# Lecture 14: Database Schema Design and Normalization

**Course:** Backend Development (CSFS3008) — Theory Unit 2  
**Author:** Ansh Tyagi  
**SAP ID:** 590014867  

---

## 1. Objective
Master relational database modeling and normalization (**1NF, 2NF, 3NF**) to eliminate update, insertion, and deletion anomalies while preserving referential integrity.

---

## 2. Contents
- `library_schema.sql`: Normalized Library Management System schema with foreign key constraints.
- `normalized_orders.sql`: Step-by-step decomposition of raw orders into 1NF, 2NF, and 3NF.
- `library_er_diagram.md`: Entity-Relationship diagram and cardinality documentation.
- `order_normalization.md`: Functional dependencies and normalization proof.

---

## 3. How to Run
```bash
psql -U postgres -f library_schema.sql
psql -U postgres -f normalized_orders.sql
```

---

## 💻 Source Code

### `library_er_diagram.md`
````markdown
# Library Management ER Diagram & Design

**Author:** Ansh Tyagi | SAP ID: 590014867  
**Course:** Backend Development (CSFS3008) — Theory Unit 2 L14 A  

---

## 1. Entity-Relationship Overview

```
[Publishers] (1) --------< (M) [Books] (M) >--------< (M) [Authors]
                                 |
                                 | (1)
                                 |
                                 v (M)
                              [Loans]
                                 ^ (M)
                                 |
                                 | (1)
                            [Members]
```

### Cardinalities:
- **Publishers to Books:** One-to-Many ($1:N$). A publisher can release multiple books; each book has one primary publisher.
- **Books to Authors:** Many-to-Many ($M:N$). A book can be co-authored by multiple writers, and an author can write multiple books. Decomposed via the `book_authors` junction table.
- **Members to Loans:** One-to-Many ($1:N$). A member can borrow multiple books over time.
- **Books to Loans:** One-to-Many ($1:N$). A book copy can be loaned across multiple transactions.
````

### `library_schema.sql`
```sql
-- ============================================================================
-- Lecture 14: Library Management Relational Schema
-- Course: Backend Development (Theory Unit 2 L14 A)
-- Author: Ansh Tyagi | SAP ID: 590014867
-- ============================================================================

DROP TABLE IF EXISTS loans CASCADE;
DROP TABLE IF EXISTS book_authors CASCADE;
DROP TABLE IF EXISTS books CASCADE;
DROP TABLE IF EXISTS members CASCADE;
DROP TABLE IF EXISTS authors CASCADE;
DROP TABLE IF EXISTS publishers CASCADE;

CREATE TABLE publishers (
    publisher_id SERIAL PRIMARY KEY,
    name VARCHAR(150) NOT NULL,
    address TEXT,
    email VARCHAR(100)
);

CREATE TABLE authors (
    author_id SERIAL PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    bio TEXT
);

CREATE TABLE books (
    isbn VARCHAR(20) PRIMARY KEY,
    title VARCHAR(200) NOT NULL,
    publisher_id INT REFERENCES publishers(publisher_id) ON DELETE SET NULL,
    publication_year INT CHECK (publication_year > 1800),
    available_copies INT NOT NULL DEFAULT 1 CHECK (available_copies >= 0)
);

CREATE TABLE book_authors (
    isbn VARCHAR(20) REFERENCES books(isbn) ON DELETE CASCADE,
    author_id INT REFERENCES authors(author_id) ON DELETE CASCADE,
    PRIMARY KEY (isbn, author_id)
);

CREATE TABLE members (
    member_id SERIAL PRIMARY KEY,
    full_name VARCHAR(100) NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL,
    membership_date DATE DEFAULT CURRENT_DATE
);

CREATE TABLE loans (
    loan_id SERIAL PRIMARY KEY,
    isbn VARCHAR(20) REFERENCES books(isbn),
    member_id INT REFERENCES members(member_id),
    loan_date DATE DEFAULT CURRENT_DATE,
    due_date DATE NOT NULL,
    return_date DATE,
    CHECK (due_date >= loan_date)
);

-- Sample Data
INSERT INTO publishers (name, email) VALUES
('O''Reilly Media', 'orders@oreilly.com'),
('Pearson Education', 'contact@pearson.com');

INSERT INTO authors (name) VALUES
('Robert C. Martin'),
('Martin Fowler');

INSERT INTO books (isbn, title, publisher_id, publication_year, available_copies) VALUES
('978-0132350884', 'Clean Code', 2, 2008, 5),
('978-0201485677', 'Refactoring', 2, 1999, 3);

INSERT INTO book_authors (isbn, author_id) VALUES
('978-0132350884', 1),
('978-0201485677', 2);

INSERT INTO members (full_name, email) VALUES
('Ansh Tyagi', 'tyagiansh534@gmail.com'),
('Aarav Sharma', 'aarav@example.com');

INSERT INTO loans (isbn, member_id, loan_date, due_date) VALUES
('978-0132350884', 1, CURRENT_DATE, CURRENT_DATE + INTERVAL '14 days');
```

