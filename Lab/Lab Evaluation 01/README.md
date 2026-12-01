# Lab Evaluation 01: Eisenhower Todo Web Application

**Course:** Backend Development Laboratory (CSFS3008P)  
**Author:** Ansh Tyagi  
**SAP ID:** 590014867  

---

## 1. Overview
A full-stack, server-side rendered Task Management Web Application built with **Node.js**, **Express.js**, **EJS templates**, and **PostgreSQL**.

The application organizes tasks into the 4 quadrants of the **Eisenhower Matrix** based on **Urgency** and **Importance**.

---

## 🚀 Features

- **Eisenhower 4-Quadrant Grid View**:
  - **Q1: Do First** (*Urgent & Important*): Immediate, high-priority actions.
  - **Q2: Schedule** (*Not Urgent & Important*): Long-term strategic activities.
  - **Q3: Delegate** (*Urgent & Not Important*): Time-sensitive tasks that can be delegated or automated.
  - **Q4: Eliminate / Drop** (*Not Urgent & Not Important*): Distractions and low-value tasks.
- **Task Management (CRUD)**:
  - Add tasks with title, description, urgency, importance, due date, and category.
  - Form validation ensuring task titles cannot be empty.
  - Delete tasks with immediate database removal.
  - Edit existing tasks (*Bonus Feature*).
- **Bonus & Enhancement Features**:
  - **Category Filtering**: Filter tasks by tag/category (Work, Study, Personal, etc.).
  - **Keyword Search**: Instant search across titles and descriptions.
  - **Live Quadrant Indicator**: Dynamic feedback showing target quadrant as checkboxes are toggled.
  - **Due Date Tracking**: Set and display due dates for each task.
  - **Modern Glassmorphism UI**: Responsive CSS Grid layout with distinct quadrant accents and hover states.

---

## 🛠️ Technology Stack

| Layer | Technology |
| :--- | :--- |
| **Backend** | Node.js (v18+) with Express.js |
| **Template Engine** | EJS (Embedded JavaScript) |
| **Database** | PostgreSQL (using `pg` pool driver) |
| **Styling** | Vanilla CSS with CSS Grid & Custom Properties |
| **Configuration** | `dotenv` |

---

## ⚙️ Prerequisites & Database Setup

1. Ensure **Node.js** (v18 or newer) is installed.
2. Ensure **PostgreSQL** is running on your machine (default port `5432`).
3. Ensure the database specified in `.env` exists (default: `postgres`).

### Database Table Schema

The application automatically creates the `tasks` table on startup:

```sql
CREATE TABLE IF NOT EXISTS tasks (
  id SERIAL PRIMARY KEY,
  title VARCHAR(255) NOT NULL,
  description TEXT,
  is_urgent BOOLEAN DEFAULT FALSE,
  is_important BOOLEAN DEFAULT FALSE,
  due_date DATE,
  category VARCHAR(100),
  created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);
```

---

## 📦 Installation & Execution Instructions

### 1. Install Dependencies
```bash
npm install
```

### 2. Configure Environment Variables
Create or verify the `.env` file in the root directory:
```env
PORT=3000
PGHOST=127.0.0.1
PGPORT=5432
PGUSER=postgres
PGPASSWORD=postgres
PGDATABASE=postgres
```
*(Adjust `PGUSER`, `PGPASSWORD`, or `PGDATABASE` to match your local PostgreSQL / pgAdmin configuration if different).*

### 3. Start the Application
```bash
npm start
```
Or for development mode with automatic reload:
```bash
npm run dev
```

### 4. Access the Application
Open your web browser and navigate to:
```
http://localhost:3000
```

---

## 🛣️ Application Routes

| HTTP Method | Route | Description |
| :--- | :--- | :--- |
| `GET` | `/` or `/tasks` | Display Eisenhower Matrix with all tasks |
| `GET` | `/tasks/new` | Display form to create a new task |
| `POST` | `/tasks` | Validate and insert new task into PostgreSQL |
| `GET` | `/tasks/:id/edit` | Display edit task form *(Bonus)* |
| `POST` | `/tasks/:id/edit` | Update task in PostgreSQL *(Bonus)* |
| `POST` | `/tasks/:id/delete` | Delete task by ID from PostgreSQL |

---

## 📁 Project Structure

```
├── .env                  # Environment configuration
├── .env.example          # Sample environment configuration
├── db.js                 # PostgreSQL connection pool & table initializer
├── package.json          # Project metadata and dependencies
├── public/
│   └── css/
│       └── style.css     # CSS Grid matrix styling & design system
├── README.md             # Documentation and instructions
├── server.js             # Express server and route handlers
└── views/
    ├── edit.ejs          # Edit task view
    ├── error.ejs         # Error display view
    ├── index.ejs         # Eisenhower Matrix 4-quadrant view
    ├── new.ejs           # Add new task view
    └── partials/
        ├── footer.ejs    # Shared footer component
        └── header.ejs    # Shared header & navigation component
```

---

## 💻 Source Code

### `.env.example`
```env
PORT=3000

# PostgreSQL Configuration
PGHOST=127.0.0.1
PGPORT=5432
PGUSER=postgres
PGPASSWORD=postgres
PGDATABASE=postgres
```

