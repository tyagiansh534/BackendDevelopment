# Lab Experiment 05: Programs to Demonstrate JavaScript Array, Object, and Functions

**Course:** Backend Development Laboratory (CSFS3008P)  
**Course Outcome:** CO2 – Create and build web pages and applications.  
**Author:** Ansh Tyagi  
**SAP ID:** 590014867  

---

## 1. Objective
To understand and implement fundamental JavaScript building blocks essential for web application logic and backend services:
1. Initialize, access, mutate, and traverse **Arrays**.
2. Create and manipulate **Objects** (key-value pairs, dynamic properties, dot vs bracket notation).
3. Author modular, reusable **Functions** for business logic.
4. Build a **Problem-Based Learning (PBL)** in-memory Library Management Utility performing CRUD operations on structured collections.

---

## 2. Directory Structure

```
Experiment 05/
├── script.js        # Task 1: Basic arrays, objects, and function declarations
├── script2.js       # Task 2: Advanced string, array, and object manipulation methods
├── library.js       # PBL Activity: In-memory library catalog management utility
├── index.html       # Interactive browser runner & live console dashboard
├── style.css        # Clean UI styling
└── README.md        # Lab documentation
```

---

## 3. How to Run

### Option 1: Via Node.js Terminal
Run the scripts directly using Node.js:
```bash
# Task 1
node script.js

# Task 2
node script2.js

# PBL Library Utility
node library.js
```

### Option 2: Via Web Browser / Live Server
1. Open `index.html` in your browser (or right-click in VS Code and select **Open with Live Server**).
2. Click the interactive buttons to execute tasks and observe outputs in both the styled UI and browser DevTools console (**F12**).
3. Test the interactive Library Manager by adding new books and searching by title.

---

## 💻 Source Code

### `index.html`
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Experiment 05: JavaScript Arrays, Objects & Functions</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <header class="navbar">
        <h1>Experiment 05: JavaScript Arrays, Objects & Functions</h1>
        <p class="subtitle">Author: Ansh Tyagi | SAP ID: 590014867 | Course Outcome: CO2</p>
    </header>

    <main class="container">
        <!-- Section 1: Interactive Console View -->
        <section class="card">
            <h2>Live JavaScript Console Output</h2>
            <p>Click below to execute each script and see real-time output rendered below (and in DevTools console F12).</p>
            <div class="btn-group">
                <button onclick="runTask1()">Run Task 1 (Basics)</button>
                <button onclick="runTask2()">Run Task 2 (Advanced Methods)</button>
                <button onclick="runLibraryPBL()">Run Library PBL Utility</button>
                <button onclick="clearConsole()" class="btn-clear">Clear Output</button>
            </div>
            <pre id="consoleOut" class="console-box">Click a button above to run script...</pre>
        </section>

        <!-- Section 2: Interactive Library Management Demo -->
        <section class="card">
            <h2>Interactive Library Manager (PBL Activity)</h2>
            <div class="lib-form">
                <input type="text" id="bookTitle" placeholder="Book Title (e.g. You Don't Know JS)">
                <input type="text" id="bookAuthor" placeholder="Author (e.g. Kyle Simpson)">
                <button onclick="uiAddBook()">+ Add Book</button>
            </div>

            <div class="lib-search">
                <input type="text" id="searchTitle" placeholder="Search book by title...">
                <button onclick="uiSearchBook()">🔍 Search</button>
                <span id="searchResult" class="search-feedback"></span>
            </div>

            <ul id="bookList" class="book-list"></ul>
        </section>
    </main>

    <!-- Scripts -->
    <script src="script.js"></script>
    <script src="script2.js"></script>
    <script src="library.js"></script>

    <script>
        const out = document.getElementById("consoleOut");

        function logToBox(text) {
            out.textContent += text + "\n";
            out.scrollTop = out.scrollHeight;
        }

        function clearConsole() {
            out.textContent = "";
        }

        function runTask1() {
            clearConsole();
            logToBox("=== Running Task 1: script.js ===");
            logToBox("Array: [" + fruits.join(", ") + "]");
            logToBox("Object: Name=" + student.name + ", Course=" + student.course + ", SAP ID=" + student.sapId);
            logToBox("Function Greet: " + greet(student.name));
        }

        function runTask2() {
            clearConsole();
            logToBox("=== Running Task 2: script2.js ===");
            logToBox("Original String: " + str);
            logToBox("Upper Case: " + str.toUpperCase());
            logToBox("Lower Case: " + str.toLowerCase());
            logToBox("Split: " + JSON.stringify(str.split(" ")));
            logToBox("Array Items: " + JSON.stringify(items));
            logToBox("Object User: " + JSON.stringify(user));
        }

        function runLibraryPBL() {
            clearConsole();
            logToBox("=== Running Library PBL Activity: library.js ===");
            library.forEach((b, i) => {
                logToBox(`${i+1}. "${b.title}" by ${b.author} [${b.available ? 'Available' : 'Issued'}]`);
            });
            logToBox("Total Books in Catalog: " + library.length);
        }

        function renderUIBooks() {
            const list = document.getElementById("bookList");
            list.innerHTML = "";
            library.forEach((b, idx) => {
                const li = document.createElement("li");
                li.innerHTML = `<span><strong>${b.title}</strong> by ${b.author}</span> <span class="badge ${b.available ? 'badge-ok' : ''}">${b.available ? 'Available' : 'Issued'}</span>`;
                list.appendChild(li);
            });
        }

        function uiAddBook() {
            const title = document.getElementById("bookTitle").value;
            const author = document.getElementById("bookAuthor").value;
            if (addBook(title, author)) {
                document.getElementById("bookTitle").value = "";
                document.getElementById("bookAuthor").value = "";
                renderUIBooks();
                runLibraryPBL();
            }
        }

        function uiSearchBook() {
            const title = document.getElementById("searchTitle").value;
            const res = findBook(title);
            const feedback = document.getElementById("searchResult");
            if (res) {
                feedback.className = "search-feedback found";
                feedback.textContent = `Found: "${res.title}" by ${res.author}`;
            } else {
                feedback.className = "search-feedback not-found";
                feedback.textContent = `"${title}" was not found.`;
            }
        }

        document.addEventListener("DOMContentLoaded", () => {
            renderUIBooks();
            runTask1();
        });
    </script>
