# Lecture 03: Setting Up the Backend Environment

**Course Outcome:** CO1 – Understand HTTP fundamentals and set up a working backend development environment.  
**Author:** Ansh Tyagi (SAP ID: 590014867)

---

## 1. Overview
This lecture covers the foundational concepts of backend development and HTTP:
- **HTTP Request-Response Cycle**: Request method, headers, URL, body, status codes.
- **HTTP Methods**: `GET`, `POST`, `PUT`, `PATCH`, `DELETE`.
- **Status Codes**: 
  - `200 OK`, `201 Created`
  - `400 Bad Request`, `404 Not Found`
  - `500 Internal Server Error`
- **Environment Setup**: Running server applications in Node.js (Express) and Python (Flask).

---

## 2. Directory Structure
```
Lecture 3/
├── express-demo/
│   ├── package.json
│   └── server.js
├── flask-demo/
│   ├── app.py
│   └── requirements.txt
└── README.md
```

---

## 3. Running and Testing

### Express.js Server (Port 3000)
```bash
cd express-demo
npm install
node server.js
```
- Home: `http://localhost:3000/`
- JSON Students: `http://localhost:3000/students`
- Single Student: `http://localhost:3000/students/1`
- HTML View: `http://localhost:3000/view/students`

### Flask Server (Port 5000)
```bash
cd flask-demo
py app.py
```
- Home: `http://127.0.0.1:5000/`
- Students: `http://127.0.0.1:5000/students`
- Single Student: `http://127.0.0.1:5000/students/1`

---

## 💻 Source Code

### `express-demo/package.json`
```json
{
  "name": "lecture-03-express-demo",
  "version": "1.0.0",
  "description": "Lecture 03 - Setting Up Backend Environment with Express.js",
  "main": "server.js",
  "scripts": {
    "start": "node server.js"
  },
  "keywords": ["express", "backend", "http"],
  "author": "Ansh Tyagi (SAP ID: 590014867)",
  "license": "ISC",
  "dependencies": {
    "express": "^4.19.2"
  }
}
```

### `express-demo/server.js`
```javascript
const express = require("express");
const app = express();
const PORT = process.env.PORT || 3000;

app.use(express.json());

// In-memory student records
const students = [
    { id: 1, name: "Aarav", branch: "CSE", rollNo: 1 },
    { id: 2, name: "Diya", branch: "ECE", rollNo: 2 },
    { id: 3, name: "Rohan", branch: "IT", rollNo: 3 }
];

// Task 1: Root endpoint
app.get("/", (req, res) => {
    res.send("<h1>Student Management API</h1><p>Backend Server Running (Express.js)</p>");
});

// Task 2 & 3: List all students (JSON)
app.get("/students", (req, res) => {
    res.json({
        success: true,
        count: students.length,
        students: students
    });
});

// Task 2 & 3: Get student by ID
app.get("/students/:id", (req, res) => {
    const studentId = parseInt(req.params.id, 10);
    const student = students.find(s => s.id === studentId);
    if (student) {
        res.json({ success: true, student });
    } else {
        res.status(404).json({ success: false, error: "Student not found" });
    }
});

// Task 4: HTML formatted view
app.get("/view/students", (req, res) => {
    const studentListHtml = students
        .map(s => `<li><strong>${s.name}</strong> - Branch: ${s.branch} (Roll: ${s.rollNo})</li>`)
        .join("");
    res.send(`
        <!DOCTYPE html>
        <html>
        <head><title>Student Directory</title></head>
        <body>
            <h2>Student Directory</h2>
            <ul>${studentListHtml}</ul>
            <p><a href="/">Back to Home</a></p>
        </body>
        </html>
    `);
});

// Health check endpoint
app.get("/health", (req, res) => {
    res.status(200).json({ status: "healthy", timestamp: new Date().toISOString() });
});

if (require.main === module) {
    app.listen(PORT, () => {
        console.log(`Express server running at http://localhost:${PORT}`);
    });
}

module.exports = app;
```

### `flask-demo/app.py`
```python
from flask import Flask, jsonify, request

app = Flask(__name__)

# Sample students data
students = [
    {"id": 1, "name": "Aarav", "branch": "CSE", "rollNo": 1},
    {"id": 2, "name": "Diya", "branch": "ECE", "rollNo": 2},
    {"id": 3, "name": "Rohan", "branch": "IT", "rollNo": 3}
]

@app.route("/")
def home():
    return jsonify({
        "application": "Student Management API",
        "backend": "Flask (Python)",
        "status": "running",
        "author": "Ansh Tyagi (SAP ID: 590014867)"
    })

@app.route("/students", methods=["GET"])
def get_students():
    return jsonify({
        "success": True,
        "count": len(students),
        "students": students
    }), 200

@app.route("/students/<int:student_id>", methods=["GET"])
def get_student(student_id):
    student = next((s for s in students if s["id"] == student_id), None)
    if student:
        return jsonify({"success": True, "student": student}), 200
    return jsonify({"success": False, "error": "Student not found"}), 404

@app.route("/health")
def health():
    return jsonify({"status": "healthy", "service": "flask-backend"}), 200

if __name__ == "__main__":
    app.run(host="127.0.0.1", port=5000, debug=True)
```

### `flask-demo/requirements.txt`
```text
flask>=3.0.0
```
