# Experiment 12 - A: Express.js MVC Web Application with EJS View Templating

**Course:** Backend Development Laboratory (CSFS3008P)  
**Author:** Ansh Tyagi  
**SAP ID:** 590014867  

---

## 1. Objective
To familiarize with server-side scripting using Node.js, npm, Express.js, nodemon, and EJS dynamic view templating.

## 2. Features
- Multi-route Express application (`/`, `/users`, `/profile`, `/register`, `/results`, `/timetable`).
- Dynamic server-side rendering using Embedded JavaScript (`EJS`) templates.
- Parameter handling and request body parsing.

## 3. How to Run
```bash
npm install
node app.js
```
Open `http://localhost:3000/` in your browser.

---

## 💻 Source Code

### `app.js`
```javascript
const express = require('express');
const app = express();
const PORT = 3000;

app.use(express.json());
app.use(express.urlencoded({ extended: true }));

app.set('view engine', 'ejs');
app.set('views', './views');

app.get('/', (req, res) => {
  res.send('Welcome to Express Server!');
});

app.get('/text', (req, res) => {
  res.send('This is plain text response');
});

app.get('/html', (req, res) => {
  res.send('<h1>HTML Response</h1><p>This is HTML content</p>');
});

app.get('/json', (req, res) => {
  res.json({
    message: 'This is JSON response',
    status: 'success',
    data: { name: 'Student', course: 'Backend Development' }
  });
});

app.get('/user/:id', (req, res) => {
  const userId = req.params.id;
  res.json({ message: 'User details', userId: userId });
});

app.get('/search', (req, res) => {
  const { q, page, limit } = req.query;
  res.json({
    searchQuery: q,
    page: page || 1,
    limit: limit || 10
  });
});

app.get('/calculate', (req, res) => {
  const { num1, num2, operation } = req.query;
  const n1 = parseFloat(num1);
  const n2 = parseFloat(num2);
  
  let result;
  switch(operation) {
    case 'add': result = n1 + n2; break;
    case 'subtract': result = n1 - n2; break;
    case 'multiply': result = n1 * n2; break;
    case 'divide': result = n2 !== 0 ? n1 / n2 : 'Error'; break;
    case 'modulus': result = n1 % n2; break;
    case 'power': result = Math.pow(n1, n2); break;
    default: result = 'Invalid operation';
  }
  
  res.json({ num1: n1, num2: n2, operation, result });
});

app.post('/register', (req, res) => {
  const { username, email, password } = req.body;
  res.json({
    message: 'Registration successful',
    user: { username, email }
  });
});

app.post('/login', (req, res) => {
  const { email, password } = req.body;
  
  if (email === 'test@example.com' && password === 'password123') {
    res.json({
      success: true,
      message: 'Login successful',
      token: 'sample-jwt-token'
    });
  } else {
    res.status(401).json({
      success: false,
      message: 'Invalid credentials'
    });
  }
});

app.get('/home', (req, res) => {
  res.render('home', {
    title: 'Home Page',
    heading: 'Welcome to EJS Templating',
    message: 'EJS makes it easy to generate dynamic HTML'
  });
});

app.get('/users', (req, res) => {
  const users = [
    { id: 1, name: 'John Doe', email: 'john@example.com' },
    { id: 2, name: 'Jane Smith', email: 'jane@example.com' },
    { id: 3, name: 'Bob Johnson', email: 'bob@example.com' }
  ];
  res.render('users', { users });
});

app.get('/profile/:id', (req, res) => {
  const user = {
    id: req.params.id,
    name: 'John Doe',
    email: 'john@example.com',
    age: 25,
    city: 'New York'
  };
  res.render('profile', { user });
});

// --- Lab Task 1: Basic Server ---
app.get('/task1/text', (req, res) => {
  res.send('Name: Student Name, Roll Number: 123456789, Branch: Computer Science');
});

app.get('/task1/html', (req, res) => {
  res.send('<h2>Student Details</h2><p><strong>Name:</strong> Student Name</p><p><strong>Roll Number:</strong> 123456789</p><p><strong>Branch:</strong> Computer Science</p>');
});

app.get('/task1/json', (req, res) => {
  res.json({
    name: 'Student Name',
    rollNumber: '123456789',
    branch: 'Computer Science'
  });
});

// --- Lab Task 3: Student Management ---
const labStudents = [];
let nextStudentId = 1;

app.get('/students', (req, res) => {
  res.json(labStudents);
});

app.get('/students/:id', (req, res) => {
  const student = labStudents.find(s => s.id === parseInt(req.params.id));
  if (student) {
    res.json(student);
  } else {
    res.status(404).json({ message: 'Student not found' });
  }
});

app.post('/students/add', (req, res) => {
  const { name, email, course } = req.body;
  const newStudent = { id: nextStudentId++, name, email, course };
  labStudents.push(newStudent);
  res.status(201).json({ message: 'Student added successfully', student: newStudent });
});

// --- Lab Task 4: EJS Template (Timetable) ---
app.get('/timetable', (req, res) => {
  const schedule = [
    { day: 'Monday', time: '10:00 AM - 12:00 PM', subject: 'Backend Development', faculty: 'Dr. Smith' },
    { day: 'Tuesday', time: '02:00 PM - 04:00 PM', subject: 'Database Systems', faculty: 'Prof. Johnson' },
    { day: 'Wednesday', time: '09:00 AM - 11:00 AM', subject: 'Cloud Computing', faculty: 'Dr. Brown' }
  ];
  res.render('timetable', { schedule });
});

// --- Lab Task 5: Form Handling ---
app.get('/student/register', (req, res) => {
  res.render('register');
});

app.post('/student/register', (req, res) => {
  const { name, email, course, semester } = req.body;
  res.render('result', { student: { name, email, course, semester } });
});

app.listen(PORT, () => {
  console.log(`Server running on http://localhost:${PORT}`);
  console.log('Available endpoints:');
  console.log('  GET  / - Welcome message');
  console.log('  GET  /text - Plain text');
  console.log('  GET  /html - HTML response');
  console.log('  GET  /json - JSON response');
  console.log('  GET  /user/:id - User by ID');
  console.log('  GET  /search?q=term - Search');
  console.log('  GET  /calculate?num1=10&num2=5&operation=add');
  console.log('  POST /register - Register user');
  console.log('  POST /login - Login user');
  console.log('  GET  /home - EJS home page');
  console.log('  GET  /users - Users list');
  console.log('  GET  /profile/:id - User profile');
});
```

### `package.json`
```json
{
  "name": "nodejs-express-lab",
  "version": "1.0.0",
  "description": "Node.js, Express.js, and EJS Lab",
  "main": "app.js",
  "scripts": {
    "start": "node app.js",
    "dev": "nodemon app.js"
  },
  "keywords": ["nodejs", "express", "ejs"],
  "author": "Your Name",
  "license": "ISC",
  "dependencies": {
    "ejs": "^3.1.9",
    "express": "^4.18.2"
  },
  "devDependencies": {
    "nodemon": "^3.0.1"
  }
}
```

### `views/home.ejs`
```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title><%= title %></title>
  <style>
    body {
      font-family: Arial, sans-serif;
      max-width: 800px;
      margin: 50px auto;
      padding: 20px;
      background-color: #f4f4f4;
    }
    .container {
      background: white;
      padding: 30px;
      border-radius: 8px;
      box-shadow: 0 2px 10px rgba(0,0,0,0.1);
    }
    h1 { color: #333; }
    .info { color: #666; }
  </style>
</head>
<body>
  <div class="container">
    <h1><%= heading %></h1>
    <p class="info"><%= message %></p>
    <p>Current Time: <%= new Date().toLocaleString() %></p>
  </div>
</body>
</html>
```

### `views/profile.ejs`
```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>User Profile</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      max-width: 600px;
      margin: 50px auto;
      padding: 20px;
    }
    .profile-card {
      background: white;
      padding: 30px;
      border-radius: 8px;
      box-shadow: 0 2px 10px rgba(0,0,0,0.1);
    }
    .profile-header {
      border-bottom: 2px solid #4CAF50;
      padding-bottom: 10px;
      margin-bottom: 20px;
    }
    .profile-info p {
      margin: 10px 0;
    }
    .label {
      font-weight: bold;
      color: #555;
    }
  </style>
</head>
<body>
  <div class="profile-card">
    <div class="profile-header">
      <h1>User Profile</h1>
    </div>
    <div class="profile-info">
      <p><span class="label">Name:</span> <%= user.name %></p>
      <p><span class="label">Email:</span> <%= user.email %></p>
      <p><span class="label">Age:</span> <%= user.age %></p>
      <p><span class="label">City:</span> <%= user.city %></p>
    </div>
  </div>
</body>
</html>
```

### `views/register.ejs`
```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Student Registration</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      max-width: 500px;
      margin: 50px auto;
      padding: 20px;
      background-color: #f9f9f9;
    }
    .form-container {
      background: white;
      padding: 30px;
      border-radius: 8px;
      box-shadow: 0 4px 15px rgba(0,0,0,0.1);
    }
    h2 {
      text-align: center;
      color: #333;
      margin-bottom: 20px;
    }
    .form-group {
      margin-bottom: 15px;
    }
    label {
      display: block;
      margin-bottom: 5px;
      font-weight: bold;
      color: #555;
    }
    input[type="text"],
    input[type="email"],
    select {
      width: 100%;
      padding: 10px;
      border: 1px solid #ccc;
      border-radius: 4px;
      box-sizing: border-box;
    }
    button {
      width: 100%;
      padding: 12px;
      background-color: #4CAF50;
      color: white;
      border: none;
      border-radius: 4px;
      cursor: pointer;
      font-size: 16px;
      margin-top: 10px;
    }
    button:hover {
      background-color: #45a049;
    }
  </style>
