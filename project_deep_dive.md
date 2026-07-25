# SearchEngineAccio — Complete Project Deep-Dive (TCS Prime Interview Prep)

---

## 1. What Is This Project?

**SearchEngineAccio** is a **keyword-based search engine web application** built with Java Servlets, JSP, MySQL, and Maven. The concept is inspired by how real search engines work — a **web crawler** (external/pre-run component) uses **Depth-First Search (DFS)** to traverse web pages, stores them in a MySQL database, and then the web application lets users search through those crawled pages by keyword relevance.

### One-Liner for Interview
> *"I built a search engine that uses DFS-based web crawling to discover and store web pages in a MySQL database, then ranks and retrieves them by keyword occurrence count when a user searches."*

---

## 2. Architecture Overview

```mermaid
flowchart LR
    subgraph "Frontend (JSP)"
        A["index.jsp\n(Search Box)"]
        B["search.jsp\n(Results Table)"]
        C["history.jsp\n(Search History)"]
    end
    subgraph "Backend (Java Servlets)"
        D["Search Servlet\n(/Search)"]
        E["History Servlet\n(/History)"]
    end
    subgraph "Database (MySQL)"
        F["pages table\n(pageTitle, pageLink, pageData)"]
        G["history table\n(keyword, searchLink)"]
    end
    subgraph "Offline Component"
        H["Web Crawler\n(DFS-based)"]
    end

    A -->|"GET /Search?keyword=X"| D
    A -->|"GET /History"| E
    D -->|"INSERT into history"| G
    D -->|"SELECT from pages\n(ranked by occurrence)"| F
    D -->|"forward"| B
    E -->|"SELECT * from history"| G
    E -->|"forward"| C
    H -->|"Crawls web, stores\npageTitle + pageLink + pageData"| F
```

---

## 3. How DFS (Depth-First Search) Is Used

The project name says "SearchEngineUsingDFS" — this refers to the **web crawling strategy**:

### What Is a Web Crawler?
A web crawler is a program that automatically browses the internet, starting from a seed URL, following hyperlinks, and downloading page content.

### Why DFS?
- **DFS** starts at a seed URL and follows the **first link** it finds on that page, then the first link on *that* page, and so on — going **deep** before backtracking.
- It uses a **Stack** (or recursion) to track which pages to visit next.
- Contrast with **BFS (Breadth-First Search)**, which uses a Queue and explores all links at the current depth before going deeper.

### DFS Crawling Algorithm (Pseudocode)
```
function DFS_Crawl(seedURL):
    create empty Stack
    create empty Set called visited
    push seedURL onto Stack

    while Stack is not empty:
        currentURL = pop from Stack
        if currentURL is in visited:
            continue
        
        add currentURL to visited
        page = download(currentURL)
        
        store page.title, page.url, page.content → MySQL "pages" table
        
        for each link in page.links:
            if link not in visited:
                push link onto Stack
```

### Key Data Structures
| Data Structure | Purpose |
|---|---|
| **Stack** | Stores URLs to visit next (LIFO = depth-first behavior) |
| **HashSet (visited)** | Prevents revisiting the same page (avoids infinite loops) |

> **Interview Tip**: The crawler itself is a **pre-processing/offline step**. It runs separately to populate the `pages` table. The web app you see in the code is the **online/query-time** component that searches the already-crawled data.

---

## 4. File-by-File Breakdown

### Backend (Java — `com.Accio` package)

