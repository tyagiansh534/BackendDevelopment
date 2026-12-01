# Experiment 08: Programs to Demonstrate DOM and Event Handling

**Course:** Backend Development  
**Author:** Ansh Tyagi  
**SAP ID:** 590014867  

---

## 1. Objective
To learn and demonstrate **DOM (Document Object Model) manipulation** and **event handling**, and build an interactive practical web application.

---

## 2. Directory Structure

```
Experiment 08/
├── index.html                               # Experiment 08 dashboard
├── README.md                                # Experiment documentation
│
├── Part_B_DOM_Manipulation/                 # DOM Manipulation
│   ├── index.html                           # Interactive DOM playground
│   ├── dom_demo.js                          # Selecting, modifying, creating, and removing nodes
│   └── style.css                            # Styling
│
├── Part_C_Event_Handling/                   # Event Handling
│   ├── index.html                           # Interactive Event demo page
│   ├── events_demo.js                       # Click, keyboard, form events, bubbling & delegation
│   └── style.css                            # Styling
│
└── Part_D_Practical_Exercise_ToDo_App/      # Practical Exercise
    ├── index.html                           # To-Do application UI
    └── app.js                               # State, ES6 class, DOM rendering & event delegation
```

---

## 3. How to Run

### Via Browser / Live Server
1. Open `index.html` in your web browser (or right-click in VS Code and select **Open with Live Server**).
2. Use the navigation links to explore:
   - **DOM Manipulation:** Element selection, style modification, dynamic creation & traversal.
   - **Event Handling:** Event listeners, bubbling, capturing, and delegation.
   - **Interactive To-Do List App:** Complete practical application integrating ES6, DOM, and event handling.

---

## 💻 Source Code

### `index.html`
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Experiment 08: DOM and Event Handling</title>
    <style>
        :root {
            --primary: #2563eb;
            --primary-dark: #1d4ed8;
            --bg: #f8fafc;
            --card-bg: #ffffff;
            --text: #1e293b;
            --text-muted: #64748b;
            --border: #e2e8f0;
        }
        body {
            font-family: 'Segoe UI', system-ui, -apple-system, sans-serif;
            background-color: var(--bg);
            color: var(--text);
            max-width: 960px;
            margin: 0 auto;
            padding: 40px 20px;
            line-height: 1.6;
        }
        header {
            border-bottom: 2px solid var(--border);
            padding-bottom: 24px;
            margin-bottom: 32px;
        }
        h1 { color: #0f172a; margin: 0 0 10px 0; font-size: 2rem; }
        .subtitle { color: var(--text-muted); font-size: 1.1rem; margin: 0; }
        .grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 20px;
            margin-bottom: 36px;
        }
        .card {
            background: var(--card-bg);
            border: 1px solid var(--border);
            border-radius: 8px;
            padding: 24px;
            box-shadow: 0 2px 4px rgba(0,0,0,0.04);
            display: flex;
            flex-direction: column;
            justify-content: space-between;
            transition: transform 0.2s, box-shadow 0.2s;
        }
        .card:hover {
            transform: translateY(-2px);
            box-shadow: 0 6px 12px rgba(0,0,0,0.08);
        }
        .card h2 { margin-top: 0; color: var(--primary); font-size: 1.3rem; }
        .card p { color: var(--text-muted); font-size: 0.95rem; flex-grow: 1; }
        .btn {
            display: inline-block;
            background: var(--primary);
            color: white;
            text-decoration: none;
            padding: 10px 18px;
            border-radius: 6px;
            font-weight: 500;
            text-align: center;
            transition: background 0.2s;
        }
        .btn:hover { background: var(--primary-dark); }
    </style>
