# Experiment 09: Programs Using AJAX with HTML, XML, and JSON Data

**Course:** Backend Development Laboratory (CSFS3008P)  
**Author:** Ansh Tyagi  
**SAP ID:** 590014867  

---

## 1. Objective
To understand and implement **Asynchronous JavaScript and XML (AJAX)** using modern JavaScript (`fetch`, `async`/`await`), and demonstrate dynamic data exchange with:
- **JSON** (`students.json` with `response.json()`)
- **XML** (`students.xml` with `response.text()` and `DOMParser`)
- **HTML fragments** (`notice.html` dynamically injected into the DOM)

---

## 2. Directory Structure

```
Experiment 09/
├── index.html          # Web interface for AJAX operations
├── style.css           # Modern stylesheet
├── app.js              # Fetch API request logic and DOM manipulation
├── students.json       # JSON data interchange format
├── students.xml        # Hierarchical XML data source
├── notice.html         # Asynchronous HTML snippet
└── README.md           # Experiment documentation
```

---

## 3. How to Run
Run via a local HTTP web server (e.g., Live Server in VS Code):
1. Right-click `index.html` > **Open with Live Server**.
2. Click **Fetch JSON Students** to parse and display structured student JSON.
3. Click **Fetch XML Students** to retrieve XML and parse nodes via `DOMParser`.
4. Click **Fetch HTML Notice** to demonstrate asynchronous partial HTML page updates.
5. Inspect the Network tab in DevTools (**F12**) to observe HTTP status codes, response headers, and payloads.

---

## 💻 Source Code

### `app.js`
```javascript
const tableBody = document.querySelector("#studentTable");
const statusMessage = document.querySelector("#status");
const htmlContainer = document.querySelector("#htmlNoticeContainer");

// Display tabular records
function displayStudents(students, format) {
    tableBody.replaceChildren();
    htmlContainer.style.display = "none";
    document.querySelector("#studentTableContainer").style.display = "table";

    students.forEach(student => {
        const row = document.createElement("tr");

        [student.id, student.name, student.course, student.semester, student.email].forEach(val => {
            const cell = document.createElement("td");
            cell.textContent = val;
            row.appendChild(cell);
        });

        tableBody.appendChild(row);
    });

    statusMessage.className = "status success";
    statusMessage.textContent = `Successfully loaded ${students.length} records using ${format}.`;
}

// 1. Fetch JSON Data
document.querySelector("#loadJsonBtn").addEventListener("click", async () => {
    statusMessage.className = "status loading";
    statusMessage.textContent = "Requesting students.json via AJAX Fetch...";

    try {
        const response = await fetch("students.json");
        if (!response.ok) throw new Error(`HTTP error: ${response.status}`);

        const data = await response.json();
        displayStudents(data.students, "JSON");
    } catch (err) {
        statusMessage.className = "status error";
        statusMessage.textContent = `Failed to load JSON: ${err.message}`;
    }
});

// 2. Fetch XML Data
document.querySelector("#loadXmlBtn").addEventListener("click", async () => {
    statusMessage.className = "status loading";
    statusMessage.textContent = "Requesting students.xml via AJAX Fetch...";

    try {
        const response = await fetch("students.xml");
        if (!response.ok) throw new Error(`HTTP error: ${response.status}`);

        const xmlText = await response.text();
        const xmlDoc = new DOMParser().parseFromString(xmlText, "application/xml");

        if (xmlDoc.querySelector("parsererror")) {
            throw new Error("Invalid XML document returned from server.");
        }

        const students = Array.from(xmlDoc.querySelectorAll("student")).map(s => ({
            id: s.getAttribute("id"),
            name: s.querySelector("name")?.textContent || "-",
            course: s.querySelector("course")?.textContent || "-",
            semester: s.querySelector("semester")?.textContent || "-",
            email: s.querySelector("email")?.textContent || "-"
        }));

        displayStudents(students, "XML (DOMParser)");
    } catch (err) {
        statusMessage.className = "status error";
        statusMessage.textContent = `Failed to load XML: ${err.message}`;
    }
});

// 3. Fetch HTML Fragment
document.querySelector("#loadHtmlBtn").addEventListener("click", async () => {
    statusMessage.className = "status loading";
    statusMessage.textContent = "Requesting notice.html via AJAX Fetch...";

    try {
        const response = await fetch("notice.html");
        if (!response.ok) throw new Error(`HTTP error: ${response.status}`);

        const html = await response.text();
        document.querySelector("#studentTableContainer").style.display = "none";
        htmlContainer.innerHTML = html;
        htmlContainer.style.display = "block";

        statusMessage.className = "status success";
        statusMessage.textContent = "HTML fragment loaded successfully via AJAX.";
    } catch (err) {
        statusMessage.className = "status error";
        statusMessage.textContent = `Failed to load HTML: ${err.message}`;
    }
});
```