</body>
</html>
```

### `library.js`
```javascript
// ============================================================================
// Lab Experiment 05 - PBL Activity: Library Management Utility
// Course: Backend Development Laboratory (CSFS3008P)
// Author: Ansh Tyagi | SAP ID: 590014867
// ============================================================================

// 1. Define Library Array
const library = [
    { title: "Clean Code", author: "Robert C. Martin", available: true },
    { title: "Design Patterns", author: "Erich Gamma et al.", available: true }
];

// 2. Add Book Function
function addBook(title, author) {
    if (!title || !author) {
        console.log("Error: Title and Author are required to add a book.");
        return false;
    }
    const newBook = {
        title: title.trim(),
        author: author.trim(),
        available: true,
        addedAt: new Date().toLocaleDateString()
    };
    library.push(newBook);
    console.log(`✓ Added: "${newBook.title}" by ${newBook.author}`);
    return newBook;
}

// 3. Find Book Function (Case-insensitive)
function findBook(title) {
    const query = title.trim().toLowerCase();
    const found = library.find(b => b.title.toLowerCase() === query);
    if (found) {
        console.log(`✓ Found: "${found.title}" by ${found.author} (Status: ${found.available ? 'Available' : 'Borrowed'})`);
        return found;
    } else {
        console.log(`✗ Book with title "${title}" not found in library.`);
        return null;
    }
}

// 4. Display Complete Library
function displayLibrary() {
    console.log("\n--- Current Library Catalog ---");
    library.forEach((book, index) => {
        console.log(`${index + 1}. "${book.title}" by ${book.author} [${book.available ? 'Available' : 'Issued'}]`);
    });
    console.log(`Total Books: ${library.length}\n`);
}

// 5. Test Operations
console.log("=== Testing Library Management Utility ===");
addBook("The Pragmatic Programmer", "David Thomas & Andrew Hunt");
addBook("Refactoring", "Martin Fowler");

displayLibrary();

findBook("Clean Code");
findBook("Introduction to Algorithms");

if (typeof module !== 'undefined') {
    module.exports = { library, addBook, findBook, displayLibrary };
}
```

### `script.js`
```javascript
// ============================================================================
// Lab Experiment 05 - Task 1: Basic JavaScript (Arrays, Objects, Functions)
// Course: Backend Development Laboratory (CSFS3008P)
// Author: Ansh Tyagi | SAP ID: 590014867
// ============================================================================

// 1. Arrays Demonstration
const fruits = ['Apple', 'Banana', 'Mango'];
console.log('--- Array Demonstration ---');
console.log('Fruits array:', fruits);
fruits.push('Orange');
console.log('After push:', fruits);

// 2. Objects Demonstration
const student = {
    name: 'Ansh Tyagi',
    sapId: '590014867',
    age: 21,
    course: 'Backend Development'
};
console.log('\n--- Object Demonstration ---');
console.log('Student object:', student);
console.log('Student Name:', student.name);
console.log('SAP ID:', student.sapId);

// 3. Functions Demonstration
function greet(name) {
    return `Hello, ${name}! Welcome to Backend Development Lab.`;
}

console.log('\n--- Function Demonstration ---');
console.log(greet(student.name));

