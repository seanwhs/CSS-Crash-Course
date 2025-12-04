# **CSS 1-Day Crash Course – Slide Outline**

---

### **Slide 1: Title Slide**

* **Title:** CSS Crash Course – 1 Day
* **Subtitle:** Style Your Webpages Like a Pro
* **Presenter Name / Date**

---

### **Slide 2: What is CSS?**

* CSS = Cascading Style Sheets
* Purpose: Adds style and layout to HTML content
* Difference from HTML:

  * HTML = Structure
  * CSS = Appearance

---

### **Slide 3: Ways to Apply CSS**

* **Inline CSS:** `<p style="color: red;">Hello</p>`
* **Internal CSS:**

```html
<style>
  p { color: red; }
</style>
```

* **External CSS:**

```html
<link rel="stylesheet" href="style.css">
```

---

### **Slide 4: CSS Syntax**

* Structure:

```css
selector {
  property: value;
}
```

* Example:

```css
p {
  color: blue;
  font-size: 16px;
}
```

---

### **Slide 5: CSS Selectors**

* **Element Selector:** `p { ... }`
* **Class Selector:** `.classname { ... }`
* **ID Selector:** `#idname { ... }`
* **Grouping Selectors:** `h1, h2, h3 { ... }`

---

### **Slide 6: Colors & Backgrounds**

* Text color: `color: red;`
* Background color: `background-color: yellow;`
* Background image: `background-image: url('image.jpg');`
* Gradients: `linear-gradient(to right, red, yellow);`

---

### **Slide 7: Text Styling**

* Font family: `font-family`
* Font size: `font-size`
* Font weight: `font-weight`
* Text alignment: `text-align`
* Text decoration: `text-decoration`

---

### **Slide 8: Box Model**

* Components: Content, Padding, Border, Margin
* Example diagram with labeled parts
* CSS properties:

  * `padding`, `margin`, `border`, `width`, `height`

---

### **Slide 9: Layout & Positioning**

* Display: `block`, `inline`, `inline-block`, `none`
* Position: `static`, `relative`, `absolute`, `fixed`
* Flexbox:

```css
display: flex;
justify-content: center;
align-items: center;
```

---

### **Slide 10: Lists & Links**

* Lists: `list-style: none;`
* Horizontal menus: `display: inline-block;`
* Link states: `:link`, `:visited`, `:hover`, `:active`

---

### **Slide 11: Buttons Styling**

* Background color, padding, border radius
* Hover effects:

```css
button:hover {
  background-color: green;
}
```

---

### **Slide 12: Pseudo-classes & Pseudo-elements**

* Pseudo-classes: `:hover`, `:focus`, `:first-child`
* Pseudo-elements: `::before`, `::after`
* Example: Add decorative content with `::before`

---

### **Slide 13: Transitions & Animations**

* Smooth effects:

```css
transition: background-color 0.3s ease;
```

* Hover animations for buttons or links

---

### **Slide 14: Final Hands-On Project**

* Build a multi-section webpage with:

  * Header with navigation
  * Content sections with text/images
  * Footer
  * Buttons and links styled
* Apply colors, fonts, spacing, and layout

---

### **Slide 15: Best Practices**

* Keep CSS organized (external stylesheet recommended)
* Use semantic class and ID names
* Avoid inline styles for maintainability
* Test on multiple browsers

---

### **Slide 16: Resources**

* [MDN CSS Documentation](https://developer.mozilla.org/en-US/docs/Web/CSS)
* [W3Schools CSS Tutorial](https://www.w3schools.com/css/)
* [CSS-Tricks](https://css-tricks.com/)
* Practice platforms: CodePen, JSFiddle

---
