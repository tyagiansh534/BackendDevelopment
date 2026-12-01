# Experiment 10: Programs to Familiarize jQuery

**Course:** Backend Development Laboratory (CSFS3008P)  
**Author:** Ansh Tyagi  
**SAP ID:** 590014867  

---

## 1. Objective
To familiarize with **jQuery** syntax, selectors, DOM manipulation methods, visual animations, and asynchronous data exchange via jQuery AJAX utilities.

---

## 2. Implemented Programs

### Program 1: jQuery DOM Manipulation, Selectors & Visual Effects
- **Selectors:** ID, class, and element selectors (`$("#targetBox")`, `$(".card")`).
- **Class & Style Manipulation:** `.toggleClass()`, `.removeClass()`, `.css()`.
- **Content & Structure:** `.text()`, `.html()`, `.append()`, `.empty()`.
- **Animations / Effects:** `.fadeToggle()`, `.slideToggle()`, `.show()`.

### Program 2: jQuery AJAX Asynchronous Data Retrieval
- **Core AJAX:** `$.ajax()` with `method: "GET"`, `dataType: "json"`, `success`, and `error` callbacks.
- **Shorthand Utility:** `$.getJSON()` with `.done()` and `.fail()` promises.
- **Error Handling:** Graceful HTTP 404 / network fault interception and user feedback display.

---

## 3. Directory Structure

```
Experiment 10/
├── index.html          # Dual-card presentation for both jQuery programs
├── style.css           # Styling for interactive controls and table
├── app.js              # Complete jQuery implementation for Program 1 & Program 2
├── students.json       # Mock JSON data source
└── README.md           # Experiment documentation
```

---

## 4. How to Run
Open `index.html` in a web browser using VS Code Live Server.
- Click Program 1 controls to test dynamic effects and DOM mutation.
- Click Program 2 buttons to trigger `$.ajax()` and `$.getJSON()` asynchronous data queries.

---

## 💻 Source Code