</head>
<body>
  <div class="form-container">
    <h2>Student Registration</h2>
    <form action="/student/register" method="POST">
      <div class="form-group">
        <label for="name">Full Name</label>
        <input type="text" id="name" name="name" required placeholder="Enter your full name">
      </div>
      <div class="form-group">
        <label for="email">Email Address</label>
        <input type="email" id="email" name="email" required placeholder="Enter your email">
      </div>
      <div class="form-group">
        <label for="course">Course</label>
        <select id="course" name="course" required>
          <option value="">Select a Course</option>
          <option value="Computer Science">Computer Science</option>
          <option value="Information Technology">Information Technology</option>
          <option value="Software Engineering">Software Engineering</option>
        </select>
      </div>
      <div class="form-group">
        <label for="semester">Semester</label>
        <select id="semester" name="semester" required>
          <option value="">Select Semester</option>
          <option value="1">Semester 1</option>
          <option value="2">Semester 2</option>
          <option value="3">Semester 3</option>
          <option value="4">Semester 4</option>
        </select>
      </div>
      <button type="submit">Register</button>
    </form>
  </div>
</body>
</html>
```

### `views/result.ejs`
```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Registration Result</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      max-width: 600px;
      margin: 50px auto;
      padding: 20px;
    }
    .result-card {
      background: white;
      padding: 30px;
      border-radius: 8px;
      box-shadow: 0 4px 15px rgba(0,0,0,0.1);
      border-top: 4px solid #4CAF50;
    }
    h2 {
      color: #333;
      margin-top: 0;
    }
    .info-group {
      margin-bottom: 15px;
      padding-bottom: 15px;
      border-bottom: 1px solid #eee;
    }
    .info-group:last-child {
      border-bottom: none;
    }
    .label {
      display: block;
      font-size: 14px;
      color: #888;
      margin-bottom: 5px;
    }
    .value {
      font-size: 18px;
      color: #333;
      font-weight: bold;
    }
    .back-link {
      display: inline-block;
      margin-top: 20px;
      padding: 10px 20px;
      background-color: #f1f1f1;
      color: #333;
      text-decoration: none;
      border-radius: 4px;
    }
    .back-link:hover {
      background-color: #ddd;
    }
  </style>
