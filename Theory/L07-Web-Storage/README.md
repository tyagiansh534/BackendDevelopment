# LECTURE 7: Web Storage API - Complete Guide

Welcome to Lecture 7! In this lecture, you'll learn how to persist data in the browser using the Web Storage API. Unlike cookies or sessions (Lecture 6), Web Storage is perfect for storing data locally on the user's machine.

---

## Table of Contents

1. [What is Web Storage?](#what-is-web-storage)
2. [localStorage vs sessionStorage](#localstorage-vs-sessionstorage)
3. [JSON Basics](#json-basics)
4. [Hands-On Examples](#hands-on-examples)
5. [Common Mistakes](#common-mistakes)
6. [Console Cheat Sheet](#console-cheat-sheet)
7. [Notes App Project](#notes-app-project)

---

## What is Web Storage?

**Web Storage** is a browser feature that allows you to store data locally on a user's computer.

### Key Characteristics:
- Data is stored as **strings** (key-value pairs)
- No server involvement - all data stays on the client side
- Much larger storage capacity than cookies (5-10 MB vs 4 KB)
- Not sent to the server with every request
- Survives browser restarts (for localStorage)

### Why Use Web Storage?

| Use Case | Example |
|----------|---------|
| User preferences | Theme (dark/light), font size, language |
| Cache | Recently viewed products, search history |
| Temporary data | Multi-step form data, shopping cart |
| Session tokens | JWT tokens for authentication |
| Offline functionality | Draft posts, unsaved changes |

---

## localStorage vs sessionStorage

Both use the **same API**, but have different lifespans:

### localStorage

```javascript
// SAVE data (persists forever)
localStorage.setItem('theme', 'dark');

// READ data
const theme = localStorage.getItem('theme'); // 'dark'

// Data survives browser restart!
```

[ADVANTAGE] Persists until explicitly deleted
[ADVANTAGE] Shared across all tabs of same website
[ADVANTAGE] Great for long-term storage (preferences, cache)

[LIMITATION] Data persists even if user forgets they saved it
[LIMITATION] Limited to current origin (domain)

### sessionStorage

```javascript
// SAVE data (clears when tab closes)
sessionStorage.setItem('cartItems', '3');

// READ data
const items = sessionStorage.getItem('cartItems'); // '3'

// Data is deleted when you close the tab!
```

[ADVANTAGE] Automatically cleared (tab-specific)
[ADVANTAGE] Private to each tab - no cross-tab pollution
[ADVANTAGE] Perfect for temporary data

[LIMITATION] Data lost when tab closes
[LIMITATION] Not accessible from other tabs

---

## API Methods

Both `localStorage` and `sessionStorage` have the same methods:

### Basic Operations

```javascript
// SAVE a value
localStorage.setItem(key, value);

// READ a value
const value = localStorage.getItem(key);

// REMOVE a specific item
localStorage.removeItem(key);

// REMOVE everything
localStorage.clear();

// Get total number of items
localStorage.length;

// Get key at index
localStorage.key(0);
```

### Example

```javascript
// Set item
localStorage.setItem('username', 'Alice');

// Get item
console.log(localStorage.getItem('username')); // 'Alice'

// Check if key exists
if (localStorage.getItem('username') !== null) {
    console.log('User found!');
}

// List all items
for (let i = 0; i < localStorage.length; i++) {
    const key = localStorage.key(i);
    const value = localStorage.getItem(key);
    console.log(`${key} = ${value}`);
}
```

---

## JSON Basics

### The Problem: Objects Don't Store Well

```javascript
const user = { name: 'Alice', age: 25 };

// Wrong way - object becomes string "[object Object]"
localStorage.setItem('user', user); // DATA LOST!
console.log(localStorage.getItem('user')); // "[object Object]"

// Right way - use JSON.stringify()
localStorage.setItem('user', JSON.stringify(user));
console.log(localStorage.getItem('user')); // '{"name":"Alice","age":25}'
```

### JSON.stringify() - Object to String

Converts a JavaScript object into a JSON string:

```javascript
const book = {
    title: 'Learning JS',
    pages: 450,
    author: 'John Doe'
};

// Convert to JSON string
const jsonString = JSON.stringify(book);
console.log(jsonString);
// '{"title":"Learning JS","pages":450,"author":"John Doe"}'

// Save to storage
localStorage.setItem('book', jsonString);

// Pretty print (3rd parameter = indentation)
const pretty = JSON.stringify(book, null, 2);
console.log(pretty);
/*
{
  "title": "Learning JS",
  "pages": 450,
  "author": "John Doe"
}
*/
```

### JSON.parse() - String to Object

Converts a JSON string back into a JavaScript object:

```javascript
const jsonString = '{"name":"Bob","age":30,"city":"LA"}';

// Convert string back to object
const person = JSON.parse(jsonString);
console.log(person.name); // 'Bob'
console.log(person.age);  // 30

// Now you can use it as a normal object
person.age = 31;
console.log(person.age);  // 31
```

### Complete Round Trip

```javascript
// Original object
const settings = {
    theme: 'dark',
    fontSize: 16,
    autoSave: true
};

// Step 1: Convert to JSON and save
const json = JSON.stringify(settings);
localStorage.setItem('settings', json);

// Step 2: Read from storage
const retrievedJson = localStorage.getItem('settings');

// Step 3: Convert back to object
const restoredSettings = JSON.parse(retrievedJson);
console.log(restoredSettings.theme); // 'dark'
```

---

## Hands-On Examples

### Example 1: Simple Form Saving

**Save form data to localStorage:**

```javascript
function saveForm() {
    const name = document.getElementById('nameInput').value;
    const email = document.getElementById('emailInput').value;

    // Save to storage
    localStorage.setItem('formName', name);
    localStorage.setItem('formEmail', email);

    alert('Form saved!');
}

function loadForm() {
    const name = localStorage.getItem('formName');
    const email = localStorage.getItem('formEmail');

    if (name) document.getElementById('nameInput').value = name;
    if (email) document.getElementById('emailInput').value = email;
}

// Load on page load
window.addEventListener('DOMContentLoaded', loadForm);
```

### Example 2: Theme Switcher

**Save and restore user's theme preference:**

```javascript
function toggleTheme() {
    const currentTheme = localStorage.getItem('theme') || 'light';
    const newTheme = currentTheme === 'light' ? 'dark' : 'light';

    // Save preference
    localStorage.setItem('theme', newTheme);

    // Apply theme
    document.body.className = newTheme;
    console.log('Theme set to:', newTheme);
}

// Load theme on page load
window.addEventListener('DOMContentLoaded', function() {
    const theme = localStorage.getItem('theme') || 'light';
    document.body.className = theme;
});
```

### Example 3: Shopping Cart

**Store cart items with sessionStorage:**

```javascript
function addToCart(productName, price) {
    // Get existing cart
    const cartJson = sessionStorage.getItem('cart');
    let cart = cartJson ? JSON.parse(cartJson) : [];

    // Add new item
    cart.push({
        name: productName,
        price: price,
        addedAt: new Date().toLocaleString()
    });

    // Save back
    sessionStorage.setItem('cart', JSON.stringify(cart));
}

function viewCart() {
    const cartJson = sessionStorage.getItem('cart');
    const cart = cartJson ? JSON.parse(cartJson) : [];

    console.log('Cart items:', cart);
    return cart;
}

function clearCart() {
    sessionStorage.removeItem('cart');
}

// Usage
addToCart('Laptop', 1000);
addToCart('Mouse', 50);
console.log(viewCart());
```

### Example 4: Visit Counter

**Count how many times user visited:**

```javascript
function updateVisitCount() {
    // Get current count
    let count = localStorage.getItem('visitCount');
    count = count ? parseInt(count) : 0;

    // Increment
    count++;

    // Save back
    localStorage.setItem('visitCount', count);

    console.log('You have visited', count, 'times');
}

// Call on page load
window.addEventListener('DOMContentLoaded', updateVisitCount);
```

---

## Comparison Table

| Feature | localStorage | sessionStorage | Cookies |
|---------|-------------|----------------|---------|
| **Storage Capacity** | 5-10 MB | 5-10 MB | 4 KB |
| **Data Format** | String only | String only | String only |
| **Expiration** | Never (until deleted) | Tab close | Configurable |
| **Scope** | Domain-wide | Tab-specific | Domain-wide |
| **Sent to Server** | No | No | Yes |
| **Accessible by** | JavaScript only | JavaScript only | JavaScript & Server |
| **Best For** | Long-term data | Temporary data | Authentication |

---

## Common Mistakes

### [ERROR] Mistake 1: Forgetting to stringify objects

```javascript
// WRONG - object becomes "[object Object]"
const user = { name: 'Alice' };
localStorage.setItem('user', user); // BAD!

// RIGHT - stringify first
localStorage.setItem('user', JSON.stringify(user)); // GOOD!
```

### [ERROR] Mistake 2: Forgetting to parse when retrieving

```javascript
// WRONG - getting a string, not an object
const userJson = localStorage.getItem('user');
console.log(userJson.name); // undefined! (it's a string)

// RIGHT - parse first
const user = JSON.parse(localStorage.getItem('user'));
console.log(user.name); // 'Alice' (correct!)
```

### [ERROR] Mistake 3: Not checking for null

```javascript
// WRONG - crashes if key doesn't exist
const data = JSON.parse(localStorage.getItem('key')); // Error if null!

// RIGHT - check first
const data = localStorage.getItem('key');
if (data) {
    const parsed = JSON.parse(data);
}

// OR with default value
const parsed = localStorage.getItem('key') 
    ? JSON.parse(localStorage.getItem('key'))
    : {};
```

### [ERROR] Mistake 4: Type confusion

```javascript
// Remember: storage stores STRINGS only
localStorage.setItem('count', 5);
const count = localStorage.getItem('count'); // "5" (string!)

// Need to convert
const countNum = parseInt(count); // 5 (number)

// Better: stringify everything
localStorage.setItem('data', JSON.stringify({ count: 5 }));
const { count } = JSON.parse(localStorage.getItem('data'));
```

### [ERROR] Mistake 5: Not handling missing storage

```javascript
// Check if storage is available
if (typeof(Storage) !== 'undefined') {
    localStorage.setItem('key', 'value'); // Safe
} else {
    console.log('localStorage not supported');
}
```

---

## Console Cheat Sheet

Open the browser DevTools Console (F12) and try these:

```javascript
// ===== Basic Operations =====
localStorage.setItem('key', 'value');
localStorage.getItem('key');
localStorage.removeItem('key');
localStorage.clear();

// ===== Check Storage =====
localStorage.length                    // How many items
localStorage.key(0)                     // First key
console.table(localStorage)             // Table view of all items

// ===== JSON Operations =====
JSON.stringify({a: 1, b: 2})           // Object to string
JSON.parse('{"a":1,"b":2}')            // String to object

// ===== Size Check =====
new Blob(Object.values(localStorage)).size + ' bytes'

// ===== Export All Data =====
copy(localStorage)
JSON.stringify(localStorage)

// ===== sessionStorage =====
sessionStorage.setItem('temp', 'value')
sessionStorage.getItem('temp')
sessionStorage.length
```

---

## Notes App Project

The main project for this lecture is `notes-app.html` - a complete todo/notes application using Web Storage.

### Features

[OK] Create new notes with text
[OK] View all saved notes
[OK] Mark notes as complete/incomplete
[OK] Edit existing notes
[OK] Delete individual notes
[OK] Delete all notes at once
[OK] Data persists after page refresh
[OK] Statistics (total, completed, pending)
[OK] Filter notes (All, Pending, Completed)
[OK] Professional UI with CSS styling

### Data Structure

Each note is stored as:

```javascript
{
    id: 1705330000000,           // Timestamp-based unique ID
    text: 'Learn localStorage',   // Note text (max 200 chars)
    completed: false,             // Completion status
    createdAt: '1/15/2024, 10:00', // Creation time
    updatedAt: null                 // Set when the note is edited or completed
}
```

All notes are stored as a JSON array in localStorage under the key `myNotes`:

```javascript
localStorage.getItem('myNotes')
// Returns: '[{"id":1705330000000,"text":"Learn localStorage",...}, ...]'
```

### How to Use the App

1. **Open** `notes-app.html` in your browser
2. **Add Note**: Type text and click "Add Note" (or press Enter)
3. **Complete Note**: Click "Complete" to mark as done
4. **Edit Note**: Click "Edit" to modify the text
5. **Delete Note**: Click "Delete" to remove single note
6. **Filter**: Use buttons to filter All, Pending, or Completed
7. **Statistics**: See totals at the top
8. **Clear All**: Delete all notes at once

### Key Functions

```javascript
// Get all notes
getNotes()

// Save notes to storage
saveNotes(notes)

// Add a new note
addNote()

// Mark complete/incomplete
toggleComplete(id)

// Edit note text
editNote(id)

// Delete a note
deleteNote(id)

// Delete all notes
clearAllNotes()

// Render notes to page
renderNotes()

// Filter notes (all, pending, completed)
filterNotes(status, button)
```

### Customization Ideas

Try these enhancements:

1. **Add Categories**: Add a category field to each note
2. **Search**: Filter notes by searching text
3. **Colors**: Different colors for different categories
4. **Dark Mode**: Add a toggle for dark theme
5. **Export**: Export all notes as JSON file
6. **Import**: Import notes from JSON file
7. **Sync**: Sync notes across browser tabs using storage events
8. **Timestamps**: Show note creation and update times
9. **Priority**: Add high/medium/low priority levels
10. **Due Dates**: Add due date functionality

---

## Browser DevTools Tips

### View localStorage

1. Open DevTools (F12)
2. Go to "Application" tab
3. Click "Local Storage" on the left
4. Select your domain
5. See all key-value pairs in a table

### View sessionStorage

Same as above, but click "Session Storage" instead.

### Clear Storage

```javascript
// From console
localStorage.clear()
sessionStorage.clear()

// Or from DevTools Application tab, right-click and Clear
```

### Monitor Storage Changes

```javascript
window.addEventListener('storage', function(e) {
    console.log('Storage changed!');
    console.log('Key:', e.key);
    console.log('Old value:', e.oldValue);
    console.log('New value:', e.newValue);
});
```

---

## Quick Reference

### When to Use What?

| Scenario | Use This |
|----------|----------|
| Save user preferences (permanent) | localStorage |
| Shopping cart during session | sessionStorage |
| Authentication token (1 session) | sessionStorage or cookies |
| Cache API data | localStorage |
| Form draft before submit | sessionStorage |
| Remember login (days/weeks) | localStorage |
| Temporary calculation data | sessionStorage |

### Storage Limits

- Chrome/Firefox/Edge: ~10 MB per domain
- Safari: ~5 MB per domain
- Opera: ~10 MB per domain
- IE: ~10 MB per domain

### Security Notes

[WARNING] localStorage is accessible to any JavaScript on the page
[WARNING] Don't store passwords or sensitive data
[WARNING] Don't store authentication tokens directly (use httpOnly cookies instead)
[WARNING] Clear sensitive data when user logs out

---

## Learn By Doing

1. **Run localStorage.js** - See all methods in action
2. **Run sessionStorage.js** - Compare with localStorage
3. **Run json-basics.js** - Understand stringify/parse
4. **Build notes-app.html** - Create complete working app
5. **Try console commands** - Practice in DevTools
6. **Customize the app** - Add your own features!

---

## Next Steps

After mastering Web Storage:

1. Learn about IndexedDB (for larger data)
2. Learn about Service Workers (for offline apps)
3. Learn about Sync API (background sync)
4. Combine with APIs for advanced apps

---

## Summary

[OK] localStorage - Data persists forever
[OK] sessionStorage - Data clears on tab close
[OK] JSON.stringify() - Convert objects to strings
[OK] JSON.parse() - Convert strings back to objects
[OK] Perfect for: preferences, cache, temporary data
[OK] Limit: 5-10 MB per domain
[OK] Security: Don't store sensitive data

---

**Happy coding! Master Web Storage and build amazing browser-based applications!**

---

## 💻 Source Code

### `json-basics.js`
```javascript
// ========================================
// LECTURE 7: JSON BASICS
// ========================================
// JSON = JavaScript Object Notation
// It's a format for converting objects to strings and back
//
// WHY? Storage only accepts STRINGS
// But we need to save OBJECTS
// Solution: JSON.stringify() and JSON.parse()

console.log('\n========== JSON DEMO ==========\n');

// ========================================
// PART 1: THE PROBLEM
// ========================================
console.log('[1] THE PROBLEM: Objects become "[object Object]"');
console.log('-----------------------------------');

const user = { name: 'Alice', age: 25, city: 'NYC' };
console.log('Original object:', user);

// What happens if we save it directly as string?
const badAttempt = '' + user;
console.log('Saving directly:', badAttempt); // "[object Object]" - USELESS!
console.log('Lost all data!\n');

// ========================================
// PART 2: JSON.stringify() - OBJECT TO STRING
// ========================================
console.log('[2] JSON.stringify() - Convert Object to String');
console.log('-----------------------------------');

const person = {
  name: 'Bob',
  age: 30,
  city: 'LA',
  skills: ['JavaScript', 'Python', 'SQL']
};

console.log('Original object:');
console.log(person);
console.log();

// Convert to JSON string
const jsonString = JSON.stringify(person);
console.log('After JSON.stringify():');
console.log(jsonString);
console.log('Type:', typeof jsonString); // "string"
console.log();

// ========================================
// PART 3: JSON.stringify WITH FORMATTING
// ========================================
console.log('[3] JSON.stringify() - Pretty Printing');
console.log('-----------------------------------');

// Make it readable (3rd parameter = indentation)
const prettyJson = JSON.stringify(person, null, 2);
console.log('Pretty-printed JSON:');
console.log(prettyJson);
console.log();

// ========================================
// PART 4: JSON.parse() - STRING TO OBJECT
// ========================================
console.log('[4] JSON.parse() - Convert String back to Object');
console.log('-----------------------------------');

const storedJson = '{"name":"Charlie","age":28,"hobbies":["reading","gaming"]}';
console.log('Stored JSON string:');
console.log(storedJson);
console.log('Type:', typeof storedJson); // "string"
console.log();

// Convert back to object
const parsedObject = JSON.parse(storedJson);
console.log('After JSON.parse():');
console.log(parsedObject);
console.log('Type:', typeof parsedObject); // "object"
console.log();

// Now we can access properties
console.log('Accessing properties:');
console.log('  Name:', parsedObject.name);
console.log('  Age:', parsedObject.age);
console.log('  First hobby:', parsedObject.hobbies[0]);
console.log();

// ========================================
// PART 5: ARRAYS IN JSON
// ========================================
console.log('[5] JSON with ARRAYS');
console.log('-----------------------------------');

const tasks = [
  { id: 1, title: 'Learn JSON', completed: true },
  { id: 2, title: 'Build a todo app', completed: false },
  { id: 3, title: 'Deploy to server', completed: false }
];

console.log('Original array of objects:');
console.log(tasks);
console.log();

const tasksJson = JSON.stringify(tasks, null, 2);
console.log('As JSON string:');
console.log(tasksJson);
console.log();

const tasksBack = JSON.parse(tasksJson);
console.log('Parsed back:');
console.log(tasksBack);
console.log('Access task 1 title:', tasksBack[0].title);
console.log();

// ========================================
// PART 6: FULL ROUND-TRIP WITH STORAGE
// ========================================
console.log('[6] COMPLETE FLOW: Object -> Storage -> Object');
console.log('-----------------------------------');

const settings = {
  theme: 'dark',
  fontSize: 16,
  notifications: true,
  languages: ['English', 'Spanish', 'French']
};

console.log('Step 1: Original object');
console.log(settings);
console.log();

// Step 2: Save to storage
console.log('Step 2: Convert to JSON and save');
const jsonData = JSON.stringify(settings);
localStorage.setItem('userSettings', jsonData);
console.log('Saved to localStorage:', jsonData);
console.log();

// Step 3: Read from storage
console.log('Step 3: Read from localStorage');
const retrievedJson = localStorage.getItem('userSettings');
console.log('Retrieved JSON:', retrievedJson);
console.log();

// Step 4: Parse back to object
console.log('Step 4: Parse JSON back to object');
const restoredSettings = JSON.parse(retrievedJson);
console.log('Restored object:');
console.log(restoredSettings);
console.log('Access theme:', restoredSettings.theme);
console.log('Access languages:', restoredSettings.languages);
console.log();

// Clean up
localStorage.removeItem('userSettings');

// ========================================
// PART 7: ERROR HANDLING
// ========================================
console.log('[7] ERROR HANDLING: Invalid JSON');
console.log('-----------------------------------');

// This is valid JSON
try {
  const valid = JSON.parse('{"name":"Alice"}');
  console.log('Valid JSON parsed:', valid);
} catch (e) {
  console.log('Error:', e.message);
}
console.log();

// This is INVALID JSON
console.log('Trying to parse invalid JSON:');
try {
  const invalid = JSON.parse("{'name':'Alice'}"); // Single quotes - invalid!
  console.log('Parsed:', invalid);
} catch (e) {
  console.log('ERROR caught:', e.message);
  console.log('This is safe - error is handled, app continues');
}
console.log();

// ========================================
// PART 8: SPECIAL VALUES
// ========================================
console.log('[8] JSON with SPECIAL VALUES');
console.log('-----------------------------------');

console.log('String: ' + JSON.stringify('hello'));
console.log('Number: ' + JSON.stringify(42));
console.log('Boolean: ' + JSON.stringify(true));
console.log('Array: ' + JSON.stringify([1, 2, 3]));
console.log('Null: ' + JSON.stringify(null));
console.log('Undefined: ' + JSON.stringify(undefined)); // undefined becomes null
console.log();

// ========================================
// PART 9: PRACTICAL PATTERNS
// ========================================
console.log('[9] PRACTICAL HELPER FUNCTIONS');
console.log('-----------------------------------');

// Helper function to save objects
function saveData(key, data) {
  localStorage.setItem(key, JSON.stringify(data));
  console.log(`Saved ${key} to localStorage`);
}

// Helper function to load objects
function loadData(key) {
  const json = localStorage.getItem(key);
  if (json) {
    return JSON.parse(json);
  }
  return null;
}

// Using the helpers
const book = {
  title: 'Learning JavaScript',
  author: 'John Doe',
  pages: 450,
  tags: ['JavaScript', 'Programming', 'Learning']
};

console.log('\nSaving and loading data:');
saveData('myBook', book);
console.log();

const retrievedBook = loadData('myBook');
console.log('Retrieved book:');
console.log(retrievedBook);
console.log('Book title:', retrievedBook.title);
console.log('Book author:', retrievedBook.author);
console.log();

// Clean up
localStorage.removeItem('myBook');

// ========================================
// PART 10: COMMON MISTAKES
// ========================================
console.log('[10] COMMON MISTAKES');
console.log('-----------------------------------');
console.log('MISTAKE 1: Forgetting to stringify');
console.log('  Wrong: localStorage.setItem("data", {a: 1})');
console.log('  Result: "[object Object]" - data lost!');
console.log('  Right: localStorage.setItem("data", JSON.stringify({a: 1}))');
console.log();

console.log('MISTAKE 2: Forgetting to parse');
console.log('  Wrong: const obj = localStorage.getItem("data");');
console.log('  obj.a -> undefined (it\'s a string!)');
console.log('  Right: const obj = JSON.parse(localStorage.getItem("data"));');
console.log('  obj.a -> works!');
console.log();

console.log('MISTAKE 3: Not handling null');
console.log('  Wrong: JSON.parse(localStorage.getItem("key"))');
console.log('  If key doesn\'t exist -> JSON.parse(null) -> Error!');
console.log('  Right: const x = localStorage.getItem("key");');
console.log('         const data = x ? JSON.parse(x) : null;');
console.log();

console.log('========== END OF DEMO ==========\n');

// ========================================
// SUMMARY
// ========================================
console.log('SUMMARY:');
console.log('- JSON is text format for storing objects');
console.log('- JSON.stringify(object) -> converts to string');
console.log('- JSON.parse(string) -> converts back to object');
console.log('- Storage only accepts strings');
console.log('- Use JSON to save/load complex data');
console.log('- Always handle errors with try...catch');
console.log();
```

### `localStorage.js`
```javascript
// ========================================
// LECTURE 7: localStorage BASICS
// ========================================
// localStorage is like a NOTE on your browser
// It saves data forever (until you delete it)
// Perfect for: user preferences, saved settings, cached data
//
// Key Point: localStorage ONLY stores STRINGS
// If you want to store objects, use JSON.stringify()

console.log('\n========== localStorage DEMO ==========\n');

// ========================================
// PART 1: BASIC METHODS
// ========================================
console.log('[1] BASIC METHODS');
console.log('-----------------------------------');

// Method 1: setItem(key, value) - SAVE data
console.log('setItem() - Save data to localStorage');
localStorage.setItem('favColor', 'blue');
localStorage.setItem('username', 'JohnDoe');
localStorage.setItem('visitCount', '5');
console.log('Saved 3 items to localStorage\n');

// Method 2: getItem(key) - READ data
console.log('getItem() - Read data from localStorage');
console.log('favColor:', localStorage.getItem('favColor'));
console.log('username:', localStorage.getItem('username'));
console.log('visitCount:', localStorage.getItem('visitCount'));
console.log('nonexistent:', localStorage.getItem('nonexistent')); // Returns null
console.log();

// ========================================
// PART 2: CHECKING VALUES
// ========================================
console.log('[2] CHECKING VALUES');
console.log('-----------------------------------');

// Check how many items we have
console.log('Total items in localStorage:', localStorage.length);

// Check if a key exists
console.log('Does "username" exist?', localStorage.getItem('username') !== null);
console.log('Does "email" exist?', localStorage.getItem('email') !== null);
console.log();

// ========================================
// PART 3: GET ALL KEYS
// ========================================
console.log('[3] GET ALL KEYS');
console.log('-----------------------------------');

// Loop through all items
console.log('All items in localStorage:');
for (let i = 0; i < localStorage.length; i++) {
  const key = localStorage.key(i);
  const value = localStorage.getItem(key);
  console.log(`  [${i}] ${key} = ${value}`);
}
console.log();

// ========================================
// PART 4: REMOVING DATA
// ========================================
console.log('[4] REMOVING DATA');
console.log('-----------------------------------');

// Remove one item
console.log('Before removeItem():');
console.log('  favColor =', localStorage.getItem('favColor'));
localStorage.removeItem('favColor');
console.log('After removeItem("favColor"):');
console.log('  favColor =', localStorage.getItem('favColor')); // null
console.log();

// Clear EVERYTHING
console.log('Clearing all localStorage...');
console.log('  Items before clear():', localStorage.length);
localStorage.clear();
console.log('  Items after clear():', localStorage.length);
console.log();

// ========================================
// PART 5: COMMON PATTERNS
// ========================================
console.log('[5] COMMON PATTERNS - SAFE DATA RETRIEVAL');
console.log('-----------------------------------');

// Safe pattern: Check if exists, use default if not
function getSetting(key, defaultValue) {
  const value = localStorage.getItem(key);
  return value !== null ? value : defaultValue;
}

console.log('Theme:', getSetting('theme', 'light')); // light (default)
localStorage.setItem('theme', 'dark');
console.log('Theme:', getSetting('theme', 'light')); // dark (from storage)
console.log();

// ========================================
// PART 6: DEMONSTRATION - USER PREFERENCES
// ========================================
console.log('[6] REAL-WORLD EXAMPLE: USER PREFERENCES');
console.log('-----------------------------------');

// Simulate saving user settings
const userSettings = {
  theme: 'dark',
  fontSize: '16px',
  language: 'English',
  autoSave: 'true',
  lastLogin: '2024-01-15'
};

console.log('Saving user settings...');
for (let key in userSettings) {
  localStorage.setItem(key, userSettings[key]);
  console.log(`  Saved: ${key} = ${userSettings[key]}`);
}
console.log();

// Retrieve and display
console.log('Reading user settings back:');
console.log('  Theme:', localStorage.getItem('theme'));
console.log('  Font Size:', localStorage.getItem('fontSize'));
console.log('  Language:', localStorage.getItem('language'));
console.log();

// ========================================
// PART 7: IMPORTANT NOTES
// ========================================
console.log('[7] IMPORTANT NOTES');
console.log('-----------------------------------');
console.log('1. Data is stored as STRINGS only');
console.log('2. Everything is stored in browser memory');
console.log('3. Each origin gets ~5-10 MB space');
console.log('4. Data persists until explicitly deleted or browser cache cleared');
console.log('5. Shared across all tabs of the same website');
console.log('6. NOT sent to server (unlike cookies)');
console.log('7. Accessible to any JavaScript on the page');
console.log();

console.log('========== END OF DEMO ==========\n');

// ========================================
// CONSOLE COMMANDS TO TRY
// ========================================
console.log('TRY THESE IN CONSOLE:');
console.log('>>> localStorage.setItem("name", "Alice")');
console.log('>>> localStorage.getItem("name")');
console.log('>>> localStorage.key(0)');
console.log('>>> localStorage.length');
console.log('>>> localStorage.removeItem("name")');
console.log('>>> localStorage.clear()');
console.log('>>> console.table(localStorage)');
console.log();
```

### `notes-app.html`
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Notes App - Web Storage Demo</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            min-height: 100vh;
            padding: 20px;
        }

        .container {
            max-width: 600px;
            margin: 0 auto;
        }

        header {
            background: rgba(255, 255, 255, 0.95);
            padding: 30px;
            border-radius: 15px;
            box-shadow: 0 10px 40px rgba(0, 0, 0, 0.2);
            margin-bottom: 30px;
        }

        h1 {
            color: #333;
            margin-bottom: 10px;
            font-size: 2.5em;
        }

        .subtitle {
            color: #666;
            font-size: 0.95em;
            margin-bottom: 20px;
        }

        .form-group {
            display: flex;
            gap: 10px;
            margin-bottom: 15px;
        }

        input[type="text"] {
            flex: 1;
            padding: 12px;
            border: 2px solid #ddd;
            border-radius: 8px;
            font-size: 1em;
            transition: border-color 0.3s;
        }

        input[type="text"]:focus {
            outline: none;
            border-color: #667eea;
            box-shadow: 0 0 0 3px rgba(102, 126, 234, 0.1);
        }

        button {
            padding: 12px 25px;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            border: none;
            border-radius: 8px;
            cursor: pointer;
            font-size: 1em;
            font-weight: 600;
            transition: transform 0.2s, box-shadow 0.2s;
        }

        button:hover {
            transform: translateY(-2px);
            box-shadow: 0 5px 15px rgba(102, 126, 234, 0.4);
        }

        button:active {
            transform: translateY(0);
        }

        .stats {
            background: rgba(0, 0, 0, 0.05);
            padding: 15px;
            border-radius: 8px;
            display: flex;
            justify-content: space-around;
            text-align: center;
        }

        .stat {
            color: #333;
        }

        .stat-number {
            font-size: 1.8em;
            font-weight: bold;
            color: #667eea;
        }

        .stat-label {
            font-size: 0.85em;
            color: #666;
            margin-top: 5px;
        }

        main {
            background: rgba(255, 255, 255, 0.95);
            padding: 30px;
            border-radius: 15px;
            box-shadow: 0 10px 40px rgba(0, 0, 0, 0.2);
        }

        .filter-buttons {
            display: flex;
            gap: 10px;
            margin-bottom: 20px;
            flex-wrap: wrap;
        }

        .filter-btn {
            padding: 8px 16px;
            background: #f0f0f0;
            color: #333;
            border: 2px solid #ddd;
            border-radius: 8px;
            cursor: pointer;
            transition: all 0.3s;
            font-size: 0.95em;
        }

        .filter-btn.active {
            background: #667eea;
            color: white;
            border-color: #667eea;
        }

        .filter-btn:hover {
            border-color: #667eea;
        }

        .notes-list {
            display: flex;
            flex-direction: column;
            gap: 15px;
        }

        .note-card {
            background: white;
            border-left: 4px solid #667eea;
            padding: 20px;
            border-radius: 8px;
            box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
            transition: all 0.3s;
        }

        .note-card:hover {
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.15);
            transform: translateY(-2px);
        }

        .note-card.completed {
            background: #f8f8f8;
            opacity: 0.7;
        }

        .note-card.completed .note-text {
            text-decoration: line-through;
            color: #999;
        }

        .note-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 10px;
        }

        .note-text {
            color: #333;
            font-size: 1.05em;
            line-height: 1.5;
            margin-bottom: 12px;
            word-wrap: break-word;
        }

        .note-time {
            font-size: 0.85em;
            color: #999;
            margin-bottom: 10px;
        }

        .note-actions {
            display: flex;
            gap: 8px;
            flex-wrap: wrap;
        }

        .btn-small {
            padding: 6px 12px;
            font-size: 0.85em;
            border-radius: 6px;
            border: none;
            cursor: pointer;
            transition: all 0.2s;
        }

        .btn-complete {
            background: #4CAF50;
            color: white;
        }

        .btn-complete:hover {
            background: #45a049;
        }

        .btn-edit {
            background: #FF9800;
            color: white;
        }

        .btn-edit:hover {
            background: #e68900;
        }

        .btn-delete {
            background: #f44336;
            color: white;
        }

        .btn-delete:hover {
            background: #da190b;
        }

        .empty-state {
            text-align: center;
            padding: 40px 20px;
            color: #999;
        }

        .empty-state-icon {
            font-size: 3em;
            margin-bottom: 15px;
        }

        .empty-state-text {
            font-size: 1.2em;
            margin-bottom: 10px;
        }

        .clear-all-btn {
            background: #f44336;
            width: 100%;
            margin-top: 20px;
        }

        .edit-form {
            background: #f9f9f9;
            padding: 15px;
            border-radius: 8px;
            margin-bottom: 10px;
        }

        .edit-form input {
            width: 100%;
            margin-bottom: 10px;
            padding: 10px;
            border: 1px solid #ddd;
            border-radius: 6px;
        }

        .edit-form button {
            margin-right: 10px;
        }

        .info-box {
            background: #e3f2fd;
            border-left: 4px solid #2196F3;
            padding: 15px;
            border-radius: 8px;
            margin-bottom: 20px;
            color: #1565c0;
            font-size: 0.95em;
        }

        @media (max-width: 600px) {
            .container {
                padding: 0;
            }

            h1 {
                font-size: 2em;
            }

            .form-group {
                flex-direction: column;
            }

            button {
                width: 100%;
            }

            .stats {
                flex-direction: column;
                gap: 15px;
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <!-- HEADER SECTION -->
        <header>
            <h1>My Notes App</h1>
            <p class="subtitle">Save notes using Web Storage API - data persists forever!</p>

            <!-- ADD NEW NOTE FORM -->
            <div class="form-group">
                <input 
                    type="text" 
                    id="noteInput" 
                    placeholder="Write your note here... (max 200 characters)" 
                    maxlength="200"
                >
                <button onclick="addNote()">Add Note</button>
            </div>

            <!-- STATISTICS -->
            <div class="stats">
                <div class="stat">
                    <div class="stat-number" id="totalNotes">0</div>
                    <div class="stat-label">Total Notes</div>
                </div>
                <div class="stat">
                    <div class="stat-number" id="completedCount">0</div>
                    <div class="stat-label">Completed</div>
                </div>
                <div class="stat">
                    <div class="stat-number" id="pendingCount">0</div>
                    <div class="stat-label">Pending</div>
                </div>
            </div>
        </header>

        <!-- MAIN CONTENT -->
        <main>
            <div class="info-box">
                [INFO] Your notes are saved in localStorage. They will persist even after closing the browser!
            </div>

            <!-- FILTER BUTTONS -->
            <div class="filter-buttons">
                <button class="filter-btn active" onclick="filterNotes('all', this)">All</button>
                <button class="filter-btn" onclick="filterNotes('pending', this)">Pending</button>
                <button class="filter-btn" onclick="filterNotes('completed', this)">Completed</button>
            </div>

            <!-- NOTES DISPLAY AREA -->
            <div class="notes-list" id="notesList">
                <div class="empty-state">
                    <div class="empty-state-icon">📝</div>
                    <div class="empty-state-text">No notes yet</div>
                    <p>Create your first note above to get started!</p>
                </div>
            </div>

            <!-- CLEAR ALL BUTTON -->
            <button class="clear-all-btn" onclick="clearAllNotes()">Clear All Notes</button>
        </main>
    </div>

    <!-- JAVASCRIPT -->
    <script>
        // ===========================
        // DATA MANAGEMENT FUNCTIONS
        // ===========================

        // Storage key name
        const STORAGE_KEY = 'myNotes';
        let currentFilter = 'all';

        // Get all notes from localStorage
        function getNotes() {
            const json = localStorage.getItem(STORAGE_KEY);
            if (!json) return [];

            try {
                const notes = JSON.parse(json);
                return Array.isArray(notes) ? notes : [];
            } catch (error) {
                console.error('Could not read saved notes:', error);
                return [];
            }
        }

        // Save notes to localStorage
        function saveNotes(notes) {
            localStorage.setItem(STORAGE_KEY, JSON.stringify(notes));
            console.log('[INFO] Notes saved to localStorage. Total:', notes.length);
        }

        // ===========================
        // CRUD OPERATIONS
        // ===========================

        // CREATE: Add a new note
        function addNote() {
            const input = document.getElementById('noteInput');
            const text = input.value.trim();

            // Validation
            if (text === '') {
                alert('Please enter a note!');
                return;
            }

            // Create note object
            const note = {
                id: Date.now(), // Use timestamp as unique ID
                text: text,
                completed: false,
                createdAt: new Date().toLocaleString(),
                updatedAt: null
            };

            // Add to storage
            const notes = getNotes();
            notes.unshift(note); // Add to beginning
            saveNotes(notes);

            // Clear input
            input.value = '';
            input.focus();

            // Refresh display
            renderNotes();

            console.log('[OK] Note added:', note.text);
        }

        // READ: Get a specific note
        function getNote(id) {
            const notes = getNotes();
            return notes.find(note => note.id === id);
        }

        // UPDATE: Mark note as complete/incomplete
        function toggleComplete(id) {
            const notes = getNotes();
            const note = notes.find(n => n.id === id);
            
            if (note) {
                note.completed = !note.completed;
                note.updatedAt = new Date().toLocaleString();
                saveNotes(notes);
                renderNotes();
                console.log('[OK] Note toggled:', note.text);
            }
        }

        // UPDATE: Edit note text
        function editNote(id) {
            const note = getNote(id);
            const newText = prompt('Edit your note:', note.text);

            if (newText !== null && newText.trim() !== '') {
                const notes = getNotes();
                const noteToUpdate = notes.find(n => n.id === id);
                noteToUpdate.text = newText.trim();
                noteToUpdate.updatedAt = new Date().toLocaleString();
                saveNotes(notes);
                renderNotes();
                console.log('[OK] Note updated:', noteToUpdate.text);
            }
        }

        // DELETE: Remove a specific note
        function deleteNote(id) {
            if (confirm('Are you sure you want to delete this note?')) {
                let notes = getNotes();
                notes = notes.filter(note => note.id !== id);
                saveNotes(notes);
                renderNotes();
                console.log('[OK] Note deleted');
            }
        }

        // DELETE: Clear all notes
        function clearAllNotes() {
            if (confirm('Are you sure? This will delete ALL notes!')) {
                localStorage.removeItem(STORAGE_KEY);
                renderNotes();
                console.log('[OK] All notes cleared');
            }
        }

        // ===========================
        // DISPLAY FUNCTIONS
        // ===========================

        // Filter notes based on status
        function filterNotes(status, button) {
            currentFilter = status;

            // Update button styles
            document.querySelectorAll('.filter-btn').forEach(btn => {
                btn.classList.remove('active');
            });
            button.classList.add('active');

            renderNotes();
        }

        // Render all notes to the page
        function renderNotes() {
            const notes = getNotes();
            const listContainer = document.getElementById('notesList');

            // Filter notes based on current filter
            let filteredNotes = notes;
            if (currentFilter === 'completed') {
                filteredNotes = notes.filter(n => n.completed);
            } else if (currentFilter === 'pending') {
                filteredNotes = notes.filter(n => !n.completed);
            }

            // Update statistics
            updateStats(notes);

            // Check if empty
            if (notes.length === 0) {
                listContainer.innerHTML = `
                    <div class="empty-state">
                        <div class="empty-state-icon">📝</div>
                        <div class="empty-state-text">No notes yet</div>
                        <p>Create your first note above to get started!</p>
                    </div>
                `;
                return;
            }

            // Display filtered notes
            if (filteredNotes.length === 0) {
                listContainer.innerHTML = `
                    <div class="empty-state">
                        <div class="empty-state-text">No ${currentFilter} notes</div>
                    </div>
                `;
                return;
            }

            // Create HTML for each note
            listContainer.innerHTML = filteredNotes.map(note => `
                <div class="note-card ${note.completed ? 'completed' : ''}">
                    <div class="note-header">
                        <div class="note-text">${escapeHtml(note.text)}</div>
                    </div>
                    <div class="note-time">
                        Created: ${note.createdAt}
                        ${note.updatedAt ? `<br>Updated: ${note.updatedAt}` : ''}
                    </div>
                    <div class="note-actions">
                        <button class="btn-small btn-complete" onclick="toggleComplete(${note.id})">
                            ${note.completed ? 'Undo' : 'Complete'}
                        </button>
                        <button class="btn-small btn-edit" onclick="editNote(${note.id})">Edit</button>
                        <button class="btn-small btn-delete" onclick="deleteNote(${note.id})">Delete</button>
                    </div>
                </div>
            `).join('');
        }

        // Update statistics display
        function updateStats(notes) {
            const total = notes.length;
            const completed = notes.filter(n => n.completed).length;
            const pending = total - completed;

            document.getElementById('totalNotes').textContent = total;
            document.getElementById('completedCount').textContent = completed;
            document.getElementById('pendingCount').textContent = pending;
        }

        // Escape HTML to prevent XSS
        function escapeHtml(text) {
            const div = document.createElement('div');
            div.textContent = text;
            return div.innerHTML;
        }

        // ===========================
        // EVENT LISTENERS
        // ===========================

        // Add note when Enter key is pressed
        document.getElementById('noteInput').addEventListener('keypress', function(e) {
            if (e.key === 'Enter') {
                addNote();
            }
        });

        // ===========================
        // INITIALIZATION
        // ===========================

        // Load notes when page loads
        window.addEventListener('DOMContentLoaded', function() {
            console.log('[INFO] Notes App loaded');
            console.log('[INFO] localStorage available:', typeof(Storage) !== 'undefined');
            
            const notes = getNotes();
            console.log('[INFO] Notes in storage:', notes.length);
            
            renderNotes();

            // Auto-focus on input
            document.getElementById('noteInput').focus();
        });

        // ===========================
        // CONSOLE CHEAT SHEET
        // ===========================
        console.log(`
========================================
NOTES APP - CONSOLE COMMANDS
========================================

Get all notes:
  >>> getNotes()

Add a note manually:
  >>> const notes = getNotes();
  >>> notes.push({id: Date.now(), text: 'New note', completed: false, createdAt: new Date().toLocaleString(), updatedAt: new Date().toLocaleString()});
  >>> saveNotes(notes);
  >>> renderNotes();

See raw localStorage:
  >>> localStorage.getItem('myNotes')

Delete all notes:
  >>> localStorage.removeItem('myNotes');
  >>> renderNotes();

Export notes as JSON:
  >>> JSON.stringify(getNotes(), null, 2)

Print all keys in storage:
  >>> console.table(localStorage)

Check storage size:
  >>> new Blob(Object.values(localStorage)).size + ' bytes'

========================================
        `);
    </script>
</body>
</html>
```

### `sessionStorage.js`
```javascript

console.log('[1] BASIC METHODS (Same as localStorage)');
console.log('-----------------------------------');

// setItem - SAVE data
sessionStorage.setItem('sessionUser', 'AliceDoe');
sessionStorage.setItem('sessionID', 'sess_123456789');
sessionStorage.setItem('loginTime', new Date().toLocaleString());
console.log('Saved session data\n');

// getItem - READ data
console.log('Reading session data:');
console.log('User:', sessionStorage.getItem('sessionUser'));
console.log('Session ID:', sessionStorage.getItem('sessionID'));
console.log('Login Time:', sessionStorage.getItem('loginTime'));
console.log();

// ========================================
// PART 2: LENGTH & KEYS
// ========================================
console.log('[2] CHECKING STORAGE');
console.log('-----------------------------------');

console.log('Total items:', sessionStorage.length);
console.log('All keys:');
for (let i = 0; i < sessionStorage.length; i++) {
  const key = sessionStorage.key(i);
  console.log(`  [${i}] ${key}`);
}
console.log();

// ========================================
// PART 3: REMOVING DATA
// ========================================
console.log('[3] REMOVING DATA');
console.log('-----------------------------------');

console.log('Before removeItem():');
console.log('  loginTime =', sessionStorage.getItem('loginTime'));
sessionStorage.removeItem('loginTime');
console.log('After removeItem():');
console.log('  loginTime =', sessionStorage.getItem('loginTime'));
console.log();

// Clear everything
console.log('Clearing sessionStorage...');
sessionStorage.clear();
console.log('Items remaining:', sessionStorage.length);
console.log();

// ========================================
// PART 4: WHEN TO USE EACH
// ========================================
console.log('[4] COMPARISON: localStorage vs sessionStorage');
console.log('-----------------------------------');
console.log('localStorage:');
console.log('  - Data persists forever');
console.log('  - Shared across ALL tabs');
console.log('  - Use for: preferences, cache, long-term data');
console.log();
console.log('sessionStorage:');
console.log('  - Data deleted when tab closes');
console.log('  - Isolated per tab');
console.log('  - Use for: temporary data, form data, session tokens');
console.log();

// ========================================
// PART 5: REAL-WORLD EXAMPLE
// ========================================
console.log('[5] REAL-WORLD EXAMPLE: MULTI-STEP FORM');
console.log('-----------------------------------');

// Imagine a 3-step registration form
// Step 1: User enters name
function stepOne(name) {
  sessionStorage.setItem('formName', name);
  console.log('Step 1: Saved name -', name);
}

// Step 2: User enters email
function stepTwo(email) {
  sessionStorage.setItem('formEmail', email);
  console.log('Step 2: Saved email -', email);
}

// Step 3: User enters password
function stepThree(password) {
  sessionStorage.setItem('formPassword', password);
  console.log('Step 3: Saved password -', '(hidden)');
}

// Step 4: Submit form
function submitForm() {
  console.log('\nSubmitting form...');
  console.log('Name:', sessionStorage.getItem('formName'));
  console.log('Email:', sessionStorage.getItem('formEmail'));
  console.log('Password: (hidden)');
  
  // After submit, clear session data
  sessionStorage.clear();
  console.log('Form data cleared from sessionStorage');
}

// Run the example
stepOne('Alice');
stepTwo('alice@example.com');
stepThree('password123');
submitForm();
console.log();

// ========================================
// PART 6: KEY BEHAVIOR DIFFERENCE
// ========================================
console.log('[6] KEY DIFFERENCE: Tab Isolation');
console.log('-----------------------------------');
console.log('IMPORTANT:');
console.log('- Open this page in 2 different tabs');
console.log('- sessionStorage data is NOT shared between tabs');
console.log('- Each tab has its own isolated sessionStorage');
console.log();
console.log('localStorage, however, IS shared:');
console.log('- localStorage is shared across ALL tabs');
console.log('- Changes in one tab appear in all tabs immediately');
console.log();

// ========================================
// PART 7: PRACTICAL DEMO
// ========================================
console.log('[7] PRACTICAL DEMO: SHOPPING CART');
console.log('-----------------------------------');

// Simulate adding items to cart
function addToCart(productName, price) {
  const items = sessionStorage.getItem('cartItems') || '0';
  const count = parseInt(items) + 1;
  sessionStorage.setItem('cartItems', count.toString());
  sessionStorage.setItem('lastItem', productName);
  console.log(`Added ${productName} ($${price})`);
}

// Add items
addToCart('Laptop', 1000);
addToCart('Mouse', 50);
addToCart('Keyboard', 100);

// Show cart summary
console.log('\nCart Summary:');
console.log('Items in cart:', sessionStorage.getItem('cartItems'));
console.log('Last item added:', sessionStorage.getItem('lastItem'));
console.log();
console.log('Note: When you close this tab, cart data will be gone!');
console.log('(Use localStorage for persistent shopping carts)\n');

console.log('========== END OF DEMO ==========\n');

// ========================================
// CONSOLE COMMANDS TO TRY
// ========================================
console.log('TRY THESE IN CONSOLE:');
console.log('>>> sessionStorage.setItem("tempKey", "tempValue")');
console.log('>>> sessionStorage.getItem("tempKey")');
console.log('>>> sessionStorage.length');
console.log('>>> sessionStorage.clear()');
console.log();
console.log('THEN: Close this tab and open it again');
console.log('All sessionStorage data will be gone!');
console.log();
```
