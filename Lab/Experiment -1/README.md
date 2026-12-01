# Experiment -1: Basic HTML5 Portfolio & Assignment Page

**Course:** Backend Development Laboratory (CSFS3008P)  
**Author:** Ansh Tyagi  
**SAP ID:** 590014867  

---

## 1. Objective
To design and implement a portfolio and assignment showcase webpage demonstrating semantic **HTML5** elements (`<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<footer>`), structured lists, tables, multimedia tags, and HTML forms.

---

## 2. How to Run
1. Open `Experiment -1.html` in any modern web browser (or right-click in VS Code -> **Open with Live Server**).
2. Inspect the page structure using Browser DevTools (**F12**).

---

## 💻 Source Code

### `Experiment -1.html`
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta name="description" content="HTML5 Elements Demonstration">
    <meta name="keywords" content="HTML5, Semantic Tags, Forms, Multimedia">
    <meta name="author" content="Student">
    <title>HTML5 Elements Demo</title>
</head>

<body>

    <header>
        <h1>HTML5 Demonstration Page</h1>
        <nav>
            <a href="#home">Home</a> |
            <a href="#about">About</a> |
            <a href="#gallery">Gallery</a> |
            <a href="#contact">Contact</a>
        </nav>
    </header>

    <main>

        <section id="home">
            <h2>Introduction</h2>
            <p>This page demonstrates various HTML5 elements.</p>
        </section>

        <section id="about">
            <h2>Semantic Elements</h2>

            <article>
                <h3>Article Example</h3>
                <p>This is an article element.</p>
            </article>

            <aside>
                <h3>Aside</h3>
                <p>This is sidebar content using the aside element.</p>
            </aside>

            <figure>
                <img src="https://via.placeholder.com/300x150" alt="Sample Image">
                <figcaption>Figure with Caption</figcaption>
            </figure>
        </section>

        <section id="gallery">
            <h2>Lists</h2>

            <h3>Ordered List</h3>
            <ol>
                <li>HTML</li>
                <li>CSS</li>
                <li>JavaScript</li>
            </ol>

            <h3>Unordered List</h3>
            <ul>
                <li>Computer</li>
                <li>Laptop</li>
                <li>Mobile</li>
            </ul>

            <h3>Description List</h3>
            <dl>
                <dt>HTML</dt>
                <dd>HyperText Markup Language</dd>

                <dt>CSS</dt>
                <dd>Cascading Style Sheets</dd>
            </dl>

            <h2>Table</h2>

            <table border="1">
                <tr>
                    <th>Name</th>
                    <th>Course</th>
                    <th>Semester</th>
                </tr>
                <tr>
                    <td>John</td>
                    <td>B.Tech CSE</td>
                    <td>4</td>
                </tr>
                <tr>
                    <td>Rahul</td>
                    <td>BCA</td>
                    <td>2</td>
                </tr>
            </table>
        </section>

        <section id="contact">
            <h2>HTML5 Form</h2>

            <form>

                <label>Name:</label><br>
                <input type="text" placeholder="Enter Name" required><br><br>

                <label>Email:</label><br>
                <input type="email" placeholder="Enter Email"><br><br>

                <label>Password:</label><br>
                <input type="password"><br><br>

                <label>Age:</label><br>
                <input type="number" min="1" max="100"><br><br>

                <label>Phone:</label><br>
                <input type="tel"><br><br>

                <label>Website:</label><br>
                <input type="url"><br><br>

                <label>Date:</label><br>
                <input type="date"><br><br>

                <label>Time:</label><br>
                <input type="time"><br><br>

                <label>Color:</label><br>
                <input type="color"><br><br>

                <label>Range:</label><br>
                <input type="range"><br><br>

                <label>Gender:</label><br>
                <input type="radio" name="gender"> Male
                <input type="radio" name="gender"> Female
                <br><br>

                <label>Skills:</label><br>
                <input type="checkbox"> HTML
                <input type="checkbox"> CSS
                <input type="checkbox"> JavaScript
                <br><br>

                <label>Branch:</label><br>
                <select>
                    <option>CSE</option>
                    <option>ECE</option>
                    <option>ME</option>
                </select>
                <br><br>

                <label>Message:</label><br>
                <textarea rows="4" cols="40"></textarea>
                <br><br>

                <input type="submit" value="Submit">
                <input type="reset" value="Reset">

            </form>
        </section>

        <section>
            <h2>Audio</h2>
            <audio controls>
                <source src="sample.mp3" type="audio/mpeg">
                Your browser does not support audio.
            </audio>

            <h2>Video</h2>
            <video width="400" controls>
                <source src="sample.mp4" type="video/mp4">
                Your browser does not support video.
            </video>
        </section>

        <section>
            <h2>Progress and Meter</h2>

            <label>Progress:</label>
            <progress value="70" max="100"></progress>

            <br><br>

            <label>Disk Usage:</label>
            <meter value="0.6">60%</meter>
        </section>

        <section>
            <h2>Details and Summary</h2>

            <details>
                <summary>Click to Expand</summary>
                <p>This is hidden content using the details element.</p>
            </details>
        </section>

    </main>

    <footer>
        <p>&copy; 2026 HTML5 Practical Experiment</p>
    </footer>

</body>
</html>
```
