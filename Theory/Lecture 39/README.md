# Lecture 39: Multi-Container Deployment (FastAPI & Express)

**Course Outcome:** CO4 – Apply security best practices and conduct testing; CO5 – Demonstrate effective team collaboration skills.  
**Author:** Ansh Tyagi (SAP ID: 590014867)

---

## 1. Overview
This lecture demonstrates running multiple heterogeneous backend services side-by-side using Docker and Docker Compose:
- **Express.js API** running in a Node.js 22 container mapped to port `3000`.
- **FastAPI API** running in a Python 3.12 container mapped to port `8000`.
- **Contract Parity**: Both microservices implement the exact same API contract (`GET /`, `GET /health`, `GET /students`) across different programming languages and runtimes.

---

## 2. Directory Structure
```
Lecture 39/
├── docker-compose.yml
├── express-app/
│   ├── server.js
│   ├── package.json
│   ├── Dockerfile
│   └── .dockerignore
├── fastapi-app/
│   ├── main.py
│   ├── requirements.txt
│   ├── Dockerfile
│   └── .dockerignore
└── README.md
```

---

## 3. Running with Docker Compose

### 1. Build and Start All Services
```bash
docker compose up -d --build
```

### 2. Verify Containers
```bash
docker compose ps
```

### 3. Verify Contract Parity
- **FastAPI**:
  - `curl http://localhost:8000/health` -> `{"status":"healthy"}`
  - `curl http://localhost:8000/students`
- **Express**:
  - `curl http://localhost:3000/health` -> `{"status":"healthy"}`
  - `curl http://localhost:3000/students`

### 4. Stop Services
```bash
docker compose down
```

---

## 💻 Source Code

### `docker-compose.yml`
```yaml
services:
  fastapi-service:
    build:
      context: ./fastapi-app
      dockerfile: Dockerfile
    container_name: student-fastapi-service
    ports:
      - "8000:8000"
    restart: unless-stopped

  express-service:
    build:
      context: ./express-app
      dockerfile: Dockerfile
    container_name: student-express-service
    ports:
      - "3000:3000"
    restart: unless-stopped
```

### `express-app/.dockerignore`
```text
node_modules/
npm-debug.log
.git/
.env
```

### `express-app/Dockerfile`
```dockerfile
FROM node:22-alpine

WORKDIR /app

COPY package*.json ./
RUN npm install --omit=dev

COPY server.js .

EXPOSE 3000

CMD ["npm", "start"]
```

### `express-app/package.json`
```json
{
  "name": "student-api-express",
  "version": "1.0.0",
  "description": "Student API using Express for Dockerization",
  "main": "server.js",
  "scripts": {
    "start": "node server.js"
  },
  "dependencies": {
    "express": "^4.19.2"
  }
}
```

### `express-app/server.js`
```javascript
const express = require("express");

const app = express();
const port = process.env.PORT || 3000;

const students = [
  { id: 1, name: "Aarav", course: "Backend Development" },
  { id: 2, name: "Diya", course: "Backend Development" },
  { id: 3, name: "Ansh Tyagi", course: "Backend Development (590014867)" }
];

app.get("/", (req, res) => {
  res.json({
    message: "Student API is running (Express in Docker)",
    framework: "Express.js",
    author: "Ansh Tyagi (SAP ID: 590014867)"
  });
});

app.get("/health", (req, res) => {
  res.json({ status: "healthy" });
});

app.get("/students", (req, res) => {
  res.json(students);
});

app.listen(port, "0.0.0.0", () => {
  console.log(`Express API listening on port ${port}`);
});
```

### `fastapi-app/.dockerignore`
```text
__pycache__/
*.pyc
.git/
.env
```

### `fastapi-app/Dockerfile`
```dockerfile
FROM python:3.12-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY main.py .

EXPOSE 8000

CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
```

### `fastapi-app/main.py`
```python
from fastapi import FastAPI

app = FastAPI(title="Student API - FastAPI (Lecture 39)")

students = [
    {"id": 1, "name": "Aarav", "course": "Backend Development"},
    {"id": 2, "name": "Diya", "course": "Backend Development"},
    {"id": 3, "name": "Ansh Tyagi", "course": "Backend Development (590014867)"}
]

@app.get("/")
def read_root():
    return {
        "message": "Student API is running (FastAPI in Docker)",
        "framework": "FastAPI",
        "author": "Ansh Tyagi (SAP ID: 590014867)"
    }

@app.get("/health")
def health_check():
    return {"status": "healthy"}

@app.get("/students")
def get_students():
    return students
```

### `fastapi-app/requirements.txt`
```text
fastapi>=0.110.0
uvicorn>=0.28.0
```
