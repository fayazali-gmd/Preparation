# CSS Revision Handbook

Quick reference for the CSS techniques collected so far.

## Table of Contents

- [Basic CSS](#basic-css)
- [Layout Debugging](#layout-debugging)

## Layout Debugging

```css
* {
  outline: 1px solid red;
}
```

- Shows element boundaries.
- Prefer `outline` over `border` because outline does not change box dimensions.
- Remove temporary debugging rules before production.

## Centering with CSS Grid

```css
.center {
  display: grid;
  place-items: center;
  min-height: 100vh;
}
```

- `display: grid`: creates a grid container.
- `place-items: center`: centers grid items on both axes.
- `min-height: 100vh`: gives the container at least viewport height.

## Background Blur

```css
.glass {
  background: rgb(255 255 255 / 22%);
  backdrop-filter: blur(8px);
}
```

- `backdrop-filter` affects the area behind the element.
- Use a transparent/semi-transparent background.
- `filter: blur()` affects the element itself, including its contents.
- Provide a readable fallback and test target browsers. MDN marks backdrop-filter Baseline 2024.

## Dark Mode

- `filter: invert(1)` inverts the element and its descendants; images and logos may look wrong.
- Treat inversion as a quick visual trick, not a full theme solution.
- Prefer CSS custom properties and a theme attribute/class.

## filter vs backdrop-filter

| Property | Effect |
|---|---|
| filter | Changes the element itself. |
| backdrop-filter | Changes pixels behind a translucent element. |



## Basic CSS

### Core definitions

- **CSS:** Cascading Style Sheets; describes the presentation of HTML documents.
- **Purpose:** Controls colours, fonts, spacing, borders, sizing and layout.
- **CSS rule:** A selector followed by a declaration block.
- **Declaration:** A property-value pair, usually ending with a semicolon.

### Three ways to apply CSS

| Type | Where it is written | Scope / use |
|---|---|---|
| Inline | HTML `style` attribute | One element; avoid for reusable styling. |
| Internal | `<style>` in the HTML document | That document. |
| External | Separate `.css` file linked with `<link rel="stylesheet">` | Reusable across documents; preferred for maintainability. |

### CSS syntax

```css
selector {
  property: value;
}
```

- Selector: chooses elements.
- Property: what to style.
- Value: how to style it.
- Semicolon: separates declarations.

### Class vs ID

| Class | ID |
|---|---|
| `.card` | `#main` |
| Reusable across elements | Unique within the document |
| Lower specificity | Higher specificity |
| Element can have multiple classes | One ID value per element |

### Quick interview answers

- **CSS stands for?** Cascading Style Sheets.
- **Why use CSS?** To separate presentation from HTML structure.
- **How to link external CSS?** `<link rel="stylesheet" href="styles.css">`.
- **What is `rel`?** It identifies the relationship of the linked resource.
- **How to apply several styles?** Put multiple property-value declarations in one rule, separated by semicolons.
- **Which selector is reusable?** Class selector.

### Related notes



## Sass — Quick Revision

- **Sass:** CSS preprocessor; compiles to standard CSS.
- **Variable:** Reusable value, e.g. `$primary: blue;`.
- **Nesting:** Groups related selectors inside a parent selector.
- **Parent selector (`&`):** Refers to the outer selector, useful for states such as `&:hover`.
- **Mixin:** Reusable group of declarations; include it with `@include`.
- **Why use Sass?** Helps organize and reuse styles in larger codebases.
- **Does the browser execute Sass?** No, Sass is compiled to CSS first.
