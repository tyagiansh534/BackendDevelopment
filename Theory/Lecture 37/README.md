# Lecture 37: Deployment Environments and Docker Containerization (FastAPI)

**Course Outcome:** CO4 – Apply security best practices and conduct testing; CO5 – Demonstrate effective team collaboration skills.  
**Author:** Ansh Tyagi (SAP ID: 590014867)

---

## 1. Overview
This lecture demonstrates packaging and containerizing a backend Python application using **Docker**:
- Selecting a lightweight base image (`python:3.12-slim`).
- Leveraging Docker layer caching with dependency installation (`requirements.txt`).
- Binding to `0.0.0.0` so container ports map correctly to the host machine.
- Defining `EXPOSE` and container startup command with `uvicorn`.

---

## 2. Directory Structure
```
Lecture 37/
├── main.py
├── requirements.txt
├── Dockerfile
├── .dockerignore
└── README.md
```

---

## 3. Build and Run Commands

### Build the Image
```bash
docker build -t student-api-fastapi:1.0 .
```

### Run the Container
```bash
docker run -d --name student-fastapi -p 8000:8000 student-api-fastapi:1.0
```

### Test the Endpoints
```bash
curl http://localhost:8000/
curl http://localhost:8000/health
curl http://localhost:8000/students
```
Expected output for `/health`:
```json
{"status":"healthy"}
```

### Stop and Cleanup
```bash
docker stop student-fastapi
docker rm student-fastapi
```

---

## 💻 Source Code

### `.dockerignore`
```text
__pycache__/
*.pyc
.git/
.env
```

### `Dockerfile`
```dockerfile
FROM python:3.12-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY main.py .

EXPOSE 8000

CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
```

### `main.py`
```python
from fastapi import FastAPI

app = FastAPI(title="Student API - FastAPI (Lecture 37)")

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

if __name__ == "__main__":
    import uvicorn
    uvicorn.run("main:app", host="0.0.0.0", port=8000, reload=True)
```

### `requirements.txt`
```text
fastapi>=0.110.0
uvicorn>=0.28.0
```
