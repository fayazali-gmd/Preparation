# JavaScript Coding Programs

This file records coding problems discussed during interview preparation.

## Table of Contents

- [Flatten a nested array](#flatten-a-nested-array)

---

## Flatten a nested array

**Interview prompt:** Flatten a nested array of arbitrary depth without using the built-in `flat()` method.

Input:

```js
const input = [1, [2, [3, 4], 5], [6, [7, 8]]];
```

Expected output:

```js
[1, 2, 3, 4, 5, 6, 7, 8]
```

### Recursive solution

```js
function flattenArray(input) {
  const result = [];

  function flatten(items) {
    for (const item of items) {
      if (Array.isArray(item)) {
        flatten(item);
      } else {
        result[result.length] = item;
      }
    }
  }

  flatten(input);
  return result;
}

const input = [1, [2, [3, 4], 5], [6, [7, 8]]];
console.log(flattenArray(input));
// [1, 2, 3, 4, 5, 6, 7, 8]
```

**How it works:**

1. Create one result array.
2. Iterate through each element.
3. When an element is an array, recursively process its elements.
4. Otherwise, append the element to the result.
5. Return the flattened result after traversal completes.

**Complexity:** For (n) total values across all nested levels, time complexity is (O(n)). The result requires (O(n)) output space; recursive call-stack usage depends on the maximum nesting depth (d), giving (O(d)) auxiliary stack space.

