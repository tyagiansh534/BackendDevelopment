# Lecture 8: Server-Side Rendering and Static Content

**Course:** Backend Development (CSFS3008) — Theory Unit 1  
**Author:** Ansh Tyagi  
**SAP ID:** 590014867  

---

## 1. Overview
This experiment demonstrates **Server-Side Rendering (SSR)** and **Static Asset Management** across two major backend ecosystems:
1. **Node.js + Express + EJS** (`Part-B-Node-Express-EJS`)
2. **Python + FastAPI + Jinja2** (`Part-C-FastAPI-Jinja2`)
3. **Shared Static Content** (`Part-D-Static-Content`)

---

## 2. Directory Structure

```
Lecture 8/
├── README.md
├── Part-B-Node-Express-EJS/         # Node.js + Express SSR
│   ├── app.js                       # Express routes and EJS engine configuration
│   ├── package.json
│   └── views/
│       ├── index.ejs                # Home view
│       └── students.ejs             # Iterative table view
├── Part-C-FastAPI-Jinja2/           # Python FastAPI SSR
│   ├── main.py                      # FastAPI app with Jinja2Templates
│   └── templates/
│       └── index.html               # Jinja2 template with loops
└── Part-D-Static-Content/           # Shared static assets
    └── public/
        └── css/
            └── style.css            # Stylesheet served via express.static / StaticFiles
```

---

## 3. How to Run

### Part B: Node.js + Express + EJS
```bash
cd "Theory/Lecture 8/Part-B-Node-Express-EJS"
npm install
node app.js
```
Open `http://localhost:3000/`

### Part C: Python FastAPI + Jinja2
```bash
cd "Theory/Lecture 8/Part-C-FastAPI-Jinja2"
py -m pip install fastapi uvicorn jinja2
py main.py
```
Open `http://127.0.0.1:8000/`

---

## 💻 Source Code

### `Part-B-Node-Express-EJS/app.js`
```javascript
const express = require('express');
const path = require('path');

const app = express();
const PORT = process.env.PORT || 3000;

// Configure EJS view engine
app.set('view engine', 'ejs');
app.set('views', path.join(__dirname, 'views'));

// Middleware for parsing URL-encoded bodies and serving static assets
app.use(express.urlencoded({ extended: true }));
app.use(express.static(path.join(__dirname, '../Part-D-Static-Content/public')));

// Sample student dataset
const students = [
    { id: 1, name: "Ansh Tyagi", sapId: "590014867", course: "B.Tech CSE", gpa: 9.1 },
    { id: 2, name: "Meera Patel", sapId: "590014868", course: "B.Tech IT", gpa: 8.8 },
    { id: 3, name: "Kabir Singh", sapId: "590014869", course: "B.Tech CSE", gpa: 8.5 }
];

// Routes
app.get('/', (req, res) => {
    res.render('index', {
        title: "Home | Lecture 8 SSR Demo",
        heading: "Server-Side Rendering with Express & EJS",
        author: "Ansh Tyagi",
        sapId: "590014867"
    });
});

app.get('/students', (req, res) => {
    res.render('students', {
        title: "Student Directory | SSR",
        students: students
    });
});

app.listen(PORT, () => {
    console.log(`Lecture 8 EJS Server running on http://localhost:${PORT}`);
});
```

### `Part-B-Node-Express-EJS/package.json`
```json
{
  "name": "lecture-8-ssr-ejs",
  "version": "1.0.0",
  "description": "Lecture 8 Part B: Server-Side Rendering with Node, Express, and EJS",
  "main": "app.js",
  "scripts": {
    "start": "node app.js"
  },
  "dependencies": {
    "ejs": "^3.1.9",
    "express": "^4.19.2"
  }
}
```

### `Part-B-Node-Express-EJS/views/index.ejs`
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title><%= title %></title>
    <link rel="stylesheet" href="/css/style.css">
</head>
<body>
    <header class="navbar">
        <div class="brand">🚀 Lecture 8 SSR Portal</div>
        <nav>
            <a href="/">Home</a>
            <a href="/students">Students Directory</a>
        </nav>
    </header>

    <main class="container">
        <h1><%= heading %></h1>
        <p class="subtitle">Demonstrating HTML generation on the server before sending to client.</p>

        <div class="card">
            <h3>Student Profile</h3>
            <p><strong>Name:</strong> <%= author %></p>
            <p><strong>SAP ID:</strong> <%= sapId %></p>
            <p><strong>Course:</strong> Backend Development (Theory Unit 1 L08)</p>
            <a href="/students" class="btn">View Students List &rarr;</a>
        </div>
    </main>
</body>
</html>
```

### `Part-B-Node-Express-EJS/views/students.ejs`
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title><%= title %></title>
    <link rel="stylesheet" href="/css/style.css">
