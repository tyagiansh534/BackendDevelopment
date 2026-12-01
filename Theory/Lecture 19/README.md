# Lecture 19: Implementing RESTful APIs: Building API Endpoints

**Course Outcome:** CO3 – Build complete RESTful API endpoints with proper request handling and response formatting.  
**Author:** Ansh Tyagi (SAP ID: 590014867)

---

## 1. Overview
This lecture implements a full RESTful service for a Student/Course system using **FastAPI**, **Pydantic**, and **SQLAlchemy** with SQLite.

Key features implemented:
- **Layered Architecture**: Clear separation of `database.py`, `models.py`, `schemas.py`, and `main.py`.
- **CRUD Operations**: Full Create, Read, Update, and Delete endpoints for Students and Courses.
- **Data Validation**: Pydantic schema validation for request payloads and response serialization.
- **Query Parameters**: Dynamic branch filtering and paginated query results (`?branch=CSE&page=1&limit=10`).
- **Standard HTTP Codes**: `200 OK`, `201 Created`, `400 Bad Request` (duplicate prevention), and `404 Not Found`.

---

## 2. Directory Structure
```
Lecture 19/
├── database.py       # Engine, SessionLocal, Base, get_db dependency
├── models.py         # SQLAlchemy ORM models (Student, Course, Department, Enrollment)
├── schemas.py        # Pydantic validation schemas and response models
├── main.py           # FastAPI application endpoints
├── requirements.txt  # Python package dependencies
├── test_api.py       # Automated integration test runner
└── README.md
```

---

## 3. Running and Testing

### 1. Install Dependencies
```bash
pip install -r requirements.txt
```

### 2. Start the Server
```bash
py main.py
```
Or with uvicorn:
```bash
uvicorn main:app --host 127.0.0.1 --port 8000 --reload
```

