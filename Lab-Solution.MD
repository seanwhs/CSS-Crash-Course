# **CSS 1-Day Crash Course – Lab Solutions**

---

## **Lab 1: Inline, Internal, and External CSS**

**HTML file (`index.html`):**

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>CSS Lab 1</title>

  <!-- Internal CSS -->
  <style>
    p {
      color: blue; /* Internal CSS makes all paragraphs blue */
    }
  </style>

  <!-- External CSS -->
  <link rel="stylesheet" href="style.css">
</head>
<body>

  <!-- Inline CSS -->
  <p style="color: red;">Hello, CSS!</p>

</body>
</html>
```

**External CSS (`style.css`):**

```css
p {
  font-family: Arial;
}
```

**Explanation:**

* Inline CSS overrides internal/external styles for the specific element.
* Internal CSS applies to all `<p>` tags in the HTML file.
* External CSS provides reusable styles and sets the font to Arial.

---

## **Lab 2: Selectors & Text Styling**

**HTML:**

```html
<p>Paragraph 1</p>
<p class="highlight">Paragraph 2</p>
<p id="important">Paragraph 3</p>
```

**CSS (`style.css` or internal):**

```css
/* Element selector */
p {
  color: green;
  font-family: Verdana;
  font-size: 16px;
  text-align: center;
}

/* Class selector */
.highlight {
  color: yellow;
}

/* ID selector */
#important {
  font-weight: bold;
  font-style: italic;
}
```

**Explanation:**

* Element selectors apply to all `<p>` elements.
* Class selector targets only elements with the `highlight` class.
* ID selector targets the element with `id="important"`.

---

## **Lab 3: Colors & Backgrounds**

**HTML:**

```html
<body>
  <header>Header Section</header>
  <div class="bg-image">Content with background image</div>
  <p class="hex">Hex color text</p>
  <p class="rgb">RGB color text</p>
  <p class="hsl">HSL color text</p>
</body>
```

**CSS:**

```css
body {
  background-color: lightgray;
}

.bg-image {
  background-image: url('example.jpg');
  height: 200px;
  background-size: cover;
}

header {
  background: linear-gradient(to right, #ff7e5f, #feb47b);
  padding: 20px;
  text-align: center;
}

.hex { color: #ff0000; }       /* Red using HEX */
.rgb { color: rgb(0, 128, 0); } /* Green using RGB */
.hsl { color: hsl(240, 100%, 50%); } /* Blue using HSL */
```

---

## **Lab 4: Box Model & Spacing**

**HTML:**

```html
<div class="box">
  This is a box with padding, border, and margin.
</div>
```

**CSS:**

```css
.box {
  padding: 20px;
  border: 2px solid black;
  margin: 30px;
  width: 200px;
  height: 100px;
  box-sizing: border-box;
}
```

**Explanation:**

* Padding: space inside the box
* Border: border thickness and style
* Margin: space outside the box
* `box-sizing: border-box` ensures width/height includes padding and border.

---

## **Lab 5: Layout & Flexbox**

**HTML:**

```html
<div class="container">
  <header>Header</header>
  <div class="main-content">Main Content</div>
  <aside class="sidebar">Sidebar</aside>
  <footer>Footer</footer>
</div>
```

**CSS:**

```css
.container {
  display: flex;
  flex-direction: column;
}

header, footer {
  background-color: #ccc;
  padding: 20px;
  text-align: center;
}

.main-content, .sidebar {
  display: flex;
  padding: 20px;
  margin: 10px;
  background-color: #eee;
}

.main-content {
  flex: 3;
}

.sidebar {
  flex: 1;
}

/* Flex container for main content + sidebar */
.container > .main-content, .container > .sidebar {
  display: flex;
  justify-content: center;
  align-items: center;
}
```

---

## **Lab 6: Lists, Links & Buttons**

**HTML:**

```html
<ul class="nav">
  <li><a href="#">Home</a></li>
  <li><a href="#">About</a></li>
  <li><a href="#">Contact</a></li>
</ul>

<button class="btn">Click Me</button>
```

**CSS:**

```css
.nav li {
  display: inline-block;
  padding: 10px 15px;
}

.nav li a {
  text-decoration: none;
  color: black;
}

.nav li a:hover {
  color: red;
}

.btn {
  background-color: blue;
  color: white;
  border: none;
  border-radius: 5px;
  padding: 10px 20px;
  cursor: pointer;
  transition: background-color 0.3s;
}

.btn:hover {
  background-color: darkblue;
}
```

---

## **Lab 7: Pseudo-classes, Pseudo-elements & Transitions**

**HTML:**

```html
<ul>
  <li>List item 1</li>
  <li>List item 2</li>
</ul>

<p class="section">First paragraph</p>
<p>Second paragraph</p>

<button class="hover-btn">Hover Me</button>
```

**CSS:**

```css
/* Pseudo-elements */
ul li::before {
  content: "★ ";
  color: orange;
}

/* Pseudo-class */
.section:first-child {
  font-weight: bold;
}

/* Transitions */
.hover-btn {
  background-color: green;
  color: white;
  padding: 10px 20px;
  border: none;
  transition: background-color 0.5s;
}

.hover-btn:hover {
  background-color: darkgreen;
}
```

---

## **Lab 8: Final Mini Project**

**HTML Skeleton:**

```html
<body>
  <header>
    <nav>
      <ul class="nav">
        <li><a href="#">Home</a></li>
        <li><a href="#">About</a></li>
        <li><a href="#">Contact</a></li>
      </ul>
    </nav>
  </header>

  <section class="content">
    <h2>About Me</h2>
    <p>This is a personal section with text and images.</p>
    <img src="profile.jpg" alt="Profile Image">
  </section>

  <aside class="sidebar">
    <h3>Sidebar</h3>
    <p>Additional info here.</p>
  </aside>

  <footer>
    <p>&copy; 2025 CSS Crash Course</p>
    <button class="btn">Subscribe</button>
  </footer>
</body>
```

**CSS (Example):**

```css
body {
  font-family: Arial, sans-serif;
  margin: 0;
  padding: 0;
  background-color: #f0f0f0;
}

header, footer {
  background-color: #333;
  color: white;
  padding: 15px;
  text-align: center;
}

.nav li {
  display: inline-block;
  margin: 0 10px;
}

.nav li a {
  color: white;
  text-decoration: none;
}

.nav li a:hover {
  color: yellow;
}

.content {
  background-color: white;
  padding: 20px;
  margin: 10px;
}

.sidebar {
  background-color: #ddd;
  padding: 15px;
  margin: 10px;
}

.btn {
  background-color: blue;
  color: white;
  padding: 10px 15px;
  border-radius: 5px;
  border: none;
  cursor: pointer;
  transition: background-color 0.3s;
}

.btn:hover {
  background-color: darkblue;
}

.content img {
  max-width: 100%;
  height: auto;
}

.content, .sidebar {
  display: flex;
  flex-direction: column;
}
```

**Tips for Final Project:**

* Combine all learned concepts: colors, fonts, spacing, flexbox, pseudo-elements, hover effects.
* Encourage creativity: gradients, images, transitions, and decorative symbols.

---