</head>
<body>
    <header>
        <h1>Experiment 08: DOM and Event Handling</h1>
        <p class="subtitle">Demonstrating DOM element selection, mutation, styles, traversal, event handling, and practical interactive To-Do App.</p>
    </header>

    <main class="grid">
        <div class="card">
            <h2>Part B: DOM Manipulation</h2>
            <p>Element selection, content mutation (innerHTML vs textContent), attributes, classes, inline styles, and dynamic node creation.</p>
            <a href="Part_B_DOM_Manipulation/index.html" class="btn">Launch DOM Playground &rarr;</a>
        </div>

        <div class="card">
            <h2>Part C: Event Handling</h2>
            <p>Event listeners, click/keyboard/form events, event bubbling & capturing, preventDefault, stopPropagation, and event delegation.</p>
            <a href="Part_C_Event_Handling/index.html" class="btn">Launch Event Demo &rarr;</a>
        </div>

        <div class="card">
            <h2>Part D: Practical Exercise</h2>
            <p>Interactive To-Do List combining ES6 Classes, DOM rendering, dataset keys, and event delegation into a full web application.</p>
            <a href="Part_D_Practical_Exercise_ToDo_App/index.html" class="btn">Launch To-Do App &rarr;</a>
        </div>
    </main>
</body>
</html>
```

### `Part_B_DOM_Manipulation/dom_demo.js`
```javascript
// Experiment 07 & 08: Part B - DOM Manipulation Demo Scripts

// Helper to log both to console and on-screen log element
function log(msg, targetId = 'console-output') {
    console.log(msg);
    const box = document.getElementById(targetId);
    if (box) {
        box.textContent += (box.textContent ? "\n" : "") + msg;
    }
}

function clearLog(targetId = 'console-output') {
    const box = document.getElementById(targetId);
    if (box) box.textContent = "";
}

// 4.2 Selecting Elements
function demoSelectingElements() {
    clearLog('log-4-2');
    
    // getElementById
    const container = document.getElementById("container");
    log(`getElementById("container"): found element with id='${container.id}'`, 'log-4-2');

    // getElementsByClassName
    const paragraphs = document.getElementsByClassName("text");
    log(`getElementsByClassName("text").length: ${paragraphs.length}`, 'log-4-2');

    // querySelector — returns first match
    const firstPara = document.querySelector(".text");
    log(`querySelector(".text"): "${firstPara.textContent}"`, 'log-4-2');

    // querySelectorAll — returns all matches
    const allParas = document.querySelectorAll(".text");
    allParas.forEach((p, idx) => log(`querySelectorAll[${idx}]: "${p.textContent}"`, 'log-4-2'));
}

// 4.3 Modifying Content
function demoModifyingContent(mode) {
    const heading = document.querySelector("#demoHeading");
    
    if (mode === 'textContent') {
        // textContent — plain text only
        heading.textContent = "New Heading (textContent)";
    } else if (mode === 'innerHTML') {
        // innerHTML — parses HTML tags
        heading.innerHTML = "<em>Italic Heading (innerHTML)</em>";
    } else if (mode === 'innerText') {
        // innerText — respects CSS styling (visible text)
        heading.innerText = "Visible Text (innerText)";
    }
}

// 4.4 Modifying Attributes
function demoModifyingAttributes() {
    clearLog('log-4-4');
    const link = document.querySelector("#demoLink");

    // Get attribute
    log(`Initial getAttribute("href"): ${link.getAttribute("href")}`, 'log-4-4');

    // Set attribute
    link.setAttribute("href", "https://example.com");
    link.setAttribute("target", "_blank");
    log(`After setAttribute: href="${link.getAttribute("href")}", target="${link.getAttribute("target")}"`, 'log-4-4');

    // Direct property access
    link.href = "https://example.com";
    log(`Direct property access link.href: ${link.href}`, 'log-4-4');
}

function demoRemoveAttribute() {
    clearLog('log-4-4');
    const link = document.querySelector("#demoLink");
    
    // Remove attribute
    link.removeAttribute("target");
    log(`Removed target attribute. Current target: ${link.getAttribute("target")}`, 'log-4-4');
}

// 4.5 Modifying Styles
function demoInlineStyles() {
    const box = document.querySelector(".box");

    // Inline styles (camelCase for CSS properties)
    box.style.backgroundColor = "blue";
    box.style.fontSize = "20px";
    box.style.marginTop = "10px";
    box.style.color = "white";
}

