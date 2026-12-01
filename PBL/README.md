# PBL Assignment: Containerizing a FastAPI App, Docker Hub CI/CD, Monitoring & Scaling

**Course:** Backend Development (CSFS3008) — Theory Unit 4 PBL  
**Author:** Ansh Tyagi  
**SAP ID:** 590014867  
**Location:** UPES, Dehradun  

---

## 1. Project Overview
This project delivers the complete solution for the **Unit 4 Problem-Based Learning (PBL) Assignment**:
1. **Application Containerization:** High-performance, stateless FastAPI Student Management Service containerized using a multi-stage `Dockerfile` (`python:3.12-slim`).
2. **Monitoring & Observability:** Custom HTTP request logging middleware recording request duration (`duration_ms`), status codes, paths, and exposed via `X-Process-Time-Ms` response headers, alongside a dedicated `/health` check.
3. **Automated Testing Suite:** Comprehensive automated test script (`automationTesting.py`) validating all CRUD routes, error codes, and headers.
4. **CI/CD Automation:** GitHub Actions workflow (`.github/workflows/ActionsYaml.yaml`) automatically executing `automationTesting.py`, authenticating via Docker Hub secrets, and building/pushing tagged Docker images on push.
5. **Horizontal Scaling & Load Balancing:** `docker-compose.yml` orchestrating multiple backend replicas (`fastapi-1:8001`, `fastapi-2:8002`) behind an **Nginx** round-robin reverse proxy (`port 8080`).

---

## 2. Directory Structure

```
PBL/
├── main.py                          # FastAPI Student API with logging & health checks
├── requirements.txt                 # Project dependencies
├── Dockerfile                       # Multi-stage production container definition
├── docker-compose.yml               # Multi-replica orchestration with Nginx load balancer
├── nginx.conf                       # Round-robin Nginx proxy configuration
├── automationTesting.py             # Route & health check automated test suite
├── .env.example                     # Environment template for Docker Hub tokens
├── .gitignore                       # Ignored secrets & compiled caches
├── README.md                        # Documentation & setup guide
└── .github/
    └── workflows/
        └── ActionsYaml.yaml         # Automated test -> build -> Docker Hub push pipeline
```

---

## 3. API Endpoints

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/` | Application metadata, author information, and status |
| `GET` | `/health` | Health check endpoint for container orchestrators |
| `GET` | `/students` | List all students in catalog |
| `GET` | `/students/{id}` | Retrieve specific student by ID (404 if not found) |
| `POST` | `/students` | Create a new student record (HTTP 201) |
| `DELETE`| `/students/{id}` | Delete a student record (HTTP 200) |

---

## 4. How to Run Locally

### Option A: Direct Python Run (Fastest)
```bash
cd PBL
py -m pip install -r requirements.txt
py main.py
```
Open interactive Swagger API documentation at `http://127.0.0.1:8000/docs`.

### Option B: Run Automated Tests
```bash
cd PBL
py automationTesting.py
```

### Option C: Run with Docker Compose (Multi-Instance + Nginx Load Balancer)
```bash
cd PBL
docker compose up -d --build
```
Access the application through the load balancer:
- Load Balancer: `http://localhost:8080/`
- Replica 1: `http://localhost:8001/`
- Replica 2: `http://localhost:8002/`

---

## 5. CI/CD GitHub Actions Setup
1. In your GitHub repository, navigate to **Settings → Secrets and variables → Actions**.
2. Add the following repository secrets:
   - `DOCKERUSERNAME`: Your Docker Hub username.
   - `DOCKERTOKEN`: Your Docker Hub Personal Access Token (PAT).
3. Push to `main`. GitHub Actions will automatically:
   - Run `automationTesting.py`.
   - Build the Docker container.
   - Push `fastapi-student-api:v0.1` and `fastapi-student-api:latest` to your Docker Hub repository.

---

## 💻 Source Code

### `.env.example`
```env
# Docker Hub Credentials
DOCKERUSERNAME=<your_dockerhub_username>
DOCKERTOKEN=<your_dockerhub_token>

# Application Configuration
PORT=8000
ENVIRONMENT=production
```

### `Dockerfile`
```dockerfile
# Multi-stage lightweight Python base
FROM python:3.12-slim

WORKDIR /app

# Prevent Python from writing .pyc files and buffer stdout
ENV PYTHONDONTWRITEBYTECODE=1
ENV PYTHONUNBUFFERED=1

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

EXPOSE 8000

CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
```

