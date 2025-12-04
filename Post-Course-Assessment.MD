# **CSS 1-Day Crash Course – Post-Course Assessment**

**Instructions:** Answer all questions. This assessment checks your understanding of CSS concepts and your ability to apply them to HTML.

---

## **Section 1: Multiple Choice**

1. What does CSS stand for?
   a) Computer Style Sheets
   b) Cascading Style Sheets
   c) Creative Style Syntax
   d) Colorful Style Sheets

2. Which CSS property is used to change text color?
   a) `background-color`
   b) `color`
   c) `font-style`
   d) `text-color`

3. Which selector targets all elements with the class “highlight”?
   a) `#highlight`
   b) `.highlight`
   c) `highlight`
   d) `*highlight`

4. What CSS property is used to add space inside an element?
   a) margin
   b) padding
   c) border
   d) spacing

5. Which property is used to create a flexible layout?
   a) `display: grid;`
   b) `display: flex;`
   c) `position: relative;`
   d) `float: left;`

---

## **Section 2: True / False**

6. The `id` selector is written with a `#` symbol. (True / False)
7. Pseudo-classes like `:hover` can be used to create interactivity. (True / False)
8. Inline CSS is recommended for large projects. (True / False)
9. `box-sizing: border-box;` includes padding and border in the element’s width. (True / False)
10. The `::before` pseudo-element can insert content before an element. (True / False)

---

## **Section 3: Short Answer / Practical**

11. Write a CSS snippet to make all `<h1>` elements blue, bold, and centered.

12. Create a CSS rule for a button with:

* Green background
* White text
* Rounded corners
* Hover effect changing background to dark green

13. Write HTML + CSS to create a horizontal navigation menu with 3 links (`Home`, `About`, `Contact`) with hover color change.

14. Using flexbox, write CSS to place a sidebar (200px) next to a main content area taking the remaining width.

15. Explain why using external CSS is better than inline CSS for larger projects.

---

## **Section 4: Practical Project (Optional / Advanced)**

**Objective:** Combine all concepts to create a small webpage.

**Tasks:**

* Create a webpage with:

  * Header with navigation
  * Two content sections with text/images
  * Footer
  * Buttons with hover effects
* Style using:

  * Colors and backgrounds
  * Box model and spacing
  * Flexbox layout
  * Fonts and text alignment

**Assessment Criteria:**

* Correct use of selectors and properties
* Proper box model and spacing
* Functional layout using flexbox
* Creative styling with colors, fonts, and hover effects

---

## **Answer Key (Guideline)**

**Multiple Choice:**

1. b
2. b
3. b
4. b
5. b

**True / False:**
6. True
7. True
8. False
9. True
10. True

**Short Answer / Practical:**

11.

```css
h1 {
  color: blue;
  font-weight: bold;
  text-align: center;
}
```

12.

```css
button {
  background-color: green;
  color: white;
  border-radius: 5px;
  padding: 10px 20px;
}
button:hover {
  background-color: darkgreen;
}
```

13.

```html
<ul class="nav">
  <li><a href="#">Home</a></li>
  <li><a href="#">About</a></li>
  <li><a href="#">Contact</a></li>
</ul>
```

```css
.nav li {
  display: inline-block;
  margin-right: 10px;
}
.nav a {
  text-decoration: none;
  color: black;
}
.nav a:hover {
  color: blue;
}
```

14.

```css
.container {
  display: flex;
}
.sidebar {
  width: 200px;
  background-color: #f0f0f0;
}
.main {
  flex: 1;
  background-color: #fff;
}
```

15. **Answer example:** External CSS keeps code organized, allows reusability across multiple pages, and makes maintenance easier.

---