function demoClassList(action) {
    clearLog('log-4-5');
    const box = document.querySelector(".box");

    if (action === 'add') {
        // Adding CSS classes
        box.classList.add("highlight");
        log(`classList.add("highlight") executed.`, 'log-4-5');
    } else if (action === 'remove') {
        // Removing CSS classes
        box.classList.remove("highlight");
        log(`classList.remove("highlight") executed.`, 'log-4-5');
    } else if (action === 'toggle') {
        // Toggle CSS class
        box.classList.toggle("active");
        log(`classList.toggle("active"). Has active? ${box.classList.contains("active")}`, 'log-4-5');
    }
    
    // Check contains
    log(`box.classList.contains("active"): ${box.classList.contains("active")}`, 'log-4-5');
}

// 4.6 Creating and Adding Elements
let elementCounter = 1;

function demoCreateAndAppend() {
    // Create element
    const newDiv = document.createElement("div");
    newDiv.textContent = `I am new! (#${elementCounter++})`;
    newDiv.classList.add("card");

    // Append to parent
    const container = document.getElementById("cardContainer");
    container.appendChild(newDiv);
}

function demoInsertBefore() {
    const newDiv = document.createElement("div");
    newDiv.textContent = `Inserted Before First Child (#${elementCounter++})`;
    newDiv.classList.add("card");

    const container = document.getElementById("cardContainer");
    const firstChild = container.firstElementChild;
    if (firstChild) {
        container.insertBefore(newDiv, firstChild);
    } else {
        container.appendChild(newDiv);
    }
}

function demoModernInsertion(method) {
    const newDiv = document.createElement("div");
    newDiv.textContent = `Inserted with .${method}() (#${elementCounter++})`;
    newDiv.classList.add("card");

    const container = document.getElementById("cardContainer");
    const firstChild = container.firstElementChild;

    if (method === 'append') {
        container.append(newDiv);
    } else if (method === 'prepend') {
        container.prepend(newDiv);
    } else if (method === 'before' && firstChild) {
        firstChild.before(newDiv);
    } else if (method === 'after' && firstChild) {
        firstChild.after(newDiv);
    } else {
        container.append(newDiv);
    }
}

// 4.7 Removing Elements
function demoRemoveChild() {
    const container = document.getElementById("cardContainer");
    const last = container.lastElementChild;
    if (last) {
        // Old way: parentNode.removeChild
        last.parentNode.removeChild(last);
    }
}

function demoElementRemove() {
    const element = document.querySelector(".remove-me");
    if (element) {
        // Modern way: element.remove()
        element.remove();
    } else {
        const anyCard = document.querySelector("#cardContainer .card");
        if (anyCard) anyCard.remove();
    }
}

