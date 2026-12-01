# L01: Node.js Basics

This folder contains the first three Node.js practice tasks.

## Tasks

- `Task-1-Hello-World` - basic Node.js HTTP server
- `Task-2-Multiple-Routes` - server with multiple routes
- `Task-3-JSON-Data` - server returning JSON data

## How to Run

Open any task folder and run:

```bash
node server.js
```

Then visit `http://localhost:3000` in the browser.

---

## 💻 Source Code

### `Task-1-Hello-World/server.js`
```javascript
const http = require('http');

const PORT = 3000;

const server = http.createServer((req, res) => {
  res.writeHead(200, { 'Content-Type': 'text/plain' });
  res.end('Hello World!');
});

server.listen(PORT, () => {
  console.log(`Server running at http://localhost:${PORT}`);
});
```

### `Task-2-Multiple-Routes/server.js`
```javascript
const http = require('http');

const PORT = 3000;

const server = http.createServer((req, res) => {
  res.setHeader('Content-Type', 'text/plain');

  if (req.url === '/' && req.method === 'GET') {
    res.writeHead(200);
    return res.end('Welcome to the home page!');
  }

  if (req.url === '/about' && req.method === 'GET') {
    res.writeHead(200);
    return res.end('This is the about page.');
  }

  if (req.url === '/contact' && req.method === 'GET') {
    res.writeHead(200);
    return res.end('Contact us at contact@example.com.');
  }

  if (req.url === '/services' && req.method === 'GET') {
    res.writeHead(200);
    return res.end('Our services include web development and API development.');
  }

  res.writeHead(404);
  res.end('Page not found.');
});

server.listen(PORT, () => {
  console.log(`Server running at http://localhost:${PORT}`);
});
```

### `Task-3-JSON-Data/server.js`
```javascript
const http = require('http');

const PORT = 3000;

const students = [
  { id: 1, name: 'Ansh Tyagi', sapId: '590014867', course: 'Backend Development' },
  { id: 2, name: 'Jasprit', course: 'Node.js' },
  { id: 3, name: 'Rohit', course: 'Express.js' }
];

const sendJson = (res, statusCode, data) => {
  res.writeHead(statusCode, { 'Content-Type': 'application/json' });
  res.end(JSON.stringify(data));
};

const server = http.createServer((req, res) => {
  const requestUrl = new URL(req.url, `http://${req.headers.host}`);

  if (req.method === 'GET' && requestUrl.pathname === '/') {
    return sendJson(res, 200, {
      message: 'Welcome to the JSON Data API'
    });
  }

  if (req.method === 'GET' && requestUrl.pathname === '/students') {
    return sendJson(res, 200, students);
  }

  const studentMatch = requestUrl.pathname.match(/^\/students\/(\d+)$/);
  if (req.method === 'GET' && studentMatch) {
    const student = students.find((item) => item.id === Number(studentMatch[1]));

    if (!student) {
      return sendJson(res, 404, { error: 'Student not found' });
    }

    return sendJson(res, 200, student);
  }

  sendJson(res, 404, { error: 'Route not found' });
});

server.listen(PORT, () => {
  console.log(`Server running at http://localhost:${PORT}`);
});
```