</head>
<body>
    <header class="navbar">
        <div class="brand">🚀 Lecture 8 SSR Portal</div>
        <nav>
            <a href="/">Home</a>
            <a href="/students">Students Directory</a>
        </nav>
    </header>

    <main class="container">
        <h1>Rendered Students List</h1>
        <p class="subtitle">Dynamically evaluated on server using EJS loops.</p>

        <table>
            <thead>
                <tr>
                    <th>ID</th>
                    <th>Name</th>
                    <th>SAP ID</th>
                    <th>Course</th>
                    <th>GPA</th>
                </tr>
            </thead>
            <tbody>
                <% students.forEach(student => { %>
                    <tr>
                        <td><%= student.id %></td>
                        <td><strong><%= student.name %></strong></td>
                        <td><%= student.sapId %></td>
                        <td><%= student.course %></td>
                        <td><%= student.gpa %></td>
                    </tr>
                <% }); %>
            </tbody>
        </table>
        <br>
        <a href="/" class="btn">&larr; Back to Home</a>
    </main>
</body>
</html>
```

### `Part-C-FastAPI-Jinja2/main.py`
```python
from fastapi import FastAPI, Request
from fastapi.responses import HTMLResponse
from fastapi.staticfiles import StaticFiles
from fastapi.templating import Jinja2Templates
import os

app = FastAPI(title="Lecture 8: FastAPI + Jinja2 SSR")

# Configure directories
base_dir = os.path.dirname(os.path.abspath(__file__))
templates_dir = os.path.join(base_dir, "templates")
static_dir = os.path.join(base_dir, "../Part-D-Static-Content/public")

templates = Jinja2Templates(directory=templates_dir)
if os.path.exists(static_dir):
    app.mount("/static", StaticFiles(directory=static_dir), name="static")

courses = [
    {"code": "CSFS3008P", "name": "Backend Development Laboratory", "credits": 2},
    {"code": "CSFS3008", "name": "Backend Development Theory", "credits": 4},
    {"code": "CSAI4001", "name": "Artificial Intelligence Systems", "credits": 3}
]

@app.get("/", response_class=HTMLResponse)
async def home(request: Request):
    return templates.TemplateResponse("index.html", {
        "request": request,
        "title": "FastAPI + Jinja2 SSR",
        "author": "Ansh Tyagi",
        "sapId": "590014867",
        "courses": courses
    })

if __name__ == "__main__":
    import uvicorn
    uvicorn.run(app, host="127.0.0.1", port=8000)
```

### `Part-C-FastAPI-Jinja2/templates/index.html`
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>{{ title }}</title>
    <link rel="stylesheet" href="/static/css/style.css">
</head>
<body>
    <header class="navbar">
        <div class="brand">⚡ FastAPI + Jinja2 SSR</div>
    </header>

    <main class="container">
        <h1>Server-Side Rendering with FastAPI & Jinja2</h1>
        <p class="subtitle">Author: {{ author }} | SAP ID: {{ sapId }}</p>

        <div class="card">
            <h3>Registered Course Offerings</h3>
            <table>
                <thead>
                    <tr>
                        <th>Course Code</th>
                        <th>Course Name</th>
                        <th>Credits</th>
                    </tr>
                </thead>
                <tbody>
                    {% for c in courses %}
                    <tr>
                        <td><strong>{{ c.code }}</strong></td>
                        <td>{{ c.name }}</td>
                        <td>{{ c.credits }}</td>
                    </tr>
                    {% endfor %}
                </tbody>
            </table>
        </div>
    </main>
</body>
</html>
```

### `Part-D-Static-Content/public/css/style.css`
```css
* { box-sizing: border-box; }
body {
    font-family: 'Segoe UI', system-ui, -apple-system, sans-serif;
    background-color: #f8fafc;
    color: #0f172a;
    margin: 0;
    line-height: 1.5;
}
.navbar {
    background: #ffffff;
    border-bottom: 1px solid #e2e8f0;
    padding: 14px 24px;
    display: flex;
    justify-content: space-between;
    align-items: center;
}
.brand { font-size: 1.15rem; font-weight: 700; color: #2563eb; }
nav a { color: #64748b; text-decoration: none; margin-left: 16px; font-weight: 500; font-size: 14px; }
nav a:hover { color: #2563eb; }
.container { max-width: 800px; margin: 30px auto; padding: 0 16px; }
h1 { margin-top: 0; color: #0f172a; }
.subtitle { color: #64748b; margin-top: -6px; margin-bottom: 24px; }
.card {
    background: #ffffff;
    border: 1px solid #e2e8f0;
    border-radius: 8px;
    padding: 24px;
    box-shadow: 0 1px 3px rgba(0,0,0,0.05);
}
.btn {
    display: inline-block;
    background: #2563eb;
    color: white;
    padding: 8px 16px;
    border-radius: 6px;
    text-decoration: none;
    font-size: 14px;
    font-weight: 500;
}
.btn:hover { background: #1d4ed8; }
table { width: 100%; border-collapse: collapse; margin-top: 16px; font-size: 14px; background: white; }
th, td { padding: 12px; border: 1px solid #e2e8f0; text-align: left; }
th { background: #f1f5f9; color: #475569; }
```
