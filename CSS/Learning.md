# CSS Learning Handbook

Practical CSS notes collected from layout, debugging and visual-effect cheat sheets.

## Table of Contents

- [Basic CSS](#basic-css)

- [Layout Debugging](#layout-debugging)
- [Centering with CSS Grid](#centering-with-css-grid)
- [Background Blur with backdrop-filter](#background-blur-with-backdrop-filter)
- [CSS Filters and Dark-Mode Shortcuts](#css-filters-and-dark-mode-shortcuts)
- [Further Reading](#further-reading)

---

## Layout Debugging

A universal selector can temporarily add a visible outline or border to every element so you can see box boundaries and diagnose unexpected spacing or overflow.

Recommended debugging version:

```css
* {
  outline: 1px solid red;
}
```

The common cheat-sheet example uses a border:

```css
* {
  border: 2px solid red;
}
```

**Why prefer outline for debugging?**
- An outline does not take up layout space or change an element's box dimensions.
- A border is part of the box model and can affect sizing/layout unless box sizing is accounted for.
- The universal selector applies to every element, including nested elements, so the result can look busy.

Remove this debugging rule before production. For a smaller area, scope the selector to a container:

```css
.debug-layout,
.debug-layout * {
  outline: 1px solid rgb(255 0 0 / 45%);
}
```

Use browser DevTools' element inspector and layout overlays alongside visual outlines to investigate the actual cause of spacing issues.

## Centering with CSS Grid

For a single item that should be centered horizontally and vertically inside a container:

```css
.center {
  display: grid;
  place-items: center;
  min-height: 100vh;
}
```

- `display: grid` establishes a grid formatting context.
- `place-items: center` is shorthand for aligning grid items on both the block and inline axes (align-items and justify-items).
- `min-height: 100vh` gives the container at least the height of the viewport, so vertical centering has space to work.

HTML:

```html
<div class="center">
  <div class="card">Centered content</div>
</div>
```

For nested content or several items, use explicit grid rows/columns or Flexbox when those better match the layout. Remember that `place-items` aligns the grid items inside their grid areas; it does not itself create viewport height.

## Background Blur with backdrop-filter

`backdrop-filter` applies an effect to the pixels behind an element, rather than blurring the element's own text and content. It is commonly used for translucent cards, navigation bars and modal surfaces.

```css
.glass-card {
  background-color: rgb(255 255 255 / 22%);
  -webkit-backdrop-filter: blur(8px);
  backdrop-filter: blur(8px);
  border: 1px solid rgb(255 255 255 / 30%);
  border-radius: 16px;
}
```

**Important:**
- The element needs a transparent or partially transparent background so the filtered backdrop can be seen.
- `filter: blur(8px)` blurs the element itself, including its contents; `backdrop-filter: blur(8px)` affects the area behind it.
- Provide a readable fallback background and maintain sufficient text contrast when the effect is unavailable or disabled.
- Backdrop effects can have rendering cost, especially across large surfaces. Prefer smaller surfaces and test on target devices.

Current MDN documentation classifies `backdrop-filter` as Baseline 2024; older devices and browser versions may still lack support. See [MDN: backdrop-filter](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/backdrop-filter).

## CSS Filters and Dark-Mode Shortcuts

### invert()

The `invert()` filter changes the colors of the element to their inverse values.

```css
.inverted {
  filter: invert(1);
}
```

The value `invert(1)` or `invert(100%)` applies full inversion. A value of `invert(0)` applies none.

### Why invert() is not a complete dark-mode solution

Applying `filter: invert(1)` to a large container also affects its descendants, including images, logos, icons, video and other visual content. It can produce unnatural colors and contrast. Adding another inversion to selected images can partially compensate, but quickly becomes fragile.

The cheat-sheet technique is useful to recognize as a visual experiment, not as a production theme architecture.

### Prefer theme variables

Use CSS custom properties to define the colors for each theme:

```css
:root {
  color-scheme: light;
  --page-bg: #ffffff;
  --surface-bg: #f3f4f6;
  --text-color: #1f2937;
}

[data-theme="dark"] {
  color-scheme: dark;
  --page-bg: #111827;
  --surface-bg: #1f2937;
  --text-color: #f9fafb;
}

body {
  background: var(--page-bg);
  color: var(--text-color);
}

.card {
  background: var(--surface-bg);
}
```

To support the operating-system preference by default:

```css
@media (prefers-color-scheme: dark) {
  :root:not([data-theme="light"]) {
    color-scheme: dark;
    --page-bg: #111827;
    --surface-bg: #1f2937;
    --text-color: #f9fafb;
  }
}
```

An application can set or remove the `data-theme` attribute when the user chooses a theme. Explicit user preference should take precedence over the operating-system default.

### filter vs backdrop-filter

| Property | What is affected |
|---|---|
| `filter` | The element itself, including its contents and rendered descendants. |
| `backdrop-filter` | The pixels behind the element, visible through its transparent/semi-transparent areas. |

See [MDN: filter](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/filter) and [MDN: invert()](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Values/filter-function/invert).

## Further Reading

- [MDN: CSS Grid Layout](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_grid_layout)
- [MDN: place-items](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/place-items)
- [MDN: backdrop-filter](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/backdrop-filter)
- [MDN: filter](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/filter)


## Basic CSS

### Table of Contents

- [What is CSS?](#what-is-css)
- [Purpose of CSS](#purpose-of-css)
- [Ways to apply CSS](#ways-to-apply-css)
- [CSS rule syntax](#css-rule-syntax)
- [Applying multiple declarations](#applying-multiple-declarations)
- [Class selector vs ID selector](#class-selector-vs-id-selector)

### What is CSS?

**CSS (Cascading Style Sheets)** is a stylesheet language used to describe how HTML elements should look on a webpage. It controls presentation such as colours, fonts, spacing and layout.

- **HTML** defines the structure and content.
- **CSS** controls presentation.
- **JavaScript** adds behaviour and interactivity.

### Purpose of CSS

CSS separates presentation from document structure and gives developers control over the visual appearance of web pages.

Common responsibilities include:
- Colours, backgrounds and borders.
- Typography and text formatting.
- Spacing, sizing and alignment.
- Page layout and responsive presentation.

### Ways to apply CSS

CSS can be applied in three common ways.

#### 1. Inline CSS

Styles are written directly on an HTML element using its `style` attribute.

```html
<p style="color: red; font-size: 16px;">Inline styled text</p>
```

Use sparingly: inline styles are difficult to reuse and maintain, and have high author-origin specificity compared with normal stylesheet rules.

#### 2. Internal CSS

Styles are written inside a `<style>` element, usually in the document's `<head>`.

```html
<head>
  <style>
    p {
      color: blue;
    }
  </style>
</head>
<body>
  <p>Styled by an internal stylesheet</p>
</body>
```

An internal stylesheet applies to that HTML document.

#### 3. External CSS

Styles are stored in a separate `.css` file and linked using a `<link>` element.

**index.html**
```html
<head>
  <link rel="stylesheet" href="styles.css">
</head>
```

**styles.css**
```css
p {
  color: green;
}
```

External stylesheets can be reused across multiple HTML documents and are generally preferred for maintainable applications.

The PDF shows `rel="stylesheet"` and `type="text/css"`. The `rel` attribute identifies the relationship between the current document and the linked resource. For a CSS stylesheet, use `rel="stylesheet"`. In modern HTML, `type="text/css"` is optional because CSS is the default stylesheet language.

### CSS rule syntax

A CSS rule consists of a **selector** and a **declaration block**.

```css
p {
  color: blue;
  font-size: 16px;
}
```

- **Selector (`p`)**: identifies the HTML elements to style.
- **Declaration block (`{ ... }`)**: contains one or more declarations.
- **Property (`color`)**: identifies what aspect to change.
- **Value (`blue`)**: specifies the setting for the property.
- **Semicolon (`;`)**: separates declarations.

### Applying multiple declarations

Multiple CSS declarations can be applied to one element by placing them in the same rule and separating each declaration with a semicolon.

```css
.card {
  color: #222;
  background-color: #f5f5f5;
  padding: 16px;
  border: 1px solid #ddd;
}
```

The same element can also match multiple CSS rules. The cascade determines which declarations win based on origin, importance, cascade layer, specificity and source order.

### Class selector vs ID selector

| Class selector | ID selector |
|---|---|
| Starts with a dot, for example `.card`. | Starts with a hash, for example `#main`. |
| Can be reused on multiple elements. | An ID value should be unique within the document. |
| An element can have multiple classes. | An element should have only one ID value. |
| Class selectors have lower specificity than ID selectors. | ID selectors have higher specificity than class selectors. |

```html
<div id="main" class="card highlighted">Content</div>
<div class="card">Another card</div>
```

```css
.card {
  padding: 12px;
}

.highlighted {
  background: lightyellow;
}

#main {
  border: 1px solid black;
}
```

**Practical guidance:** Prefer classes for reusable styling. Use IDs for unique document identification, fragment targets or JavaScript hooks when appropriate; avoid relying on IDs for routine styling because their high specificity makes overrides harder.

### Interview quick checks

1. **What does CSS stand for?** Cascading Style Sheets.
2. **What is the purpose of CSS?** To control the presentation of HTML documents.
3. **How many common ways can CSS be applied?** Inline, internal and external.
4. **What does the `rel` attribute do in a stylesheet link?** It declares the relationship as a stylesheet.
5. **What are the two main parts of a CSS rule?** A selector and a declaration block.
6. **How do you write a class selector?** With a dot followed by the class name.
7. **How do you write an ID selector?** With a hash followed by the ID name.
8. **Can multiple elements share a class?** Yes.
9. **Should an ID be reused across elements?** No; IDs should be unique within a document.
10. **How do you apply multiple declarations?** Put them in one declaration block and separate them with semicolons.


## CSS Preprocessors: Sass

Sass is a CSS preprocessor that adds features such as variables, nesting, mixins and functions. Sass source is compiled into ordinary CSS that browsers can understand.

### Variables

Variables store reusable values such as colours, spacing and font sizes.

```scss
$primary-color: #2563eb;
$spacing: 16px;

.button {
  color: white;
  background: $primary-color;
  padding: $spacing;
}
```

### Nesting

Nesting groups related selectors. Keep nesting shallow so generated selectors remain easy to understand and do not become overly specific.

```scss
.card {
  padding: 16px;

  .title {
    font-weight: 700;
  }

  &:hover {
    box-shadow: 0 2px 8px #0002;
  }
}
```

The `&` refers to the parent selector.

### Mixins

Mixins package reusable style declarations and can accept parameters.

```scss
@mixin flex-center($gap: 8px) {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: $gap;
}

.toolbar {
  @include flex-center(12px);
}
```

### Sass vs CSS

- CSS is understood directly by browsers; Sass must be compiled to CSS.
- Sass adds authoring features such as variables, mixins and nesting.
- Sass does not replace CSS; the browser ultimately receives CSS.
- Modern CSS also supports native custom properties and nesting in current browsers, so use Sass where its build-time features add value.
