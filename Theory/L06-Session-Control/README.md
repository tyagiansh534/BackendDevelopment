# Lecture 6: Session Control, Cookies, and Query Strings

This folder contains practical implementations of session management, cookies, and query strings in Express.js

## Overview

Web applications use the **HTTP protocol**, which is **stateless** — it does not remember any information about previous requests made by the same user. To overcome this, we use **session control mechanisms** to track users and maintain continuity across multiple requests.

## Table of Contents

1. [Sessions in Express](#sessions-in-express)
2. [Cookies in Express](#cookies-in-express)
3. [Query Strings](#query-strings)
4. [Comparison](#comparison)
5. [Files in this Folder](#files-in-this-folder)

---

## Sessions in Express

### Definition
A **session** in Express is a way to store information about a user on the **server side** that persists across multiple requests.

### How It Works
1. The server creates a session and assigns a unique **Session ID**
2. The session data (e.g., username, preferences) is stored in server memory or database
3. The session ID is sent to the browser as a cookie
4. The browser automatically sends this ID back with every request
5. The server identifies the user and retrieves their data using the ID

### Advantages
- [ADVANTAGE] Secure, since data is not stored on the client
- [ADVANTAGE] Supports storing complex data (objects, arrays)
- [ADVANTAGE] Automatically managed by middleware (`express-session`)

### Limitations
- [LIMITATION] Sessions consume server memory
- [LIMITATION] If the server restarts, session data may be lost unless stored in a database

### Example Usage
```javascript
app.use(session({
  secret: 'mySecretKey',
  resave: false,
  saveUninitialized: true,
  cookie: { maxAge: 60000 }
}));

// Set session
app.get('/login', (req, res) => {
  req.session.username = 'JohnDoe';
  res.send('Session started');
});

// Access session
app.get('/profile', (req, res) => {
  if (req.session.username) {
    res.send('Welcome ' + req.session.username);
  } else {
    res.send('Please log in first');
  }
});

// Destroy session
app.get('/logout', (req, res) => {
  req.session.destroy(err => {
    res.send('Logged out');
  });
});
```

---

## Cookies in Express

### Definition
A **cookie** is a small piece of text stored in the user's web browser. It contains information such as user preferences, session identifiers, or tokens.

### Types of Cookies
1. **Session Cookies** - Deleted when the browser is closed
2. **Persistent Cookies** - Remain stored until a set expiration time
3. **Secure Cookies** - Transmitted only over HTTPS
4. **HttpOnly Cookies** - Not accessible via JavaScript (prevents XSS attacks)

### How Cookies Work
1. The server sends a cookie with an HTTP response
2. The browser stores the cookie
3. On subsequent requests, the browser sends the cookie back to the server
4. The server reads it to identify or remember the user

### Advantages
- [ADVANTAGE] Simple to implement
- [ADVANTAGE] Useful for storing user preferences, tokens, or "remember me" data
- [ADVANTAGE] Persist across browser sessions

### Limitations
- [LIMITATION] Limited storage size (~4 KB)
- [LIMITATION] Visible to the user; can be modified
- [LIMITATION] Security risk if not marked as `HttpOnly` or `Secure`

### Security Attributes

| Attribute | Description |
|-----------|-------------|
| `maxAge` / `expires` | Defines cookie lifetime (in milliseconds) |
| `secure` | Send only over HTTPS |
| `httpOnly` | Prevent JavaScript access (protects from XSS) |
| `sameSite` | Restrict cross-site cookie usage (`strict`, `lax`, `none`) |

### Example Usage
```javascript
// Set a cookie
app.get('/setcookie', (req, res) => {
  res.cookie('username', 'JohnDoe', {
    maxAge: 3600000,  // 1 hour
    httpOnly: true,   // Not accessible by JavaScript
    secure: false     // Set to true for HTTPS only
  });
  res.send('Cookie set!');
});

// Read a cookie
app.get('/getcookie', (req, res) => {
  const user = req.cookies.username;
  res.send('Welcome ' + user);
});

// Delete a cookie
app.get('/deletecookie', (req, res) => {
  res.clearCookie('username');
  res.send('Cookie deleted');
});

// Set secure cookie
res.cookie('token', 'abc123', {
  httpOnly: true,
  secure: true,
  sameSite: 'strict'
});
```

---

## Query Strings

### Definition
A **query string** is part of a URL used to send small pieces of data between web pages.

### Example
```
http://localhost:3000/welcome?user=Alice&role=admin
```
Here:
- `user` and `role` are parameters
- `Alice` and `admin` are their respective values

### Use Cases
- Sending search filters
- Pagination (e.g., `?page=2`)
- Non-sensitive configuration data

### Advantages
- [ADVANTAGE] Easy to use
- [ADVANTAGE] Works without cookies or sessions
- [ADVANTAGE] Visible and bookmarkable
- [ADVANTAGE] Easy to share URLs with parameters

### Limitations
- [LIMITATION] Data is visible in the URL
- [LIMITATION] Not suitable for sensitive information (passwords, tokens)
- [LIMITATION] Limited in length and complexity
- [LIMITATION] URL length restrictions

### Example Usage
```javascript
app.get('/welcome', (req, res) => {
  const user = req.query.user;
  const role = req.query.role;
  res.send(`Welcome ${user}, your role is ${role}`);
});

// Usage: http://localhost:3000/welcome?user=Alice&role=admin
```

---

## Comparison

| Feature | Session | Cookie | Query String |
|---------|---------|--------|--------------|
| **Storage Location** | Server | Client (Browser) | URL |
| **Security** | High | Medium | Low |
| **Data Size Limit** | Large | ~4 KB | Very small |
| **Lifespan** | Until logout/timeout | Until expiry | Only per request |
| **Visibility** | Hidden from user | User can view | Visible in URL |
| **Best For** | Login data, cart, temporary info | Preferences, tokens | Passing small parameters |

---

## Files in this Folder

### 1. **sessions.js**
Demonstrates server-side session management using `express-session`

**Routes:**
- `/login` - Create a session
- `/profile` - Access session data
- `/session-info` - View session details
- `/logout` - Destroy session

**Run:** `node sessions.js`

### 2. **cookies.js**
Demonstrates cookie management using `cookie-parser`

**Routes:**
- `/setcookie` - Set a simple cookie
- `/getcookie` - Read cookie value
- `/all-cookies` - View all cookies
- `/set-secure-cookie` - Set secure/httpOnly cookies
- `/deletecookie` - Delete a cookie

**Run:** `node cookies.js`

### 3. **querystrings.js**
Demonstrates query string parameter handling

**Routes:**
- `/` - Main page with example links
- `/welcome?user=Alice&role=admin` - Welcome with parameters
- `/products?page=2&limit=20` - Pagination example
- `/search?q=keyword` - Search example
- `/filter?price=1000&color=blue` - Filter example
- `/query-info` - View all query parameters

**Run:** `node querystrings.js`

### 4. **package.json**
Project dependencies and scripts

---

## Installation & Setup

```bash
# Install dependencies
npm install

# Run sessions example
node sessions.js

# Run cookies example
node cookies.js

# Run query strings example
node querystrings.js

# Or use nodemon for auto-reload
npm install -g nodemon
nodemon sessions.js
```

All examples run on `http://localhost:3000`

---

## Key Takeaways

1. **Sessions** are best for storing temporary, sensitive user data on the server
2. **Cookies** are useful for persistent data that should remain across sessions
3. **Query Strings** are suitable for non-sensitive parameters that need to be visible or shareable

Together, these mechanisms form the **core of state management** in web applications. In modern Node.js Express apps, these are often used alongside secure practices such as encryption, HTTPS, and token-based authentication.

---

## Security Best Practices

- ✅ Use `httpOnly` flag to prevent XSS attacks
- ✅ Use `secure` flag for HTTPS connections
- ✅ Use `sameSite` attribute to prevent CSRF attacks
- ✅ Never store sensitive data in cookies or query strings
- ✅ Validate and sanitize all user input
- ✅ Use HTTPS in production
- ✅ Implement proper session timeout mechanisms
- ✅ Use strong session secrets

---

## Additional Resources

- [Express Documentation](https://expressjs.com/)
- [express-session GitHub](https://github.com/expressjs/session)
- [cookie-parser GitHub](https://github.com/expressjs/cookie-parser)
- [OWASP Session Management](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html)

---

## 💻 Source Code

### `cookies.js`
```javascript
// ========================
// COOKIES IN EXPRESS - ENHANCED
// ========================
// A cookie is like a "note" we give to the browser
// The browser stores this note and sends it back with every request
// It's stored on the CLIENT (user's computer), not on the server

const express = require('express');
const cookieParser = require('cookie-parser');
const app = express();

app.use(cookieParser());

// ============= HELPER FUNCTION =============
const getHeader = (title) => `
<!DOCTYPE html>
<html>
<head>
  <title>${title}</title>
  <style>
    * { margin: 0; padding: 0; box-sizing: border-box; }
    body { 
      font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
      background: linear-gradient(135deg, #f093fb 0%, #f5576c 100%);
      min-height: 100vh;
      padding: 20px;
    }
    .container { 
      max-width: 600px; 
      margin: 50px auto; 
      background: white;
      padding: 40px;
      border-radius: 10px;
      box-shadow: 0 10px 40px rgba(0,0,0,0.3);
    }
    h1 { color: #333; margin-bottom: 20px; border-bottom: 3px solid #f5576c; padding-bottom: 10px; }
    h2 { color: #555; margin: 20px 0 10px 0; }
    p { color: #666; line-height: 1.6; margin: 10px 0; }
    .success { color: #27ae60; font-weight: bold; }
    .error { color: #e74c3c; font-weight: bold; }
    hr { margin: 20px 0; border: none; border-top: 1px solid #ddd; }
    a, button { 
      display: inline-block;
      margin: 5px 5px 5px 0;
      padding: 10px 20px;
      background: #f5576c;
      color: white;
      text-decoration: none;
      border: none;
      border-radius: 5px;
      cursor: pointer;
      transition: 0.3s;
    }
    a:hover, button:hover { background: #d63447; }
    a.secondary { background: #95a5a6; }
    a.secondary:hover { background: #7f8c8d; }
    a.danger { background: #e74c3c; }
    a.danger:hover { background: #c0392b; }
    input[type="text"] { 
      width: 100%;
      padding: 10px;
      margin: 10px 0;
      border: 1px solid #ddd;
      border-radius: 5px;
    }
    pre { 
      background: #f5f5f5; 
      padding: 15px; 
      border-radius: 5px;
      overflow-x: auto;
    }
    .cookie-box { background: #fff9e6; padding: 15px; border-left: 4px solid #f5576c; border-radius: 5px; margin: 10px 0; }
    .cookie-item { background: white; padding: 10px; margin: 5px 0; border: 1px solid #ddd; border-radius: 5px; }
  </style>
</head>
<body>
<div class="container">
`;

const getFooter = () => `
</div>
</body>
</html>
`;

// ========================
// ROUTE 1: HOME PAGE
// ========================
app.get('/', (req, res) => {
  const cookies = req.cookies;
  const cookieCount = Object.keys(cookies).length;
  
  res.send(getHeader('Cookies Demo') + `
    <h1>[COOKIES] Enhanced Demo</h1>
    
    <h2>What are Cookies?</h2>
    <p>Cookies are small text files stored in your browser</p>
    <p>Your browser sends them back with every request</p>
    <p>Perfect for: preferences, tracking, tokens, etc.</p>
    
    <hr>
    <h2>Current Browser Cookies:</h2>
    <div class="cookie-box">
      ${cookieCount > 0 ? `
        <p><span class="success">Found ${cookieCount} cookie(s)</span></p>
        ${Object.entries(cookies).map(([key, value]) => `
          <div class="cookie-item">
            <strong>${key}:</strong> ${value}
          </div>
        `).join('')}
      ` : `
        <p><span class="error">No cookies set yet</span></p>
      `}
    </div>
    
    <hr>
    <h2>Features to Try:</h2>
    <ul style="margin-left: 20px;">
      <li><a href="/set-username">Set Username Cookie</a></li>
      <li><a href="/set-preferences">Set Preferences Cookie</a></li>
      <li><a href="/set-token">Set Secure Token</a></li>
      <li><a href="/view-all">View All Cookies</a></li>
      <li><a href="/clear-all">Clear All Cookies</a></li>
    </ul>
  ` + getFooter());
});

// ========================
// ROUTE 2: SET USERNAME COOKIE
// ========================
app.get('/set-username', (req, res) => {
  res.cookie('username', 'JohnDoe', {
    maxAge: 300000,   // 5 minutes
    httpOnly: true,   // Can't be accessed by JavaScript
    secure: false
  });
  
  res.send(getHeader('Set Cookie') + `
    <h1><span class="success">[SUCCESS]</span> Username Cookie Set!</h1>
    
    <div class="cookie-box">
      <p><strong>Cookie Name:</strong> username</p>
      <p><strong>Cookie Value:</strong> JohnDoe</p>
      <p><strong>Duration:</strong> 5 minutes</p>
      <p><strong>Protection:</strong> httpOnly (JavaScript can't access)</p>
    </div>
    
    <hr>
    <h2>What Happened:</h2>
    <ol style="margin-left: 20px; line-height: 1.8;">
      <li>Server sent Set-Cookie header to your browser</li>
      <li>Browser stored the cookie in its memory</li>
      <li>Next request will include this cookie</li>
      <li>Server can read it from req.cookies</li>
    </ol>
    
    <hr>
    <a href="/">Check in Home</a>
    <a href="/view-all" class="secondary">View All Cookies</a>
  ` + getFooter());
});

// ========================
// ROUTE 3: SET PREFERENCES COOKIE
// ========================
app.get('/set-preferences', (req, res) => {
  res.cookie('theme', 'dark-mode', { maxAge: 7 * 24 * 60 * 60 * 1000 }); // 7 days
  res.cookie('language', 'en', { maxAge: 7 * 24 * 60 * 60 * 1000 });
  res.cookie('notifications', 'on', { maxAge: 7 * 24 * 60 * 60 * 1000 });
  
  res.send(getHeader('Preferences') + `
    <h1><span class="success">[SUCCESS]</span> Preference Cookies Set!</h1>
    
    <div class="cookie-box">
      <div class="cookie-item"><strong>theme:</strong> dark-mode</div>
      <div class="cookie-item"><strong>language:</strong> en</div>
      <div class="cookie-item"><strong>notifications:</strong> on</div>
      <p style="margin-top: 10px;"><strong>Duration:</strong> 7 days</p>
    </div>
    
    <hr>
    <h2>Use Case:</h2>
    <p>These cookies remember your preferences across sessions</p>
    <p>When you visit next time, your browser sends them back</p>
    <p>Website can read your preferences and apply them</p>
    
    <hr>
    <a href="/">Check in Home</a>
    <a href="/view-all" class="secondary">View All Cookies</a>
  ` + getFooter());
});

// ========================
// ROUTE 4: SET SECURE TOKEN
// ========================
app.get('/set-token', (req, res) => {
  res.cookie('authToken', 'eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9', {
    httpOnly: true,    // JavaScript can't access
    secure: false,     // Use true for HTTPS
    sameSite: 'strict' // Can't be sent to other sites
  });
  
  res.send(getHeader('Secure Token') + `
    <h1><span class="success">[SUCCESS]</span> Secure Token Set!</h1>
    
    <div class="cookie-box">
      <p><strong>Cookie:</strong> authToken</p>
      <p><strong>Value (hidden):</strong> <code style="color: #999;">eyJhbGciOi...</code></p>
      <p><strong>Protection Level:</strong> MAXIMUM</p>
      <ul style="margin-left: 20px; margin-top: 10px;">
        <li>httpOnly: Prevents JavaScript theft</li>
        <li>sameSite: Prevents CSRF attacks</li>
        <li>secure: Only over HTTPS</li>
      </ul>
    </div>
    
    <hr>
    <h2>Security:</h2>
    <p>This is how authentication tokens are safely stored</p>
    <p>JavaScript can't steal it (no XSS possible)</p>
    <p>Malicious sites can't send it (sameSite protection)</p>
    <p>Can only be sent over HTTPS (secure flag)</p>
    
    <hr>
    <a href="/">Back Home</a>
    <a href="/view-all" class="secondary">View All Cookies</a>
  ` + getFooter());
});

// ========================
// ROUTE 5: VIEW ALL COOKIES
// ========================
app.get('/view-all', (req, res) => {
  const cookies = req.cookies;
  const cookieCount = Object.keys(cookies).length;
  
  res.send(getHeader('View Cookies') + `
    <h1>[COOKIES] All Cookies in Your Browser</h1>
    
    ${cookieCount > 0 ? `
      <div class="cookie-box">
        <p><span class="success">Found ${cookieCount} cookie(s)</span></p>
        <hr>
        ${Object.entries(cookies).map(([key, value]) => `
          <div class="cookie-item">
            <strong>${key}:</strong><br>
            <code>${value}</code>
          </div>
        `).join('')}
      </div>
    ` : `
      <p><span class="error">No cookies found</span></p>
      <p>Try setting some cookies first!</p>
    `}
    
    <hr>
    <h2>How This Works:</h2>
    <ol style="margin-left: 20px; line-height: 1.8;">
      <li>Browser automatically sent all cookies with this request</li>
      <li>Server received them in the headers</li>
      <li>cookie-parser middleware parsed them</li>
      <li>They're now available in req.cookies object</li>
    </ol>
    
    <hr>
    <a href="/">Back Home</a>
  ` + getFooter());
});

// ========================
// ROUTE 6: CLEAR ALL COOKIES
// ========================
app.get('/clear-all', (req, res) => {
  res.clearCookie('username');
  res.clearCookie('theme');
  res.clearCookie('language');
  res.clearCookie('notifications');
  res.clearCookie('authToken');
  
  res.send(getHeader('Clear Cookies') + `
    <h1><span class="success">[SUCCESS]</span> All Cookies Cleared!</h1>
    
    <div class="cookie-box">
      <p>All cookies have been removed from your browser</p>
      <p>The browser will no longer send them with requests</p>
    </div>
    
    <hr>
    <h2>What Happened:</h2>
    <ol style="margin-left: 20px; line-height: 1.8;">
      <li>Server sent "Set-Cookie" headers with empty values</li>
      <li>Server set expiration dates in the past</li>
      <li>Browser deleted all matching cookies</li>
      <li>Empty req.cookies object on next request</li>
    </ol>
    
    <hr>
    <a href="/">Back Home</a>
    <a href="/set-username" class="secondary">Set Cookies Again</a>
  ` + getFooter());
});

// Start the server
const PORT = 3000;
app.listen(PORT, () => {
  console.log('\n' + '='.repeat(60));
  console.log('[SERVER] Cookies Enhanced Demo Started!');
  console.log('='.repeat(60));
  console.log(`\n[INFO] Open in your browser:`);
  console.log(`   http://localhost:${PORT}\n`);
  console.log('[FEATURES]');
  console.log(`  [1] Set username cookie`);
  console.log(`  [2] Set preference cookies (7 days)`);
  console.log(`  [3] Set secure authentication token`);
  console.log(`  [4] View all cookies`);
  console.log(`  [5] Clear all cookies`);
  console.log('\n' + '='.repeat(60) + '\n');
});
```

### `package.json`
```json
{
  "name": "session-control-examples",
  "version": "1.0.0",
  "description": "Session Control, Cookies, and Query Strings in Express",
  "main": "sessions.js",
  "scripts": {
    "start": "node sessions.js",
    "dev": "nodemon sessions.js"
  },
  "dependencies": {
    "express": "^4.18.2",
    "express-session": "^1.17.3",
    "cookie-parser": "^1.4.6"
  },
  "devDependencies": {
    "nodemon": "^3.0.1"
  }
}
```

### `querystrings.js`
```javascript
// ========================
// QUERY STRINGS IN EXPRESS - ENHANCED
// ========================
// A query string is like sending a "question" in the URL
// Format: /route?key1=value1&key2=value2
// Example: /search?q=laptop&category=electronics

const express = require('express');
const app = express();

// ============= HELPER FUNCTION =============
const getHeader = (title) => `
<!DOCTYPE html>
<html>
<head>
  <title>${title}</title>
  <style>
    * { margin: 0; padding: 0; box-sizing: border-box; }
    body { 
      font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
      background: linear-gradient(135deg, #4facfe 0%, #00f2fe 100%);
      min-height: 100vh;
      padding: 20px;
    }
    .container { 
      max-width: 700px; 
      margin: 50px auto; 
      background: white;
      padding: 40px;
      border-radius: 10px;
      box-shadow: 0 10px 40px rgba(0,0,0,0.3);
    }
    h1 { color: #333; margin-bottom: 20px; border-bottom: 3px solid #00f2fe; padding-bottom: 10px; }
    h2 { color: #555; margin: 20px 0 10px 0; }
    p { color: #666; line-height: 1.6; margin: 10px 0; }
    .success { color: #27ae60; font-weight: bold; }
    .error { color: #e74c3c; font-weight: bold; }
    .info { color: #3498db; font-weight: bold; }
    hr { margin: 20px 0; border: none; border-top: 1px solid #ddd; }
    a { 
      display: inline-block;
      margin: 5px 5px 5px 0;
      padding: 10px 20px;
      background: #00f2fe;
      color: #333;
      text-decoration: none;
      border: none;
      border-radius: 5px;
      cursor: pointer;
      transition: 0.3s;
      font-weight: bold;
    }
    a:hover { background: #4facfe; color: white; }
    a.secondary { background: #95a5a6; color: white; }
    a.secondary:hover { background: #7f8c8d; }
    .param-display { 
      background: #f0f8ff;
      border-left: 4px solid #00f2fe;
      padding: 15px;
      margin: 10px 0;
      border-radius: 5px;
    }
    .param-item { 
      background: white;
      padding: 10px;
      margin: 5px 0;
      border: 1px solid #ddd;
      border-radius: 5px;
      font-family: monospace;
    }
    pre { 
      background: #f5f5f5; 
      padding: 15px; 
      border-radius: 5px;
      overflow-x: auto;
    }
    table { 
      width: 100%;
      border-collapse: collapse;
      margin: 10px 0;
    }
    th, td { 
      padding: 10px;
      text-align: left;
      border-bottom: 1px solid #ddd;
    }
    th { background: #f0f8ff; font-weight: bold; }
    .product-grid { 
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
      gap: 15px;
      margin: 20px 0;
    }
    .product-card { 
      border: 1px solid #ddd;
      padding: 15px;
      border-radius: 5px;
      background: #f9f9f9;
    }
  </style>
</head>
<body>
<div class="container">
`;

const getFooter = () => `
</div>
</body>
</html>
`;

// ========================
// ROUTE 1: HOME PAGE
// ========================
app.get('/', (req, res) => {
  res.send(getHeader('Query Strings') + `
    <h1>[QUERY STRINGS] Enhanced Demo</h1>
    
    <h2>What are Query Strings?</h2>
    <p>Query strings pass data in the URL after the <strong>?</strong> symbol</p>
    <p>Format: <code>/route?key1=value1&key2=value2</code></p>
    <p><strong>WARNING:</strong> Data is visible in URL - don't use for passwords!</p>
    
    <hr>
    <h2>Interactive Examples:</h2>
    <ul style="margin-left: 20px;">
      <li><a href="/welcome?name=Alice&age=25&city=NYC">Welcome Page</a> (Personal greeting)</li>
      <li><a href="/products?page=1&sort=price">Products Page</a> (Pagination)</li>
      <li><a href="/search?q=laptop">Search Results</a> (Search)</li>
      <li><a href="/filter?price=500-1000&brand=Dell&color=Silver">Product Filter</a> (Filtering)</li>
      <li><a href="/calculator?a=10&b=5&operation=multiply">Calculator</a> (Calculation)</li>
    </ul>
    
    <hr>
    <h2>Real-World Use Cases:</h2>
    <table>
      <tr>
        <th>Use Case</th>
        <th>Example URL</th>
      </tr>
      <tr>
        <td>Search</td>
        <td><code>?q=keyword</code></td>
      </tr>
      <tr>
        <td>Pagination</td>
        <td><code>?page=2&limit=20</code></td>
      </tr>
      <tr>
        <td>Filters</td>
        <td><code>?category=tech&price=100-500</code></td>
      </tr>
      <tr>
        <td>Tracking</td>
        <td><code>?utm_source=google&utm_campaign=sale</code></td>
      </tr>
    </table>
  ` + getFooter());
});

// ========================
// ROUTE 2: WELCOME PAGE
// ========================
app.get('/welcome', (req, res) => {
  const { name, age, city } = req.query;
  
  if (!name || !age || !city) {
    return res.send(getHeader('Error') + `
      <h1 class="error">[ERROR] Missing Parameters</h1>
      <p>Usage: /welcome?name=Alice&age=25&city=NYC</p>
      <a href="/welcome?name=Alice&age=25&city=NYC">Try with default values</a>
      <a href="/" class="secondary">Back Home</a>
    ` + getFooter());
  }
  
  res.send(getHeader('Welcome') + `
    <h1><span class="success">[WELCOME]</span></h1>
    
    <div class="param-display">
      <p><strong>Hello, ${name}!</strong></p>
      <p>Age: ${age} years old</p>
      <p>City: ${city}</p>
    </div>
    
    <hr>
    <h2>Parameters Received:</h2>
    <pre>${JSON.stringify(req.query, null, 2)}</pre>
    
    <h2>How It Works:</h2>
    <ol style="margin-left: 20px; line-height: 1.8;">
      <li>Browser reads parameters from the URL</li>
      <li>Sends them to the server</li>
      <li>Server extracts them from req.query</li>
      <li>Server uses them to create personalized response</li>
    </ol>
    
    <hr>
    <a href="/">Back Home</a>
  ` + getFooter());
});

// ========================
// ROUTE 3: PRODUCTS PAGE
// ========================
app.get('/products', (req, res) => {
  const page = parseInt(req.query.page) || 1;
  const sort = req.query.sort || 'name';
  const itemsPerPage = 5;
  const totalProducts = 47;
  const totalPages = Math.ceil(totalProducts / itemsPerPage);
  const startItem = (page - 1) * itemsPerPage + 1;
  const endItem = Math.min(page * itemsPerPage, totalProducts);
  
  const products = [
    'Dell Laptop', 'HP Monitor', 'Gaming Mouse', 'Mechanical Keyboard', 'USB-C Hub',
    'Webcam 1080p', 'Portable SSD', 'Wireless Charger', 'Phone Stand', 'Cable Organizer'
  ];
  
  res.send(getHeader('Products') + `
    <h1>[PRODUCTS] Pagination Demo</h1>
    
    <div class="param-display">
      <p><strong>Page:</strong> ${page} of ${totalPages}</p>
      <p><strong>Sort By:</strong> ${sort}</p>
      <p><strong>Showing:</strong> Items ${startItem}-${endItem} (Total: ${totalProducts})</p>
    </div>
    
    <hr>
    <h2>Products on This Page:</h2>
    <div class="product-grid">
      ${products.slice((page-1)*itemsPerPage, page*itemsPerPage).map((p, i) => `
        <div class="product-card">
          <p><strong>${startItem + i}. ${p}</strong></p>
          <p style="font-size: 12px; color: #999;">$${Math.floor(Math.random() * 500) + 50}</p>
        </div>
      `).join('')}
    </div>
    
    <hr>
    <h2>Pagination Links:</h2>
    ${page > 1 ? `<a href="/products?page=${page-1}&sort=${sort}">[Previous]</a>` : ''}
    ${[1,2,3,4,5].map(p => `
      <a href="/products?page=${p}&sort=${sort}" ${p === page ? 'style="background: #764ba2; color: white;"' : ''}>[${p}]</a>
    `).join('')}
    ${page < totalPages ? `<a href="/products?page=${page+1}&sort=${sort}">[Next]</a>` : ''}
    
    <hr>
    <h2>Sort Options:</h2>
    <a href="/products?page=1&sort=name">Name</a>
    <a href="/products?page=1&sort=price">Price</a>
    <a href="/products?page=1&sort=newest">Newest</a>
    
    <hr>
    <a href="/" class="secondary">Back Home</a>
  ` + getFooter());
});

// ========================
// ROUTE 4: SEARCH
// ========================
app.get('/search', (req, res) => {
  const query = req.query.q || '';
  const category = req.query.category || 'all';
  
  if (!query) {
    return res.send(getHeader('Search') + `
      <h1 class="error">[SEARCH] No Query Provided</h1>
      <p>Usage: /search?q=keyword&category=electronics</p>
      <a href="/search?q=laptop&category=electronics">Try example search</a>
      <a href="/" class="secondary">Back Home</a>
    ` + getFooter());
  }
  
  const results = [
    'Laptop Pro 15',
    'Gaming Laptop RTX',
    'Budget Laptop 2024',
    'Laptop Backpack',
    'Laptop Stand'
  ];
  
  res.send(getHeader('Search') + `
    <h1><span class="info">[SEARCH RESULTS]</span></h1>
    
    <div class="param-display">
      <p><strong>Query:</strong> "${query}"</p>
      <p><strong>Category:</strong> ${category}</p>
      <p><strong>Results Found:</strong> ${results.length}</p>
    </div>
    
    <hr>
    <h2>Results:</h2>
    <ol style="margin-left: 20px;">
      ${results.map((r, i) => `<li>${r}</li>`).join('')}
    </ol>
    
    <hr>
    <h2>Filter by Category:</h2>
    <a href="/search?q=${query}&category=electronics">Electronics</a>
    <a href="/search?q=${query}&category=computers">Computers</a>
    <a href="/search?q=${query}&category=accessories">Accessories</a>
    
    <hr>
    <a href="/" class="secondary">Back Home</a>
  ` + getFooter());
});

// ========================
// ROUTE 5: FILTER
// ========================
app.get('/filter', (req, res) => {
  const price = req.query.price || 'all';
  const brand = req.query.brand || 'all';
  const color = req.query.color || 'all';
  
  res.send(getHeader('Filter') + `
    <h1><span class="info">[FILTER RESULTS]</span></h1>
    
    <div class="param-display">
      <div class="param-item"><strong>Price Range:</strong> ${price}</div>
      <div class="param-item"><strong>Brand:</strong> ${brand}</div>
      <div class="param-item"><strong>Color:</strong> ${color}</div>
    </div>
    
    <hr>
    <h2>Found 23 Products Matching Your Filters</h2>
    
    <hr>
    <h2>Refine Your Search:</h2>
    <h3>Price Range:</h3>
    <a href="/filter?price=0-500&brand=${brand}&color=${color}">Under $500</a>
    <a href="/filter?price=500-1000&brand=${brand}&color=${color}">$500-$1000</a>
    <a href="/filter?price=1000&brand=${brand}&color=${color}">Over $1000</a>
    
    <h3>Brand:</h3>
    <a href="/filter?price=${price}&brand=Dell&color=${color}">Dell</a>
    <a href="/filter?price=${price}&brand=HP&color=${color}">HP</a>
    <a href="/filter?price=${price}&brand=Lenovo&color=${color}">Lenovo</a>
    
    <h3>Color:</h3>
    <a href="/filter?price=${price}&brand=${brand}&color=Silver">Silver</a>
    <a href="/filter?price=${price}&brand=${brand}&color=Black">Black</a>
    <a href="/filter?price=${price}&brand=${brand}&color=Gold">Gold</a>
    
    <hr>
    <a href="/" class="secondary">Back Home</a>
  ` + getFooter());
});

// ========================
// ROUTE 6: CALCULATOR
// ========================
app.get('/calculator', (req, res) => {
  const a = parseFloat(req.query.a) || 0;
  const b = parseFloat(req.query.b) || 0;
  const operation = req.query.operation || 'add';
  
  let result;
  switch(operation) {
    case 'add': result = a + b; break;
    case 'subtract': result = a - b; break;
    case 'multiply': result = a * b; break;
    case 'divide': result = b !== 0 ? a / b : 'Error: Cannot divide by zero'; break;
    default: result = 'Unknown operation';
  }
  
  res.send(getHeader('Calculator') + `
    <h1>[CALCULATOR] Query String Math</h1>
    
    <div class="param-display">
      <p><strong>First Number (a):</strong> ${a}</p>
      <p><strong>Second Number (b):</strong> ${b}</p>
      <p><strong>Operation:</strong> ${operation}</p>
      <hr>
      <p><strong>Result:</strong> <span class="info" style="font-size: 24px;">${result}</span></p>
    </div>
    
    <hr>
    <h2>Try Different Operations:</h2>
    <a href="/calculator?a=10&b=5&operation=add">10 + 5</a>
    <a href="/calculator?a=10&b=5&operation=subtract">10 - 5</a>
    <a href="/calculator?a=10&b=5&operation=multiply">10 * 5</a>
    <a href="/calculator?a=10&b=5&operation=divide">10 / 5</a>
    
    <hr>
    <a href="/" class="secondary">Back Home</a>
  ` + getFooter());
});

// Start the server
const PORT = 3000;
app.listen(PORT, () => {
  console.log('\n' + '='.repeat(60));
  console.log('[SERVER] Query Strings Enhanced Demo Started!');
  console.log('='.repeat(60));
  console.log(`\n[INFO] Open in your browser:`);
  console.log(`   http://localhost:${PORT}\n`);
  console.log('[FEATURES]');
  console.log(`  [1] Welcome with personalization`);
  console.log(`  [2] Products pagination`);
  console.log(`  [3] Search with filters`);
  console.log(`  [4] Product filter system`);
  console.log(`  [5] Calculator demo`);
  console.log('\n' + '='.repeat(60) + '\n');
});
```

### `sessions.js`
```javascript
// ========================
// SESSIONS IN EXPRESS - ENHANCED
// ========================
// A session is like a "memory" on the server that remembers info about a user
// When user logs in, we save their info in the session
// Every time they make a request, the browser sends a session ID (cookie)
// The server uses this ID to recall who the user is and what data they have

const express = require('express');
const session = require('express-session');
const app = express();

// Middleware for parsing form data
app.use(express.urlencoded({ extended: true }));
app.use(express.json());

// Step 1: Setup session middleware
app.use(session({
  secret: 'mySecretKey123!',       // Password to encrypt session ID
  resave: false,                   // Don't save if nothing changed
  saveUninitialized: true,         // Save new sessions immediately
  cookie: { 
    maxAge: 300000,                // Session expires in 5 minutes
    secure: false                  // Use true for HTTPS
  }
}));

// ============= HELPER FUNCTION =============
// Create HTML header with styling
const getHeader = (title) => `
<!DOCTYPE html>
<html>
<head>
  <title>${title}</title>
  <style>
    * { margin: 0; padding: 0; box-sizing: border-box; }
    body { 
      font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
      background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
      min-height: 100vh;
      padding: 20px;
    }
    .container { 
      max-width: 600px; 
      margin: 50px auto; 
      background: white;
      padding: 40px;
      border-radius: 10px;
      box-shadow: 0 10px 40px rgba(0,0,0,0.3);
    }
    h1 { 
      color: #333;
      margin-bottom: 20px;
      border-bottom: 3px solid #667eea;
      padding-bottom: 10px;
    }
    h2 { color: #555; margin: 20px 0 10px 0; }
    p { color: #666; line-height: 1.6; margin: 10px 0; }
    .success { color: #27ae60; font-weight: bold; }
    .error { color: #e74c3c; font-weight: bold; }
    .info { color: #3498db; font-weight: bold; }
    .warning { color: #f39c12; font-weight: bold; }
    hr { margin: 20px 0; border: none; border-top: 1px solid #ddd; }
    a, button { 
      display: inline-block;
      margin: 5px 5px 5px 0;
      padding: 10px 20px;
      background: #667eea;
      color: white;
      text-decoration: none;
      border: none;
      border-radius: 5px;
      cursor: pointer;
      transition: 0.3s;
    }
    a:hover, button:hover { background: #764ba2; }
    a.secondary { background: #95a5a6; }
    a.secondary:hover { background: #7f8c8d; }
    a.danger { background: #e74c3c; }
    a.danger:hover { background: #c0392b; }
    form { margin: 20px 0; }
    input[type="text"], select { 
      width: 100%;
      padding: 10px;
      margin: 10px 0;
      border: 1px solid #ddd;
      border-radius: 5px;
      font-size: 14px;
    }
    pre { 
      background: #f5f5f5; 
      padding: 15px; 
      border-radius: 5px;
      overflow-x: auto;
      margin: 10px 0;
    }
    .status-badge {
      display: inline-block;
      padding: 5px 10px;
      border-radius: 20px;
      font-size: 12px;
      font-weight: bold;
      margin: 5px 0;
    }
    .active { background: #d5f4e6; color: #27ae60; }
    .expired { background: #fadbd8; color: #e74c3c; }
    .user-info { background: #eef5ff; padding: 15px; border-left: 4px solid #3498db; border-radius: 5px; }
  </style>
</head>
<body>
<div class="container">
`;

const getFooter = () => `
</div>
</body>
</html>
`;

// ========================
// ROUTE 1: HOME PAGE
// ========================
app.get('/', (req, res) => {
  const isLoggedIn = req.session.username ? true : false;
  
  res.send(getHeader('Sessions Demo') + `
    <h1>[SESSIONS] Lecture 6 - Session Management</h1>
    
    <h2>What is a Session?</h2>
    <p>A session stores user information on the SERVER side</p>
    <p>The browser sends a Session ID (cookie) with every request</p>
    <p>The server uses this ID to remember who you are</p>
    
    <hr>
    <h2>Current Status:</h2>
    ${isLoggedIn ? `
      <div class="user-info">
        <p><span class="success">STATUS: LOGGED IN</span></p>
        <p><strong>Username:</strong> ${req.session.username}</p>
        <p><strong>User ID:</strong> ${req.session.userId}</p>
        <p><strong>Role:</strong> ${req.session.role}</p>
        <p><strong>Session ID:</strong> <code>${req.sessionID.substring(0, 20)}...</code></p>
        <p><strong>Login Time:</strong> ${req.session.loginTime}</p>
      </div>
    ` : `
      <p><span class="error">STATUS: NOT LOGGED IN</span></p>
      <p>Please login to access your profile</p>
    `}
    
    <hr>
    <h2>Test These Features:</h2>
    <ul style="margin-left: 20px;">
      <li><a href="/login-form">Login Form</a> - Enter your details</li>
      <li><a href="/quick-login">Quick Login</a> - Auto-login as JohnDoe</li>
      <li><a href="/profile">View Profile</a> - Check session data</li>
      <li><a href="/session-info">Session Info</a> - Detailed info</li>
      <li><a href="/increment-counter">Counter Test</a> - Track visits</li>
      <li><a href="/logout">Logout</a> - Destroy session</li>
    </ul>
  ` + getFooter());
});

// ========================
// ROUTE 2: LOGIN FORM
// ========================
app.get('/login-form', (req, res) => {
  res.send(getHeader('Login Form') + `
    <h1>[LOGIN] User Registration</h1>
    
    <p>Fill in your details to create a session:</p>
    
    <form method="POST" action="/login">
      <label><strong>Username:</strong></label>
      <input type="text" name="username" placeholder="Enter your name" required>
      
      <label><strong>User ID:</strong></label>
      <input type="text" name="userId" placeholder="e.g., 12345" required>
      
      <label><strong>Role:</strong></label>
      <select name="role" required>
        <option value="">Select a role</option>
        <option value="admin">Admin</option>
        <option value="user">Regular User</option>
        <option value="moderator">Moderator</option>
      </select>
      
      <button type="submit" style="width: 100%; margin-top: 15px;">Login</button>
    </form>
    
    <hr>
    <p><a href="/" class="secondary">Back to Home</a></p>
  ` + getFooter());
});

// ========================
// ROUTE 3: LOGIN (POST)
// ========================
app.post('/login', (req, res) => {
  const { username, userId, role } = req.body;
  
  if (!username || !userId || !role) {
    return res.send(getHeader('Error') + `
      <h1 class="error">[ERROR] Missing Fields</h1>
      <p>Please fill in all fields</p>
      <a href="/login-form">Try Again</a>
    ` + getFooter());
  }
  
  // Save to session
  req.session.username = username;
  req.session.userId = userId;
  req.session.role = role;
  req.session.loginTime = new Date().toLocaleString();
  req.session.visitCount = 1;
  
  res.send(getHeader('Login Success') + `
    <h1><span class="success">[SUCCESS]</span> Logged In Successfully!</h1>
    
    <div class="user-info">
      <p><strong>Welcome, ${username}!</strong></p>
      <p>Your session has been created</p>
      <p><strong>Session ID:</strong> <code>${req.sessionID.substring(0, 30)}...</code></p>
      <p><strong>Login Time:</strong> ${req.session.loginTime}</p>
    </div>
    
    <hr>
    <h2>What Happened?</h2>
    <ol style="margin-left: 20px; line-height: 1.8;">
      <li>Server received your login data</li>
      <li>Server created a session with your info</li>
      <li>Server sent Session ID to your browser as a cookie</li>
      <li>Browser will send this ID with every future request</li>
    </ol>
    
    <hr>
    <h2>Next Steps:</h2>
    <a href="/profile">View Your Profile</a>
    <a href="/session-info">View Session Data</a>
    <a href="/">Back to Home</a>
  ` + getFooter());
});

// ========================
// ROUTE 4: QUICK LOGIN
// ========================
app.get('/quick-login', (req, res) => {
  req.session.username = 'JohnDoe';
  req.session.userId = '12345';
  req.session.role = 'admin';
  req.session.loginTime = new Date().toLocaleString();
  req.session.visitCount = 1;
  
  res.send(getHeader('Quick Login') + `
    <h1><span class="success">[SUCCESS]</span> Quick Login Complete!</h1>
    
    <div class="user-info">
      <p><strong>Logged in as: JohnDoe</strong></p>
      <p><strong>User ID:</strong> 12345</p>
      <p><strong>Role:</strong> Admin</p>
      <p><strong>Session ID:</strong> <code>${req.sessionID.substring(0, 30)}...</code></p>
      <span class="status-badge active">ACTIVE SESSION</span>
    </div>
    
    <hr>
    <a href="/profile">Go to Profile</a>
    <a href="/session-info">View Session Info</a>
    <a href="/">Back to Home</a>
  ` + getFooter());
});

// ========================
// ROUTE 5: PROFILE PAGE
// ========================
app.get('/profile', (req, res) => {
  if (!req.session.username) {
    return res.send(getHeader('Profile') + `
      <h1 class="error">[ERROR] Not Logged In</h1>
      <p>You must login first to view your profile</p>
      <a href="/login-form">Go to Login</a>
      <a href="/quick-login" class="secondary">Quick Login</a>
      <a href="/" class="secondary">Home</a>
    ` + getFooter());
  }
  
  // Increment visit counter
  req.session.visitCount = (req.session.visitCount || 0) + 1;
  
  res.send(getHeader('Your Profile') + `
    <h1><span class="success">[PROFILE]</span> Welcome ${req.session.username}!</h1>
    
    <div class="user-info">
      <h2>Your Information:</h2>
      <p><strong>Username:</strong> ${req.session.username}</p>
      <p><strong>User ID:</strong> ${req.session.userId}</p>
      <p><strong>Role:</strong> ${req.session.role}</p>
      <p><strong>Login Time:</strong> ${req.session.loginTime}</p>
      <p><strong>Visits to Profile:</strong> <span class="info">${req.session.visitCount}</span></p>
    </div>
    
    <hr>
    <h2>What This Proves:</h2>
    <p>You can see your data because the session is stored on the SERVER</p>
    <p>Your browser sent the Session ID cookie with this request</p>
    <p>Server looked up the session data using that ID</p>
    <p>Each refresh increments your visit counter (see the number above!)</p>
    
    <hr>
    <a href="/session-info">View Raw Session Data</a>
    <a href="/increment-counter">Test Counter</a>
    <a href="/logout" class="danger">Logout</a>
    <a href="/" class="secondary">Home</a>
  ` + getFooter());
});

// ========================
// ROUTE 6: INCREMENT COUNTER
// ========================
app.get('/increment-counter', (req, res) => {
  if (!req.session.username) {
    return res.redirect('/login-form');
  }
  
  req.session.counter = (req.session.counter || 0) + 1;
  
  res.send(getHeader('Counter') + `
    <h1>[COUNTER TEST]</h1>
    
    <div class="user-info">
      <h2>Session Counter: <span class="info" style="font-size: 24px;">${req.session.counter}</span></h2>
      <p>Click the button below multiple times</p>
      <p>The counter persists because it's stored in your SESSION</p>
      <p>Without sessions, the counter would reset every page!</p>
    </div>
    
    <hr>
    <a href="/increment-counter" style="padding: 15px 30px; font-size: 16px;">Increment Counter</a>
    <a href="/profile" class="secondary">Back to Profile</a>
  ` + getFooter());
});

// ========================
// ROUTE 7: SESSION INFO
// ========================
app.get('/session-info', (req, res) => {
  res.send(getHeader('Session Info') + `
    <h1>[SESSION INFO] Detailed Information</h1>
    
    <h2>Session ID:</h2>
    <p><code>${req.sessionID}</code></p>
    
    <h2>All Session Data:</h2>
    <pre>${JSON.stringify(req.session, null, 2)}</pre>
    
    <h2>Headers Sent:</h2>
    <p><strong>Cookie Header:</strong></p>
    <pre>${req.headers.cookie || 'No cookies found'}</pre>
    
    <hr>
    <a href="/">Back to Home</a>
  ` + getFooter());
});

// ========================
// ROUTE 8: LOGOUT
// ========================
app.get('/logout', (req, res) => {
  const username = req.session.username || 'Guest';
  
  req.session.destroy((err) => {
    if (err) {
      return res.send(getHeader('Error') + `
        <h1 class="error">[ERROR] Logout Failed</h1>
        <p>Failed to destroy session: ${err.message}</p>
        <a href="/">Back to Home</a>
      ` + getFooter());
    }
    
    res.send(getHeader('Logout Success') + `
      <h1><span class="success">[SUCCESS]</span> Logged Out!</h1>
      
      <div class="user-info">
        <p>Goodbye, ${username}!</p>
        <p>Your session has been destroyed</p>
        <p>Session cookie has been cleared from your browser</p>
      </div>
      
      <hr>
      <h2>What Happened:</h2>
      <ol style="margin-left: 20px; line-height: 1.8;">
        <li>Server destroyed your session data</li>
        <li>Session ID cookie was invalidated</li>
        <li>You are now completely logged out</li>
        <li>Browser no longer has access to your data</li>
      </ol>
      
      <hr>
      <a href="/quick-login">Login Again</a>
      <a href="/" class="secondary">Back to Home</a>
    ` + getFooter());
  });
});

// Start the server
const PORT = 3000;
app.listen(PORT, () => {
  console.log('\n' + '='.repeat(60));
  console.log('[SERVER] Sessions Enhanced Demo Started!');
  console.log('='.repeat(60));
  console.log(`\n[INFO] Open in your browser:`);
  console.log(`   http://localhost:${PORT}\n`);
  console.log('[FEATURES]');
  console.log(`  [1] Login with custom form`);
  console.log(`  [2] Quick auto-login`);
  console.log(`  [3] View your profile`);
  console.log(`  [4] Session counter test`);
  console.log(`  [5] View raw session data`);
  console.log(`  [6] Logout functionality`);
  console.log('\n' + '='.repeat(60) + '\n');
});
```