// 4.8 Traversing the DOM
function demoTraverse() {
    clearLog('log-4-8');
    const item = document.querySelector("#middleItem");

    // Parent
    log(`Parent Element: <${item.parentElement.tagName.toLowerCase()} id="${item.parentElement.id}">`, 'log-4-8');

    // Children of parent list
    const parentList = item.parentElement;
    log(`Parent's children count: ${parentList.children.length}`, 'log-4-8');
    log(`Parent's firstElementChild: "${parentList.firstElementChild.textContent.trim()}"`, 'log-4-8');
    log(`Parent's lastElementChild: "${parentList.lastElementChild.textContent.trim()}"`, 'log-4-8');

    // Siblings
    log(`Previous Element Sibling: "${item.previousElementSibling ? item.previousElementSibling.textContent.trim() : 'none'}"`, 'log-4-8');
    log(`Next Element Sibling: "${item.nextElementSibling ? item.nextElementSibling.textContent.trim() : 'none'}"`, 'log-4-8');
}
```

### `Part_B_DOM_Manipulation/index.html`
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Part B: DOM Manipulation</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <a href="../index.html" class="back-link">&larr; Back to Main Index</a>
    <h1>Experiment 07 & 08: Part B - DOM Manipulation</h1>
    <p>Explore all the DOM manipulation methods directly based on the experiment document.</p>

    <!-- 4.2 Selecting Elements -->
    <div class="demo-card">
        <h2>4.2 Selecting Elements</h2>
        <div id="container" style="border: 1px solid #cbd5e1; padding: 10px; margin: 10px 0; border-radius: 4px;">
            <p class="text">First paragraph</p>
            <p class="text">Second paragraph</p>
        </div>
        <button onclick="demoSelectingElements()">Run Element Selection</button>
        <div id="log-4-2" class="console-box">Click button to run selection code...</div>
    </div>

    <!-- 4.3 Modifying Content -->
    <div class="demo-card">
        <h2>4.3 Modifying Content</h2>
        <h3 id="demoHeading">Original Heading</h3>
        <button onclick="demoModifyingContent('textContent')">heading.textContent</button>
        <button onclick="demoModifyingContent('innerHTML')">heading.innerHTML</button>
        <button onclick="demoModifyingContent('innerText')">heading.innerText</button>
    </div>

    <!-- 4.4 Modifying Attributes -->
    <div class="demo-card">
        <h2>4.4 Modifying Attributes</h2>
        <p>Current Link: <a id="demoLink" href="#">Sample Link</a></p>
        <button onclick="demoModifyingAttributes()">setAttribute('href', ...)</button>
        <button onclick="demoRemoveAttribute()">removeAttribute('target')</button>
        <div id="log-4-4" class="console-box">Click button to inspect attribute operations...</div>
    </div>

    <!-- 4.5 Modifying Styles -->
    <div class="demo-card">
        <h2>4.5 Modifying Styles</h2>
        <div class="box">Styled Box</div>
        <button onclick="demoInlineStyles()">Apply Inline Styles</button>
        <button onclick="demoClassList('add')">classList.add('highlight')</button>
        <button onclick="demoClassList('remove')">classList.remove('highlight')</button>
        <button onclick="demoClassList('toggle')">classList.toggle('active')</button>
        <div id="log-4-5" class="console-box">Click class buttons to check class state...</div>
    </div>

    <!-- 4.6 & 4.7 Creating, Adding, and Removing Elements -->
    <div class="demo-card">
        <h2>4.6 Creating & Adding Elements &amp; 4.7 Removing Elements</h2>
        <div id="cardContainer" style="border: 1px dashed #cbd5e1; padding: 10px; min-height: 60px; border-radius: 4px;">
            <div class="card remove-me">Initial Card (has class 'remove-me')</div>
        </div>
        <div style="margin-top: 10px;">
            <button onclick="demoCreateAndAppend()">appendChild()</button>
            <button onclick="demoInsertBefore()">insertBefore()</button>
            <button onclick="demoModernInsertion('append')">append()</button>
            <button onclick="demoModernInsertion('prepend')">prepend()</button>
            <button onclick="demoElementRemove()">Modern: element.remove()</button>
            <button onclick="demoRemoveChild()">Old: parentNode.removeChild()</button>
        </div>
    </div>

    <!-- 4.8 Traversing the DOM -->
    <div class="demo-card">
        <h2>4.8 Traversing the DOM</h2>
        <ul id="traverseList" style="background: #f8fafc; padding: 15px 30px; border: 1px solid #e2e8f0; border-radius: 4px;">
            <li>First Child Item</li>
            <li id="middleItem" style="font-weight: bold; color: #2563eb;">Middle Item (Selected: #middleItem)</li>
            <li>Last Child Item</li>
        </ul>
        <button onclick="demoTraverse()">Traverse from #middleItem</button>
        <div id="log-4-8" class="console-box">Click button to traverse DOM relations...</div>
    </div>

    <script src="dom_demo.js"></script>
</body>
</html>
```

