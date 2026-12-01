# Express Project: Introduction to Express.js

**Course:** Backend Development (CSFS3008) — Theory Unit 3 L25  
**Author:** Ansh Tyagi  
**SAP ID:** 590014867  

---

## 1. Overview
A clean, modular **Express.js** starter boilerplate demonstrating:
- JSON request parsing (`express.json()`).
- Custom logging middleware.
- RESTful endpoints (`GET /api/items`, `POST /api/items`).
- Centralized error-handling middleware.

---

## 2. How to Run
```bash
cd "Theory/express-project"
npm install
node app.js
```
Open `http://localhost:3000/` in browser or Postman.

---

## 💻 Source Code

### `app.js`
```javascript
const express = require('express');
const app = express();
const PORT = process.env.PORT || 3000;

// Middleware
app.use(express.json());
app.use((req, res, next) => {
    console.log(`[${new Date().toISOString()}] ${req.method} ${req.url}`);
    next();
});

// In-memory data store
let items = [
    { id: 1, name: "Introduction to Express.js", status: "completed" },
    { id: 2, name: "Routing and Middleware", status: "in-progress" }
];

// Routes
app.get('/', (req, res) => {
    res.json({
        message: "Welcome to Express Project API",
        author: "Ansh Tyagi",
        sapId: "590014867",
        endpoints: ["GET /api/items", "POST /api/items"]
    });
});

app.get('/api/items', (req, res) => {
    res.json({ count: items.length, data: items });
});

app.post('/api/items', (req, res) => {
    const { name, status } = req.body;
    if (!name) {
        return res.status(400).json({ error: "Name is required" });
    }
    const newItem = {
        id: items.length + 1,
        name,
        status: status || "pending"
    };
    items.push(newItem);
    res.status(201).json(newItem);
});

// Error handling middleware
app.use((err, req, res, next) => {
    console.error(err.stack);
    res.status(500).json({ error: "Something went wrong!" });
});

app.listen(PORT, () => {
    console.log(`Express server running on http://localhost:${PORT}`);
});
```

### `package.json`
```json
{
  "name": "express-project",
  "version": "1.0.0",
  "description": "Introduction to Express.js: Basic REST API Boilerplate",
  "main": "app.js",
  "scripts": {
    "start": "node app.js"
  },
  "dependencies": {
    "express": "^4.19.2"
  }
}
```