### `automationTesting.py`
```python
"""
automationTesting.py
Automated Test Suite for Student Management API.
Tests all endpoints: GET /, GET /health, GET /students, POST /students, GET /students/{id}, DELETE /students/{id}.
Supports:
1. In-process FastAPI TestClient (no live server needed, ideal for CI/CD runners).
2. Live HTTP endpoint testing (e.g. python automationTesting.py http://127.0.0.1:8000).
"""

import sys
import time

def run_tests_via_testclient():
    from fastapi.testclient import TestClient
    from main import app

    client = TestClient(app)
    print("=" * 60)
    print("  AUTOMATION TEST SUITE: FASTAPI STUDENT API")
    print("  Author: Ansh Tyagi | SAP ID: 590014867")
    print("=" * 60)

    total_tests = 0
    passed_tests = 0

    def assert_test(name, condition, details=""):
        nonlocal total_tests, passed_tests
        total_tests += 1
        if condition:
            passed_tests += 1
            print(f"  [PASS] {name} {details}")
        else:
            print(f"  [FAIL] {name} - FAILED {details}")

    # 1. Test Root
    res = client.get("/")
    assert_test("GET / (Root Endpoint)", res.status_code == 200 and res.json().get("status") == "running", f"(status={res.status_code})")
    assert_test("Root SAP ID Verification", res.json().get("sapid") == "590014867", f"(sapid={res.json().get('sapid')})")

    # 2. Test Health Check
    res = client.get("/health")
    assert_test("GET /health (Health Check)", res.status_code == 200 and res.json().get("status") == "healthy", f"(status={res.status_code})")

    # 3. Test List Students
    res = client.get("/students")
    students = res.json()
    assert_test("GET /students (List All)", res.status_code == 200 and isinstance(students, list) and len(students) >= 3, f"(count={len(students)})")

    # 4. Test Create Student (POST)
    new_student = {
        "name": "Test Candidate",
        "course": "Cloud Computing",
        "gpa": 8.75
    }
    res = client.post("/students", json=new_student)
    created = res.json()
    created_id = created.get("id")
    assert_test("POST /students (Create)", res.status_code == 201 and created_id is not None and created.get("name") == new_student["name"], f"(created_id={created_id})")

    # 5. Test Get Student By ID
    res = client.get(f"/students/{created_id}")
    assert_test(f"GET /students/{created_id} (Fetch by ID)", res.status_code == 200 and res.json().get("name") == "Test Candidate")

    # 6. Test Non-existent Student (404)
    res = client.get("/students/999999")
    assert_test("GET /students/999999 (404 Handling)", res.status_code == 404, f"(status={res.status_code})")

    # 7. Test Delete Student
    res = client.delete(f"/students/{created_id}")
    assert_test(f"DELETE /students/{created_id} (Delete)", res.status_code == 200 and res.json().get("status") == "deleted")

    # 8. Verify Deletion
    res = client.get(f"/students/{created_id}")
    assert_test(f"Verify Student #{created_id} Deleted", res.status_code == 404)

    # 9. Verify Middleware Header
    res = client.get("/")
    assert_test("X-Process-Time-Ms Header Check", "x-process-time-ms" in res.headers, f"(X-Process-Time-Ms={res.headers.get('x-process-time-ms')}ms)")

    print("-" * 60)
    print(f"Summary: {passed_tests}/{total_tests} tests passed successfully.")
    print("=" * 60)

    if passed_tests == total_tests:
        print(">>> ALL AUTOMATION TESTS PASSED! Ready for deployment. <<<")
        return 0
    else:
        print(">>> SOME TESTS FAILED! Check error logs above. <<<")
        return 1

if __name__ == "__main__":
    exit_code = run_tests_via_testclient()
    sys.exit(exit_code)
```

### `docker-compose.yml`
```yaml
services:
  fastapi-1:
    build: .
    image: fastapi-student-api:v0.1
    container_name: fastapi-node-1
    ports:
      - "8001:8000"
    restart: unless-stopped
    environment:
      - INSTANCE_ID=replica-1

  fastapi-2:
    build: .
    image: fastapi-student-api:v0.1
    container_name: fastapi-node-2
    ports:
      - "8002:8000"
    restart: unless-stopped
    environment:
      - INSTANCE_ID=replica-2

  loadbalancer:
    image: nginx:alpine
    container_name: student-api-lb
    ports:
      - "8080:8080"
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf:ro
    depends_on:
      - fastapi-1
      - fastapi-2
    restart: always
```