### `Part_B_DOM_Manipulation/style.css`
```css
body {
    font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
    max-width: 900px;
    margin: 30px auto;
    padding: 0 20px;
    line-height: 1.6;
    background-color: #f8fafc;
    color: #1e293b;
}

h1, h2, h3 {
    color: #0f172a;
}

.demo-card {
    background: #ffffff;
    border: 1px solid #e2e8f0;
    border-radius: 8px;
    padding: 20px;
    margin-bottom: 24px;
    box-shadow: 0 1px 3px rgba(0,0,0,0.1);
}

button {
    background: #3b82f6;
    color: white;
    border: none;
    padding: 8px 16px;
    border-radius: 4px;
    cursor: pointer;
    font-size: 14px;
    margin-right: 8px;
    margin-top: 8px;
    transition: background 0.2s;
}

button:hover {
    background: #2563eb;
}

.box {
    width: 200px;
    padding: 15px;
    background-color: #e2e8f0;
    border: 2px dashed #94a3b8;
    margin: 10px 0;
    text-align: center;
    border-radius: 4px;
    transition: all 0.3s ease;
}

.card {
    background: #f0fdf4;
    border: 1px solid #86efac;
    color: #166534;
    padding: 10px;
    margin: 6px 0;
    border-radius: 4px;
}

.highlight {
    outline: 3px solid #f59e0b;
    background-color: #fef3c7 !important;
}

.active {
    box-shadow: 0 0 10px #22c55e;
    color: #15803d;
    font-weight: bold;
}

.hidden {
    display: none;
}

.console-box {
    background: #1e293b;
    color: #f8fafc;
    padding: 12px;
    border-radius: 6px;
    font-family: Consolas, monospace;
    font-size: 13px;
    margin-top: 10px;
    min-height: 30px;
    white-space: pre-wrap;
}

.back-link {
    display: inline-block;
    margin-bottom: 20px;
    color: #2563eb;
    text-decoration: none;
    font-weight: bold;
}

.back-link:hover {
    text-decoration: underline;
}
```

