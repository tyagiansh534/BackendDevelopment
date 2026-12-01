# Experiment 11: Interactive Website Using HTML, CSS, JavaScript, and AJAX

**Course:** Backend Development Laboratory (CSFS3008P)  
**Course Outcomes:** CO2, CO3  
**Author:** Ansh Tyagi  
**SAP ID:** 590014867  

---

## 1. Objective
To design and build an interactive web portal using **HTML5, CSS3, JavaScript (ES6+), and AJAX** demonstrating:
1. Dynamic, asynchronous data consumption from both **JSON** and **XML** sources.
2. In-memory live search and multi-attribute filtering without full-page reloads.
3. Separation of presentation, application logic, and data layers.
4. On-demand course catalog fetching and responsive user interface design.

---

## 2. Directory Structure

```
Experiment 11/
├── index.html          # Interactive Academic Portal dashboard
├── style.css           # Responsive modern CSS layout and styling
├── app.js              # State management, AJAX Fetch requests, filtering and rendering
├── students.json       # JSON data source for students
├── students.xml        # XML data source for students
├── courses.json        # Course catalog data source
└── README.md           # Experiment documentation
```

---

## 3. Key Features
- **Dual Data Source Toggle:** Switch between JSON and XML endpoints with live status indicators.
- **Instant Search & Filter:** Filter by student name, ID, email, or department dropdown.
- **Computed Dashboard Metrics:** Real-time calculation of total students, average GPA, and active enrollment count.
- **Tabbed Navigation:** Seamless switching between Student Directory, Courses Catalog, and Architecture documentation.

---

## 4. How to Run
1. Open this directory in VS Code.
2. Launch `index.html` via **Live Server**.
3. Use the search bar, department filter, and data source toggle buttons to explore live AJAX requests.

---

## 💻 Source Code

