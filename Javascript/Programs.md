# JavaScript Coding Programs

This file records coding problems asked during interview preparation.

## Table of Contents

- [Likes](#likes)
- [Pangram](#pangram)
- [Flatten a nested array](#flatten-a-nested-array)

---

## Likes

**Problem:**

Given an array of names, return the correct likes message based on the number of people who liked a post.

\`\`\`js
function likes(names) {
  switch (names.length) {
    case 0:
      return "no one likes this";

    case 1:
      return \`\${names[0]} likes this\`;

    case 2:
      return \`\${names[0]} and \${names[1]} like this\`;

    case 3:
      return \`\${names[0]}, \${names[1]} and \${names[2]} like this\`;

    default:
      return \`\${names[0]}, \${names[1]} and \${names.length - 2} others like this\`;
  }
}

console.log(likes([])); // "no one likes this"
console.log(likes(["Peter"])); // "Peter likes this"
console.log(likes(["Jacob", "Alex"])); // "Jacob and Alex like this"
console.log(likes(["Max", "John", "Mark"])); // "Max, John and Mark like this"
console.log(likes(["Alex", "Jacob", "Mark", "Max"])); // "Alex, Jacob and 2 others like this"
\`\`\`

**How it works:**

1. The switch statement handles each supported number of names.
2. For zero to three names, the function formats the exact message.
3. For four or more names, it displays the first two names and calculates the remaining count with names.length - 2.
4. Each branch returns immediately.

**Complexity analysis:**

- **Time complexity:** O(k), where k is the length of the returned message, because the output string must be created.
- **Auxiliary space:** O(1) apart from the returned string.

**Technical terms to stress:** **switch statement**, **branching**, **template literals**, **string interpolation**, **edge cases**.

### How to explain it to the interviewer

“I branch on the array length. The first four cases have fixed message formats. For larger arrays, I include the first two names and calculate how many additional people liked the post using names.length - 2.”

---

## Pangram

**Problem:**

A pangram is a sentence that contains every letter of the English alphabet at least once. Detect whether a given string is a pangram. Ignore letter case, numbers and punctuation.

\`\`\`js
function isPangram(string) {
  return new Set(
    [...string.toLowerCase()].filter(
      char => char >= "a" && char <= "z"
    )
  ).size === 26;
}

console.log(isPangram("The quick brown fox jumps over the lazy dog")); // true
console.log(isPangram("Hello world")); // false
\`\`\`

**How it works:**

1. toLowerCase() makes the check case-insensitive.
2. Spread syntax converts the string into an array of characters.
3. filter() keeps only English letters from a to z, ignoring spaces, numbers and punctuation.
4. Set stores only unique letters, so repeated letters do not increase its size.
5. If the Set contains 26 unique letters, every letter from a to z is present.

**Why use Set?**

A Set automatically removes duplicates. For example:

\`\`\`js
const letters = new Set();

letters.add("a");
letters.add("a");
letters.add("b");

console.log(letters.size); // 2
// The Set contains only "a" and "b".
\`\`\`

**Complexity analysis:**

- **Time complexity:** O(n), where n is the input string length. The characters are processed to filter and collect unique letters.
- **Auxiliary space:** O(n) for the intermediate character arrays; the Set itself can contain at most 26 letters.

**Technical terms to stress:** **Set**, **uniqueness**, **spread syntax**, **filtering**, **case normalization**, **character validation**.

### How to explain it to the interviewer

“I normalize the input to lowercase, keep only English alphabetic characters, and insert them into a Set. Since a Set stores unique values, a size of 26 confirms that every alphabet letter occurs at least once.”

---

## Flatten a nested array

**Interviewer asked:**

Flatten the following nested array without using built-in functions. Use modern JavaScript syntax.

\`\`\`js
const input = [1, [2, [3, 4], 5], [6, [7, 8]]];

console.log(flattenArray(input));

// Expected Output:
// [1, 2, 3, 4, 5, 6, 7, 8]
\`\`\`

### Solution — recursion with modern ES syntax

\`\`\`js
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
\`\`\`

**Built-in array helpers avoided:** flat(), flatMap(), concat(), reduce(), map() and push(). The solution uses indexed iteration and assigns directly at result[result.length].

**Note:** instanceof Array is suitable for ordinary same-realm interview inputs. In cross-realm scenarios (for example, arrays created in another window or iframe), Array.isArray() is the more reliable check, but it is a built-in function.

### Alternative solution — recursive result composition

This is the recursive approach included in the uploaded notes. Each recursive call returns a flattened sub-array, which is then copied into the current result.

\`\`\`js
const flattenArray = (arr) => {
  const result = [];

  for (const item of arr) {
    if (Array.isArray(item)) {
      const nested = flattenArray(item);

      for (const value of nested) {
        result[result.length] = value;
      }
    } else {
      result[result.length] = item;
    }
  }

  return result;
};

const input = [1, [2, [3, 4], 5], [6, [7, 8]]];

console.log(flattenArray(input));
// [1, 2, 3, 4, 5, 6, 7, 8]
\`\`\`

### How to explain it to the interviewer

1. I use **recursion** because the input can contain arrays nested to an arbitrary depth.
2. I iterate through each element. If an element is an array, I recursively process it; otherwise, I append it to the result.
3. This performs a **depth-first traversal**: each nested array is completely processed before moving to the next sibling element.
4. The **base case** is reaching a non-array value, which is added to the result.

### Complexity analysis

- **Time complexity:** O(n) — each value is visited once, where n is the total number of values across all nesting levels.
- **Output space:** O(n) — the flattened result contains all values.
- **Auxiliary space:** O(d) for the accumulator-based recursive solution, where d is the maximum nesting depth. The alternative result-composition version also allocates intermediate arrays during recursion.

### Technical terms to stress

**Recursion**, **depth-first traversal (DFS)**, **base case**, **nested array**, **call stack**, **time complexity**, **auxiliary space**.
