# CSS Programs and Practice

Practical exercises and short interview-ready answers for CSS.

## Table of Contents

- [Basic CSS Practice](#basic-css-practice)

---

## Basic CSS Practice

### Exercise 1: Apply three types of CSS

**Task:** Create a small HTML page that demonstrates:
1. An inline style on one paragraph.
2. An internal stylesheet that styles a heading.
3. An external stylesheet that styles a second paragraph.

**Example solution**

**index.html**
```html
<!DOCTYPE html>
<html lang="en">
<head>
  <title>CSS Types</title>
  <link rel="stylesheet" href="styles.css">

  <style>
    h1 {
      color: blue;
    }
  </style>
</head>
<body>
  <h1>Learning CSS</h1>
  <p style="color: red;">This uses inline CSS.</p>
  <p class="external">This uses external CSS.</p>
</body>
</html>
```

**styles.css**
```css
.external {
  color: green;
}
```

**Interview answer:** CSS can be applied in three ways: inline using the `style` attribute, internal using a `<style>` element, and external using a separate CSS file linked with `<link>`.

### Exercise 2: Create and reuse a class

**Task:** Create two cards using the same `.card` class. Give both cards padding, a border and a background colour.

**Example solution**
```html
<div class="card">First card</div>
<div class="card">Second card</div>
```

```css
.card {
  padding: 16px;
  border: 1px solid #ccc;
  background-color: #f5f5f5;
  margin-bottom: 10px;
}
```

**Interview answer:** A class selector starts with a dot and can be reused on multiple HTML elements. It helps apply consistent styling without repeating CSS.

### Exercise 3: Use an ID selector

**Task:** Give one main container the ID `main` and apply a border using `#main`.

**Example solution**
```html
<div id="main">Main content</div>
```

```css
#main {
  border: 2px solid black;
  padding: 16px;
}
```

**Interview answer:** An ID selector starts with `#` and targets an element by its ID. An ID should be unique within an HTML document.

### Exercise 4: Combine declarations

**Task:** Style a button using one CSS rule with text colour, background colour, padding and border radius.

**Example solution**
```html
<button class="primary-button">Submit</button>
```

```css
.primary-button {
  color: white;
  background-color: blue;
  padding: 10px 16px;
  border-radius: 6px;
}
```

**Interview answer:** Multiple CSS declarations can be written inside one selector's declaration block. Each declaration contains a property and value and is separated by a semicolon.

### Exercise 5: Inspect selector specificity

**Task:** Create an element that matches both a class selector and an ID selector. Give the same property different values in both rules and observe which declaration wins.

**Example solution**
```html
<p id="message" class="note">Hello CSS</p>
```

```css
.note {
  color: green;
}

#message {
  color: red;
}
```

**Expected result:** The text is red because an ID selector has higher specificity than a class selector, assuming the declarations are in the same cascade context and no other cascade factors override them.

**Interview answer:** CSS specificity decides which matching selector's declaration takes precedence. An ID selector has higher specificity than a class selector, while a class selector has higher specificity than an element selector.

### Self-check – Short answers

**1. What is the difference between inline, internal and external CSS?**

Inline CSS is written in an element's `style` attribute, internal CSS is written inside a `<style>` tag, and external CSS is written in a separate `.css` file.

**2. What are selector, property and value in CSS?**

A selector chooses the HTML element, a property defines what to style, and a value defines how to style it.

**3. Why are classes preferred for reusable styling?**

A class can be applied to many elements, making styles reusable and easier to maintain.

**4. Why should IDs be unique?**

An ID identifies one specific element in a document. Reusing an ID can cause confusing behaviour with CSS, JavaScript and accessibility tools.