| File | Role |
|---|---|
| [DatabaseConnection.java](file:///c:/Resume_Projects/SearchEngineUsingDFS/src/main/java/com/Accio/DatabaseConnection.java) | **Singleton** database connection manager. Uses JDBC to connect to MySQL (`searchaccio` database). Implements lazy initialization — creates connection only on first call. |
| [Search.java](file:///c:/Resume_Projects/SearchEngineUsingDFS/src/main/java/com/Accio/Search.java) | **Core Servlet** mapped to `/Search`. Takes a keyword, logs it to `history` table, queries the `pages` table with a **keyword frequency ranking algorithm**, and forwards the top 30 results to `search.jsp`. |
| [SearchResult.java](file:///c:/Resume_Projects/SearchEngineUsingDFS/src/main/java/com/Accio/SearchResult.java) | **POJO/Model** class with `pageTitle` and `pageLink` fields + getters/setters. Used to transport search result data from Servlet to JSP. |
| [History.java](file:///c:/Resume_Projects/SearchEngineUsingDFS/src/main/java/com/Accio/History.java) | **Servlet** mapped to `/History`. Fetches all past search keywords from the `history` table and forwards them to `history.jsp`. |
| [HistoryResult.java](file:///c:/Resume_Projects/SearchEngineUsingDFS/src/main/java/com/Accio/HistoryResult.java) | **POJO/Model** class with `keyword` and `link` fields + getters/setters. |

### Frontend (JSP + CSS)

| File | Role |
|---|---|
| [index.jsp](file:///c:/Resume_Projects/SearchEngineUsingDFS/src/main/webapp/index.jsp) | **Home page** — a search box input and two buttons: "Search" and "History". |
| [search.jsp](file:///c:/Resume_Projects/SearchEngineUsingDFS/src/main/webapp/search.jsp) | **Results page** — displays search results in a table (Title + clickable Link). Uses JSP scriptlets to iterate over `ArrayList<SearchResult>`. |
| [history.jsp](file:///c:/Resume_Projects/SearchEngineUsingDFS/src/main/webapp/history.jsp) | **History page** — shows all past searches (Keyword + Link) in a table. |
| [styles.css](file:///c:/Resume_Projects/SearchEngineUsingDFS/src/main/webapp/styles.css) | Basic styling — centered layout, styled input/button, inline-block result tables. |

### Configuration

| File | Role |
|---|---|
| [web.xml](file:///c:/Resume_Projects/SearchEngineUsingDFS/src/main/webapp/WEB-INF/web.xml) | Deployment descriptor (minimal — servlets are configured via `@WebServlet` annotations). |
| [pom.xml](file:///c:/Resume_Projects/SearchEngineUsingDFS/pom.xml) | Maven build config. Dependencies: `javax.servlet-api 4.0.1` and `JUnit 3.8.1`. Packages as WAR file. |

---

## 5. The Ranking Algorithm — How Search Results Are Ordered

This is the **most interesting part** for an interview. The SQL query in [Search.java (line 30)](file:///c:/Resume_Projects/SearchEngineUsingDFS/src/main/java/com/Accio/Search.java#L30) is:

```sql
SELECT pageTitle, pageLink,
  (LENGTH(LOWER(pageData)) - LENGTH(REPLACE(LOWER(pageData), 'keyword', ''))) / LENGTH('keyword')
  AS countoccurence
FROM pages
ORDER BY countoccurence DESC
LIMIT 30;
```

### How It Works (Step by Step):
1. **`LOWER(pageData)`** — converts page content to lowercase (case-insensitive search)
2. **`REPLACE(LOWER(pageData), 'keyword', '')`** — removes all occurrences of the keyword from the text
3. **`LENGTH(original) - LENGTH(after_removal)`** — gives the total characters removed
4. **`÷ LENGTH('keyword')`** — divides by keyword length to get the **exact count of occurrences**
5. **`ORDER BY countoccurence DESC`** — pages with the most keyword matches appear first
6. **`LIMIT 30`** — returns only the top 30 most relevant results

### Example
If `pageData` = "java is great and java is fun" and keyword = "java":
- Original length = 29
- After removing "java": " is great and  is fun" → length = 21
- Difference = 29 - 21 = 8
- 8 ÷ 4 (length of "java") = **2 occurrences** ✓

> **Interview Tip**: This is essentially a **TF (Term Frequency)** ranking — a simplified version of what real search engines use (TF-IDF). Be prepared to discuss TF-IDF if asked how you'd improve it.

---

## 6. Database Schema

The MySQL database `searchaccio` has two tables:

### `pages` table (populated by the DFS crawler)
| Column | Type | Description |
|---|---|---|
| `pageTitle` | VARCHAR | Title of the crawled web page |
| `pageLink` | VARCHAR | URL of the web page |
| `pageData` | TEXT/LONGTEXT | Full text content of the page (used for keyword matching) |

### `history` table (populated by the Search servlet at query time)
| Column | Type | Description |
|---|---|---|
| `keyword` | VARCHAR | The search term entered by the user |
| `searchLink` | VARCHAR | The full URL of that search query |

---

## 7. Technology Stack

| Layer | Technology | Version/Details |
|---|---|---|
| **Language** | Java | Core language |
| **Build Tool** | Apache Maven | Manages dependencies, builds WAR file |
| **Web Framework** | Java Servlets + JSP | `javax.servlet-api 4.0.1` |
| **Server** | Apache Tomcat | Application server (deploys WAR) |
| **Database** | MySQL | `searchaccio` database, JDBC driver: `com.mysql.cj.jdbc.Driver` |
| **Frontend** | HTML + CSS + JSP scriptlets | Server-side rendered pages |
| **Algorithm** | DFS (Depth-First Search) | Used for web crawling |
| **Testing** | JUnit | `3.8.1` (included in pom.xml) |
| **Design Pattern** | Singleton | `DatabaseConnection` uses lazy initialization |
| **Architecture** | MVC | Model (POJOs) → Controller (Servlets) → View (JSPs) |

---

## 8. Design Patterns & Concepts Used

### 1. MVC (Model-View-Controller)
- **Model**: `SearchResult.java`, `HistoryResult.java` — data carriers
- **View**: `index.jsp`, `search.jsp`, `history.jsp` — display layer
- **Controller**: `Search.java`, `History.java` (Servlets) — business logic

### 2. Singleton Pattern
- `DatabaseConnection.java` maintains a **single static `Connection` object** — if it already exists, it returns the same one (lazy initialization)

### 3. Request-Forward Pattern
- Servlets process data, set request attributes, and **forward** to JSPs using `request.getRequestDispatcher("/search.jsp").forward(request, response)`
- This is server-side forwarding (URL doesn't change in the browser)

---

## 9. Flow of Execution

### When User Searches:
```
1. User types keyword in index.jsp → clicks "Search"
2. Browser sends GET request: /Search?keyword=java
3. Search Servlet receives the request
4. INSERT keyword + search URL into `history` table
5. Execute ranking SQL query on `pages` table
6. Build ArrayList<SearchResult> from ResultSet
7. Set "results" as request attribute
8. Forward to search.jsp
9. search.jsp iterates over results → renders HTML table
10. User sees ranked results with clickable links
```

### When User Clicks "History":
```
1. User clicks "History" button on index.jsp
2. Browser sends GET: /History
3. History Servlet queries `SELECT * FROM history`
4. Builds ArrayList<HistoryResult>
5. Forwards to history.jsp
6. history.jsp renders the history table
```

---

## 10. Key Interview Questions & Answers

### Q1: "Why did you choose DFS over BFS for crawling?"
> DFS is memory-efficient — it uses a stack (O(depth)) vs BFS's queue (O(breadth)). For deep websites with hierarchical structures (like documentation sites), DFS naturally follows link chains to their end. However, BFS would be better for finding all pages close to the seed URL quickly.

### Q2: "How do you handle duplicate pages in the crawler?"
> We maintain a **visited set (HashSet)** that stores URLs already crawled. Before crawling any URL, we check if it's already in the set. This prevents infinite loops from circular links.

### Q3: "Is your search SQL query vulnerable to SQL injection?"
> Yes — the keyword is **string-concatenated** into the SQL query on line 30 of Search.java, which is a vulnerability. The history INSERT uses `PreparedStatement` correctly, but the search query does not. To fix it, I would use a stored procedure or implement the counting logic in Java after fetching data.

### Q4: "How would you improve the ranking?"
> - Implement **TF-IDF** (Term Frequency × Inverse Document Frequency) instead of just raw occurrence count
> - Add **page rank** based on incoming links (like Google's PageRank)
> - Use an **inverted index** for O(1) keyword lookups instead of scanning every page
> - Add **stemming** (e.g., "running" → "run") for better matching

### Q5: "What is the Singleton pattern and where did you use it?"
> Singleton ensures a class has only one instance. `DatabaseConnection` keeps a single static `Connection` object. On the first call, it creates the connection; subsequent calls reuse it. This avoids the overhead of creating new database connections repeatedly.

### Q6: "Explain the MVC architecture in your project."
> **Model**: `SearchResult` and `HistoryResult` are plain Java objects (POJOs) that carry data. **View**: JSP pages render the HTML. **Controller**: Servlets (`Search`, `History`) handle HTTP requests, interact with the database, and forward data to views.

### Q7: "What is the difference between `forward()` and `redirect()`?"
> `forward()` is server-side — the server internally passes the request to another resource; the URL in the browser doesn't change. `redirect()` sends a response to the browser telling it to make a new request to a different URL. I used `forward()` because the JSP needs access to the request attributes set by the servlet.

### Q8: "Why Maven?"
> Maven manages project dependencies (Servlet API, JUnit), standardizes the project structure, and automates building the WAR file for deployment on Tomcat.

### Q9: "What is a WAR file?"
> **Web Application Archive** — a packaged format for deploying Java web applications to a servlet container like Tomcat. It contains compiled classes, JSPs, configuration files, and static resources in a standardized directory structure.

### Q10: "What are the limitations of your project?"
> - SQL injection vulnerability in the search query
> - No pagination (only top 30 results)
> - No caching — every search hits the database
> - Ranking is based only on term frequency, not semantic understanding
> - The crawler component is separate/offline — doesn't update in real-time
> - Database credentials are hardcoded

---

## 11. Concepts You Should Be Ready to Explain

| Concept | Why It Matters |
|---|---|
| **DFS vs BFS** | Core algorithm choice — know time/space complexity: DFS = O(V+E) time, O(V) space |
| **Stack vs Queue** | DFS uses Stack (LIFO), BFS uses Queue (FIFO) |
| **Graph Traversal** | The web is a directed graph — pages are nodes, hyperlinks are edges |
| **Servlet Lifecycle** | `init()` → `service()` → `destroy()` — managed by the servlet container |
| **JDBC** | Java Database Connectivity — the API used to connect to MySQL |
| **PreparedStatement vs Statement** | PreparedStatement prevents SQL injection; Statement is vulnerable |
| **HTTP GET vs POST** | This project uses GET. GET sends data in URL params; POST sends in request body |
| **JSP Scriptlets** | `<% %>` for Java code, `<%= %>` for expression output — embedded in HTML |
| **WAR deployment** | How Tomcat deploys web apps |
| **Inverted Index** | How real search engines work — improvement over your approach |

---

## 12. Summary (Your Elevator Pitch)

> *"I built a search engine called SearchEngineAccio using Java Servlets, JSP, and MySQL. The system has two phases: first, a DFS-based web crawler traverses web pages starting from seed URLs, following hyperlinks depth-first using a stack, and stores the page title, URL, and full text content in a MySQL database. Second, when a user searches, the application calculates keyword frequency in each stored page using a SQL-based term counting formula, ranks results by relevance, and displays the top 30 matches. It also maintains a search history. The project follows MVC architecture, uses the Singleton pattern for database connections, and is built with Maven and deployed on Tomcat as a WAR file."*
