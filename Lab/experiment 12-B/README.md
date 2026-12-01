# Experiment 12B: State Management in Node.js

This repository contains the implementation of **Experiment 12B**, focusing on understanding and implementing **State Management** in Node.js using both Cookies and Sessions.

Since HTTP is a stateless protocol, each request is independent. This project demonstrates two methods to persist user data across multiple requests:
1. **Server-Side Sessions** (using `express-session`)
2. **Client-Side Cookies** (using `cookie-parser`)

---

## 🛠️ Prerequisites
- [Node.js](https://nodejs.org/) installed on your machine.
- A web browser to test the endpoints.

---

## 📦 Installation
1. Clone this repository or download the source code.
2. Open your terminal and navigate to the project folder.
3. Install the required dependencies by running:
   ```bash
   npm install
   ```
   *(This will install `express`, `express-session`, and `cookie-parser`)*

---

## 🚀 Usage

Because there are two separate examples, they must be run one at a time on port 3000.

### 1. Testing Session Management
This script demonstrates how to track user data (like a page view counter) securely on the server side, and how to safely destroy that data (like logging out).

1. Start the session server:
   ```bash
   node session-example.js
   ```
2. Open your browser and go to `http://localhost:3000/`. Refresh the page multiple times to see your session view counter increase.
3. To destroy your session, go to `http://localhost:3000/destroy`.
4. Stop the server in your terminal by pressing `Ctrl + C`.

### 2. Testing Cookie Management
This script demonstrates how a server can send a cookie to be stored in the user's browser, and how the browser automatically sends that cookie back to the server on subsequent requests.

1. Start the cookie server:
   ```bash
   node cookie-example.js
   ```
2. Open your browser and go to `http://localhost:3000/set-cookie`. The server will instruct your browser to save a cookie (`username=JohnDoe`).
3. Next, go to `http://localhost:3000/get-cookie`. The browser will send the cookie back to the server, and the server will display it on the screen.
4. Stop the server in your terminal by pressing `Ctrl + C`.

### 3. Testing To-Do List Manager (Session & Cookie)
This script demonstrates combining both concepts to create a fully functional session-based To-Do list, complete with a dark mode toggle stored in a cookie.

1. Start the To-Do server:
   ```bash
   node todo-app.js
   ```
2. Open your browser and go to `http://localhost:3000/`. 
3. Try adding and deleting some To-Dos. You can also try changing the Theme!
4. Stop the server in your terminal by pressing `Ctrl + C`.

---

## 📂 File Structure
- `package.json` - Project metadata and dependencies.
- `session-example.js` - Code demonstrating `express-session`.
- `cookie-example.js` - Code demonstrating `cookie-parser`.
- `todo-app.js` - Lab Exercise: To-Do List Manager.

---

## 💻 Source Code

### `cookie-example.js`
```javascript
const express = require('express');
const cookieParser = require('cookie-parser');

const app = express();
app.use(cookieParser());

app.get('/set-cookie', (req, res) => {
    res.cookie('username', 'AnshTyagi', { maxAge: 900000 });
    res.send('Cookie has been set');
});

app.get('/get-cookie', (req, res) => {
    const user = req.cookies['username'];
    res.send(`Cookie Retrieved: ${user}`);
});

app.get('/delete-cookie', (req, res) => {
    res.clearCookie('username');
    res.send('Cookie deleted');
});

app.listen(3000, () => {
    console.log('Server started on http://localhost:3000');
});
```

### `package.json`
```json
{
  "name": "backend25-exp12b",
  "version": "1.0.0",
  "description": "Experiment 12B State Management",
  "main": "session-example.js",
  "scripts": {
    "start": "node session-example.js"
  },
  "dependencies": {
    "cookie-parser": "^1.4.6",
    "express": "^4.18.2",
    "express-session": "^1.17.3"
  }
}
```

### `session-example.js`
```javascript
const express = require('express');
const session = require('express-session');

const app = express();

app.use(session({
    secret: 'mysecretkey',
    resave: false,
    saveUninitialized: true
}));

app.get('/', (req, res) => {
    if (req.session.views) {
        req.session.views++;
        res.send(`Welcome back! You visited ${req.session.views} times.`);
    } else {
        req.session.views = 1;
        res.send('Welcome to the session demo. Refresh to count visits.');
    }
});

app.get('/destroy', (req, res) => {
    req.session.destroy(err => {
        if (err) {
            return res.send('Error destroying session');
        }
        res.send('Session destroyed');
    });
});

app.listen(3000, () => {
    console.log('Server started on http://localhost:3000');
});
```

### `todo-app.js`
```javascript
const express = require('express');
const session = require('express-session');
const cookieParser = require('cookie-parser');

const app = express();

// Middleware
app.use(express.urlencoded({ extended: true }));
app.use(cookieParser());
app.use(session({
    secret: 'todo-secret-key',
    resave: false,
    saveUninitialized: true
}));

// Route: View To-Dos
app.get('/', (req, res) => {
    // Initialize todos array for this session if it doesn't exist
    if (!req.session.todos) {
        req.session.todos = [];
    }

    // Read theme from cookie (default to 'light' if not set)
    const theme = req.cookies['theme'] || 'light';
    const bgColor = theme === 'dark' ? '#333' : '#fff';
    const textColor = theme === 'dark' ? '#fff' : '#000';

    // Generate HTML String
    let html = `
    <html>
    <head>
        <title>Session To-Do List</title>
        <style>
            body { background-color: ${bgColor}; color: ${textColor}; font-family: Arial, sans-serif; padding: 20px; }
            form { margin-bottom: 20px; }
            ul { list-style-type: none; padding: 0; }
            li { padding: 10px 0; border-bottom: 1px solid #ccc; display: flex; justify-content: space-between; max-width: 400px; }
            button { margin-left: 10px; cursor: pointer; }
        </style>
    </head>
    <body>
        <h1>My To-Do List</h1>
        
        <!-- Add To-Do Form -->
        <form action="/add" method="POST">
            <input type="text" name="todoItem" placeholder="New to-do item" required>
            <button type="submit">Add</button>
        </form>

        <!-- List To-Dos -->
        <ul>`;

    req.session.todos.forEach((item, index) => {
        html += `
            <li>
                ${item}
                <form action="/delete/${index}" method="POST" style="display:inline; margin:0;">
                    <button type="submit">Delete</button>
                </form>
            </li>`;
    });

    html += `
        </ul>

        <hr style="margin-top:40px;">
        
        <!-- Theme Toggle Form (Optional Challenge) -->
        <form action="/theme" method="POST">
            <label>Theme Preference:</label>
            <select name="theme">
                <option value="light" ${theme === 'light' ? 'selected' : ''}>Light Mode</option>
                <option value="dark" ${theme === 'dark' ? 'selected' : ''}>Dark Mode</option>
            </select>
            <button type="submit">Save Theme</button>
        </form>

    </body>
    </html>
    `;

    res.send(html);
});

// Route: Add To-Do
app.post('/add', (req, res) => {
    if (!req.session.todos) req.session.todos = [];
    if (req.body.todoItem) {
        req.session.todos.push(req.body.todoItem);
    }
    res.redirect('/');
});

// Route: Delete To-Do
app.post('/delete/:id', (req, res) => {
    if (req.session.todos) {
        const id = parseInt(req.params.id);
        req.session.todos = req.session.todos.filter((item, index) => index !== id);
    }
    res.redirect('/');
});

// Route: Save Theme Cookie
app.post('/theme', (req, res) => {
    const selectedTheme = req.body.theme;
    res.cookie('theme', selectedTheme, { maxAge: 900000 }); // 15 minutes
    res.redirect('/');
});

app.listen(3000, () => {
    console.log('To-Do App Server running on http://localhost:3000');
});
```