### `Part_C_Event_Handling/events_demo.js`
```javascript
// Experiment 07 & 08: Part C - Event Handling Demo Scripts

function logTo(boxId, msg) {
    console.log(msg);
    const box = document.getElementById(boxId);
    if (box) {
        box.textContent += (box.textContent ? "\n" : "") + msg;
    }
}

function clearBox(boxId) {
    const box = document.getElementById(boxId);
    if (box) box.textContent = "";
}

// 5.2 Method 2: DOM Property
const domPropBtn = document.getElementById("domPropBtn");
if (domPropBtn) {
    domPropBtn.onclick = function() {
        alert("Clicked! (Attached via DOM Property: btn.onclick)");
        logTo('log-5-2', "Clicked via DOM Property (btn.onclick)");
    };
}

// 5.2 Method 3: addEventListener()
const addEventBtn = document.getElementById("addEventBtn");
if (addEventBtn) {
    // First listener
    addEventBtn.addEventListener("click", function() {
        alert("Clicked! (Handler 1 via addEventListener)");
        logTo('log-5-2', "Handler 1 executed (addEventListener)");
    });

    // Second listener (Multiple listeners supported!)
    addEventBtn.addEventListener("click", () => {
        logTo('log-5-2', "Handler 2 executed: 'Second handler' logged to console");
    });
}

// 5.4 The Event Object
const eventObjBtn = document.getElementById("eventObjBtn");
if (eventObjBtn) {
    eventObjBtn.addEventListener("click", function(event) {
        clearBox('log-5-4');
        logTo('log-5-4', `event.type: ${event.type}`);
        logTo('log-5-4', `event.target: <${event.target.tagName.toLowerCase()} id="${event.target.id}">`);
        logTo('log-5-4', `event.clientX: ${event.clientX}`);
        logTo('log-5-4', `event.clientY: ${event.clientY}`);
        logTo('log-5-4', `event.timeStamp: ${event.timeStamp.toFixed(2)} ms`);
    });
}

// 5.5 Keyboard Events
const keyInput = document.getElementById("keyInput");
if (keyInput) {
    keyInput.addEventListener("keydown", (event) => {
        clearBox('log-5-5');
        logTo('log-5-5', `Key pressed: ${event.key}`);
        logTo('log-5-5', `Code: ${event.code}`);
        logTo('log-5-5', `Ctrl pressed: ${event.ctrlKey}`);
        logTo('log-5-5', `Shift pressed: ${event.shiftKey}`);
    });
}

// 5.6 Form Events
const form = document.getElementById("myForm");
const usernameInput = document.getElementById("username");

if (form && usernameInput) {
    form.addEventListener("submit", (event) => {
        event.preventDefault(); // Prevents page reload
        const username = usernameInput.value;
        logTo('log-5-6', `Form submitted! Prevented reload. Value: "${username}"`);
    });

    // Input event — fires on every keystroke
    usernameInput.addEventListener("input", (e) => {
        const liveVal = e.target.value;
        const liveBox = document.getElementById('liveInputPreview');
        if (liveBox) liveBox.textContent = `Current value: "${liveVal}"`;
        console.log(`Current value: ${liveVal}`);
    });
}

// 5.7 Event Bubbling Demonstration
const outer = document.getElementById("outer");
const inner = document.getElementById("inner");

if (outer && inner) {
    outer.addEventListener("click", () => {
        logTo('log-5-7', "Outer clicked (Bubbled up to outer)");
    });

    inner.addEventListener("click", () => {
        logTo('log-5-7', "Inner clicked");
    });
}

// 5.8 stopPropagation() and preventDefault()
const outerStop = document.getElementById("outerStop");
const innerStop = document.getElementById("innerStop");

if (outerStop && innerStop) {
    outerStop.addEventListener("click", () => {
        logTo('log-5-8', "Outer clicked");
    });

    innerStop.addEventListener("click", (event) => {
        event.stopPropagation(); // Stops bubbling to outer
        logTo('log-5-8', "Inner clicked (event.stopPropagation() prevented outer handler)");
    });
}

const preventLink = document.getElementById("preventLink");
if (preventLink) {
    preventLink.addEventListener("click", (event) => {
        event.preventDefault(); // Prevents navigation
        logTo('log-5-8', "Link clicked but not followed (event.preventDefault())");
    });
}

// 5.9 Event Delegation
const taskList = document.getElementById("taskList");
if (taskList) {
    taskList.addEventListener("click", (event) => {
        if (event.target.tagName === "LI") {
            event.target.classList.toggle("done");
            logTo('log-5-9', `Clicked item via Delegation: "${event.target.textContent}" (toggled .done)`);
        }
    });
}

function addDelegatedTask() {
    const list = document.getElementById("taskList");
    const count = list.children.length + 1;
    const li = document.createElement("li");
    li.textContent = `Dynamically Added Task ${count}`;
    list.appendChild(li);
    logTo('log-5-9', `Added "Task ${count}". Note: it automatically inherits click handling via delegation!`);
}
```