### `app.js`
```javascript
let allStudents = [];
let activeSource = "JSON";

// Tab Navigation
document.querySelectorAll(".nav-tab").forEach(tab => {
    tab.addEventListener("click", () => {
        document.querySelectorAll(".nav-tab").forEach(t => t.classList.remove("active"));
        document.querySelectorAll(".tab-pane").forEach(p => p.classList.remove("active"));
        tab.classList.add("active");
        document.getElementById(`tab-${tab.dataset.tab}`).classList.add("active");

        if (tab.dataset.tab === "courses" && document.getElementById("coursesGrid").children.length === 0) {
            loadCourses();
        }
    });
});

// Update Statistics Bar
function updateStats(students) {
    document.getElementById("statTotal").textContent = students.length;
    if (students.length === 0) {
        document.getElementById("statGpa").textContent = "0.0";
        document.getElementById("statActive").textContent = "0";
        return;
    }
    const avgGpa = (students.reduce((acc, s) => acc + parseFloat(s.gpa || 0), 0) / students.length).toFixed(2);
    const activeCount = students.filter(s => s.status === "Active").length;
    document.getElementById("statGpa").textContent = avgGpa;
    document.getElementById("statActive").textContent = activeCount;
}

// Render Table Rows
function renderTable(students) {
    const tbody = document.getElementById("studentTbody");
    tbody.replaceChildren();

    if (students.length === 0) {
        tbody.innerHTML = `<tr><td colspan="7" style="text-align:center; color:#94a3b8; padding:24px;">No matching records found.</td></tr>`;
        return;
    }

    students.forEach(s => {
        const tr = document.createElement("tr");

        const statusBadge = `<span class="badge ${s.status === 'Active' ? 'badge-active' : 'badge-grad'}">${s.status}</span>`;

        tr.innerHTML = `
            <td><strong>#${s.id}</strong></td>
            <td>${s.name}</td>
            <td>${s.course}</td>
            <td>${s.semester}</td>
            <td><strong>${s.gpa}</strong></td>
            <td>${s.email}</td>
            <td>${statusBadge}</td>
        `;
        tbody.appendChild(tr);
    });
}

// Filter Logic
function applyFilters() {
    const query = document.getElementById("searchInput").value.toLowerCase().trim();
    const course = document.getElementById("courseFilter").value;

    const filtered = allStudents.filter(s => {
        const matchesQuery = s.name.toLowerCase().includes(query) ||
                             String(s.id).includes(query) ||
                             s.email.toLowerCase().includes(query);
        const matchesCourse = course === "ALL" || s.course === course;
        return matchesQuery && matchesCourse;
    });

    renderTable(filtered);
    updateStats(filtered);
}

document.getElementById("searchInput").addEventListener("input", applyFilters);
document.getElementById("courseFilter").addEventListener("change", applyFilters);

// Load JSON Students via AJAX
async function loadJsonStudents() {
    const alert = document.getElementById("statusAlert");
    alert.textContent = "Loading students asynchronously from students.json...";

    try {
        const res = await fetch("students.json");
        if (!res.ok) throw new Error(`HTTP ${res.status}`);
        const data = await res.json();
        allStudents = data.students;
        activeSource = "JSON";
        applyFilters();
        alert.textContent = `Successfully loaded ${allStudents.length} records via AJAX JSON.`;
    } catch (err) {
        alert.textContent = `Error loading JSON: ${err.message}`;
    }
}

// Load XML Students via AJAX
async function loadXmlStudents() {
    const alert = document.getElementById("statusAlert");
    alert.textContent = "Loading students asynchronously from students.xml...";

    try {
        const res = await fetch("students.xml");
        if (!res.ok) throw new Error(`HTTP ${res.status}`);
        const xmlText = await res.text();
        const xmlDoc = new DOMParser().parseFromString(xmlText, "application/xml");

        allStudents = Array.from(xmlDoc.querySelectorAll("student")).map(s => ({
            id: s.getAttribute("id"),
            name: s.querySelector("name")?.textContent || "-",
            course: s.querySelector("course")?.textContent || "-",
            semester: s.querySelector("semester")?.textContent || "-",
            gpa: s.querySelector("gpa")?.textContent || "0.0",
            email: s.querySelector("email")?.textContent || "-",
            status: s.querySelector("status")?.textContent || "Active"
        }));

        activeSource = "XML";
        applyFilters();
        alert.textContent = `Successfully parsed ${allStudents.length} records via AJAX XML (DOMParser).`;
    } catch (err) {
        alert.textContent = `Error loading XML: ${err.message}`;
    }
}

// Source toggle listeners
document.getElementById("btnSrcJson").addEventListener("click", function () {
    document.getElementById("btnSrcJson").classList.add("active");
    document.getElementById("btnSrcXml").classList.remove("active");
    loadJsonStudents();
});

document.getElementById("btnSrcXml").addEventListener("click", function () {
    document.getElementById("btnSrcXml").classList.add("active");
    document.getElementById("btnSrcJson").classList.remove("active");
    loadXmlStudents();
});

document.getElementById("btnRefresh").addEventListener("click", () => {
    if (activeSource === "JSON") loadJsonStudents();
    else loadXmlStudents();
});

// Load Courses via AJAX
async function loadCourses() {
    const status = document.getElementById("courseStatus");
    const grid = document.getElementById("coursesGrid");
    status.textContent = "Fetching courses catalog asynchronously...";

    try {
        const res = await fetch("courses.json");
        if (!res.ok) throw new Error(`HTTP ${res.status}`);
        const data = await res.json();

        grid.replaceChildren();
        data.courses.forEach(c => {
            const card = document.createElement("div");
            card.className = "course-card";
            card.innerHTML = `
                <h3>${c.title}</h3>
                <p><strong>Code:</strong> ${c.code} | <strong>Credits:</strong> ${c.credits}</p>
                <p><strong>Instructor:</strong> ${c.instructor}</p>
                <p><strong>Department:</strong> ${c.dept}</p>
            `;
            grid.appendChild(card);
        });

        status.textContent = `Catalog loaded (${data.courses.length} courses).`;
    } catch (err) {
        status.textContent = `Failed to load courses: ${err.message}`;
    }
}

document.getElementById("btnLoadCourses").addEventListener("click", loadCourses);

// Initial Load
document.addEventListener("DOMContentLoaded", () => {
    loadJsonStudents();
});
```