### `db.js`
```javascript
require('dotenv').config();
const { Pool } = require('pg');

const pool = new Pool({
  host: process.env.PGHOST || '127.0.0.1',
  port: parseInt(process.env.PGPORT || '5432', 10),
  user: process.env.PGUSER || 'postgres',
  password: process.env.PGPASSWORD || 'postgres',
  database: process.env.PGDATABASE || 'postgres',
});

async function initDB() {
  const createTableQuery = `
    CREATE TABLE IF NOT EXISTS tasks (
      id SERIAL PRIMARY KEY,
      title VARCHAR(255) NOT NULL,
      description TEXT,
      is_urgent BOOLEAN DEFAULT FALSE,
      is_important BOOLEAN DEFAULT FALSE,
      due_date DATE,
      category VARCHAR(100),
      created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
    );
  `;

  try {
    const client = await pool.connect();
    console.log('Successfully connected to PostgreSQL database:', pool.options.database);
    await client.query(createTableQuery);
    console.log('Ensured table "tasks" exists in PostgreSQL.');
    client.release();
  } catch (err) {
    console.error('Error connecting to PostgreSQL database:', err.message);
    console.warn('Please check your .env file credentials (PGUSER, PGPASSWORD, PGDATABASE, PGPORT, PGHOST).');
  }
}

module.exports = {
  pool,
  query: (text, params) => pool.query(text, params),
  initDB,
};
```

### `package.json`
```json
{
  "name": "eisenhower-todo",
  "version": "1.0.0",
  "description": "Eisenhower Matrix Todo Web Application built with Node.js, Express, EJS, and PostgreSQL",
  "main": "server.js",
  "scripts": {
    "start": "node server.js",
    "dev": "node --watch server.js"
  },
  "keywords": [
    "eisenhower-matrix",
    "todo",
    "express",
    "ejs",
    "postgresql"
  ],
  "author": "",
  "license": "ISC",
  "dependencies": {
    "dotenv": "^16.4.5",
    "ejs": "^3.1.10",
    "express": "^4.21.2",
    "pg": "^8.13.1"
  }
}
```

