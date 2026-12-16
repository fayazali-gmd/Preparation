# JavaScript Coding Programs

This file records coding problems asked during interview preparation.

## Table of Contents

- [Flatten a nested array](#flatten-a-nested-array)

---

## Flatten a nested array

**Interviewer asked:**

Flatten the following nested array without using built-in functions. Use modern JavaScript syntax.

```js
const input = [1, [2, [3, 4], 5], [6, [7, 8]]];

console.log(flattenArray(input));

// Expected Output:
// [1, 2, 3, 4, 5, 6, 7, 8]
```

### Solution — recursion with modern ES syntax

```js
const flattenArray = (input) => {
  const result = [];

  const flatten = (items) => {
    for (let i = 0; i < items.length; i++) {
      const item = items[i];

      if (item instanceof Array) {
        flatten(item);
      } else {
        result[result.length] = item;
      }
    }
  };

  flatten(input);
  return result;
};

const input = [1, [2, [3, 4], 5], [6, [7, 8]]];

console.log(flattenArray(input));
// [1, 2, 3, 4, 5, 6, 7, 8]
```

**Built-in array helpers avoided:** `flat()`, `flatMap()`, `concat()`, `reduce()`, `map()` and `push()`. The solution uses indexed iteration and assigns directly at `result[result.length]`.

**Note:** `instanceof Array` is suitable for ordinary same-realm interview inputs. In cross-realm scenarios (for example, arrays created in another window or iframe), `Array.isArray()` is the more reliable check, but it is a built-in function.

### How to explain it to the interviewer

1. I use **recursion** because the input can contain arrays nested to an arbitrary depth.
2. I iterate through each element. If an element is an array, I recursively process it; otherwise, I append it to the result.
3. This performs a **depth-first traversal**: each nested array is completely processed before moving to the next sibling element.
4. The **base case** is reaching a non-array value, which is added to the result.

### Complexity analysis

- **Time complexity:** $O(n)$ — each value is visited once, where $n$ is the total number of values across all nesting levels.
- **Output space:** $O(n)$ — the flattened result contains all values.
- **Auxiliary space:** $O(d)$ — recursive call-stack space, where $d$ is the maximum nesting depth.

### Technical terms to stress

**Recursion**, **depth-first traversal (DFS)**, **base case**, **nested array**, **call stack**, **time complexity**, **auxiliary space**.