### `courses.json`
```json
{
  "courses": [
    { "code": "CSFS3008", "title": "Backend Development", "credits": 4, "instructor": "Dr. Prateek Raj Gautam", "dept": "CSE" },
    { "code": "CSFS3002", "title": "Data Structures & Algorithms", "credits": 4, "instructor": "Prof. R. K. Sharma", "dept": "CSE" },
    { "code": "CSIX2001", "title": "Database Management Systems", "credits": 3, "instructor": "Dr. Sunita Mehta", "dept": "IT" },
    { "code": "CSAI4001", "title": "Applied Machine Learning", "credits": 4, "instructor": "Dr. Vikram Seth", "dept": "AI & ML" }
  ]
}
```

### `index.html`
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Academic Portal | Experiment 11</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <header class="navbar">
        <div class="nav-brand">
            <span class="logo-icon">🎓</span>
            <span class="logo-text">SoCS Portal</span>
        </div>
        <nav class="nav-links">
            <button class="nav-tab active" data-tab="students">Students Directory</button>
            <button class="nav-tab" data-tab="courses">Courses Catalog</button>
            <button class="nav-tab" data-tab="about">About & Architecture</button>
        </nav>
    </header>

    <main class="main-content">
        <!-- TAB 1: STUDENTS -->
        <section id="tab-students" class="tab-pane active">
            <div class="header-actions">
                <div>
                    <h1>Student Directory</h1>
                    <p class="subtitle">Asynchronously fetched and dynamically filtered with AJAX.</p>
                </div>
                <div class="source-toggles">
                    <span>Data Source:</span>
                    <button id="btnSrcJson" class="toggle-btn active">JSON</button>
                    <button id="btnSrcXml" class="toggle-btn">XML</button>
                </div>
            </div>

            <!-- Stats Bar -->
            <div class="stats-row">
                <div class="stat-card">
                    <span class="stat-label">Total Records</span>
                    <span id="statTotal" class="stat-value">0</span>
                </div>
                <div class="stat-card">
                    <span class="stat-label">Average GPA</span>
                    <span id="statGpa" class="stat-value">0.0</span>
                </div>
                <div class="stat-card">
                    <span class="stat-label">Active Enrollments</span>
                    <span id="statActive" class="stat-value">0</span>
                </div>
            </div>

            <!-- Filter Controls -->
            <div class="controls-bar">
                <div class="search-box">
                    <input type="text" id="searchInput" placeholder="Search by name, ID, or email...">
                </div>
                <div class="filter-box">
                    <select id="courseFilter">
                        <option value="ALL">All Courses</option>
                        <option value="B.Tech CSE">B.Tech CSE</option>
                        <option value="B.Tech IT">B.Tech IT</option>
                        <option value="B.Tech AI & ML">B.Tech AI & ML</option>
                        <option value="B.Tech Cloud Computing">B.Tech Cloud Computing</option>
                    </select>
                </div>
                <button id="btnRefresh" class="btn-refresh">↻ Reload Data</button>
            </div>

            <div id="statusAlert" class="status-alert">Initialising student data via AJAX...</div>

            <div class="table-container">
                <table>
                    <thead>
                        <tr>
                            <th>ID</th>
                            <th>Student Name</th>
                            <th>Department</th>
                            <th>Semester</th>
                            <th>GPA</th>
                            <th>Email</th>
                            <th>Status</th>
                        </tr>
                    </thead>
                    <tbody id="studentTbody">
                        <tr><td colspan="7" style="text-align:center;">Loading records...</td></tr>
                    </tbody>
                </table>
            </div>
        </section>

        <!-- TAB 2: COURSES -->
        <section id="tab-courses" class="tab-pane">
            <div class="header-actions">
                <div>
                    <h1>Department Courses</h1>
                    <p class="subtitle">Loaded on-demand from <code>courses.json</code> via AJAX Fetch API.</p>
                </div>
                <button id="btnLoadCourses" class="toggle-btn active">Refresh Courses</button>
            </div>

            <div id="courseStatus" class="status-alert">Ready to load courses.</div>
            <div id="coursesGrid" class="courses-grid"></div>
        </section>

        <!-- TAB 3: ABOUT -->
        <section id="tab-about" class="tab-pane">
            <div class="card-detail">
                <h2>Experiment 11: Asynchronous Architecture</h2>
                <p>This web application combines modern <strong>HTML5, CSS3, JavaScript (ES6+), and AJAX</strong> to demonstrate a decoupled single-page application model:</p>
                <ul>
                    <li><strong>Decoupled Presentation & Data:</strong> The frontend layout renders instantly while data payloads (JSON and XML) are loaded over HTTP without page refreshes.</li>
                    <li><strong>Dual Format Support:</strong> Demonstrates real-time switching between native JSON deserialization (`response.json()`) and XML Document Object traversal (`DOMParser`).</li>
                    <li><strong>Client-Side Processing:</strong> In-memory filtering and multi-criteria searching without redundant network overhead.</li>
                    <li><strong>Graceful Error Handling:</strong> Intercepts network disruptions, HTTP 404/500 errors, and provides user feedback alerts.</li>
                </ul>
            </div>
        </section>
    </main>

    <footer class="footer">
        <p>Backend Development Laboratory (CSFS3008P) | Ansh Tyagi (SAP ID: 590014867)</p>
    </footer>

    <script src="app.js"></script>