### `index.html`
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Experiment 09: Asynchronous Data Exchange Using AJAX</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <main class="container">
        <h1>Experiment 09: AJAX with JSON, XML and HTML</h1>
        <p class="desc">Asynchronous JavaScript and XML (AJAX) data retrieval using the modern Fetch API.</p>

        <div class="btn-group">
            <button id="loadJsonBtn" class="btn-json">Fetch JSON Students</button>
            <button id="loadXmlBtn" class="btn-xml">Fetch XML Students</button>
            <button id="loadHtmlBtn" class="btn-html">Fetch HTML Notice</button>
        </div>

        <div id="status" class="status">Click any button above to make an asynchronous HTTP request.</div>

        <table id="studentTableContainer">
            <thead>
                <tr>
                    <th>ID</th>
                    <th>Name</th>
                    <th>Course</th>
                    <th>Semester</th>
                    <th>Email</th>
                </tr>
            </thead>
            <tbody id="studentTable">
                <tr>
                    <td colspan="5" style="text-align:center; color:#94a3b8;">No records loaded yet.</td>
                </tr>
            </tbody>
        </table>

        <div id="htmlNoticeContainer" style="display: none;"></div>
    </main>

    <script src="app.js"></script>
</body>
</html>
```

### `notice.html`
```html
<div class="html-card">
    <h3>Asynchronous HTML Content Loaded</h3>
    <p>This snippet was fetched dynamically via <strong>AJAX (Fetch API)</strong> from <code>notice.html</code> without reloading the page.</p>
    <ul>
        <li><strong>Server Status:</strong> Online (200 OK)</li>
        <li><strong>Payload Format:</strong> text/html</li>
        <li><strong>Cache Header:</strong> no-cache</li>
    </ul>
</div>
```

### `students.json`
```json
{
  "students": [
    { "id": 101, "name": "Aarav Sharma", "course": "B.Tech CSE", "semester": "V", "email": "aarav.sharma@example.com" },
    { "id": 102, "name": "Meera Patel", "course": "B.Tech IT", "semester": "V", "email": "meera.patel@example.com" },
    { "id": 103, "name": "Kabir Singh", "course": "B.Tech CSE", "semester": "VII", "email": "kabir.singh@example.com" },
    { "id": 104, "name": "Riya Sen", "course": "B.Tech AI & ML", "semester": "V", "email": "riya.sen@example.com" },
    { "id": 105, "name": "Devansh Verma", "course": "B.Tech Cloud Computing", "semester": "VII", "email": "devansh.verma@example.com" }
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
        <email>aarav.sharma@example.com</email>
    </student>
    <student id="102">
        <name>Meera Patel</name>
        <course>B.Tech IT</course>
        <semester>V</semester>
        <email>meera.patel@example.com</email>
    </student>
    <student id="103">
        <name>Kabir Singh</name>
        <course>B.Tech CSE</course>
        <semester>VII</semester>
        <email>kabir.singh@example.com</email>
    </student>
    <student id="104">
        <name>Riya Sen</name>
        <course>B.Tech AI &amp; ML</course>
        <semester>V</semester>
        <email>riya.sen@example.com</email>
    </student>
    <student id="105">
        <name>Devansh Verma</name>
        <course>B.Tech Cloud Computing</course>
        <semester>VII</semester>
        <email>devansh.verma@example.com</email>
    </student>
</students>
```

### `style.css`
```css
* { box-sizing: border-box; }
body {
    font-family: 'Segoe UI', system-ui, -apple-system, sans-serif;
    background: #f1f5f9;
    color: #1e293b;
    margin: 0;
    padding: 30px 16px;
}
.container {
    max-width: 900px;
    margin: 0 auto;
    background: #ffffff;
    border-radius: 10px;
    padding: 30px;
    box-shadow: 0 4px 6px -1px rgba(0,0,0,0.1);
}
h1 { margin-top: 0; color: #0f172a; font-size: 1.8rem; }
p.desc { color: #64748b; font-size: 0.95rem; margin-bottom: 20px; }
.btn-group { display: flex; gap: 10px; flex-wrap: wrap; margin-bottom: 20px; }
button {
    background: #2563eb;
    color: white;
    border: none;
    padding: 10px 18px;
    border-radius: 6px;
    font-size: 14px;
    font-weight: 500;
    cursor: pointer;
    transition: background 0.2s;
}
button:hover { background: #1d4ed8; }
.btn-xml { background: #059669; }
.btn-xml:hover { background: #047857; }
.btn-html { background: #7c3aed; }
.btn-html:hover { background: #6d28d9; }
.status {
    padding: 12px;
    border-radius: 6px;
    font-size: 14px;
    margin-bottom: 20px;
    background: #f8fafc;
    border-left: 4px solid #cbd5e1;
}
.status.loading { background: #eff6ff; border-left-color: #3b82f6; color: #1e40af; }
.status.success { background: #f0fdf4; border-left-color: #22c55e; color: #15803d; }
.status.error { background: #fef2f2; border-left-color: #ef4444; color: #b91c1c; }
table {
    width: 100%;
    border-collapse: collapse;
    margin-top: 10px;
}
th, td {
    padding: 12px;
    border: 1px solid #e2e8f0;
    text-align: left;
    font-size: 14px;
}
th { background: #f8fafc; color: #475569; font-weight: 600; }
tr:nth-child(even) { background: #f8fafc; }
.html-card {
    background: #faf5ff;
    border: 1px solid #e9d5ff;
    border-radius: 8px;
    padding: 20px;
    margin-top: 15px;
}
.html-card h3 { margin-top: 0; color: #6b21a8; }
```