### `server.js`
```javascript
require('dotenv').config();
const express = require('express');
const path = require('path');
const db = require('./db');

const app = express();
const PORT = process.env.PORT || 3000;

// Initialize Database Table
db.initDB();

// Middleware
app.set('view engine', 'ejs');
app.set('views', path.join(__dirname, 'views'));
app.use(express.urlencoded({ extended: true }));
app.use(express.json());
app.use(express.static(path.join(__dirname, 'public')));

// Helper to format date
app.locals.formatDate = (dateString) => {
  if (!dateString) return null;
  const d = new Date(dateString);
  return isNaN(d) ? null : d.toISOString().split('T')[0];
};

app.locals.displayDate = (dateString) => {
  if (!dateString) return null;
  const d = new Date(dateString);
  return isNaN(d) ? null : d.toLocaleDateString('en-US', { month: 'short', day: 'numeric', year: 'numeric' });
};

// -------------------------------------------------------------
// ROUTES
// -------------------------------------------------------------

// 1. GET / and /tasks - Display Eisenhower Matrix
app.get(['/', '/tasks'], async (req, res) => {
  try {
    const selectedCategory = req.query.category || '';
    const searchQuery = req.query.search || '';

    let queryText = 'SELECT * FROM tasks';
    const params = [];
    const conditions = [];

    if (selectedCategory) {
      params.push(selectedCategory);
      conditions.push(`category = $${params.length}`);
    }

    if (searchQuery) {
      params.push(`%${searchQuery}%`);
      conditions.push(`(title ILIKE $${params.length} OR description ILIKE $${params.length})`);
    }

    if (conditions.length > 0) {
      queryText += ' WHERE ' + conditions.join(' AND ');
    }

    queryText += ' ORDER BY created_at DESC';

    const result = await db.query(queryText, params);
    const allTasks = result.rows;

    // Fetch all distinct categories for filter dropdown
    const catResult = await db.query('SELECT DISTINCT category FROM tasks WHERE category IS NOT NULL AND category != \'\' ORDER BY category ASC');
    const categories = catResult.rows.map(r => r.category);

    // Eisenhower Matrix segregation
    const matrix = {
      q1_do: allTasks.filter(t => t.is_urgent && t.is_important),
      q2_schedule: allTasks.filter(t => !t.is_urgent && t.is_important),
      q3_delegate: allTasks.filter(t => t.is_urgent && !t.is_important),
      q4_eliminate: allTasks.filter(t => !t.is_urgent && !t.is_important),
    };

    const stats = {
      total: allTasks.length,
      q1: matrix.q1_do.length,
      q2: matrix.q2_schedule.length,
      q3: matrix.q3_delegate.length,
      q4: matrix.q4_eliminate.length,
    };

    res.render('index', {
      matrix,
      stats,
      categories,
      selectedCategory,
      searchQuery,
      totalCount: allTasks.length,
    });
  } catch (err) {
    console.error('Error fetching tasks:', err);
    res.status(500).render('error', { error: 'Failed to load tasks from database.' });
  }
});

// 2. GET /tasks/new - Show form to create a task
app.get('/tasks/new', (req, res) => {
  res.render('new', { error: null, formData: {} });
});

// 3. POST /tasks - Create a new task with validation
app.post('/tasks', async (req, res) => {
  const { title, description, isUrgent, isImportant, due_date, category } = req.body;

  // Validation: Check that title is not empty
  if (!title || !title.trim()) {
    return res.status(400).render('new', {
      error: 'Task title is required and cannot be empty.',
      formData: req.body,
    });
  }

  const isUrgentBool = isUrgent === 'on' || isUrgent === 'true' || isUrgent === true;
  const isImportantBool = isImportant === 'on' || isImportant === 'true' || isImportant === true;
  const dueDateVal = due_date && due_date.trim() !== '' ? due_date : null;
  const categoryVal = category && category.trim() !== '' ? category.trim() : null;

  try {
    const insertQuery = `
      INSERT INTO tasks (title, description, is_urgent, is_important, due_date, category, created_at)
      VALUES ($1, $2, $3, $4, $5, $6, CURRENT_TIMESTAMP)
      RETURNING *;
    `;
    await db.query(insertQuery, [
      title.trim(),
      description ? description.trim() : '',
      isUrgentBool,
      isImportantBool,
      dueDateVal,
      categoryVal,
    ]);

    res.redirect('/tasks');
  } catch (err) {
    console.error('Error inserting task:', err);
    res.status(500).render('new', {
      error: 'Failed to save task to database: ' + err.message,
      formData: req.body,
    });
  }
});

// 4. GET /tasks/:id/edit - (Bonus) Show edit form
app.get('/tasks/:id/edit', async (req, res) => {
  const taskId = parseInt(req.params.id, 10);
  if (isNaN(taskId)) {
    return res.status(400).redirect('/tasks');
  }

  try {
    const result = await db.query('SELECT * FROM tasks WHERE id = $1', [taskId]);
    if (result.rows.length === 0) {
      return res.status(404).render('error', { error: 'Task not found.' });
    }

    res.render('edit', { task: result.rows[0], error: null });
  } catch (err) {
    console.error('Error fetching task for edit:', err);
    res.status(500).render('error', { error: 'Failed to retrieve task.' });
  }
});

// 5. POST /tasks/:id/edit - (Bonus) Update an existing task
app.post('/tasks/:id/edit', async (req, res) => {
  const taskId = parseInt(req.params.id, 10);
  const { title, description, isUrgent, isImportant, due_date, category } = req.body;

  if (isNaN(taskId)) {
    return res.status(400).redirect('/tasks');
  }

  if (!title || !title.trim()) {
    return res.status(400).render('edit', {
      task: { id: taskId, ...req.body },
      error: 'Task title is required and cannot be empty.',
    });
  }

  const isUrgentBool = isUrgent === 'on' || isUrgent === 'true' || isUrgent === true;
  const isImportantBool = isImportant === 'on' || isImportant === 'true' || isImportant === true;
  const dueDateVal = due_date && due_date.trim() !== '' ? due_date : null;
  const categoryVal = category && category.trim() !== '' ? category.trim() : null;

  try {
    const updateQuery = `
      UPDATE tasks
      SET title = $1, description = $2, is_urgent = $3, is_important = $4, due_date = $5, category = $6
      WHERE id = $7;
    `;
    await db.query(updateQuery, [
      title.trim(),
      description ? description.trim() : '',
      isUrgentBool,
      isImportantBool,
      dueDateVal,
      categoryVal,
      taskId,
    ]);

    res.redirect('/tasks');
  } catch (err) {
    console.error('Error updating task:', err);
    res.status(500).render('edit', {
      task: { id: taskId, ...req.body },
      error: 'Failed to update task: ' + err.message,
    });
  }
});

// 6. POST /tasks/:id/delete - Delete task
app.post('/tasks/:id/delete', async (req, res) => {
  const taskId = parseInt(req.params.id, 10);
  if (isNaN(taskId)) {
    return res.status(400).redirect('/tasks');
  }

  try {
    await db.query('DELETE FROM tasks WHERE id = $1', [taskId]);
    res.redirect('/tasks');
  } catch (err) {
    console.error('Error deleting task:', err);
    res.status(500).render('error', { error: 'Failed to delete task: ' + err.message });
  }
});

// Start Server
app.listen(PORT, () => {
  console.log(`====================================================`);
  console.log(` Eisenhower Todo Server is running on http://localhost:${PORT}`);
  console.log(` Connected to PostgreSQL on ${process.env.PGHOST || '127.0.0.1'}:${process.env.PGPORT || 5432}`);
  console.log(`====================================================`);
});
```

### `public/css/style.css`
```css
@import url('https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@300;400;500;600;700;800&family=JetBrains+Mono:wght@400;500&display=swap');