</body>
</html>
```

### `students.json`
```json
{
  "students": [
    { "id": 101, "name": "Aarav Sharma", "course": "B.Tech CSE", "semester": "V", "gpa": 8.9, "email": "aarav.sharma@example.com", "status": "Active" },
    { "id": 102, "name": "Meera Patel", "course": "B.Tech IT", "semester": "V", "gpa": 9.2, "email": "meera.patel@example.com", "status": "Active" },
    { "id": 103, "name": "Kabir Singh", "course": "B.Tech CSE", "semester": "VII", "gpa": 7.8, "email": "kabir.singh@example.com", "status": "Active" },
    { "id": 104, "name": "Riya Sen", "course": "B.Tech AI & ML", "semester": "V", "gpa": 9.5, "email": "riya.sen@example.com", "status": "Active" },
    { "id": 105, "name": "Devansh Verma", "course": "B.Tech Cloud Computing", "semester": "VII", "gpa": 8.4, "email": "devansh.verma@example.com", "status": "Graduated" },
    { "id": 106, "name": "Simran Kaur", "course": "B.Tech IT", "semester": "III", "gpa": 8.7, "email": "simran.kaur@example.com", "status": "Active" },
    { "id": 107, "name": "Ishaan Joshi", "course": "B.Tech AI & ML", "semester": "III", "gpa": 8.1, "email": "ishaan.joshi@example.com", "status": "Active" }
  ]
}
```

### `students.xml`
```xml
<?xml version="1.0" encoding="UTF-8"?>
<students>
    <student id="101">
        <name>Aarav Sharma</name>
        <course>B.Tech CSE</course>
        <semester>V</semester>
        <gpa>8.9</gpa>
        <email>aarav.sharma@example.com</email>
        <status>Active</status>
    </student>
    <student id="102">
        <name>Meera Patel</name>
        <course>B.Tech IT</course>
        <semester>V</semester>
        <gpa>9.2</gpa>
        <email>meera.patel@example.com</email>
        <status>Active</status>
    </student>
    <student id="103">
        <name>Kabir Singh</name>
        <course>B.Tech CSE</course>
        <semester>VII</semester>
        <gpa>7.8</gpa>
        <email>kabir.singh@example.com</email>
        <status>Active</status>
    </student>
    <student id="104">
        <name>Riya Sen</name>
        <course>B.Tech AI &amp; ML</course>
        <semester>V</semester>
        <gpa>9.5</gpa>
        <email>riya.sen@example.com</email>
        <status>Active</status>
    </student>
    <student id="105">
        <name>Devansh Verma</name>
        <course>B.Tech Cloud Computing</course>
        <semester>VII</semester>
        <gpa>8.4</gpa>
        <email>devansh.verma@example.com</email>
        <status>Graduated</status>
    </student>