### `app.js`
```javascript
$(document).ready(function () {
    // ==========================================
    // PROGRAM 1: jQuery DOM Manipulation & Effects
    // ==========================================
    const $box = $("#targetBox");
    const $p1Feedback = $("#p1Feedback");

    $("#btnToggleClass").on("click", function () {
        $box.toggleClass("highlight");
        $p1Feedback.text("Toggled 'highlight' class using .toggleClass().");
    });

    $("#btnFade").on("click", function () {
        $box.fadeToggle(400, function () {
            $p1Feedback.text("Executed .fadeToggle() animation.");
        });
    });

    $("#btnSlide").on("click", function () {
        $box.slideToggle(350, function () {
            $p1Feedback.text("Executed .slideToggle() animation.");
        });
    });

    $("#btnChangeText").on("click", function () {
        const timestamp = new Date().toLocaleTimeString();
        $("#boxText").text(`Updated at ${timestamp}`);
        $p1Feedback.text("Modified inner text via .text().");
    });

    $("#btnAppend").on("click", function () {
        $box.append(" <small>★</small>");
        $p1Feedback.text("Appended element node via .append().");
    });

    $("#btnResetBox").on("click", function () {
        $box.show().removeClass("highlight").html('<span id="boxText">Interactive Box</span>');
        $p1Feedback.text("Reset box to default state.");
    });

    // ==========================================
    // PROGRAM 2: jQuery AJAX ($.ajax & $.getJSON)
    // ==========================================
    const $tbody = $("#studentTableBody");
    const $ajaxStatus = $("#ajaxStatus");

    function renderTable(students, method) {
        $tbody.empty();
        $.each(students, function (index, student) {
            const row = `<tr>
                <td>${student.id}</td>
                <td><strong>${student.name}</strong></td>
                <td>${student.course}</td>
                <td>${student.marks}</td>
                <td>${student.city}</td>
            </tr>`;
            $tbody.append(row);
        });

        $ajaxStatus.removeClass("error loading").addClass("success")
            .text(`Loaded ${students.length} students via jQuery ${method}.`);
    }

    // 1. $.ajax() implementation
    $("#btnLoadAjax").on("click", function () {
        $ajaxStatus.removeClass("error success").addClass("loading")
            .text("Sending asynchronous HTTP GET request via $.ajax()...");

        $.ajax({
            url: "students.json",
            method: "GET",
            dataType: "json",
            success: function (data) {
                renderTable(data.students, "$.ajax()");
            },
            error: function (xhr, status, error) {
                $ajaxStatus.removeClass("loading success").addClass("error")
                    .text(`$.ajax() failed: ${error || status} (HTTP ${xhr.status})`);
            }
        });
    });

    // 2. $.getJSON() shorthand implementation
    $("#btnLoadGetJson").on("click", function () {
        $ajaxStatus.removeClass("error success").addClass("loading")
            .text("Sending asynchronous request via $.getJSON() shorthand...");

        $.getJSON("students.json")
            .done(function (data) {
                renderTable(data.students, "$.getJSON()");
            })
            .fail(function (xhr, status, error) {
                $ajaxStatus.removeClass("loading success").addClass("error")
                    .text(`$.getJSON() failed: ${error || status}`);
            });
    });

    // 3. Error handling demo
    $("#btnTriggerError").on("click", function () {
        $ajaxStatus.removeClass("error success").addClass("loading")
            .text("Requesting non-existent file to test error callback...");

        $.ajax({
            url: "non_existent_file.json",
            method: "GET",
            dataType: "json",
            error: function (xhr, status, error) {
                $ajaxStatus.removeClass("loading success").addClass("error")
                    .text(`Error callback successfully caught: HTTP ${xhr.status} ${xhr.statusText}`);
            }
        });
    });

    $("#btnClearTable").on("click", function () {
        $tbody.html('<tr><td colspan="5" style="text-align:center; color:#94a3b8;">Table cleared.</td></tr>');
        $ajaxStatus.removeClass("error success loading").text("Table cleared.");
    });
});
```

### `index.html`
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Experiment 10: jQuery Programs</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <div class="container">
        <header>
            <h1>Experiment 10: Familiarization with jQuery</h1>
            <p class="subtitle">Demonstrating jQuery DOM Manipulation, Effects, and Asynchronous AJAX.</p>
        </header>

        <!-- Program 1: DOM Manipulation & Effects -->
        <section class="card">
            <h2>Program 1: jQuery DOM Selectors, Manipulation & Effects</h2>
            <p>Interactive manipulation of classes, CSS properties, text content, and animations using jQuery.</p>
            
            <div class="demo-box" id="targetBox">
                <span id="boxText">Interactive Box</span>
            </div>

            <div class="btn-group">
                <button id="btnToggleClass">Toggle Highlight</button>
                <button id="btnFade">Fade In / Out</button>
                <button id="btnSlide">Slide Toggle</button>
                <button id="btnChangeText">Change Content</button>
                <button id="btnAppend">Append Element</button>
                <button id="btnResetBox">Reset Box</button>
            </div>

            <div id="p1Feedback" class="feedback">Click buttons to test jQuery actions.</div>
        </section>

        <!-- Program 2: jQuery AJAX -->
        <section class="card">
            <h2>Program 2: jQuery Asynchronous HTTP ($.ajax & $.getJSON)</h2>
            <p>Fetching and rendering remote student records using <code>$.ajax()</code> with loading and error handling.</p>

            <div class="btn-group">
                <button id="btnLoadAjax" class="btn-primary">Execute $.ajax()</button>
                <button id="btnLoadGetJson" class="btn-secondary">Execute $.getJSON()</button>
                <button id="btnTriggerError" class="btn-danger">Simulate 404 Error</button>
                <button id="btnClearTable">Clear Table</button>
            </div>

            <div id="ajaxStatus" class="feedback">Ready for jQuery AJAX request.</div>

            <table>
                <thead>
                    <tr>
                        <th>ID</th>
                        <th>Name</th>
                        <th>Course</th>
                        <th>Marks</th>
                        <th>City</th>
                    </tr>
                </thead>
                <tbody id="studentTableBody">
                    <tr><td colspan="5" style="text-align:center; color:#94a3b8;">No records loaded.</td></tr>
                </tbody>
            </table>
        </section>
    </div>

    <!-- jQuery CDN with fallback -->
    <script src="https://code.jquery.com/jquery-3.7.1.min.js"></script>
    <script src="app.js"></script>
