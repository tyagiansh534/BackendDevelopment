# Lecture 13: Introduction to Databases (SQL vs NoSQL)

**Course:** Backend Development (CSFS3008) — Theory Unit 2  
**Author:** Ansh Tyagi  
**SAP ID:** 590014867  

---

## 1. Objective
Compare relational databases (**PostgreSQL**) and document-oriented NoSQL databases (**MongoDB**) through hands-on schema creation, CRUD queries, joins, and aggregation pipelines.

---

## 2. Contents
- `student_management.sql`: PostgreSQL normalized schema, sample inserts, and join queries.
- `mongodb_students.js`: MongoDB document inserts, queries, indexing, and aggregation pipelines.
- `sql-vs-mongodb.md`: Architecture and CAP theorem comparison.
- `postgresql-quick-reference.md`: `psql` CLI cheat sheet.

---

## 3. How to Run
```bash
# PostgreSQL
psql -U postgres -f student_management.sql

# MongoDB
mongosh < mongodb_students.js
```

---

## 💻 Source Code

### `mongodb_students.js`
```javascript
// ============================================================================
// Lecture 13: MongoDB Student Management Document Database (mongosh)
// Course: Backend Development (Theory Unit 2 L13)
// Author: Ansh Tyagi | SAP ID: 590014867
// ============================================================================

use student_management_db;

db.students.drop();

// Ingest documents with embedded and referenced structures
db.students.insertMany([
  {
    student_id: 1,
    name: "Ansh Tyagi",
    email: "tyagiansh534@gmail.com",
    gpa: 9.15,
    department: {
      code: "CSE",
      name: "Computer Science and Engineering",
      building: "Block 1"
    },
    enrollments: [
      { course_code: "CSFS3008", title: "Backend Development", credits: 4, grade: "A+" },
      { course_code: "CSFS3002", title: "Data Structures & Algorithms", credits: 4, grade: "A" }
    ]
  },
  {
    student_id: 2,
    name: "Aarav Sharma",
    email: "aarav@example.com",
    gpa: 8.50,
    department: {
      code: "CSE",
      name: "Computer Science and Engineering",
      building: "Block 1"
    },
    enrollments: [
      { course_code: "CSFS3008", title: "Backend Development", credits: 4, grade: "B+" }
    ]
  },
  {
    student_id: 3,
    name: "Meera Patel",
    email: "meera@example.com",
    gpa: 9.20,
    department: {
      code: "IT",
      name: "Information Technology",
      building: "Block 2"
    },
    enrollments: [
      { course_code: "CSIX2001", title: "Database Management Systems", credits: 3, grade: "A+" }
    ]
  }
]);

// Query 1: Find high-performing students (GPA >= 9.0)
db.students.find(
  { gpa: { $gte: 9.0 } },
  { name: 1, gpa: 1, "department.code": 1 }
);

// Query 2: Find all students taking CSFS3008
db.students.find(
  { "enrollments.course_code": "CSFS3008" },
  { name: 1, "enrollments.$": 1 }
);

// Query 3: Aggregation pipeline for average GPA per department
db.students.aggregate([
  {
    $group: {
      _id: "$department.name",
      totalStudents: { $sum: 1 },
      avgGpa: { $avg: "$gpa" }
    }
  }
]);
```

### `postgresql-quick-reference.md`
````markdown
# PostgreSQL Quick Reference Guide

## Essential `psql` Commands
- `\l` : List all databases
- `\c <dbname>` : Connect to a database
- `\dt` : List all tables in current database
- `\d <tablename>` : Describe columns and constraints of a table
- `\q` : Quit psql CLI

## Essential DDL & DML Syntax

```sql
-- Create database
CREATE DATABASE university;

-- Table with primary key and foreign key
CREATE TABLE students (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    gpa NUMERIC(3,2) CHECK (gpa >= 0.0)
);

-- Insert row
INSERT INTO students (name, gpa) VALUES ('Ansh Tyagi', 9.15);

-- Inner Join
SELECT s.name, c.title
FROM students s
JOIN enrollments e ON s.id = e.student_id
JOIN courses c ON e.course_id = c.id;
```
````

