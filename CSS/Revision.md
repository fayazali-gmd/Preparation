# CSS Revision Handbook

Quick reference for the CSS techniques collected so far.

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