</students>
```

### `style.css`
```css
:root {
    --primary: #2563eb;
    --primary-dark: #1d4ed8;
    --bg: #f8fafc;
    --card-bg: #ffffff;
    --text: #0f172a;
    --text-muted: #64748b;
    --border: #e2e8f0;
    --success: #16a34a;
    --error: #dc2626;
}
* { box-sizing: border-box; }
body {
    margin: 0;
    font-family: 'Segoe UI', system-ui, -apple-system, sans-serif;
    background-color: var(--bg);
    color: var(--text);
    line-height: 1.5;
}
.navbar {
    background: #ffffff;
    border-bottom: 1px solid var(--border);
    padding: 0 24px;
    display: flex;
    justify-content: space-between;
    align-items: center;
    height: 64px;
}
.nav-brand { font-size: 1.2rem; font-weight: 700; color: var(--primary); display: flex; align-items: center; gap: 8px; }
.nav-links { display: flex; gap: 8px; }
.nav-tab {
    background: transparent;
    border: none;
    padding: 8px 16px;
    font-size: 14px;
    font-weight: 500;
    color: var(--text-muted);
    cursor: pointer;
    border-radius: 6px;
    transition: all 0.2s;
}
.nav-tab:hover { background: #f1f5f9; color: var(--text); }
.nav-tab.active { background: #eff6ff; color: var(--primary); font-weight: 600; }
.main-content { max-width: 1100px; margin: 30px auto; padding: 0 20px; }
.tab-pane { display: none; }
.tab-pane.active { display: block; }
.header-actions { display: flex; justify-content: space-between; align-items: center; flex-wrap: wrap; margin-bottom: 20px; }
h1 { margin: 0 0 4px 0; font-size: 1.8rem; }
.subtitle { margin: 0; color: var(--text-muted); font-size: 0.95rem; }
.source-toggles { display: flex; align-items: center; gap: 8px; font-size: 14px; font-weight: 500; }
.toggle-btn {
    border: 1px solid var(--border);
    background: white;
    padding: 6px 14px;
    border-radius: 6px;
    cursor: pointer;
    font-size: 13px;
    font-weight: 600;
    color: var(--text-muted);
}
.toggle-btn.active { background: var(--primary); color: white; border-color: var(--primary); }
.stats-row { display: grid; grid-template-columns: repeat(auto-fit, minmax(200px, 1fr)); gap: 16px; margin-bottom: 24px; }
.stat-card {
    background: var(--card-bg);
    border: 1px solid var(--border);
    border-radius: 8px;
    padding: 16px 20px;
    box-shadow: 0 1px 3px rgba(0,0,0,0.03);
}
.stat-label { font-size: 12px; font-weight: 600; text-transform: uppercase; color: var(--text-muted); display: block; }
.stat-value { font-size: 24px; font-weight: 700; color: var(--primary); margin-top: 4px; display: block; }
.controls-bar {
    display: flex;
    gap: 12px;
    margin-bottom: 20px;
    flex-wrap: wrap;
}
.search-box { flex: 1; min-width: 250px; }
input[type="text"], select {
    width: 100%;
    padding: 10px 14px;
    border: 1px solid var(--border);
    border-radius: 6px;
    font-size: 14px;
    background: white;
}
.btn-refresh {
    background: #f1f5f9;
    border: 1px solid var(--border);
    padding: 10px 16px;
    border-radius: 6px;
    cursor: pointer;
    font-size: 14px;
    font-weight: 500;
}
.btn-refresh:hover { background: #e2e8f0; }
.status-alert {
    padding: 10px 16px;
    border-radius: 6px;
    font-size: 13px;
    margin-bottom: 16px;
    background: #eff6ff;
    border-left: 4px solid var(--primary);
    color: #1e40af;
}
.table-container { background: white; border: 1px solid var(--border); border-radius: 8px; overflow-x: auto; }
table { width: 100%; border-collapse: collapse; font-size: 14px; }
th, td { padding: 12px 16px; text-align: left; border-bottom: 1px solid var(--border); }
th { background: #f8fafc; color: var(--text-muted); font-weight: 600; }
tr:hover { background: #f8fafc; }
.badge { display: inline-block; padding: 3px 8px; border-radius: 12px; font-size: 11px; font-weight: 600; }
.badge-active { background: #dcfce7; color: #166534; }
.badge-grad { background: #e2e8f0; color: #475569; }
.courses-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(280px, 1fr)); gap: 16px; margin-top: 16px; }
.course-card {
    background: white;
    border: 1px solid var(--border);
    border-radius: 8px;
    padding: 20px;
}
.course-card h3 { margin: 0 0 8px 0; color: var(--primary); font-size: 1.15rem; }
.course-card p { margin: 4px 0; font-size: 13px; color: var(--text-muted); }
.card-detail { background: white; border: 1px solid var(--border); border-radius: 8px; padding: 24px; }
.footer { text-align: center; margin-top: 50px; padding: 24px 0; font-size: 13px; color: var(--text-muted); border-top: 1px solid var(--border); }
```