</body>
</html>
```

### `students.json`
```json
{
  "students": [
    { "id": 201, "name": "Aditya Rao", "course": "B.Tech CSE", "marks": 92, "city": "Dehradun" },
    { "id": 202, "name": "Ananya Gupta", "course": "B.Tech CSE", "marks": 88, "city": "Delhi" },
    { "id": 203, "name": "Rohan Malhotra", "course": "B.Tech IT", "marks": 85, "city": "Chandigarh" },
    { "id": 204, "name": "Sanya Kapoor", "course": "B.Tech AI & ML", "marks": 95, "city": "Mumbai" }
  ]
}
```

### `style.css`
```css
* { box-sizing: border-box; }
body {
    font-family: 'Segoe UI', system-ui, -apple-system, sans-serif;
    background: #f8fafc;
    color: #1e293b;
    margin: 0;
    padding: 30px 16px;
}
.container { max-width: 900px; margin: 0 auto; }
header { margin-bottom: 24px; }
h1 { color: #0f172a; margin: 0 0 6px 0; }
.subtitle { color: #64748b; margin: 0; font-size: 1rem; }
.card {
    background: #ffffff;
    border-radius: 10px;
    border: 1px solid #e2e8f0;
    padding: 24px;
    margin-bottom: 24px;
    box-shadow: 0 2px 4px rgba(0,0,0,0.04);
}
h2 { margin-top: 0; color: #1e40af; font-size: 1.3rem; }
.demo-box {
    width: 100%;
    height: 90px;
    background: #3b82f6;
    color: white;
    font-weight: 600;
    display: flex;
    align-items: center;
    justify-content: center;
    border-radius: 8px;
    margin: 16px 0;
    transition: background 0.3s;
}
.demo-box.highlight {
    background: #e11d48 !important;
    box-shadow: 0 0 15px rgba(225, 29, 72, 0.5);
}
.btn-group { display: flex; gap: 8px; flex-wrap: wrap; margin-bottom: 16px; }
button {
    background: #0284c7;
    color: white;
    border: none;
    padding: 8px 14px;
    border-radius: 6px;
    font-size: 13px;
    font-weight: 500;
    cursor: pointer;
    transition: background 0.2s;
}
button:hover { background: #0369a1; }
.btn-primary { background: #2563eb; }
.btn-primary:hover { background: #1d4ed8; }
.btn-secondary { background: #059669; }
.btn-secondary:hover { background: #047857; }
.btn-danger { background: #dc2626; }
.btn-danger:hover { background: #b91c1c; }
.feedback {
    padding: 10px 14px;
    border-radius: 6px;
    background: #f1f5f9;
    font-size: 13px;
    margin-bottom: 16px;
    border-left: 4px solid #94a3b8;
}
.feedback.success { background: #f0fdf4; border-left-color: #22c55e; color: #15803d; }
.feedback.error { background: #fef2f2; border-left-color: #ef4444; color: #b91c1c; }
.feedback.loading { background: #eff6ff; border-left-color: #3b82f6; color: #1d4ed8; }
table { width: 100%; border-collapse: collapse; margin-top: 10px; font-size: 14px; }
th, td { padding: 10px 12px; border: 1px solid #e2e8f0; text-align: left; }
th { background: #f8fafc; color: #475569; font-weight: 600; }
tr:nth-child(even) { background: #f8fafc; }
```