### `Part_C_Event_Handling/index.html`
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Part C: Event Handling</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <a href="../index.html" class="back-link">&larr; Back to Main Index</a>
    <h1>Experiment 07 & 08: Part C - Event Handling</h1>
    <p>Explore events, bubbling, propagation, delegation, and form handling directly based on the experiment document.</p>

    <!-- 5.2 Three Ways to Attach Event Handlers -->
    <div class="demo-card">
        <h2>5.2 Three Ways to Attach Event Handlers</h2>
        <!-- Method 1: HTML attribute -->
        <button onclick="alert('Clicked! (Method 1: HTML attribute onclick)')">Method 1: HTML attribute</button>
        <!-- Method 2: DOM property -->
        <button id="domPropBtn">Method 2: DOM property (btn.onclick)</button>
        <!-- Method 3: addEventListener -->
        <button id="addEventBtn">Method 3: addEventListener()</button>
        <div id="log-5-2" class="console-box">Click any button above to see behavior...</div>
    </div>

    <!-- 5.4 The Event Object -->
    <div class="demo-card">
        <h2>5.4 The Event Object</h2>
        <button id="eventObjBtn">Click Me to Inspect Event Object</button>
        <div id="log-5-4" class="console-box">Click the button to inspect type, target, coordinates, and timestamp...</div>
    </div>

    <!-- 5.5 Keyboard Events -->
    <div class="demo-card">
        <h2>5.5 Keyboard Events</h2>
        <input type="text" id="keyInput" placeholder="Click here and press any key...">
        <div id="log-5-5" class="console-box">Press keys in the input field above to see key, code, ctrlKey, shiftKey...</div>
    </div>

    <!-- 5.6 Form Events -->
    <div class="demo-card">
        <h2>5.6 Form Events</h2>
        <form id="myForm">
            <input type="text" id="username" placeholder="Enter username..." required>
            <button type="submit">Submit</button>
        </form>
        <div id="liveInputPreview" style="margin-top: 8px; font-weight: bold; color: #2563eb;">Current value: ""</div>
        <div id="log-5-6" class="console-box">Form submission logs (preventDefault prevents page reload)...</div>
    </div>

    <!-- 5.7 Event Bubbling -->
    <div class="demo-card">
        <h2>5.7 Event Bubbling</h2>
        <p>Click the inner button and notice both inner and outer listeners fire (event bubbles up):</p>
        <div id="outer" class="outer-box">
            <strong>#outer container (Orange)</strong><br><br>
            <button id="inner">#inner button (Click Me)</button>
        </div>
        <div id="log-5-7" class="console-box">Click inner button to see bubbling sequence...</div>
    </div>

    <!-- 5.8 stopPropagation() and preventDefault() -->
    <div class="demo-card">
        <h2>5.8 stopPropagation() &amp; preventDefault()</h2>
        <div id="outerStop" class="outer-box">
            <strong>#outerStop container</strong><br><br>
            <button id="innerStop">#innerStop (calls event.stopPropagation())</button>
        </div>
        <br>
        <a id="preventLink" href="https://example.com" style="color: #2563eb; font-weight: bold;">Link with event.preventDefault() (does not navigate)</a>
        <div id="log-5-8" class="console-box">Click button or link to see behavior...</div>
    </div>

    <!-- 5.9 Event Delegation -->
    <div class="demo-card">
        <h2>5.9 Event Delegation</h2>
        <p>A single click listener on <code>#taskList</code> listens for clicks on any <code>&lt;li&gt;</code>:</p>
        <button onclick="addDelegatedTask()">+ Add New Task to List</button>
        <ul id="taskList" class="interactive-list" style="margin-top: 15px;">
            <li>Task 1 (Click to strike-through)</li>
            <li>Task 2 (Click to strike-through)</li>
            <li>Task 3 (Click to strike-through)</li>
        </ul>
        <div id="log-5-9" class="console-box">Click any task to toggle .done class via delegation...</div>
    </div>

    <script src="events_demo.js"></script>
</body>
</html>
```

### `Part_C_Event_Handling/style.css`
```css
body {
    font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
    max-width: 900px;
    margin: 30px auto;
    padding: 0 20px;
    line-height: 1.6;
    background-color: #f8fafc;
    color: #1e293b;
}

h1, h2, h3 {
    color: #0f172a;
}

.demo-card {
    background: #ffffff;
    border: 1px solid #e2e8f0;
    border-radius: 8px;
    padding: 20px;
    margin-bottom: 24px;
    box-shadow: 0 1px 3px rgba(0,0,0,0.1);
}

button {
    background: #3b82f6;
    color: white;
    border: none;
    padding: 8px 16px;
    border-radius: 4px;
    cursor: pointer;
    font-size: 14px;
    margin-right: 8px;
    margin-top: 8px;
    transition: background 0.2s;
}

button:hover {
    background: #2563eb;
}

input[type="text"] {
    padding: 8px 12px;
    border: 1px solid #cbd5e1;
    border-radius: 4px;
    width: 60%;
    margin-right: 8px;
}

.outer-box {
    background-color: #fef3c7;
    border: 2px solid #f59e0b;
    padding: 25px;
    border-radius: 6px;
    margin-top: 10px;
}