### `normalized_orders.sql`
```sql
-- ============================================================================
-- Lecture 14: Step-by-Step Order Database Normalization (1NF, 2NF, 3NF)
-- Course: Backend Development (Theory Unit 2 L14 B)
-- Author: Ansh Tyagi | SAP ID: 590014867
-- ============================================================================

-- ----------------------------------------------------------------------------
-- STEP 0: Unnormalized Form (UNF) - Contains repeating groups and comma-separated items
-- Anomaly: Violation of atomicity, impossible to index individual items properly.
-- ----------------------------------------------------------------------------
-- unnormalized_orders(order_id, customer_name, customer_city, items, total_amount)

-- ----------------------------------------------------------------------------
-- STEP 1: First Normal Form (1NF)
-- Rule: Each column must contain atomic (indivisible) values; primary key defined.
-- ----------------------------------------------------------------------------
CREATE TABLE orders_1nf (
    order_id INT,
    item_id INT,
    customer_name VARCHAR(100),
    customer_city VARCHAR(100),
    item_name VARCHAR(100),
    item_price NUMERIC(10,2),
    quantity INT,
    PRIMARY KEY (order_id, item_id)
);

-- ----------------------------------------------------------------------------
-- STEP 2: Second Normal Form (2NF)
-- Rule: In 1NF and no partial dependencies (every non-key attribute must depend
--       on the ENTIRE composite primary key).
-- Decompose into Orders and Order_Items:
-- ----------------------------------------------------------------------------
CREATE TABLE orders_2nf (
    order_id INT PRIMARY KEY,
    customer_name VARCHAR(100),
    customer_city VARCHAR(100)
);

CREATE TABLE order_items_2nf (
    order_id INT REFERENCES orders_2nf(order_id),
    item_id INT,
    item_name VARCHAR(100),
    item_price NUMERIC(10,2),
    quantity INT,
    PRIMARY KEY (order_id, item_id)
);

-- ----------------------------------------------------------------------------
-- STEP 3: Third Normal Form (3NF)
-- Rule: In 2NF and no transitive dependencies (no non-key attribute depends
--       on another non-key attribute).
-- Customer info moved to customers table; Item details moved to items table.
-- ----------------------------------------------------------------------------
DROP TABLE IF EXISTS order_items_3nf CASCADE;
DROP TABLE IF EXISTS orders_3nf CASCADE;
DROP TABLE IF EXISTS items_3nf CASCADE;
DROP TABLE IF EXISTS customers_3nf CASCADE;

CREATE TABLE customers_3nf (
    customer_id SERIAL PRIMARY KEY,
    customer_name VARCHAR(100) NOT NULL,
    customer_city VARCHAR(100) NOT NULL
);

CREATE TABLE items_3nf (
    item_id SERIAL PRIMARY KEY,
    item_name VARCHAR(100) NOT NULL,
    unit_price NUMERIC(10,2) NOT NULL
);

CREATE TABLE orders_3nf (
    order_id SERIAL PRIMARY KEY,
    customer_id INT REFERENCES customers_3nf(customer_id),
    order_date DATE DEFAULT CURRENT_DATE
);

CREATE TABLE order_items_3nf (
    order_id INT REFERENCES orders_3nf(order_id) ON DELETE CASCADE,
    item_id INT REFERENCES items_3nf(item_id),
    quantity INT NOT NULL CHECK (quantity > 0),
    unit_price NUMERIC(10,2) NOT NULL, -- Historical price snapshot
    PRIMARY KEY (order_id, item_id)
);

-- Ingestion into fully normalized 3NF schema
INSERT INTO customers_3nf (customer_name, customer_city) VALUES
('Ansh Tyagi', 'Dehradun'),
('Aarav Sharma', 'Delhi');

INSERT INTO items_3nf (item_name, unit_price) VALUES
('Mechanical Keyboard', 4500.00),
('Wireless Mouse', 1800.00);

INSERT INTO orders_3nf (customer_id) VALUES (1);

INSERT INTO order_items_3nf (order_id, item_id, quantity, unit_price) VALUES
(1, 1, 1, 4500.00),
(1, 2, 2, 1800.00);

-- Query to verify total order value
SELECT o.order_id, c.customer_name, c.customer_city,
       SUM(oi.quantity * oi.unit_price) AS total_order_value
FROM orders_3nf o
JOIN customers_3nf c ON o.customer_id = c.customer_id
JOIN order_items_3nf oi ON o.order_id = oi.order_id
GROUP BY o.order_id, c.customer_name, c.customer_city;
```

### `order_normalization.md`
```markdown
# Database Normalization Guide: 1NF, 2NF, 3NF

**Author:** Ansh Tyagi | SAP ID: 590014867  
**Course:** Backend Development (CSFS3008) — Theory Unit 2 L14 B  

---

## 1. Why Normalize?
Database normalization eliminates data redundancy and prevents update, insertion, and deletion anomalies.

## 2. The Three Standard Normal Forms

### 1. First Normal Form (1NF)
- **Criterion:** Every column must hold atomic (indivisible) values. No repeating groups or arrays stored as comma-separated text.
- **Fix:** Each item gets its own row with a primary key.

### 2. Second Normal Form (2NF)
- **Criterion:** Must be in 1NF, and all non-key attributes must be fully functionally dependent on the entire composite primary key (No partial dependencies).
- **Fix:** Separate entity attributes dependent on part of the key into distinct tables (`orders` vs `order_items`).

### 3. Third Normal Form (3NF)
- **Criterion:** Must be in 2NF, and no transitive dependencies (non-key columns cannot depend on other non-key columns).
- **Fix:** Move customer information (`customer_city` dependent on `customer_name` / `customer_id`) into an independent `customers` table.
```