// Export for module reuse if needed
if (typeof module !== 'undefined') {
    module.exports = { fruits, student, greet };
}
```

### `script2.js`
```javascript
// ============================================================================
// Lab Experiment 05 - Task 2: Advanced JavaScript Methods
// Course: Backend Development Laboratory (CSFS3008P)
// Author: Ansh Tyagi | SAP ID: 590014867
// ============================================================================

// --- String Methods ---
const str = "Backend Development Laboratory";
console.log("--- String Methods ---");
console.log("Original string:", str);
console.log("Upper Case (toUpperCase):", str.toUpperCase());
console.log("Lower Case (toLowerCase):", str.toLowerCase());

// split(): Splits string into array by delimiter
const words = str.split(" ");
console.log("Split by space into array:", words);

// --- Array Methods (Add, Read, Update, Delete) ---
console.log("\n--- Array Methods ---");
let items = ['Node', 'Express'];
console.log("Initial array:", items);

// Add: push() adds element to end of array
items.push('MongoDB');
console.log("After Adding (push):", items);

// Read: Accessing element by index
console.log("First Item (Index 0):", items[0]);
console.log("Second Item (Index 1):", items[1]);

// Update: Modifying an element by index
items[0] = 'Node.js';
console.log("After Updating Index 0:", items);

// Delete/Remove: pop() removes the last element
const removed = items.pop();
console.log(`Removed element (${removed}), Array now:`, items);

// --- Object Methods (Add, Read, Update) ---
console.log("\n--- Object Methods ---");
let user = { name: "Ansh Tyagi", role: "Backend Developer" };
console.log("Initial user object:", user);

// Add: Adding a new key-value pair
user.age = 21;
user.framework = "Express.js";
console.log("After Adding Keys:", user);

// Read: Accessing value using dot notation and bracket notation
console.log("User Name (Dot notation):", user.name);
console.log("Role (Bracket notation):", user["role"]);

// Update: Modifying an existing value
user.role = "Lead Backend Engineer";
console.log("After Updating Role:", user);

if (typeof module !== 'undefined') {
    module.exports = { str, items, user };
}
```

### `style.css`
```css
* { box-sizing: border-box; }
body {
    font-family: 'Segoe UI', system-ui, -apple-system, sans-serif;
    background-color: #f8fafc;
    color: #1e293b;
    margin: 0;
    line-height: 1.5;
}
.navbar {
    background: #ffffff;
    border-bottom: 1px solid #e2e8f0;
    padding: 20px 24px;
    text-align: center;
}
h1 { margin: 0 0 6px 0; color: #0f172a; font-size: 1.6rem; }
.subtitle { margin: 0; color: #64748b; font-size: 0.95rem; }
.container { max-width: 850px; margin: 30px auto; padding: 0 16px; }
.card {
    background: #ffffff;
    border: 1px solid #e2e8f0;
    border-radius: 8px;
    padding: 24px;
    margin-bottom: 24px;
    box-shadow: 0 1px 3px rgba(0,0,0,0.05);
}
h2 { margin-top: 0; color: #2563eb; font-size: 1.25rem; }
.btn-group { display: flex; gap: 8px; flex-wrap: wrap; margin-bottom: 16px; }
button {
    background: #2563eb;
    color: white;
    border: none;
    padding: 8px 16px;
    border-radius: 6px;
    font-size: 13px;
    font-weight: 500;
    cursor: pointer;
    transition: background 0.2s;
}
button:hover { background: #1d4ed8; }
.btn-clear { background: #64748b; }
.btn-clear:hover { background: #475569; }
.console-box {
    background: #0f172a;
    color: #38bdf8;
    padding: 16px;
    border-radius: 6px;
    font-family: 'Courier New', Courier, monospace;
    font-size: 13px;
    white-space: pre-wrap;
    max-height: 250px;
    overflow-y: auto;
}
.lib-form, .lib-search {
    display: flex;
    gap: 10px;
    margin-bottom: 16px;
    flex-wrap: wrap;
}
input[type="text"] {
    flex: 1;
    min-width: 180px;
    padding: 8px 12px;
    border: 1px solid #cbd5e1;
    border-radius: 6px;
    font-size: 13px;
}
.book-list { list-style: none; padding: 0; margin: 0; border-top: 1px solid #e2e8f0; }
.book-list li {
    padding: 10px 0;
    border-bottom: 1px solid #e2e8f0;
    display: flex;
    justify-content: space-between;
    align-items: center;
    font-size: 14px;
}
.badge { font-size: 11px; padding: 2px 8px; border-radius: 12px; background: #e2e8f0; color: #475569; font-weight: 600; }
.badge-ok { background: #dcfce7; color: #166534; }
.search-feedback { font-size: 13px; display: inline-flex; align-items: center; }
.search-feedback.found { color: #16a34a; font-weight: 600; }
.search-feedback.not-found { color: #dc2626; font-weight: 600; }
```