.inner-box {
    background-color: #dbeafe;
    border: 2px solid #3b82f6;
    padding: 15px;
    border-radius: 4px;
    display: inline-block;
}

.console-box {
    background: #1e293b;
    color: #f8fafc;
    padding: 12px;
    border-radius: 6px;
    font-family: Consolas, monospace;
    font-size: 13px;
    margin-top: 10px;
    min-height: 35px;
    white-space: pre-wrap;
}

ul.interactive-list {
    list-style: none;
    padding: 0;
}

ul.interactive-list li {
    padding: 10px 14px;
    border-bottom: 1px solid #e2e8f0;
    cursor: pointer;
    transition: background 0.2s;
}

ul.interactive-list li:hover {
    background: #f1f5f9;
}

.done {
    text-decoration: line-through;
    color: #94a3b8;
}

.back-link {
    display: inline-block;
    margin-bottom: 20px;
    color: #2563eb;
    text-decoration: none;
    font-weight: bold;
}

.back-link:hover {
    text-decoration: underline;
}
```

### `Part_D_Practical_Exercise_ToDo_App/app.js`
```javascript
// Experiment 07 & 08: Section 6 - Practical Exercise: Interactive To-Do List

// State
let tasks = [];

// DOM elements
const input = document.getElementById("taskInput");
const addBtn = document.getElementById("addBtn");
const list = document.getElementById("taskList");

// ES6 class for Task
class Task {
    constructor(title) {
        this.id = Date.now();
        this.title = title;
        this.completed = false;
    }
}

// Render tasks
const renderTasks = () => {
    list.innerHTML = "";
    tasks.forEach(({ id, title, completed }) => {
        const li = document.createElement("li");
        li.dataset.id = id;

        const span = document.createElement("span");
        span.textContent = title;
        if (completed) span.classList.add("done");

        const delBtn = document.createElement("button");
        delBtn.textContent = "Delete";
        delBtn.classList.add("delete-btn");

        li.append(span, delBtn);
        list.appendChild(li);
    });
};

// Add task
const addTask = () => {
    const title = input.value.trim();
    if (!title) return;
    tasks = [...tasks, new Task(title)]; // spread operator
    input.value = "";
    renderTasks();
};

// Event listeners
addBtn.addEventListener("click", addTask);

input.addEventListener("keydown", (e) => {
    if (e.key === "Enter") addTask();
});

// Event delegation for toggle & delete
list.addEventListener("click", (event) => {
    const li = event.target.closest("li");
    if (!li) return;
    const id = Number(li.dataset.id);

    if (event.target.classList.contains("delete-btn")) {
        tasks = tasks.filter(t => t.id !== id);
        renderTasks();
    } else {
        tasks = tasks.map(t =>
            t.id === id ? { ...t, completed: !t.completed } : t
        );
        renderTasks();
    }
});
```

### `Part_D_Practical_Exercise_ToDo_App/index.html`
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>ES6 To-Do App</title>
    <style>
        body { font-family: Arial, sans-serif; max-width: 500px; margin: 40px auto; padding: 0 15px; }
        input { padding: 8px; width: 70%; box-sizing: border-box; }
        button { padding: 8px 16px; cursor: pointer; }
        ul { list-style: none; padding: 0; }
        li { padding: 10px; border-bottom: 1px solid #ddd;
             display: flex; justify-content: space-between; align-items: center; }
        li span { cursor: pointer; flex-grow: 1; margin-right: 10px; }
        .done { text-decoration: line-through; color: gray; }
        .delete-btn { background: red; color: white; border: none; border-radius: 3px; }
        .back-link { display: inline-block; margin-bottom: 20px; color: #2563eb; text-decoration: none; font-weight: bold; }
        .back-link:hover { text-decoration: underline; }
    </style>
</head>
<body>
    <a href="../index.html" class="back-link">&larr; Back to Main Index</a>
    <h1>My To-Do List</h1>
    <input type="text" id="taskInput" placeholder="Enter a task...">
    <button id="addBtn">Add</button>
    <ul id="taskList"></ul>

    <script src="app.js"></script>
</body>
</html>
```
