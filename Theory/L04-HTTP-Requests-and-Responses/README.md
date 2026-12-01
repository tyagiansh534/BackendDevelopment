# L04: HTTP Requests and Responses

This folder contains tasks 4 through 8 for HTTP responses, templating, Flask routes, and browser developer tools.

## Tasks

- `Task-4-HTML-Responses` - Node.js server returning HTML
- `Task-5-EJS-Templating` - Express app using EJS templates
- `Task-6-Flask-Hello-World` - basic Flask app
- `Task-7-Flask-Routes-JSON-POST` - Flask API with routes, JSON, and POST request handling
- `Task-8-DevTools` - browser DevTools screenshot

## How to Run

For Node.js tasks:

```bash
node server.js
```

For Flask tasks:

```bash
python app.py
```

---

## 💻 Source Code

### `Task-4-HTML-Responses/server.js`
```javascript
const http = require('http');

const PORT = 3000;

const sendHtml = (res, statusCode, html) => {
  res.writeHead(statusCode, { 'Content-Type': 'text/html; charset=utf-8' });
  res.end(html);
};

const server = http.createServer((req, res) => {
  const requestUrl = new URL(req.url, `http://${req.headers.host}`);

  if (req.method === 'GET' && requestUrl.pathname === '/') {
    return sendHtml(res, 200, `
      <!DOCTYPE html>
      <html lang="en">
        <head><title>Home</title></head>
        <body>
          <h1>Welcome to the HTML Responses Server</h1>
          <p>This is the home page.</p>
        </body>
      </html>
    `);
  }

  if (req.method === 'GET' && requestUrl.pathname === '/about') {
    return sendHtml(res, 200, `
      <!DOCTYPE html>
      <html lang="en">
        <head><title>About</title></head>
        <body>
          <h1>About Us</h1>
          <p>We build simple and useful Node.js applications.</p>
        </body>
      </html>
    `);
  }

  if (req.method === 'GET' && requestUrl.pathname === '/contact') {
    return sendHtml(res, 200, `
      <!DOCTYPE html>
      <html lang="en">
        <head><title>Contact</title></head>
        <body>
          <h1>Contact Us</h1>
          <p>Email: contact@example.com</p>
        </body>
      </html>
    `);
  }

  sendHtml(res, 404, `
    <!DOCTYPE html>
    <html lang="en">
      <head><title>404 - Not Found</title></head>
      <body>
        <h1>404 - Page Not Found</h1>
        <p>The requested page does not exist.</p>
      </body>
    </html>
  `);
});

server.listen(PORT, () => {
  console.log(`Server running at http://localhost:${PORT}`);
});
```

### `Task-5-EJS-Templating/server.js`
```javascript
const express = require('express');
const ejs = require('ejs');
const path = require('path');

const app = express();
const PORT = 3000;

app.set('view engine', 'ejs');
app.set('views', path.join(__dirname, 'views'));

app.get('/', (req, res) => {
  res.render('home', {
    title: 'Welcome to EJS Templating',
    message: 'This page is rendered dynamically using EJS.'
  });
});

app.get('/students', (req, res) => {
  const students = [
    { name: 'Ansh Tyagi', sapId: '590014867', course: 'Backend Development' },
    { name: 'Jasprit', course: 'Node.js' },
    { name: 'Rohit', course: 'Express.js' }
  ];

  res.render('students', {
    title: 'Student List',
    students
  });
});

app.listen(PORT, () => {
  console.log(`Server running at http://localhost:${PORT}`);
});
```

### `Task-5-EJS-Templating/views/home.ejs`
```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title><%= title %></title>
  </head>
  <body>
    <h1><%= title %></h1>
    <p><%= message %></p>
  </body>
</html>
```

### `Task-5-EJS-Templating/views/students.ejs`
```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title><%= title %></title>
  </head>
  <body>
    <h1><%= title %></h1>
    <ul>
      <% students.forEach((student) => { %>
        <li>
          <strong><%= student.name %></strong> - <%= student.course %>
        </li>
      <% }); %>
    </ul>
  </body>
</html>
```

### `Task-6-Flask-Hello-World/app.py`
```python
from flask import Flask

app = Flask(__name__)


@app.route('/')
def hello_world():
    return 'Hello World!'


if __name__ == '__main__':
    app.run(debug=True, port=5000)
```

### `Task-7-Flask-Routes-JSON-POST/app.py`
```python
from flask import Flask, jsonify, request

app = Flask(__name__)

students = [
    {'id': 1, 'name': 'Ansh Tyagi', 'sap_id': '590014867', 'course': 'Backend Development'},
    {'id': 2, 'name': 'Jasprit', 'course': 'Node.js'},
    {'id': 3, 'name': 'Rohit', 'course': 'Flask'}
]


@app.route('/')
def home():
    return jsonify({'message': 'Welcome to the Flask API'})


@app.route('/about')
def about():
    return jsonify({
        'application': 'Task 7 Flask Routes, JSON and POST',
        'description': 'A simple Flask API'
    })


@app.route('/students', methods=['GET'])
def get_students():
    return jsonify(students)


@app.route('/students', methods=['POST'])
def add_student():
    student_data = request.get_json(silent=True)

    if not student_data:
        return jsonify({'error': 'Request body must contain JSON data'}), 400

    required_fields = ['name', 'course']
    missing_fields = [field for field in required_fields if not student_data.get(field)]

    if missing_fields:
        return jsonify({
            'error': 'Missing required fields',
            'fields': missing_fields
        }), 400

    new_student = {
        'id': len(students) + 1,
        'name': student_data['name'],
        'course': student_data['course']
    }
    students.append(new_student)

    return jsonify({
        'message': 'Student added successfully',
        'student': new_student
    }), 201


if __name__ == '__main__':
    app.run(debug=True, port=5000)
```