:root {
  --bg-primary: #0f172a;
  --bg-secondary: #1e293b;
  --bg-card: rgba(30, 41, 59, 0.75);
  --bg-card-hover: rgba(51, 65, 85, 0.85);
  --border-color: rgba(255, 255, 255, 0.08);
  --border-focus: #6366f1;

  --text-primary: #f8fafc;
  --text-secondary: #94a3b8;
  --text-muted: #64748b;

  --font-main: 'Plus Jakarta Sans', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
  --font-mono: 'JetBrains Mono', monospace;

  /* Quadrant Accents */
  --q1-color: #ef4444;
  --q1-bg: rgba(239, 68, 68, 0.12);
  --q1-border: rgba(239, 68, 68, 0.35);

  --q2-color: #3b82f6;
  --q2-bg: rgba(59, 130, 246, 0.12);
  --q2-border: rgba(59, 130, 246, 0.35);

  --q3-color: #f59e0b;
  --q3-bg: rgba(245, 158, 11, 0.12);
  --q3-border: rgba(245, 158, 11, 0.35);

  --q4-color: #8b5cf6;
  --q4-bg: rgba(139, 92, 246, 0.12);
  --q4-border: rgba(139, 92, 246, 0.35);

  --radius-sm: 8px;
  --radius-md: 14px;
  --radius-lg: 20px;
  --shadow-card: 0 10px 25px -5px rgba(0, 0, 0, 0.3), 0 8px 10px -6px rgba(0, 0, 0, 0.3);
  --shadow-glow: 0 0 20px rgba(99, 102, 241, 0.25);
  --transition: all 0.25s cubic-bezier(0.4, 0, 0.2, 1);
}

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: var(--font-main);
  background-color: var(--bg-primary);
  background-image: 
    radial-gradient(at 0% 0%, rgba(99, 102, 241, 0.15) 0px, transparent 50%),
    radial-gradient(at 100% 100%, rgba(239, 68, 68, 0.1) 0px, transparent 50%),
    radial-gradient(at 50% 50%, rgba(15, 23, 42, 0.9) 0px, var(--bg-primary) 100%);
  background-attachment: fixed;
  color: var(--text-primary);
  min-height: 100vh;
  line-height: 1.6;
  display: flex;
  flex-direction: column;
}

.container {
  max-width: 1400px;
  margin: 0 auto;
  padding: 0 2rem;
  width: 100%;
}

/* ---------------- Navbar ---------------- */
.navbar {
  background: rgba(15, 23, 42, 0.85);
  backdrop-filter: blur(16px);
  -webkit-backdrop-filter: blur(16px);
  border-bottom: 1px solid var(--border-color);
  position: sticky;
  top: 0;
  z-index: 100;
  padding: 1rem 0;
}