### `sql-vs-mongodb.md`
```markdown
# SQL (PostgreSQL) vs NoSQL (MongoDB)

**Author:** Ansh Tyagi | SAP ID: 590014867  
**Course:** Backend Development (CSFS3008) — Theory Unit 2 L13  

---

## 1. Architectural Comparison

| Dimension | Relational Databases (PostgreSQL) | Document Databases (MongoDB) |
| :--- | :--- | :--- |
| **Data Model** | Tabular relations (Rows & Columns) with explicit foreign keys | Hierarchical JSON-like documents (BSON) |
| **Schema** | Rigid, predefined schema with DDL constraints | Dynamic, polymorphic schema per document |
| **Query Language** | Structured Query Language (SQL) | JavaScript / Object-based Query API |
| **Relationships** | Normalized tables connected via `JOIN` clauses | Denormalized embedded subdocuments or `$lookup` references |
| **Transactions** | Full ACID (Atomicity, Consistency, Isolation, Durability) | Multi-document ACID transactions since v4.0 |
| **Scaling** | Primarily vertical scaling; read replicas | Native horizontal scaling through auto-sharding |

---

## 2. When to Use Which?

### Choose PostgreSQL When:
1. Data has complex relational connections requiring relational integrity.
2. Financial, billing, or enterprise transactions require strict ACID guarantees.
3. Complex multi-table aggregations, joins, and analytical reporting are standard.

### Choose MongoDB When:
1. Rapid iterative prototyping where schema changes constantly.
2. Ingesting high-velocity, polymorphic document structures (e.g., event logs, catalog items).
3. Massive horizontal write scale is required across distributed clusters.
```

### `student_management.sql`
```sql
-- ============================================================================
-- Lecture 13: PostgreSQL Student Management Relational Database
-- Course: Backend Development (Theory Unit 2 L13)
-- Author: Ansh Tyagi | SAP ID: 590014867
-- ============================================================================

DROP TABLE IF EXISTS enrollments CASCADE;
DROP TABLE IF EXISTS courses CASCADE;
DROP TABLE IF EXISTS students CASCADE;
DROP TABLE IF EXISTS departments CASCADE;

-- 1. Departments Table
CREATE TABLE departments (
    dept_id VARCHAR(10) PRIMARY KEY,
    dept_name VARCHAR(100) NOT NULL,
    building VARCHAR(50) NOT NULL
);

-- 2. Students Table
CREATE TABLE students (
    student_id SERIAL PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL,
    dept_id VARCHAR(10) REFERENCES departments(dept_id) ON DELETE CASCADE,
    gpa NUMERIC(3,2) CHECK (gpa >= 0.00 AND gpa <= 10.00),
    enrolled_date DATE DEFAULT CURRENT_DATE
);

-- 3. Courses Table
CREATE TABLE courses (
    course_code VARCHAR(20) PRIMARY KEY,
    title VARCHAR(150) NOT NULL,
    credits INT CHECK (credits > 0 AND credits <= 6),
    dept_id VARCHAR(10) REFERENCES departments(dept_id) ON DELETE CASCADE
);

-- 4. Enrollments Table (Many-to-Many junction)
CREATE TABLE enrollments (
    enrollment_id SERIAL PRIMARY KEY,
    student_id INT REFERENCES students(student_id) ON DELETE CASCADE,
    course_code VARCHAR(20) REFERENCES courses(course_code) ON DELETE CASCADE,
    semester VARCHAR(10) NOT NULL,
    grade VARCHAR(2),
    UNIQUE(student_id, course_code, semester)
);

-- Sample Data Ingestion
INSERT INTO departments (dept_id, dept_name, building) VALUES
('CSE', 'Computer Science and Engineering', 'Block 1'),
('IT', 'Information Technology', 'Block 2'),
('AIML', 'Artificial Intelligence & Machine Learning', 'Block 3');

INSERT INTO students (name, email, dept_id, gpa) VALUES
('Ansh Tyagi', 'tyagiansh534@gmail.com', 'CSE', 9.15),
('Aarav Sharma', 'aarav@example.com', 'CSE', 8.50),
('Meera Patel', 'meera@example.com', 'IT', 9.20),
('Kabir Singh', 'kabir@example.com', 'AIML', 7.90);

INSERT INTO courses (course_code, title, credits, dept_id) VALUES
('CSFS3008', 'Backend Development', 4, 'CSE'),
('CSFS3002', 'Data Structures & Algorithms', 4, 'CSE'),
('CSIX2001', 'Database Management Systems', 3, 'IT'),
('CSAI4001', 'Machine Learning', 4, 'AIML');

INSERT INTO enrollments (student_id, course_code, semester, grade) VALUES
(1, 'CSFS3008', 'V', 'A+'),
(1, 'CSFS3002', 'V', 'A'),
(2, 'CSFS3008', 'V', 'B+'),
(3, 'CSIX2001', 'V', 'A+'),
(4, 'CSAI4001', 'V', 'A');

-- Useful Queries
-- Query 1: Join students with their department and enrolled courses
SELECT s.student_id, s.name, d.dept_name, c.title AS course_title, e.grade
FROM students s
JOIN departments d ON s.dept_id = d.dept_id
JOIN enrollments e ON s.student_id = e.student_id
JOIN courses c ON e.course_code = c.course_code
ORDER BY s.student_id;

-- Query 2: Aggregate count of students per department
SELECT d.dept_name, COUNT(s.student_id) AS total_students, ROUND(AVG(s.gpa), 2) AS average_gpa
FROM departments d
LEFT JOIN students s ON d.dept_id = s.dept_id
GROUP BY d.dept_name;
```