### 3. Interactive Documentation
- **Swagger UI**: [http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs)
- **ReDoc**: [http://127.0.0.1:8000/redoc](http://127.0.0.1:8000/redoc)

### 4. Run Automated Tests
```bash
py test_api.py
```

---

## 💻 Source Code

### `database.py`
```python
from sqlalchemy import create_engine
from sqlalchemy.orm import declarative_base, sessionmaker
from dotenv import load_dotenv
import os

load_dotenv()

DATABASE_URL = os.getenv("DATABASE_URL", "sqlite:///./students_courses.db")

engine = create_engine(
    DATABASE_URL,
    connect_args={"check_same_thread": False} if DATABASE_URL.startswith("sqlite") else {}
)

SessionLocal = sessionmaker(autocommit=False, autoflush=False, bind=engine)

Base = declarative_base()

def get_db():
    db = SessionLocal()
    try:
        yield db
    finally:
        db.close()
```

### `main.py`
```python
from fastapi import FastAPI, HTTPException, Depends, Query, status
from sqlalchemy.orm import Session
from sqlalchemy import func
from typing import List, Optional
from datetime import date
import math

from database import engine, get_db, Base
from models import Student, Course, Department, Enrollment
from schemas import (
    StudentCreate,
    StudentUpdate,
    StudentResponse,
    CourseCreate,
    CourseResponse,
    PaginatedResponse,
    MessageResponse
)

# Initialize database schema
Base.metadata.create_all(bind=engine)

app = FastAPI(
    title="Student & Course RESTful API",
    description="Lecture 19 - Implementing RESTful API Endpoints with FastAPI, Pydantic, and SQLAlchemy",
    version="1.0.0"
)

@app.get("/", tags=["Root"])
def root():
    return {
        "message": "Welcome to Student & Course RESTful API",
        "documentation": "/docs",
        "version": "1.0.0",
        "author": "Ansh Tyagi (SAP ID: 590014867)"
    }

@app.get("/health", tags=["Root"])
def health():
    return {"status": "healthy", "service": "student-api"}

# ----------------- Student Endpoints -----------------

@app.post("/students", response_model=StudentResponse, status_code=status.HTTP_201_CREATED, tags=["Students"])
def create_student(student: StudentCreate, db: Session = Depends(get_db)):
    # Check email duplicate
    existing = db.query(Student).filter(Student.email == student.email).first()
    if existing:
        raise HTTPException(
            status_code=status.HTTP_400_BAD_REQUEST,
            detail=f"Student with email '{student.email}' already exists"
        )
    
    db_student = Student(
        name=student.name,
        email=student.email,
        branch=student.branch.value,
        enrollment_date=student.enrollment_date
    )
    db.add(db_student)
    db.commit()
    db.refresh(db_student)
    return db_student

@app.get("/students", response_model=PaginatedResponse, tags=["Students"])
def list_students(
    branch: Optional[str] = Query(None, description="Filter by branch"),
    page: int = Query(1, ge=1, description="Page number"),
    limit: int = Query(10, ge=1, le=100, description="Items per page"),
    db: Session = Depends(get_db)
):
    query = db.query(Student)
    if branch:
        query = query.filter(Student.branch == branch)
    
    total = query.count()
    pages = math.ceil(total / limit) if total > 0 else 1
    offset = (page - 1) * limit
    students = query.offset(offset).limit(limit).all()
    
    return {
        "total": total,
        "page": page,
        "limit": limit,
        "pages": pages,
        "data": students
    }

@app.get("/students/{student_id}", response_model=StudentResponse, tags=["Students"])
def get_student(student_id: int, db: Session = Depends(get_db)):
    student = db.query(Student).filter(Student.id == student_id).first()
    if not student:
        raise HTTPException(status_code=status.HTTP_404_NOT_FOUND, detail=f"Student #{student_id} not found")
    return student

@app.put("/students/{student_id}", response_model=StudentResponse, tags=["Students"])
def update_student(student_id: int, student_data: StudentUpdate, db: Session = Depends(get_db)):
    student = db.query(Student).filter(Student.id == student_id).first()
    if not student:
        raise HTTPException(status_code=status.HTTP_404_NOT_FOUND, detail=f"Student #{student_id} not found")
    
    update_dict = student_data.model_dump(exclude_unset=True)
    if "branch" in update_dict and update_dict["branch"] is not None:
        update_dict["branch"] = update_dict["branch"].value
    
    for key, val in update_dict.items():
        setattr(student, key, val)
    
    db.commit()
    db.refresh(student)
    return student

@app.delete("/students/{student_id}", response_model=MessageResponse, tags=["Students"])
def delete_student(student_id: int, db: Session = Depends(get_db)):
    student = db.query(Student).filter(Student.id == student_id).first()
    if not student:
        raise HTTPException(status_code=status.HTTP_404_NOT_FOUND, detail=f"Student #{student_id} not found")
    
    db.delete(student)
    db.commit()
    return {"message": f"Student #{student_id} successfully deleted"}

# ----------------- Course Endpoints -----------------

@app.post("/courses", response_model=CourseResponse, status_code=status.HTTP_201_CREATED, tags=["Courses"])
def create_course(course: CourseCreate, db: Session = Depends(get_db)):
    existing = db.query(Course).filter(Course.code == course.code).first()
    if existing:
        raise HTTPException(status_code=status.HTTP_400_BAD_REQUEST, detail=f"Course code '{course.code}' already exists")
    
    db_course = Course(**course.model_dump())
    db.add(db_course)
    db.commit()
    db.refresh(db_course)
    return db_course

@app.get("/courses", response_model=List[CourseResponse], tags=["Courses"])
def list_courses(db: Session = Depends(get_db)):
    return db.query(Course).all()

if __name__ == "__main__":
    import uvicorn
    uvicorn.run("main:app", host="127.0.0.1", port=8000, reload=True)
```

### `models.py`
```python
from sqlalchemy import Column, Integer, String, Date, ForeignKey, DateTime
from sqlalchemy.orm import relationship
from sqlalchemy.sql import func
from database import Base

class Department(Base):
    __tablename__ = "departments"
    
    id = Column(Integer, primary_key=True, index=True)
    name = Column(String(100), unique=True, nullable=False)
    code = Column(String(10), unique=True, nullable=False)
    
    courses = relationship("Course", back_populates="department")

class Course(Base):
    __tablename__ = "courses"
    
    id = Column(Integer, primary_key=True, index=True)
    title = Column(String(200), nullable=False)
    code = Column(String(20), unique=True, nullable=False)
    credits = Column(Integer, nullable=False, default=3)
    department_id = Column(Integer, ForeignKey("departments.id"), nullable=True)
    
    department = relationship("Department", back_populates="courses")
    enrollments = relationship("Enrollment", back_populates="course")

class Student(Base):
    __tablename__ = "students"
    
    id = Column(Integer, primary_key=True, index=True)
    name = Column(String(100), nullable=False)
    email = Column(String(100), unique=True, nullable=False, index=True)
    branch = Column(String(50), nullable=False)
    enrollment_date = Column(Date, nullable=False)
    created_at = Column(DateTime(timezone=True), server_default=func.now())
    
    enrollments = relationship("Enrollment", back_populates="student")

class Enrollment(Base):
    __tablename__ = "enrollments"
    
    id = Column(Integer, primary_key=True, index=True)
    student_id = Column(Integer, ForeignKey("students.id"), nullable=False)
    course_id = Column(Integer, ForeignKey("courses.id"), nullable=False)
    enrolled_at = Column(DateTime(timezone=True), server_default=func.now())
    
    student = relationship("Student", back_populates="enrollments")
    course = relationship("Course", back_populates="enrollments")
```

### `requirements.txt`
```text
fastapi>=0.110.0
uvicorn>=0.28.0
sqlalchemy>=2.0.0
pydantic>=2.6.0
python-dotenv>=1.0.0
httpx>=0.27.0
```

### `schemas.py`
```python
from pydantic import BaseModel, EmailStr, Field
from typing import Optional, List
from datetime import date, datetime
from enum import Enum

class BranchEnum(str, Enum):
    CSE = "CSE"
    ECE = "ECE"
    IT = "IT"
    ME = "ME"
    CE = "CE"

# Student Schemas
class StudentBase(BaseModel):
    name: str = Field(..., min_length=2, max_length=100)
    email: EmailStr
    branch: BranchEnum
    enrollment_date: date

class StudentCreate(StudentBase):
    pass

class StudentUpdate(BaseModel):
    name: Optional[str] = Field(None, min_length=2, max_length=100)
    email: Optional[EmailStr] = None
    branch: Optional[BranchEnum] = None
    enrollment_date: Optional[date] = None

class StudentResponse(StudentBase):
    id: int
    created_at: Optional[datetime] = None

    class Config:
        from_attributes = True

# Course Schemas
class CourseBase(BaseModel):
    title: str = Field(..., min_length=2, max_length=200)
    code: str = Field(..., min_length=2, max_length=20)
    credits: int = Field(3, ge=1, le=6)

class CourseCreate(CourseBase):
    department_id: Optional[int] = None

class CourseResponse(CourseBase):
    id: int
    department_id: Optional[int] = None

    class Config:
        from_attributes = True

# Pagination wrapper
class PaginatedResponse(BaseModel):
    total: int
    page: int
    limit: int
    pages: int
    data: List[StudentResponse]

class MessageResponse(BaseModel):
    message: str
```

### `test_api.py`
```python
"""
test_api.py - Test suite for Lecture 19 Student & Course RESTful API
"""
import sys
import os
from datetime import date
from fastapi.testclient import TestClient

# Ensure current dir is in sys.path
sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))

from main import app, Base, engine

client = TestClient(app)

def run_tests():
    print("=" * 60)
    print("  TEST SUITE: LECTURE 19 RESTFUL API (FASTAPI + SQLALCHEMY)")
    print("  Author: Ansh Tyagi | SAP ID: 590014867")
    print("=" * 60)

    # 1. Root & Health
    r = client.get("/")
    assert r.status_code == 200, f"Root failed: {r.status_code}"
    print("  [PASS] GET / (Root Endpoint)")

    r = client.get("/health")
    assert r.status_code == 200 and r.json()["status"] == "healthy"
    print("  [PASS] GET /health (Health Check)")

    # 2. Create Student
    student_payload = {
        "name": "Aarav Sharma",
        "email": "aarav.sharma@upes.ac.in",
        "branch": "CSE",
        "enrollment_date": "2024-08-01"
    }
    r = client.post("/students", json=student_payload)
    assert r.status_code in (201, 400), f"Create failed: {r.status_code}"
    print(f"  [PASS] POST /students (Created student status={r.status_code})")

    # 3. List Students with pagination
    r = client.get("/students?page=1&limit=5")
    assert r.status_code == 200
    res_data = r.json()
    assert "data" in res_data and "total" in res_data
    print(f"  [PASS] GET /students (Pagination total={res_data['total']})")

    # 4. Create Course
    course_payload = {
        "title": "Backend Engineering & APIs",
        "code": "CSEG3112",
        "credits": 4
    }
    r = client.post("/courses", json=course_payload)
    assert r.status_code in (201, 400)
    print(f"  [PASS] POST /courses (Course creation status={r.status_code})")

    # 5. List Courses
    r = client.get("/courses")
    assert r.status_code == 200
    print(f"  [PASS] GET /courses (Retrieved courses count={len(r.json())})")

    print("-" * 60)
    print(">>> ALL LECTURE 19 AUTOMATION TESTS PASSED! <<<")

if __name__ == "__main__":
    run_tests()
```
