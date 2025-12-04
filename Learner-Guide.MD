# **CSS 1-Day Crash Course – Learner Guide**

**Objective:** Learn CSS basics and apply them to style HTML pages. By the end of the course, you will be able to create a visually appealing multi-section webpage.

---

## **1. What is CSS?**

* **CSS = Cascading Style Sheets**
* Purpose: Style HTML content (color, font, layout, spacing, etc.)
* **HTML vs CSS:**

  * HTML → structure
  * CSS → presentation

---

## **2. Ways to Include CSS**

1. **Inline CSS:** Directly in HTML tag

```html
<p style="color: red;">Hello World</p>
```

2. **Internal CSS:** Within `<style>` tag in `<head>`

```html
<style>
  p { color: blue; }
</style>
```

3. **External CSS:** Separate `.css` file linked in HTML

```html
<link rel="stylesheet" href="style.css">
```

---

## **3. CSS Syntax**

```css
selector {
  property: value;
}
```

* **Selector:** The HTML element you want to style (`p`, `.class`, `#id`)
* **Property:** What you want to change (`color`, `font-size`)
* **Value:** The setting for that property (`red`, `16px`)

**Example:**

```css
p {
  color: green;
  font-size: 18px;
}
```

---

## **4. Selectors**

* **Element Selector:** `p { ... }`
* **Class Selector:** `.classname { ... }`
* **ID Selector:** `#idname { ... }`
* **Grouping Selectors:** `h1, h2, h3 { ... }`

---

## **5. Colors & Backgrounds**

* **Colors:** Named, HEX, RGB, HSL

```css
color: red;
color: #FF0000;
color: rgb(255,0,0);
color: hsl(0, 100%, 50%);
```

* **Backgrounds:**

```css
background-color: yellow;
background-image: url('image.jpg');
background-repeat: no-repeat;
background-size: cover;
```

* **Gradients:**

```css
background: linear-gradient(to right, red, yellow);
```

---

## **6. Text Styling**

```css
font-family: Arial, sans-serif;
font-size: 16px;
font-weight: bold;
text-align: center;
text-decoration: underline;
color: blue;
```

---

## **7. Box Model**

* Every element is a box: **Content → Padding → Border → Margin**
* **Properties:**

  * `width`, `height`
  * `padding` (inside spacing)
  * `border`
  * `margin` (outside spacing)

**Tip:** Use `box-sizing: border-box;` to include padding and border in total width.

---

## **8. Layout & Positioning**

* **Display:**

  * `block`, `inline`, `inline-block`, `none`
* **Positioning:**

  * `static`, `relative`, `absolute`, `fixed`
* **Flexbox Basics:**

```css
display: flex;
justify-content: center;
align-items: center;
```

---

## **9. Lists, Links & Buttons**

* **Lists:**

```css
ul { list-style: none; }
li { display: inline-block; margin-right: 10px; }
```

* **Links:**

```css
a { color: blue; text-decoration: none; }
a:hover { color: red; }
```

* **Buttons:**

```css
button {
  background-color: green;
  color: white;
  padding: 10px 20px;
  border-radius: 5px;
}
button:hover { background-color: darkgreen; }
```

---

## **10. Pseudo-classes & Pseudo-elements**

* **Pseudo-classes:**

  * `:hover`, `:focus`, `:first-child`
* **Pseudo-elements:**

  * `::before`, `::after`

**Example:**

```css
button:hover {
  background-color: red;
}
p::before {
  content: "★ ";
}
```

---

## **11. Transitions & Animations**

* Smooth effects on hover or changes

```css
transition: background-color 0.3s ease;
```

---

## **12. Hands-On Mini Project**

**Build a small webpage including:**

* Header with navigation
* Content sections with text/images
* Footer
* Styled buttons and links
* Apply colors, fonts, spacing, and layout

**Tips:**

* Use external CSS for clean code
* Experiment with different colors, fonts, and spacing
* Test layout in browser and adjust flexbox or margins as needed

---

## **13. Best Practices**

* Keep CSS organized using external files
* Use semantic class and ID names
* Avoid inline styles for maintainability
* Test on multiple browsers
* Comment your CSS for clarity:

```css
/* Header styles */
header { background-color: #f0f0f0; }
```

---

## **14. Resources**

* [MDN CSS](https://developer.mozilla.org/en-US/docs/Web/CSS)
* [W3Schools CSS](https://www.w3schools.com/css/)
* [CSS-Tricks](https://css-tricks.com/)
* Practice platforms: CodePen, JSFiddle

---