.nav-container {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.brand-link {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  text-decoration: none;
  color: var(--text-primary);
  font-weight: 800;
  font-size: 1.35rem;
  letter-spacing: -0.02em;
}

.brand-icon {
  width: 38px;
  height: 38px;
  background: linear-gradient(135deg, #6366f1, #ef4444);
  border-radius: var(--radius-sm);
  display: flex;
  align-items: center;
  justify-content: center;
  box-shadow: var(--shadow-glow);
  font-size: 1.2rem;
}

.nav-actions {
  display: flex;
  align-items: center;
  gap: 1rem;
}

/* ---------------- Buttons ---------------- */
.btn {
  display: inline-flex;
  align-items: center;
  gap: 0.5rem;
  padding: 0.65rem 1.25rem;
  border-radius: var(--radius-sm);
  font-weight: 600;
  font-size: 0.9rem;
  cursor: pointer;
  text-decoration: none;
  transition: var(--transition);
  border: 1px solid transparent;
  font-family: var(--font-main);
}

.btn-primary {
  background: linear-gradient(135deg, #4f46e5, #6366f1);
  color: #ffffff;
  box-shadow: 0 4px 14px rgba(79, 70, 229, 0.4);
}

.btn-primary:hover {
  background: linear-gradient(135deg, #4338ca, #4f46e5);
  transform: translateY(-2px);
  box-shadow: 0 6px 20px rgba(79, 70, 229, 0.6);
}

.btn-secondary {
  background: var(--bg-secondary);
  color: var(--text-primary);
  border-color: var(--border-color);
}

.btn-secondary:hover {
  background: var(--bg-card-hover);
  border-color: rgba(255, 255, 255, 0.2);
}

.btn-danger {
  background: rgba(239, 68, 68, 0.15);
  color: #fca5a5;
  border-color: rgba(239, 68, 68, 0.3);
  padding: 0.4rem 0.75rem;
  font-size: 0.8rem;
}

.btn-danger:hover {
  background: #ef4444;
  color: #ffffff;
  border-color: #ef4444;
}

.btn-edit {
  background: rgba(59, 130, 246, 0.15);
  color: #93c5fd;
  border-color: rgba(59, 130, 246, 0.3);
  padding: 0.4rem 0.75rem;
  font-size: 0.8rem;
}

.btn-edit:hover {
  background: #3b82f6;
  color: #ffffff;
}

/* ---------------- Header Banner & Stats ---------------- */
.hero-section {
  padding: 2rem 0 1.5rem 0;
}

.hero-header {
  display: flex;
  justify-content: space-between;
  align-items: flex-end;
  margin-bottom: 1.5rem;
  flex-wrap: wrap;
  gap: 1rem;
}

.hero-title h1 {
  font-size: 2.2rem;
  font-weight: 800;
  letter-spacing: -0.03em;
  background: linear-gradient(135deg, #ffffff 40%, #94a3b8 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
}

.hero-title p {
  color: var(--text-secondary);
  font-size: 0.95rem;
  margin-top: 0.25rem;
}

/* Stats Row */
.stats-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
  gap: 1rem;
  margin-bottom: 2rem;
}

.stat-card {
  background: var(--bg-card);
  backdrop-filter: blur(12px);
  border: 1px solid var(--border-color);
  border-radius: var(--radius-md);
  padding: 1.25rem;
  display: flex;
  align-items: center;
  gap: 1rem;
  transition: var(--transition);
}

.stat-card:hover {
  transform: translateY(-3px);
  border-color: rgba(255, 255, 255, 0.18);
}

.stat-icon {
  width: 44px;
  height: 44px;
  border-radius: var(--radius-sm);
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 1.35rem;
}

.stat-info .stat-value {
  font-size: 1.5rem;
  font-weight: 800;
  line-height: 1.1;
}

.stat-info .stat-label {
  font-size: 0.8rem;
  color: var(--text-secondary);
  text-transform: uppercase;
  letter-spacing: 0.05em;
  font-weight: 600;
}

/* ---------------- Filter & Search Controls ---------------- */
.controls-bar {
  background: var(--bg-card);
  backdrop-filter: blur(12px);
  border: 1px solid var(--border-color);
  border-radius: var(--radius-md);
  padding: 1rem 1.25rem;
  margin-bottom: 2rem;
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
  gap: 1rem;
}

.search-filter-form {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  flex-wrap: wrap;
  flex: 1;
}

.input-control, .select-control {
  background: var(--bg-secondary);
  border: 1px solid var(--border-color);
  color: var(--text-primary);
  padding: 0.6rem 1rem;
  border-radius: var(--radius-sm);
  font-family: var(--font-main);
  font-size: 0.9rem;
  outline: none;
  transition: var(--transition);
}

.input-control:focus, .select-control:focus {
  border-color: var(--border-focus);
  box-shadow: 0 0 0 3px rgba(99, 102, 241, 0.25);
}

.select-control option {
  background: var(--bg-secondary);
  color: var(--text-primary);
}

/* ---------------- Eisenhower 4-Quadrant Grid ---------------- */
.matrix-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 1.5rem;
  margin-bottom: 3rem;
}

@media (max-width: 900px) {
  .matrix-grid {
    grid-template-columns: 1fr;
  }
}

.quadrant-column {
  background: var(--bg-card);
  backdrop-filter: blur(16px);
  border-radius: var(--radius-lg);
  border: 1px solid var(--border-color);
  display: flex;
  flex-direction: column;
  overflow: hidden;
  box-shadow: var(--shadow-card);
  transition: var(--transition);
}

.quadrant-column:hover {
  border-color: rgba(255, 255, 255, 0.16);
}

/* Quadrant Specific Themes */
.q1-do {
  border-top: 4px solid var(--q1-color);
}
.q1-do .quadrant-header {
  background: linear-gradient(180deg, var(--q1-bg) 0%, transparent 100%);
}

.q2-schedule {
  border-top: 4px solid var(--q2-color);
}
.q2-schedule .quadrant-header {
  background: linear-gradient(180deg, var(--q2-bg) 0%, transparent 100%);
}

.q3-delegate {
  border-top: 4px solid var(--q3-color);
}
.q3-delegate .quadrant-header {
  background: linear-gradient(180deg, var(--q3-bg) 0%, transparent 100%);
}

.q4-eliminate {
  border-top: 4px solid var(--q4-color);
}
.q4-eliminate .quadrant-header {
  background: linear-gradient(180deg, var(--q4-bg) 0%, transparent 100%);
}

.quadrant-header {
  padding: 1.25rem 1.5rem;
  border-bottom: 1px solid var(--border-color);
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.quadrant-meta {
  display: flex;
  align-items: center;
  gap: 0.75rem;
}

.quadrant-badge {
  font-size: 0.75rem;
  font-weight: 800;
  text-transform: uppercase;
  padding: 0.3rem 0.65rem;
  border-radius: var(--radius-sm);
  letter-spacing: 0.05em;
}

.badge-q1 { background: var(--q1-color); color: #fff; }
.badge-q2 { background: var(--q2-color); color: #fff; }
.badge-q3 { background: var(--q3-color); color: #000; }
.badge-q4 { background: var(--q4-color); color: #fff; }

.quadrant-title h2 {
  font-size: 1.15rem;
  font-weight: 700;
  color: var(--text-primary);
}

.quadrant-desc {
  font-size: 0.8rem;
  color: var(--text-secondary);
}

.task-badge-count {
  background: var(--bg-secondary);
  color: var(--text-primary);
  font-size: 0.85rem;
  font-weight: 700;
  padding: 0.2rem 0.6rem;
  border-radius: 20px;
  border: 1px solid var(--border-color);
}

.quadrant-body {
  padding: 1.25rem;
  display: flex;
  flex-direction: column;
  gap: 1rem;
  flex: 1;
  min-height: 220px;
}

/* ---------------- Task Cards ---------------- */
.task-card {
  background: var(--bg-secondary);
  border: 1px solid var(--border-color);
  border-radius: var(--radius-md);
  padding: 1.15rem;
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
  transition: var(--transition);
  position: relative;
}

.task-card:hover {
  transform: translateY(-2px);
  background: var(--bg-card-hover);
  border-color: rgba(255, 255, 255, 0.18);
  box-shadow: 0 8px 20px rgba(0, 0, 0, 0.3);
}

.task-header {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  gap: 0.5rem;
}

.task-title {
  font-size: 1.05rem;
  font-weight: 700;
  color: var(--text-primary);
  word-break: break-word;
}

.task-desc {
  font-size: 0.88rem;
  color: var(--text-secondary);
  line-height: 1.5;
  white-space: pre-wrap;
  word-break: break-word;
}

.task-tags {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  flex-wrap: wrap;
  margin-top: 0.25rem;
}

.tag-pill {
  font-size: 0.75rem;
  padding: 0.2rem 0.55rem;
  border-radius: 4px;
  font-weight: 600;
  display: inline-flex;
  align-items: center;
  gap: 0.3rem;
}

.tag-category {
  background: rgba(99, 102, 241, 0.15);
  color: #a5b4fc;
  border: 1px solid rgba(99, 102, 241, 0.3);
}

.tag-date {
  background: rgba(148, 163, 184, 0.1);
  color: var(--text-secondary);
  font-family: var(--font-mono);
  font-size: 0.72rem;
}

.tag-due {
  background: rgba(239, 68, 68, 0.15);
  color: #fca5a5;
  border: 1px solid rgba(239, 68, 68, 0.3);
  font-weight: 600;
}

.task-footer {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding-top: 0.75rem;
  border-top: 1px solid rgba(255, 255, 255, 0.05);
  margin-top: 0.25rem;
}

.task-created {
  font-size: 0.75rem;
  color: var(--text-muted);
}

.task-actions {
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

/* Empty State */
.empty-state {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 2.5rem 1rem;
  text-align: center;
  color: var(--text-muted);
  border: 1px dashed var(--border-color);
  border-radius: var(--radius-md);
  margin: auto 0;
}

.empty-icon {
  font-size: 2rem;
  margin-bottom: 0.5rem;
  opacity: 0.5;
}

.empty-state p {
  font-size: 0.85rem;
}

/* ---------------- Form Styles (New / Edit) ---------------- */
.form-card {
  background: var(--bg-card);
  backdrop-filter: blur(16px);
  border: 1px solid var(--border-color);
  border-radius: var(--radius-lg);
  padding: 2.5rem;
  max-width: 680px;
  margin: 2rem auto 4rem auto;
  box-shadow: var(--shadow-card);
}

.form-header {
  margin-bottom: 2rem;
}

.form-header h2 {
  font-size: 1.75rem;
  font-weight: 800;
  letter-spacing: -0.02em;
}

.form-header p {
  color: var(--text-secondary);
  font-size: 0.9rem;
  margin-top: 0.25rem;
}

.form-group {
  margin-bottom: 1.5rem;
}

.form-label {
  display: block;
  font-weight: 600;
  font-size: 0.88rem;
  margin-bottom: 0.5rem;
  color: var(--text-primary);
}

.form-label .required {
  color: var(--q1-color);
}

.form-input, .form-textarea, .form-select {
  width: 100%;
  background: var(--bg-secondary);
  border: 1px solid var(--border-color);
  border-radius: var(--radius-sm);
  padding: 0.75rem 1rem;
  color: var(--text-primary);
  font-family: var(--font-main);
  font-size: 0.95rem;
  outline: none;
  transition: var(--transition);
}

.form-input:focus, .form-textarea:focus, .form-select:focus {
  border-color: var(--border-focus);
  box-shadow: 0 0 0 3px rgba(99, 102, 241, 0.25);
}

.form-textarea {
  min-height: 100px;
  resize: vertical;
}

/* Matrix Toggle Cards */
.matrix-toggles-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 1rem;
  margin-bottom: 1.5rem;
}

@media (max-width: 600px) {
  .matrix-toggles-grid {
    grid-template-columns: 1fr;
  }
}

.toggle-card {
  background: var(--bg-secondary);
  border: 1px solid var(--border-color);
  border-radius: var(--radius-md);
  padding: 1.15rem;
  display: flex;
  align-items: flex-start;
  gap: 0.85rem;
  cursor: pointer;
  transition: var(--transition);
}

.toggle-card:hover {
  border-color: rgba(255, 255, 255, 0.2);
  background: var(--bg-card-hover);
}

.toggle-card input[type="checkbox"] {
  width: 20px;
  height: 20px;
  accent-color: #6366f1;
  margin-top: 0.2rem;
  cursor: pointer;
}

.toggle-content strong {
  display: block;
  font-size: 0.95rem;
  color: var(--text-primary);
}

.toggle-content span {
  display: block;
  font-size: 0.8rem;
  color: var(--text-secondary);
  margin-top: 0.2rem;
}

/* Live Quadrant Indicator */
.quadrant-preview-box {
  background: rgba(15, 23, 42, 0.6);
  border: 1px solid var(--border-color);
  border-radius: var(--radius-sm);
  padding: 1rem;
  margin-bottom: 1.75rem;
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.preview-label {
  font-size: 0.85rem;
  color: var(--text-secondary);
}

.preview-target {
  font-weight: 700;
  font-size: 0.9rem;
  padding: 0.35rem 0.85rem;
  border-radius: var(--radius-sm);
}

/* Form Actions */
.form-actions {
  display: flex;
  justify-content: flex-end;
  gap: 1rem;
  margin-top: 2rem;
  padding-top: 1.5rem;
  border-top: 1px solid var(--border-color);
}

/* ---------------- Alert / Notifications ---------------- */
.alert {
  padding: 1rem 1.25rem;
  border-radius: var(--radius-sm);
  margin-bottom: 1.5rem;
  font-size: 0.9rem;
  display: flex;
  align-items: center;
  gap: 0.75rem;
}

.alert-danger {
  background: rgba(239, 68, 68, 0.15);
  border: 1px solid rgba(239, 68, 68, 0.3);
  color: #fca5a5;
}

/* ---------------- Footer ---------------- */
footer {
  margin-top: auto;
  border-top: 1px solid var(--border-color);
  background: rgba(15, 23, 42, 0.8);
  padding: 1.5rem 0;
  text-align: center;
  color: var(--text-muted);
  font-size: 0.85rem;
}

.footer-content {
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
  gap: 1rem;
}

.footer-links {
  display: flex;
  gap: 1.5rem;
}

.footer-link {
  color: var(--text-secondary);
  text-decoration: none;
  transition: var(--transition);
}

.footer-link:hover {
  color: var(--text-primary);
}
```

### `views/edit.ejs`
```html
<%- include('partials/header') %>

<div class="container">
  <div class="form-card">
    <div class="form-header">
      <h2>Edit Task</h2>
      <p>Modify task attributes, urgency, importance, due date, or category.</p>
    </div>

    <% if (error) { %>
      <div class="alert alert-danger">
        <span>⚠️</span>
        <div><%= error %></div>
      </div>
    <% } %>

    <form action="/tasks/<%= task.id %>/edit" method="POST" id="edit-task-form">
      <div class="form-group">
        <label for="title" class="form-label">Task Title <span class="required">*</span></label>
        <input 
          type="text" 
          id="title" 
          name="title" 
          class="form-input" 
          placeholder="e.g. Prepare presentation" 
          value="<%= task.title || '' %>" 
          required 
          autofocus
        >
      </div>

      <div class="form-group">
        <label for="description" class="form-label">Description</label>
        <textarea 
          id="description" 
          name="description" 
          class="form-textarea" 
          placeholder="Add extra notes..."
        ><%= task.description || '' %></textarea>
      </div>

      <div class="matrix-toggles-grid">
        <label class="toggle-card">
          <input 
            type="checkbox" 
            id="isUrgent" 
            name="isUrgent" 
            <%= (task.is_urgent || task.isUrgent) ? 'checked' : '' %>
            onchange="updateQuadrantPreview()"
          >
          <div class="toggle-content">
            <strong>⚡ Is Urgent?</strong>
            <span>Requires immediate action.</span>
          </div>
        </label>

        <label class="toggle-card">
          <input 
            type="checkbox" 
            id="isImportant" 
            name="isImportant" 
            <%= (task.is_important || task.isImportant) ? 'checked' : '' %>
            onchange="updateQuadrantPreview()"
          >
          <div class="toggle-content">
            <strong>🎯 Is Important?</strong>
            <span>High impact on long-term goals.</span>
          </div>
        </label>
      </div>

      <!-- Live Quadrant Destination Indicator -->
      <div class="quadrant-preview-box">
        <span class="preview-label">Current Quadrant:</span>
        <span id="preview-badge" class="preview-target badge-q4">Q4: Eliminate / Drop</span>
      </div>

      <div style="display: grid; grid-template-columns: 1fr 1fr; gap: 1rem; margin-bottom: 1.5rem;">
        <div class="form-group" style="margin-bottom: 0;">
          <label for="category" class="form-label">Category / Tag</label>
          <input 
            type="text" 
            id="category" 
            name="category" 
            class="form-input" 
            placeholder="e.g. Work, Study" 
            value="<%= task.category || '' %>"
          >
        </div>

        <div class="form-group" style="margin-bottom: 0;">
          <label for="due_date" class="form-label">Due Date</label>
          <input 
            type="date" 
            id="due_date" 
            name="due_date" 
            class="form-input" 
            value="<%= formatDate(task.due_date) || '' %>"
          >
        </div>
      </div>

      <div class="form-actions">
        <a href="/tasks" class="btn btn-secondary">Cancel</a>
        <button type="submit" class="btn btn-primary" id="btn-save-task">
          <span>💾</span> Save Changes
        </button>
      </div>
    </form>
  </div>
</div>

<script>
  function updateQuadrantPreview() {
    const isUrgent = document.getElementById('isUrgent').checked;
    const isImportant = document.getElementById('isImportant').checked;
    const previewBadge = document.getElementById('preview-badge');

    if (isUrgent && isImportant) {
      previewBadge.className = 'preview-target badge-q1';
      previewBadge.textContent = 'Q1: Do First (Urgent & Important)';
    } else if (!isUrgent && isImportant) {
      previewBadge.className = 'preview-target badge-q2';
      previewBadge.textContent = 'Q2: Schedule (Important)';
    } else if (isUrgent && !isImportant) {
      previewBadge.className = 'preview-target badge-q3';
      previewBadge.textContent = 'Q3: Delegate (Urgent)';
    } else {
      previewBadge.className = 'preview-target badge-q4';
      previewBadge.textContent = 'Q4: Eliminate / Drop (Neither)';
    }
  }

  document.addEventListener('DOMContentLoaded', updateQuadrantPreview);
</script>

<%- include('partials/footer') %>
```

### `views/error.ejs`
```html
<%- include('partials/header') %>

<div class="container" style="padding: 4rem 1rem; text-align: center;">
  <div class="form-card" style="margin: 0 auto;">
    <div style="font-size: 3rem; margin-bottom: 1rem;">⚠️</div>
    <h2 style="margin-bottom: 1rem; color: var(--q1-color);">Something Went Wrong</h2>
    <p style="color: var(--text-secondary); margin-bottom: 2rem;"><%= error || 'An unexpected error occurred.' %></p>
    <a href="/tasks" class="btn btn-primary">Return to Matrix</a>
  </div>
</div>

<%- include('partials/footer') %>
```

### `views/index.ejs`
```html
<!DOCTYPE html>
<html>
<head>
    <title>Eisenhower Todo</title>
    <style>
        body { font-family: sans-serif; padding: 20px; }
        .matrix { display: grid; grid-template-columns: 1fr 1fr; gap: 20px; margin-top: 20px; }
        .quadrant { border: 2px solid #333; padding: 15px; }
        .task { border: 1px solid #ccc; padding: 10px; margin-bottom: 10px; background-color: #f9f9f9; }
        .task h4 { margin: 0 0 5px 0; }
        .task p { margin: 0 0 10px 0; font-size: 0.9em; }
    </style>
</head>
<body>
    <h1>Eisenhower Todo Matrix</h1>
    <a href="/tasks/new" style="padding: 10px; background: #007bff; color: white; text-decoration: none;">+ Add New Task</a>

    <div class="matrix">
        <!-- Quadrant 1 -->
        <div class="quadrant">
            <h2 style="color: red;">Do (Urgent & Important)</h2>
            <% matrix.q1_do.forEach(function(task) { %>
                <div class="task">
                    <h4><%= task.title %></h4>
                    <p><%= task.description %></p>
                    <form action="/tasks/<%= task.id %>/delete" method="POST">
                        <button type="submit">Delete</button>
                    </form>
                </div>
            <% }); %>
            <% if(matrix.q1_do.length === 0) { %><p>No tasks.</p><% } %>
        </div>

        <!-- Quadrant 2 -->
        <div class="quadrant">
            <h2 style="color: blue;">Schedule (Not Urgent & Important)</h2>
            <% matrix.q2_schedule.forEach(function(task) { %>
                <div class="task">
                    <h4><%= task.title %></h4>
                    <p><%= task.description %></p>
                    <form action="/tasks/<%= task.id %>/delete" method="POST">
                        <button type="submit">Delete</button>
                    </form>
                </div>
            <% }); %>
            <% if(matrix.q2_schedule.length === 0) { %><p>No tasks.</p><% } %>
        </div>

        <!-- Quadrant 3 -->
        <div class="quadrant">
            <h2 style="color: orange;">Delegate (Urgent & Not Important)</h2>
            <% matrix.q3_delegate.forEach(function(task) { %>
                <div class="task">
                    <h4><%= task.title %></h4>
                    <p><%= task.description %></p>
                    <form action="/tasks/<%= task.id %>/delete" method="POST">
                        <button type="submit">Delete</button>
                    </form>
                </div>
            <% }); %>
            <% if(matrix.q3_delegate.length === 0) { %><p>No tasks.</p><% } %>
        </div>

        <!-- Quadrant 4 -->
        <div class="quadrant">
            <h2 style="color: gray;">Eliminate (Not Urgent & Not Important)</h2>
            <% matrix.q4_eliminate.forEach(function(task) { %>
                <div class="task">
                    <h4><%= task.title %></h4>
                    <p><%= task.description %></p>
                    <form action="/tasks/<%= task.id %>/delete" method="POST">
                        <button type="submit">Delete</button>
                    </form>
                </div>
            <% }); %>
            <% if(matrix.q4_eliminate.length === 0) { %><p>No tasks.</p><% } %>
        </div>
    </div>
</body>
</html>
```

### `views/new.ejs`
```html
<!DOCTYPE html>
<html>
<head>
    <title>Add Task</title>
    <style>
        body { font-family: sans-serif; padding: 20px; }
        .form-group { margin-bottom: 15px; }
        label { font-weight: bold; }
    </style>
</head>
<body>
    <h1>Add a New Task</h1>
    
    <% if (error) { %>
        <p style="color: red; font-weight: bold;"><%= error %></p>
    <% } %>

    <form action="/tasks" method="POST">
        <div class="form-group">
            <label>Title:</label><br>
            <input type="text" name="title" required style="width: 300px;">
        </div>
        
        <div class="form-group">
            <label>Description:</label><br>
            <textarea name="description" rows="4" style="width: 300px;"></textarea>
        </div>
        
        <div class="form-group">
            <label>
                <input type="checkbox" name="isUrgent"> Is Urgent
            </label>
        </div>
        
        <div class="form-group">
            <label>
                <input type="checkbox" name="isImportant"> Is Important
            </label>
        </div>
        
        <button type="submit" style="padding: 10px 20px; background: #28a745; color: white; border: none;">Save Task</button>
        <a href="/tasks" style="margin-left: 10px;">Cancel</a>
    </form>
</body>
</html>
```

### `views/partials/footer.ejs`
```html
  </main>
  <footer>
    <div class="container footer-content">
      <div>
        <strong>Eisenhower Todo</strong> — Server-side rendered with Express, EJS & PostgreSQL.
      </div>
      <div class="footer-links">
        <a href="/" class="footer-link">Dashboard</a>
        <a href="/tasks/new" class="footer-link">New Task</a>
      </div>
    </div>
  </footer>
</body>
</html>
```

### `views/partials/header.ejs`
```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Eisenhower Todo - Matrix Task Manager</title>
  <link rel="stylesheet" href="/css/style.css">
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
</head>
<body>
  <nav class="navbar">
    <div class="container nav-container">
      <a href="/" class="brand-link">
        <div class="brand-icon">⚡</div>
        <span>Eisenhower<span style="color: #818cf8;">Todo</span></span>
      </a>
      <div class="nav-actions">
        <a href="/tasks" class="btn btn-secondary" id="nav-matrix-btn">
          <span>📊</span> Matrix View
        </a>
        <a href="/tasks/new" class="btn btn-primary" id="nav-add-task-btn">
          <span>➕</span> Add Task
        </a>
      </div>
    </div>
  </nav>
  <main>
```
