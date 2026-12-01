# Lecture 5: RESTful APIs and FastAPI

This folder covers REST design and implements the hands-on FastAPI CRUD task from the lecture slides.

## REST quick reference

| Operation | HTTP method | Student endpoint | Success status |
| --- | --- | --- | --- |
| List | `GET` | `/students` | `200 OK` |
| Read one | `GET` | `/students/{id}` | `200 OK` |
| Create | `POST` | `/students` | `201 Created` |
| Replace | `PUT` | `/students/{id}` | `200 OK` |
| Delete | `DELETE` | `/students/{id}` | `204 No Content` |

REST uses resource-based, plural-noun URLs such as `/students`, remains stateless, and returns appropriate HTTP status codes. The API documentation is generated automatically by FastAPI.

## Setup

From the project root in PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
python -m pip install -r Theory\L05-RESTful-APIs-FastAPI\requirements.txt
```

The required packages are FastAPI (validation and API framework) and Uvicorn (development server).

## Task 1: Student Management API

Run:

```powershell
cd Theory\L05-RESTful-APIs-FastAPI
..\..\.venv\Scripts\python.exe main.py
```

Visit [Swagger UI](http://127.0.0.1:5000/docs) and [ReDoc](http://127.0.0.1:5000/redoc). The API stores sample data in memory, so restarting the server resets it.

### Endpoints

| Method | Endpoint | Purpose |
| --- | --- | --- |
| `GET` | `/students` | List every student |
| `GET` | `/students?branch=CSE` | Filter students by branch |
| `GET` | `/students/1` | Get one student |
| `POST` | `/students` | Create a student |
| `PUT` | `/students/1` | Replace a student |
| `DELETE` | `/students/1` | Delete a student |

Example create request body:

```json
{
  "name": "Priya",
  "branch": "CSE"
}
```

## Lab exercise: Course Management API

`course_api.py` completes the course-resource lab. Run it with:

```powershell
cd Theory\L05-RESTful-APIs-FastAPI
..\..\.venv\Scripts\python.exe -m uvicorn course_api:app --reload --port 5001
```

Use `http://127.0.0.1:5001/docs`. It provides all five CRUD operations and supports `GET /courses?department=CSE`.

## Concepts used

- `BaseModel` validates request and response data.
- `list[Student]` and `Optional[str]` describe list and optional query values.
- `Query` defines the optional filter query parameter.
- `HTTPException` returns a clean `404` response when a resource is missing.
- `response_model` documents and validates outgoing data.

---

## 💻 Source Code

### `course_api.py`
```python
"""Lecture 5 lab exercise: a RESTful Course Management API."""

from typing import Optional

from fastapi import FastAPI, HTTPException, Query, status
from pydantic import BaseModel, Field

app = FastAPI(title="Course Management API", version="1.0.0")


class Course(BaseModel):
    id: int
    title: str
    credits: int
    department: str


class CourseCreate(BaseModel):
    title: str = Field(min_length=1, max_length=150)
    credits: int = Field(ge=1, le=10)
    department: str = Field(min_length=1, max_length=50)


courses: list[Course] = [
    Course(id=1, title="Data Structures", credits=4, department="CSE"),
    Course(id=2, title="Digital Electronics", credits=3, department="ECE"),
    Course(id=3, title="Database Systems", credits=4, department="CSE"),
]
next_id = 4


@app.get("/courses", response_model=list[Course], tags=["Courses"])
def list_courses(
    department: Optional[str] = Query(default=None, min_length=1),
) -> list[Course]:
    if department is None:
        return courses
    return [course for course in courses if course.department.casefold() == department.casefold()]


@app.get("/courses/{course_id}", response_model=Course, tags=["Courses"])
def get_course(course_id: int) -> Course:
    for course in courses:
        if course.id == course_id:
            return course
    raise HTTPException(status_code=404, detail="Course not found")


@app.post("/courses", response_model=Course, status_code=status.HTTP_201_CREATED, tags=["Courses"])
def create_course(course: CourseCreate) -> Course:
    global next_id
    new_course = Course(id=next_id, **course.model_dump())
    courses.append(new_course)
    next_id += 1
    return new_course


@app.put("/courses/{course_id}", response_model=Course, tags=["Courses"])
def update_course(course_id: int, course: CourseCreate) -> Course:
    for index, existing_course in enumerate(courses):
        if existing_course.id == course_id:
            updated_course = Course(id=course_id, **course.model_dump())
            courses[index] = updated_course
            return updated_course
    raise HTTPException(status_code=404, detail="Course not found")


@app.delete("/courses/{course_id}", status_code=status.HTTP_204_NO_CONTENT, tags=["Courses"])
def delete_course(course_id: int) -> None:
    for index, course in enumerate(courses):
        if course.id == course_id:
            courses.pop(index)
            return None
    raise HTTPException(status_code=404, detail="Course not found")
```

### `main.py`
```python
"""Lecture 5 task: a RESTful Student Management API."""

from typing import Optional

import uvicorn
from fastapi import FastAPI, HTTPException, Query, status
from pydantic import BaseModel, Field

app = FastAPI(title="Student Management API", version="1.0.0")


class Student(BaseModel):
    id: int
    name: str
    branch: str


class StudentCreate(BaseModel):
    name: str = Field(min_length=1, max_length=100)
    branch: str = Field(min_length=1, max_length=50)


students: list[Student] = [
    Student(id=1, name="Ansh Tyagi", branch="CSE"),
    Student(id=2, name="Diya", branch="ECE"),
    Student(id=3, name="Rohan", branch="IT"),
]
next_id = 4


@app.get("/", tags=["Health"])
def read_root() -> dict[str, str]:
    return {"message": "Student Management API is running"}


@app.get("/students", response_model=list[Student], tags=["Students"])
def list_students(
    branch: Optional[str] = Query(default=None, min_length=1),
) -> list[Student]:
    """Return every student, or only students from one branch."""
    if branch is None:
        return students
    return [student for student in students if student.branch.casefold() == branch.casefold()]


@app.get("/students/{student_id}", response_model=Student, tags=["Students"])
def get_student(student_id: int) -> Student:
    for student in students:
        if student.id == student_id:
            return student
    raise HTTPException(status_code=404, detail="Student not found")


@app.post(
    "/students",
    response_model=Student,
    status_code=status.HTTP_201_CREATED,
    tags=["Students"],
)
def create_student(student: StudentCreate) -> Student:
    global next_id
    new_student = Student(id=next_id, **student.model_dump())
    students.append(new_student)
    next_id += 1
    return new_student


@app.put("/students/{student_id}", response_model=Student, tags=["Students"])
def update_student(student_id: int, student: StudentCreate) -> Student:
    for index, existing_student in enumerate(students):
        if existing_student.id == student_id:
            updated_student = Student(id=student_id, **student.model_dump())
            students[index] = updated_student
            return updated_student
    raise HTTPException(status_code=404, detail="Student not found")


@app.delete(
    "/students/{student_id}", status_code=status.HTTP_204_NO_CONTENT, tags=["Students"]
)
def delete_student(student_id: int) -> None:
    for index, student in enumerate(students):
        if student.id == student_id:
            students.pop(index)
            return None
    raise HTTPException(status_code=404, detail="Student not found")


if __name__ == "__main__":
    uvicorn.run("main:app", host="127.0.0.1", port=5000, reload=True)
```

### `requirements.txt`
```text
fastapi==0.141.1
uvicorn==0.52.4
```