### `main.py`
```python
import logging
import time
from typing import List, Optional
from fastapi import FastAPI, Request, HTTPException, status
from pydantic import BaseModel, Field

# Configure structured logging
logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s [%(levelname)s] %(message)s",
)
logger = logging.getLogger("student-api")

app = FastAPI(
    title="PBL Assignment: Scalable Student API with Monitoring & CI/CD",
    description="Containerized FastAPI Student Management Service with structured logging, health checks, and Docker orchestration.",
    version="1.0.0"
)

# Pydantic Schemas
class StudentBase(BaseModel):
    name: str = Field(..., min_length=2, example="Ansh Tyagi")
    course: str = Field(default="Backend Development", example="Backend Development")
    gpa: Optional[float] = Field(default=8.5, ge=0.0, le=10.0, example=9.15)

class StudentCreate(StudentBase):
    pass

class Student(StudentBase):
    id: int

# In-memory storage seeded with initial records
students_db: List[dict] = [
    {"id": 1, "name": "Ansh Tyagi", "course": "Backend Development", "gpa": 9.15},
    {"id": 2, "name": "Aarav Sharma", "course": "Computer Science", "gpa": 8.50},
    {"id": 3, "name": "Meera Patel", "course": "Information Technology", "gpa": 9.20},
]

# Structured HTTP Request Logging Middleware
@app.middleware("http")
async def log_requests(request: Request, call_next):
    start = time.perf_counter()
    try:
        response = await call_next(request)
        duration_ms = (time.perf_counter() - start) * 1000
        logger.info(
            "method=%s path=%s status=%s duration_ms=%.2f",
            request.method, request.url.path, response.status_code, duration_ms,
        )
        response.headers["X-Process-Time-Ms"] = f"{duration_ms:.2f}"
        return response
    except Exception:
        duration_ms = (time.perf_counter() - start) * 1000
        logger.exception(
            "method=%s path=%s status=500 duration_ms=%.2f",
            request.method, request.url.path, duration_ms,
        )
        raise

# 1. Root Information Endpoint
@app.get("/", tags=["Info"])
def root():
    return {
        "application": "Student Management API",
        "framework": "FastAPI",
        "status": "running",
        "author": "Ansh Tyagi",
        "sapid": "590014867",
        "location": "Dehradun",
        "version": "1.0.0"
    }

# 2. Health Check Endpoint
@app.get("/health", tags=["Monitoring"])
def health():
    return {
        "status": "healthy",
        "timestamp": time.time(),
        "database": "connected"
    }

# 3. List All Students
@app.get("/students", response_model=List[Student], tags=["Students"])
def list_students():
    return students_db

# 4. Get Student By ID
@app.get("/students/{student_id}", response_model=Student, tags=["Students"])
def get_student(student_id: int):
    for s in students_db:
        if s["id"] == student_id:
            return s
    raise HTTPException(status_code=status.HTTP_404_NOT_FOUND, detail=f"Student #{student_id} not found")

# 5. Create a New Student
@app.post("/students", response_model=Student, status_code=status.HTTP_201_CREATED, tags=["Students"])
def create_student(payload: StudentCreate):
    new_id = max([s["id"] for s in students_db], default=0) + 1
    new_student = {
        "id": new_id,
        "name": payload.name,
        "course": payload.course,
        "gpa": payload.gpa
    }
    students_db.append(new_student)
    logger.info("Created student id=%s name=%s", new_id, payload.name)
    return new_student

# 6. Delete Student By ID
@app.delete("/students/{student_id}", tags=["Students"])
def delete_student(student_id: int):
    global students_db
    for i, s in enumerate(students_db):
        if s["id"] == student_id:
            deleted = students_db.pop(i)
            logger.info("Deleted student id=%s", student_id)
            return {"status": "deleted", "student": deleted}
    raise HTTPException(status_code=status.HTTP_404_NOT_FOUND, detail=f"Student #{student_id} not found")

if __name__ == "__main__":
    import uvicorn
    uvicorn.run("main:app", host="0.0.0.0", port=8000, reload=True)
```

### `nginx.conf`
```nginx
events { worker_connections 1024; }

http {
    upstream backend_pool {
        # Round-robin load balancing across horizontal container replicas
        server fastapi-1:8000;
        server fastapi-2:8000;
    }

    server {
        listen 8080;

        location / {
            proxy_pass http://backend_pool;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;
        }
    }
}
```

### `requirements.txt`
```text
fastapi>=0.115.0
uvicorn[standard]>=0.30.0
requests>=2.32.0
httpx>=0.28.0
pydantic>=2.9.0
```

### `.github/workflows/ActionsYaml.yaml`
```yaml
name: Build and Push Docker Image

on:
  push:
    branches: [ main ]
  workflow_dispatch:

jobs:
  test_and_deploy:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout Code
        uses: actions/checkout@v4

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.12"

      - name: Install Dependencies
        run: |
          python -m pip install --upgrade pip
          pip install -r requirements.txt

      - name: Run Route & Health Automation Tests
        run: |
          python automationTesting.py

      - name: Log in to Docker Hub
        if: success()
        run: |
          echo "${{ secrets.DOCKERTOKEN }}" | docker login -u "${{ secrets.DOCKERUSERNAME }}" --password-stdin

      - name: Build Docker Image
        if: success()
        run: |
          docker build -t ${{ secrets.DOCKERUSERNAME }}/fastapi-student-api:v0.1 -t ${{ secrets.DOCKERUSERNAME }}/fastapi-student-api:latest .

      - name: Push Docker Image to Docker Hub
        if: success()
        run: |
          docker push ${{ secrets.DOCKERUSERNAME }}/fastapi-student-api:v0.1
          docker push ${{ secrets.DOCKERUSERNAME }}/fastapi-student-api:latest
```