</head>
<body>
  <div class="result-card">
    <h2>Registration Successful!</h2>
    <p>Thank you for registering. Here are the details you submitted:</p>
    
    <div class="info-group">
      <span class="label">Full Name</span>
      <span class="value"><%= student.name %></span>
    </div>
    
    <div class="info-group">
      <span class="label">Email Address</span>
      <span class="value"><%= student.email %></span>
    </div>
    
    <div class="info-group">
      <span class="label">Course</span>
      <span class="value"><%= student.course %></span>
    </div>
    
    <div class="info-group">
      <span class="label">Semester</span>
      <span class="value"><%= student.semester %></span>
    </div>
    
    <a href="/student/register" class="back-link">&larr; Register Another Student</a>
  </div>
</body>
</html>
```

### `views/timetable.ejs`
```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Course Timetable</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      max-width: 800px;
      margin: 50px auto;
      padding: 20px;
    }
    table {
      width: 100%;
      border-collapse: collapse;
      box-shadow: 0 2px 10px rgba(0,0,0,0.1);
    }
    th, td {
      padding: 15px;
      text-align: left;
      border-bottom: 1px solid #ddd;
    }
    th {
      background-color: #2196F3;
      color: white;
    }
    tr:hover {
      background-color: #f5f5f5;
    }
    h1 {
      color: #333;
      text-align: center;
    }
  </style>
</head>
<body>
  <h1>Course Timetable</h1>
  <table>
    <thead>
      <tr>
        <th>Day</th>
        <th>Time</th>
        <th>Subject</th>
        <th>Faculty</th>
      </tr>
    </thead>
    <tbody>
      <% schedule.forEach(function(session) { %>
        <tr>
          <td><strong><%= session.day %></strong></td>
          <td><%= session.time %></td>
          <td><%= session.subject %></td>
          <td><%= session.faculty %></td>
        </tr>
      <% }); %>
    </tbody>
  </table>
</body>
</html>
```

### `views/users.ejs`
```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Users List</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      max-width: 800px;
      margin: 50px auto;
      padding: 20px;
    }
    table {
      width: 100%;
      border-collapse: collapse;
    }
    th, td {
      padding: 12px;
      text-align: left;
      border-bottom: 1px solid #ddd;
    }
    th {
      background-color: #4CAF50;
      color: white;
    }
  </style>
</head>
<body>
  <h1>Users List</h1>
  <table>
    <thead>
      <tr>
        <th>ID</th>
        <th>Name</th>
        <th>Email</th>
      </tr>
    </thead>
    <tbody>
      <% users.forEach(function(user) { %>
        <tr>
          <td><%= user.id %></td>
          <td><%= user.name %></td>
          <td><%= user.email %></td>
        </tr>
      <% }); %>
    </tbody>
  </table>
  
  <% if (users.length === 0) { %>
    <p>No users found.</p>
  <% } %>
</body>
</html>
```
