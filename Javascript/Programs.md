# JavaScript Coding Programs

This file records coding problems asked during interview preparation.

## Table of Contents

### Existing problems
- [Likes](#likes)
- [Pangram](#pangram)
- [Flatten a nested array — recursion](#flatten-a-nested-array)
- [Flatten a nested array — iterative stack](#iterative-flatten-using-a-stack)

### Output and runtime puzzles
- [JavaScript output puzzles](#javascript-output-puzzles)
- [Timers, var and let closures](#timers-var-and-let-closures)
- [Event loop output order](#event-loop-output-order)
- [Promise and async/await output order](#promise-and-asyncawait-output-order)

### Array method practice
- [Implement a stack using push and pop](#implement-a-stack-using-push-and-pop)
- [Join strings with a separator](#join-strings-with-a-separator)
- [Implement a queue using unshift and pop](#implement-a-queue-using-unshift-and-pop)
- [Slice and concatenate arrays](#slice-and-concatenate-arrays)
- [Reverse then sort numbers](#reverse-then-sort-numbers)
- [Double values and filter results](#double-values-and-filter-results)
- [Sum an array using reduce](#sum-an-array-using-reduce)
- [Find a string by prefix or substring](#find-a-string-by-prefix-or-substring)
- [Check whether an array includes a value](#check-whether-an-array-includes-a-value)
- [Print people using forEach](#print-people-using-foreach)

### Arrays, strings and collections
- [Generate all contiguous subarrays](#generate-all-contiguous-subarrays)
- [Count character frequency](#count-character-frequency)
- [Extract numbers from a nested array](#extract-numbers-from-a-nested-array)
- [Check whether two strings are anagrams](#check-whether-two-strings-are-anagrams)
- [Insert an item with splice](#insert-an-item-with-splice)
- [slice vs splice](#slice-vs-splice)
- [Reverse a string](#reverse-a-string)
- [Find the maximum number](#find-the-maximum-number)
- [Slice and concatenate arrays](#slice-and-concatenate-arrays)
- [Merge arrays and ignore placeholder zeroes](#merge-arrays-and-ignore-placeholder-zeroes)
- [Remove duplicate objects by ID](#remove-duplicate-objects-by-id)
- [Remove duplicate values from an array](#remove-duplicate-values-from-an-array)
- [Reverse each word without reverse](#reverse-each-word-without-reverse)
- [Remove duplicate characters](#remove-duplicate-characters)
- [Merge sorted arrays in place](#merge-sorted-arrays-in-place)
- [Find the first repeating character](#find-the-first-repeating-character)
- [Sum values without an explicit loop](#sum-values-without-an-explicit-loop)
- [Infinite sum with currying](#infinite-sum-with-currying)

### Core algorithms: sorting, number theory and strings
- [Bubble sort](#bubble-sort)
- [Greatest common divisor (GCD / HCF)](#greatest-common-divisor-gcd--hcf)
- [Least common multiple (LCM)](#least-common-multiple-lcm)
- [Reverse an integer](#reverse-an-integer)
- [Check whether a string is a palindrome](#check-whether-a-string-is-a-palindrome)
- [Check whether a number is prime](#check-whether-a-number-is-prime)
- [Generate prime numbers in a range](#generate-prime-numbers-in-a-range)

### Function fundamentals
- [Calculate rectangle area](#calculate-rectangle-area)
- [Convert Celsius to Fahrenheit](#convert-celsius-to-fahrenheit)
- [Check whether a number is even](#check-whether-a-number-is-even)

### Functions and polyfills
- [Implement Array.prototype.map](#implement-arrayprototypemap)
- [Implement Array.prototype.filter](#implement-arrayprototypefilter)
- [Implement Array.prototype.reduce](#implement-arrayprototypereduce)
- [Polyfill Array.prototype.includes](#polyfill-arrayprototypeincludes)

### Async and browser event patterns
- [Debounce input handling](#debounce-input-handling)
- [Throttle scroll handling](#throttle-scroll-handling)
- [Sequence async tasks with callbacks, Promises and async/await](#sequence-async-tasks-with-callbacks-promises-and-asyncawait)

### Objects, browser and application tasks
- [Build purchase summaries](#build-purchase-summaries)
- [Shallow copy vs deep copy](#shallow-copy-vs-deep-copy)
- [Align five divs without Flexbox or Grid](#align-five-divs-without-flexbox-or-grid)
- [Implement a stopwatch](#implement-a-stopwatch)
- [Build an optimized To-do list](#build-an-optimized-to-do-list)

---

## Likes

**Problem:**

Given an array of names, return the correct likes message based on the number of people who liked a post.

```js
function likes(names) {
  switch (names.length) {
    case 0:
      return "no one likes this";

    case 1:
      return `${names[0]} likes this`;

    case 2:
      return `${names[0]} and ${names[1]} like this`;

    case 3:
      return `${names[0]}, ${names[1]} and ${names[2]} like this`;

    default:
      return `${names[0]}, ${names[1]} and ${names.length - 2} others like this`;
  }
}

console.log(likes([])); // "no one likes this"
console.log(likes(["Peter"])); // "Peter likes this"
console.log(likes(["Jacob", "Alex"])); // "Jacob and Alex like this"
console.log(likes(["Max", "John", "Mark"])); // "Max, John and Mark like this"
console.log(likes(["Alex", "Jacob", "Mark", "Max"])); // "Alex, Jacob and 2 others like this"
```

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

```js
function isPangram(string) {
  return new Set(
    [...string.toLowerCase()].filter(
      char => char >= "a" && char <= "z"
    )
  ).size === 26;
}

console.log(isPangram("The quick brown fox jumps over the lazy dog")); // true
console.log(isPangram("Hello world")); // false
```

**How it works:**

1. toLowerCase() makes the check case-insensitive.
2. Spread syntax converts the string into an array of characters.
3. filter() keeps only English letters from a to z, ignoring spaces, numbers and punctuation.
4. Set stores only unique letters, so repeated letters do not increase its size.
5. If the Set contains 26 unique letters, every letter from a to z is present.

**Why use Set?**

A Set automatically removes duplicates. For example:

```js
const letters = new Set();

letters.add("a");
letters.add("a");
letters.add("b");

console.log(letters.size); // 2
// The Set contains only "a" and "b".
```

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

**Built-in array helpers avoided:** flat(), flatMap(), concat(), reduce(), map() and push(). The solution uses indexed iteration and assigns directly at result[result.length].

**Note:** instanceof Array is suitable for ordinary same-realm interview inputs. In cross-realm scenarios (for example, arrays created in another window or iframe), Array.isArray() is the more reliable check, but it is a built-in function.

### Alternative solution — recursive result composition

This is the recursive approach included in the uploaded notes. Each recursive call returns a flattened sub-array, which is then copied into the current result.

```js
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
```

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


---

## JavaScript output puzzles

These short expressions test operator behavior, type coercion, equality and execution context.

### Chained relational comparisons

**Problem:** Predict the output.

```js
console.log(3 > 2 > 1); // false
console.log(3 > 2 && 2 > 1); // true
```

**Explanation:**

1. Relational operators are evaluated left to right: first, 3 > 2 produces true.
2. The second comparison is therefore true > 1.
3. In the numeric comparison, true converts to 1. The expression becomes 1 > 1, which is false.
4. Use two comparisons joined with && when you mean to check a descending chain.

### String concatenation followed by numeric coercion

```js
console.log(("10" + "1") - 1 === 100); // true
console.log("5" - 3); // 2
console.log("5" + 3); // "53"
console.log(true + true); // 2
```

**Explanation:** The plus operator concatenates when string operands are involved. The minus operator performs numeric conversion. Booleans convert to 1 or 0 in numeric contexts.

### Array and object coercion

```js
console.log([] + []); // ""
console.log({} + []); // "[object Object]"
```

Both operands are converted to primitive values for the addition operation. Arrays commonly stringify by joining their elements, so an empty array becomes an empty string. A plain object normally stringifies to "[object Object]".

**Parsing caveat:** At the start of a statement, bare {} can be parsed as a block rather than an object literal. In that particular statement context, {} + [] can behave like unary plus applied to an empty array and produce 0. Inside console.log(...), the braces are parsed as an object literal, producing the string shown above.

### Floating-point precision and NaN

```js
console.log(0.1 + 0.2 === 0.3); // false
console.log(NaN === NaN); // false
console.log(Number.isNaN(NaN)); // true
console.log(Object.is(NaN, NaN)); // true
```

**Explanation:**

- JavaScript Number uses IEEE 754 binary floating-point representation. Many decimal fractions cannot be represented exactly, so 0.1 + 0.2 produces a nearby value rather than exactly 0.3.
- Compare floating-point values using an application-appropriate tolerance, or use integer minor units for currency calculations.
- NaN is unequal to every value, including itself. Use Number.isNaN() to test specifically for NaN.

### Hoisting and the temporal dead zone

```js
a = 10;
var a;
console.log(a); // 10 in a non-strict classic script
```

A var declaration is hoisted and initialized to undefined, while the assignment remains where it appears. In a non-strict classic script, assigning to an undeclared name can also create a global property. That implicit-global behavior is not allowed in strict mode or ES modules.

```js
a = 10;
let a;
console.log(a);
```

This throws a ReferenceError: the lexical binding for a exists from the start of its scope, but it is uninitialized until the let declaration is evaluated. The assignment occurs inside the temporal dead zone. It is not a redeclaration SyntaxError.

**Interview terms:** left-to-right evaluation, coercion, primitive conversion, IEEE 754, NaN, hoisting, lexical binding, temporal dead zone.

---

## Timers, var and let closures

**Problem:** Explain why the two loops log different values.

### With var

```js
function createTimers() {
  for (var i = 0; i < 5; i++) {
    setTimeout(() => {
      console.log(i);
    }, 1000);
  }
}

createTimers();
// After the timers become runnable:
// 5
// 5
// 5
// 5
// 5
```

### With let

```js
function createTimers() {
  for (let i = 0; i < 5; i++) {
    setTimeout(() => {
      console.log(i);
    }, 1000);
  }
}

createTimers();
// After the timers become runnable:
// 0
// 1
// 2
// 3
// 4
```

**Explanation:**

- var is function-scoped. All callbacks close over the same i binding. By the time callbacks run, the loop has finished and i is 5.
- let is block-scoped and creates a distinct per-iteration binding for the loop variable. Each callback retains the value from its own iteration.
- setTimeout schedules callbacks; it does not run them immediately. The delay is a minimum scheduling threshold, not a promise of exact execution time.

**Technical terms:** lexical environment, closure, function scope, block scope, per-iteration binding, task queue.

---

## Implement a stack using push and pop

**Problem:** Implement a last-in, first-out (LIFO) stack with array \`push()\` and \`pop()\`.

\`\`\`js
function createStack() {
  const items = [];
  return {
    push(value) { return items.push(value); },
    pop() { return items.pop(); },
    peek() { return items[items.length - 1]; },
    isEmpty() { return items.length === 0; }
  };
}

const stack = createStack();
stack.push(10);
stack.push(20);
console.log(stack.pop());  // 20
console.log(stack.peek()); // 10
\`\`\`

**Complexity:** O(1) amortized time for push/pop; O(n) storage.

---

## Join strings with a separator

**Problem:** Join strings using a supplied separator.

\`\`\`js
function joinStrings(words, separator) {
  return words.join(separator);
}

console.log(joinStrings(["JavaScript", "Node", "React"], " | "));
// "JavaScript | Node | React"
\`\`\`

**Complexity:** O(n + L), where L is the output string length.

---

## Implement a queue using unshift and pop

**Problem:** Implement a first-in, first-out (FIFO) queue. Add items at the beginning with \`unshift()\` and remove the oldest item from the end with \`pop()\`.

\`\`\`js
function createQueue() {
  const items = [];
  return {
    enqueue(value) { return items.unshift(value); },
    dequeue() { return items.pop(); },
    isEmpty() { return items.length === 0; }
  };
}

const queue = createQueue();
queue.enqueue("A");
queue.enqueue("B");
console.log(queue.dequeue()); // "A"
console.log(queue.dequeue()); // "B"
\`\`\`

**Complexity:** O(n) per operation because elements may shift. For high-throughput queues, use a head index or deque.

---

## Slice and concatenate arrays

**Problem:** Slice from start (inclusive) to end (exclusive), then concatenate another array.

\`\`\`js
function sliceAndConcatArrays(values, start, end, extra) {
  return values.slice(start, end).concat(extra);
}

console.log(sliceAndConcatArrays([1, 2, 3, 4, 5], 1, 4, [6, 7]));
// [2, 3, 4, 6, 7]
\`\`\`

**Complexity:** O(k + m) time and space, where k is the slice length and m is the extra array length.

---

## Reverse then sort numbers

**Problem:** Reverse an array, then sort it in ascending numeric order.

\`\`\`js
function reverseThenSort(numbers) {
  return [...numbers].reverse().sort((a, b) => a - b);
}

console.log(reverseThenSort([3, 1, 2, 10])); // [1, 2, 3, 10]
\`\`\`

**Note:** The spread creates a shallow copy so the input is not mutated. The comparator is required for numeric sorting.

**Complexity:** O(n log n) time and O(n) space.

---

## Double values and filter results

**Problem:** Double each number, then keep only doubled values that are not greater than 10.

\`\`\`js
function doubleAndFilter(numbers) {
  return numbers
    .map(number => number * 2)
    .filter(number => number <= 10);
}

console.log(doubleAndFilter([1, 3, 5, 6, 8])); // [2, 6, 10]
\`\`\`

**Complexity:** O(n) time and O(n) space.

---

## Sum an array using reduce

**Problem:** Return the sum of all numbers.

\`\`\`js
function sumArray(numbers) {
  return numbers.reduce((total, current) => total + current, 0);
}

console.log(sumArray([1, 2, 3, 4, 5])); // 15
console.log(sumArray([])); // 0
\`\`\`

**Complexity:** O(n) time and O(1) auxiliary space.

---

## Find a string by prefix or substring

**Problem:** Return the index of the first string starting with a prefix. If none starts with it, return the index of the first string containing it anywhere. Return -1 if there is no match.

\`\`\`js
function findStringIndex(words, prefix) {
  const startsWithMatch = words.find(word => word.startsWith(prefix));

  if (startsWithMatch !== undefined) {
    return words.indexOf(startsWithMatch);
  }

  return words.findIndex(word => word.indexOf(prefix) !== -1);
}

console.log(findStringIndex(["JavaScript", "Node.js", "React"], "No")); // 1
console.log(findStringIndex(["JavaScript", "Node.js", "React"], "act")); // 2
console.log(findStringIndex(["JavaScript", "Node.js"], "xyz")); // -1
\`\`\`

**Note:** \`find()\` returns the matching string, so array \`indexOf()\` gets its position. The fallback uses string \`indexOf()\` to test for a substring.

**Complexity:** O(n × m) worst case, where n is the number of strings and m is the string length.

---

## Check whether an array includes a value

**Problem:** Return whether the array contains the requested value.

\`\`\`js
function containsValue(values, target) {
  return values.includes(target);
}

console.log(containsValue([1, 2, 3], 2)); // true
console.log(containsValue([1, 2, 3], 5)); // false
\`\`\`

**Complexity:** O(n) time and O(1) auxiliary space.

---

## Print people using forEach

**Problem:** Print each person's name and age.

\`\`\`js
function printPeople(people) {
  people.forEach(person => {
    console.log(\`\${person.name} is \${person.age} years old\`);
  });
}

printPeople([
  { name: "John", age: 28 },
  { name: "Sara", age: 25 }
]);
// John is 28 years old
// Sara is 25 years old
\`\`\`

**Remember:** \`forEach()\` is for side effects and returns \`undefined\`; it does not create a transformed array.

**Complexity:** O(n) time and O(1) auxiliary space, excluding output handling.

---

## Generate all contiguous subarrays

**Problem:** Given [1, 2, 3, 4], generate every non-empty contiguous subarray in original order.

**Expected output:**

```js
[
  [1], [1, 2], [1, 2, 3], [1, 2, 3, 4],
  [2], [2, 3], [2, 3, 4],
  [3], [3, 4],
  [4]
]
```

**Solution:**

```js
function getSubarrays(arr) {
  const result = [];

  for (let start = 0; start < arr.length; start++) {
    for (let end = start; end < arr.length; end++) {
      result.push(arr.slice(start, end + 1));
    }
  }

  return result;
}

console.log(getSubarrays([1, 2, 3, 4]));
```

**How it works:** The outer loop chooses a starting index. The inner loop extends the ending index from that start. slice() copies the range and excludes its second index, so end + 1 includes the current end element.

**Complexity:**

- Number of subarrays: n(n + 1) / 2, which is O(n²).
- Total time and total output space are O(n³) in the general case, because the result contains O(n²) subarrays with O(n) total copied elements in the largest ranges.
- Auxiliary space excluding the returned result is O(1), ignoring each temporary slice.

---

## Count character frequency

**Problem:** Count every non-space character in a string and return a JSON-formatted result.

**Input:** "this is super"

**Expected counts:** t: 1, h: 1, i: 2, s: 2, u: 1, p: 1, e: 1, r: 1.

**Solution:**

```js
function countCharacters(str) {
  const charCount = Object.create(null);

  for (const char of str) {
    if (char === " ") continue;

    charCount[char] = (charCount[char] ?? 0) + 1;
  }

  return JSON.stringify(charCount, null, 2);
}

console.log(countCharacters("this is super"));
```

**How it works:** for...of iterates Unicode code points. Object.create(null) creates a dictionary without Object.prototype, avoiding inherited property-name collisions. Nullish coalescing supplies zero for a character not yet counted.

**Complexity:** O(n) time and O(u) space, where n is the input length and u is the number of distinct non-space characters.

---

## Extract numbers from a nested array

**Problem:** Flatten nested arrays and keep only values whose type is number.

```js
const input = [1, 2, 3, "5", {}, null, ["6", 7, ["9", 10]]];

const output = input
  .flat(Infinity)
  .filter(item => typeof item === "number");

console.log(output); // [1, 2, 3, 7, 10]
```

**Explanation:**

- flat(Infinity) flattens nested arrays at every depth.
- filter() keeps values whose typeof result is "number".
- Strings containing digits are still strings and are excluded. null and objects are also excluded.

**Important edge case:** typeof NaN is also "number". Add Number.isFinite(item) to the predicate when NaN and Infinity must be excluded.

**Complexity:** O(n) time and O(n) additional space for the flattened result, where n is the total number of elements across all nested arrays.

---

## Check whether two strings are anagrams

**Problem:** Determine whether two strings contain the same letters with the same frequencies, regardless of letter case and whitespace.

**Solution — normalized sorting:**

```js
function areAnagrams(str1, str2) {
  const normalize = value =>
    value.toLowerCase().replace(/\s/g, "").split("").sort().join("");

  return normalize(str1) === normalize(str2);
}

console.log(areAnagrams("AVCBTY", "YAVBTC")); // true
console.log(areAnagrams("listen", "silent")); // true
console.log(areAnagrams("hello", "world")); // false
```

**How it works:** Normalize both strings, sort their characters, and compare the resulting strings. Sorting makes order irrelevant while retaining repeated characters, so character frequencies must match.

**Complexity:** O(n log n) time for sorting and O(n) space for the normalized character arrays/strings.

**Interviewer note:** This version ignores whitespace and case but does not remove punctuation or normalize accented characters. Add those rules explicitly if the problem requires them.

---

## Insert an item with splice

**Problem:** Insert 4.5 between 4 and 5 without manually rebuilding the array.

```js
const numbers = [1, 2, 3, 4, 5];

numbers.splice(4, 0, 4.5);

console.log(numbers); // [1, 2, 3, 4, 4.5, 5]
```

**Syntax:** array.splice(startIndex, deleteCount, itemToAdd)

- startIndex is the insertion/removal position.
- deleteCount is the number of elements to remove. Use 0 for insertion only.
- itemToAdd is the value to insert.

**Complexity:** O(n) in the general case because following elements may need to be shifted. splice() mutates the original array.

---

## slice vs splice

Both methods work with array positions, but their behavior is different.

```js
const original = [1, 2, 3, 4, 5];

const copied = original.slice(3);
console.log(copied);   // [4, 5]
console.log(original); // [1, 2, 3, 4, 5]

const removed = original.splice(3, 2);
console.log(removed);  // [4, 5]
console.log(original); // [1, 2, 3]
```

- slice(start, end) returns a shallow copy and does not mutate the source array. The end index is exclusive.
- splice(start, deleteCount, ...items) changes the source array and returns the removed elements.

**Interview terms:** non-mutating, mutating, shallow copy, exclusive end index.

---

## Build purchase summaries

**Problem:** For each user, calculate the total purchase amount and return a readable summary.

```js
const users = [
  {
    id: 1,
    name: "Alice",
    age: 30,
    purchases: [
      { item: "Book", price: 9.99 },
      { item: "Pen", price: 1.5 }
    ]
  },
  {
    id: 2,
    name: "Bob",
    age: 25,
    purchases: [
      { item: "Notebook", price: 5.25 },
      { item: "Pencil", price: 0.99 },
      { item: "Bag", price: 20 }
    ]
  }
];

const summaries = users.map(({ name, age, purchases = [] }) => {
  const total = purchases
    .reduce((sum, { price }) => sum + (price ?? 0), 0)
    .toFixed(2);

  return name + " (" + age + " years old) spent a total of $" + total;
});

console.log(summaries);
// [
//   "Alice (30 years old) spent a total of $11.49",
//   "Bob (25 years old) spent a total of $26.24"
// ]
```

**Features demonstrated:**

- Destructuring extracts name, age and purchases.
- A default value handles a missing purchases property.
- map() creates one summary per user.
- reduce() aggregates purchase prices.
- Nullish coalescing treats a missing/null price as zero.
- toFixed(2) formats the displayed total to two decimal places.

**Complexity:** O(p) time across all p purchase records, plus O(u) output storage for u users.

**Production note:** toFixed() formats a floating-point result; it is not a robust money arithmetic system. For financial calculations, use integer minor units or a decimal arithmetic library.

---

## Calculate rectangle area

**Problem:** Write a function that accepts width and height and returns the rectangle's area.

```js
function calculateRectangleArea(width, height) {
  return width * height;
}

console.log(calculateRectangleArea(5, 7)); // 35
console.log(calculateRectangleArea(4, 3)); // 12
```

**Logic:** Area = width × height.

**Complexity:** O(1) time and O(1) space.

---

## Convert Celsius to Fahrenheit

**Problem:** Convert a temperature in Celsius to Fahrenheit.

```js
function convertToFahrenheit(celsius) {
  return (celsius * 9 / 5) + 32;
}

console.log(convertToFahrenheit(20)); // 68
console.log(convertToFahrenheit(0));  // 32
console.log(convertToFahrenheit(-40)); // -40
```

**Formula:** Fahrenheit = (Celsius × 9 / 5) + 32.

**Complexity:** O(1) time and O(1) space.

---

## Check whether a number is even

**Problem:** Return `true` if a number is even; otherwise return `false`.

```js
function isEven(number) {
  return number % 2 === 0;
}

console.log(isEven(6));  // true
console.log(isEven(3));  // false
console.log(isEven(-4)); // true
```

**Logic:** An even integer has a remainder of zero when divided by 2.

**Complexity:** O(1) time and O(1) space.

---

## Reverse a string

**Problem:** Reverse "hello" to produce "olleh".

**Solution — concise built-in approach:**

```js
function reverseString(str) {
  return Array.from(str).reverse().join("");
}

console.log(reverseString("hello")); // "olleh"
```

Array.from() iterates code points, avoiding the common surrogate-pair split caused by str.split(""). This still does not preserve every user-perceived grapheme cluster, such as a letter combined with a separate accent mark.

**Complexity:** O(n) time and O(n) space.

---

## Find the maximum number

**Problem:** Return the largest value from an array.

**Concise solution:**

```js
function findMax(numbers) {
  if (numbers.length === 0) {
    throw new Error("Cannot find a maximum of an empty array");
  }

  return Math.max(...numbers);
}

console.log(findMax([3, 7, 2, 9])); // 9
```

**How it works:** Spread syntax passes array elements as individual arguments to Math.max().

**Complexity:** O(n) time. The spread operation creates an argument list; extremely large arrays can exceed the engine's argument-count limit.

**Large-array alternative:**

```js
function findMax(numbers) {
  if (numbers.length === 0) {
    throw new Error("Cannot find a maximum of an empty array");
  }

  return numbers.reduce((max, value) => value > max ? value : max);
}
```

---

## Slice and concatenate arrays

**Problem:** Extract elements from start (inclusive) to end (exclusive), then append another array.

```js
function sliceAndConcat(originalArray, start, end, additionalArray) {
  const slicedArray = originalArray.slice(start, end);
  return slicedArray.concat(additionalArray);
}

const result = sliceAndConcat(
  [1, 2, 3, 4, 5, 6, 7],
  2,
  5,
  [8, 9, 10]
);

console.log(result); // [3, 4, 5, 8, 9, 10]
```

slice() creates a shallow copy of the selected range; concat() returns a new combined array. Neither method mutates the original arrays.

**Complexity:** O(k + m) time and space, where k is the selected range length and m is the length of the additional array.

---

## Merge arrays and ignore placeholder zeroes

**Problem:** Combine two arrays, remove zero placeholders, and sort the remaining numeric values.

```js
const nums1 = [1, 2, 3, 0, 0, 0, 0];
const nums2 = [2, 5, 6, 7];

const combined = nums1
  .concat(nums2)
  .filter(value => value !== 0)
  .sort((a, b) => a - b);

console.log(combined); // [1, 2, 2, 3, 5, 6, 7]
```

**Important:** Concatenating and filtering alone does not sort the result. The numeric comparator (a, b) => a - b is needed because the default sort compares values as strings.

**Complexity:** O(n log n) time due to sorting and O(n) additional space.

**Assumption:** Zero is a placeholder, not a valid data value. If zero is valid input, use explicit valid-element counts or a different placeholder representation.

---

## Remove duplicate objects by ID

**Problem:** Keep the last object for each id, then sort the remaining objects by id.

```js
const inputArray = [
  { id: 3, name: "Alice" },
  { id: 1, name: "Bob" },
  { id: 2, name: "Charlie" },
  { id: 1, name: "David" },
  { id: 3, name: "Eva" }
];

const byId = new Map(
  inputArray.map(item => [item.id, item])
);

const result = [...byId.values()]
  .sort((a, b) => a.id - b.id);

console.log(result);
// [
//   { id: 1, name: "David" },
//   { id: 2, name: "Charlie" },
//   { id: 3, name: "Eva" }
// ]
```

**How it works:** Map keys are unique. Setting a key again replaces its value, so the last object for each id is retained. Map preserves key insertion order, but the final sort establishes ascending id order.

**To keep the first occurrence instead:** Only insert when the Map does not already contain the id.

**Complexity:** O(n) expected time to build the Map plus O(u log u) to sort u unique objects; O(u) space.

---

## Remove duplicate values from an array

**Problem:** Remove repeated primitive values from an array while preserving the order of their first occurrences.

**Input:**

```js
const array = [1, 3, 2, 3, 2, 1, true, false, true, "Ayush", 2, 3];
```

**Expected output:**

```js
[1, 3, 2, true, false, "Ayush"]
```

### Solution — Set and spread

```js
function removeDuplicates(array) {
  return [...new Set(array)];
}

const values = [1, 3, 2, 3, 2, 1, true, false, true, "Ayush", 2, 3];

console.log(removeDuplicates(values));
// [1, 3, 2, true, false, "Ayush"]
```

**How it works:**
1. Set stores each unique value once.
2. The Set preserves insertion order.
3. Spread syntax converts the Set back into an array.

**Complexity:** O(n) expected time and O(u) additional space, where n is the input length and u is the number of unique values.

**Important:** This removes repeated primitive values and repeated references. It does not merge separate objects that happen to have identical properties.

## Reverse each word without reverse

**Problem:** Reverse every word in a sentence, but do not use the built-in reverse() method.

**Input:** "one two three four five"

**Expected output:** "eno owt eerht ruof evif"

```js
function reverseWords(sentence) {
  const words = sentence.split(" ");

  const reversedWords = words.map(word => {
    let reversedWord = "";

    for (let i = word.length - 1; i >= 0; i--) {
      reversedWord += word[i];
    }

    return reversedWord;
  });

  return reversedWords.join(" ");
}

const input = "one two three four five";
console.log(reverseWords(input)); // "eno owt eerht ruof evif"
```

**How it works:** Split the sentence into words, traverse each word backward using an index, and join the transformed words with spaces. The built-in reverse() is not used.

**Complexity:** O(n) time and O(n) space across all characters.

**Note:** This indexed implementation reverses UTF-16 code units. Use Array.from(word) and iterate its code points when the input may contain supplementary Unicode characters.

---

## Remove duplicate characters

**Problem:** Remove repeated characters while preserving the first occurrence and original order.

**Input:** "aabcdafd"

**Expected output:** "abcdf"

```js
function removeDuplicateChars(str) {
  const seen = new Set();
  let result = "";

  for (const char of str) {
    if (!seen.has(char)) {
      seen.add(char);
      result += char;
    }
  }

  return result;
}

console.log(removeDuplicateChars("aabcdafd")); // "abcdf"
```

**How it works:** Set tracks characters already encountered. The output is appended only the first time each character appears. Set preserves insertion order, although this solution uses it only for membership checks.

**Complexity:** O(n) expected time and O(u) space, where u is the number of unique characters.

---

## Merge sorted arrays in place

**Problem:** Given two sorted arrays, merge the second into the first. The first array has enough trailing capacity to hold all values. Do not allocate a third result array.

```js
function merge(num1, m, num2, n) {
  let i = m - 1;
  let j = n - 1;
  let k = m + n - 1;

  while (i >= 0 && j >= 0) {
    if (num1[i] > num2[j]) {
      num1[k] = num1[i];
      i--;
    } else {
      num1[k] = num2[j];
      j--;
    }

    k--;
  }

  while (j >= 0) {
    num1[k] = num2[j];
    j--;
    k--;
  }
}

const nums1 = [1, 2, 3, 0, 0, 0];
const nums2 = [2, 5, 6];

merge(nums1, 3, nums2, 3);
console.log(nums1); // [1, 2, 2, 3, 5, 6]
```

**How it works:**

1. i points to the last valid element in num1.
2. j points to the last element in num2.
3. k points to the final available position in num1.
4. Compare from right to left and write the larger value at k. This avoids overwriting values in num1 that have not yet been processed.
5. If num2 still has values, copy them. Remaining values in num1 are already correctly positioned.

**Complexity:** O(m + n) time and O(1) auxiliary space. The merge mutates num1.

---

## Iterative flatten using a stack

**Problem:** Flatten a nested array without Array.flat() and without recursion.

**Input:** [1, 2, 3, [4, 5, 6, [7, 8, [10, 11]]], 9]

**Expected output:** [1, 2, 3, 4, 5, 6, 7, 8, 10, 11, 9]

```js
function flattenIterative(arr) {
  const result = [];
  const stack = [...arr];

  while (stack.length > 0) {
    const value = stack.pop();

    if (Array.isArray(value)) {
      // Push from right to left so the stack processes left to right.
      for (let i = value.length - 1; i >= 0; i--) {
        stack.push(value[i]);
      }
    } else {
      result.push(value);
    }
  }

  return result;
}

console.log(flattenIterative([1, 2, 3, [4, 5, 6, [7, 8, [10, 11]]], 9]));
// [1, 2, 3, 4, 5, 6, 7, 8, 10, 11, 9]
```

**How it works:** A stack is last-in, first-out. When an array is popped, its elements are pushed in reverse order so that the leftmost element is processed next. This preserves the original traversal order without recursion or a final reverse().

**Complexity:** O(n) time and O(n) worst-case auxiliary space, where n is the total number of values.

**Why use this approach?** It avoids consuming the JavaScript call stack at deep nesting levels. It also avoids spreading a large nested array into push(), which can exceed argument limits.

---

## Align five divs without Flexbox or Grid

**Problem:** Display five div elements in one horizontal row without Flexbox, Grid, margin or padding. Use display: inline-block.

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <style>
    .container {
      font-size: 0; /* Removes whitespace gaps between inline-block elements. */
    }

    .box {
      display: inline-block;
      width: 100px;
      height: 100px;
      background: steelblue;
      color: white;
      font-size: 16px;
      text-align: center;
      line-height: 100px;
    }
  </style>
</head>
<body>
  <div class="container">
    <div class="box">1</div>
    <div class="box">2</div>
    <div class="box">3</div>
    <div class="box">4</div>
    <div class="box">5</div>
  </div>
</body>
</html>
```

**Explanation:** inline-block elements flow horizontally like inline content while still accepting width and height. HTML whitespace between them can create visible gaps; setting the parent's font-size to zero removes those text-space gaps, and the child's font-size restores readable text.

**Trade-off:** inline-block participates in inline formatting and can wrap when there is insufficient width. Flexbox or Grid is generally preferable in production layouts, but this solution meets the stated constraint.

---

## Sum values without an explicit loop

**Problem:** Calculate the sum of all numeric elements without writing a for or while loop.

**Solution — reduce():**

```js
function sum(arr) {
  return arr.reduce((total, num) => total + num, 0);
}

console.log(sum([1, 2, 3, 4, 5])); // 15
console.log(sum([])); // 0
```

**Alternative — recursion with an index:**

```js
function sumRecursive(arr, index = 0) {
  if (index >= arr.length) return 0;

  return arr[index] + sumRecursive(arr, index + 1);
}

console.log(sumRecursive([1, 2, 3, 4, 5])); // 15
```

**Complexity:**

- reduce(): O(n) time and O(1) auxiliary space for this accumulator operation.
- Recursive version: O(n) time and O(n) call-stack space.

**Interview point:** reduce() is a declarative aggregation method. Recursion demonstrates a base case and progress toward that base case, but very large arrays can cause call-stack exhaustion.

---

## Shallow copy vs deep copy

**Problem:** Demonstrate why changing a nested property in a shallow copy also changes the original object, and show how to create an independent deep copy.

### Shallow copy

```js
const original = { a: 1, b: { c: 2 } };
const shallow = { ...original };

shallow.b.c = 10;

console.log(original.b.c); // 10
```

The spread syntax creates a new outer object, but the nested object at b is still the same referenced object.

### Deep copy

```js
const original = { a: 1, b: { c: 2 } };
const deep = structuredClone(original);

deep.b.c = 10;

console.log(original.b.c); // 2
console.log(deep.b.c); // 10
```

structuredClone() recursively clones supported data types and preserves independent nested object structures.

**JSON alternative and its limitations:**

```js
const deep = JSON.parse(JSON.stringify(original));
```

The JSON technique works only for JSON-compatible data. It does not preserve values such as undefined, functions, symbols, Map or Set; Date values become strings, and circular references and BigInt cause errors. structuredClone() supports more built-in data types, but it cannot clone every possible JavaScript value (for example, functions).

**Interview terms:** reference identity, shallow copy, deep copy, nested references, structured cloning, serialization.

---

## Event loop output order

**Problem:** Predict the output.

```js
console.log("1");

setTimeout(() => {
  console.log("2");
}, 0);

Promise.resolve().then(() => {
  console.log("3");
});

console.log("4");
```

**Output:**

```text
1
4
3
2
```

**Execution sequence:**

1. Synchronous statements run first, so 1 is printed.
2. setTimeout schedules a timer task.
3. Promise.then queues a microtask.
4. The remaining synchronous statement prints 4.
5. After the current task completes, the microtask queue is drained, so 3 is printed.
6. The timer callback runs in a later task, printing 2.

**Interview terms:** call stack, current task, microtask queue, timer task, event loop.

---

## Promise and async/await output order

**Problem:** Predict the output when a Promise callback, an async function and a timer are scheduled together.

```js
console.log("A");

setTimeout(() => console.log("B"), 0);

Promise.resolve().then(() => console.log("C"));

(async function () {
  console.log("D");
  await null;
  console.log("E");
})();

console.log("F");
```

**Output:**

```text
A
D
F
C
E
B
```

**Step-by-step execution:**

1. A prints synchronously.
2. The timer callback is scheduled as a later task.
3. The Promise callback is queued as a microtask.
4. The async function starts immediately, so D prints. At await null, its continuation is queued as a microtask.
5. F prints synchronously.
6. Microtasks run in queue order: C was queued before the async continuation E.
7. The timer task runs afterward and prints B.

**Key point:** await pauses only the current async function. It does not block the JavaScript thread or stop unrelated synchronous code.

---

## Find the first repeating character

**Problem:** Return the first character whose second occurrence is encountered while scanning from left to right.

**Input:** "success"

**Expected output:** "c"

```js
function firstRepeatingChar(str) {
  const seen = new Set();

  for (const char of str) {
    if (seen.has(char)) {
      return char;
    }

    seen.add(char);
  }

  return null;
}

console.log(firstRepeatingChar("success")); // "c"
console.log(firstRepeatingChar("abc")); // null
```

**How it works:** Add each character to a Set. If the character is already present, it is the first repeat encountered during the scan.

**Complexity:** O(n) expected time and O(u) space, where u is the number of distinct characters.

---

## Implement a stopwatch

**Problem:** Implement start, stop and reset operations, with a live elapsed-time display.

```js
class Stopwatch {
  constructor(onTick = console.log) {
    this.startTime = 0;
    this.elapsed = 0;
    this.timer = null;
    this.onTick = onTick;
  }

  start() {
    if (this.timer !== null) return;

    this.startTime = Date.now() - this.elapsed;

    this.timer = setInterval(() => {
      this.elapsed = Date.now() - this.startTime;
      this.onTick((this.elapsed / 1000).toFixed(2) + "s");
    }, 100);
  }

  stop() {
    if (this.timer === null) return;

    clearInterval(this.timer);
    this.timer = null;
    this.elapsed = Date.now() - this.startTime;
  }

  reset() {
    this.stop();
    this.elapsed = 0;
    this.startTime = 0;
    this.onTick("0.00s");
  }
}

const stopwatch = new Stopwatch(value => console.log(value));

stopwatch.start();
setTimeout(() => stopwatch.stop(), 3000);
setTimeout(() => stopwatch.reset(), 4000);
```

**How it works:**

- start() records the start timestamp and starts an interval. Calling start() repeatedly does not create multiple intervals.
- stop() clears the interval and stores the elapsed duration.
- reset() stops the timer and sets the elapsed duration to zero.
- The elapsed value is calculated from timestamps rather than incrementing a counter, so delayed interval callbacks do not accumulate timing drift.

**Complexity:** O(1) work per timer tick and O(1) state.

**Production note:** Date.now() is wall-clock time and can be adjusted by the system clock. For measuring durations in production browser code, performance.now() is monotonic and is usually preferable.

---

## Build an optimized To-do list

**Problem:** Build a To-do list with add, toggle and remove operations. In React, reduce unnecessary child re-renders; in vanilla JavaScript, use event delegation and update only the affected DOM.

### React solution — reducer and memoized rows

```jsx
import React, {
  memo,
  useCallback,
  useMemo,
  useReducer,
  useState
} from "react";

const TodoItem = memo(function TodoItem({
  id,
  text,
  done,
  onToggle,
  onRemove
}) {
  return (
    <li>
      <label>
        <input
          type="checkbox"
          checked={done}
          onChange={() => onToggle(id)}
        />
        <span style={{
          textDecoration: done ? "line-through" : "none"
        }}>
          {text}
        </span>
      </label>
      <button onClick={() => onRemove(id)}>Remove</button>
    </li>
  );
});

function reducer(state, action) {
  switch (action.type) {
    case "add": {
      const text = action.text.trim();
      if (!text) return state;

      const id = state.nextId;

      return {
        nextId: id + 1,
        items: [...state.items, { id, text, done: false }]
      };
    }

    case "toggle":
      return {
        ...state,
        items: state.items.map(item =>
          item.id === action.id
            ? { ...item, done: !item.done }
            : item
        )
      };

    case "remove":
      return {
        ...state,
        items: state.items.filter(item => item.id !== action.id)
      };

    default:
      return state;
  }
}

export default function TodoApp() {
  const [state, dispatch] = useReducer(reducer, {
    nextId: 1,
    items: []
  });
  const [text, setText] = useState("");

  const onAdd = useCallback(() => {
    dispatch({ type: "add", text });
    setText("");
  }, [text]);

  const onToggle = useCallback(
    id => dispatch({ type: "toggle", id }),
    []
  );

  const onRemove = useCallback(
    id => dispatch({ type: "remove", id }),
    []
  );

  const counts = useMemo(() => {
    const total = state.items.length;
    const done = state.items.reduce(
      (count, item) => count + (item.done ? 1 : 0),
      0
    );

    return { total, done, left: total - done };
  }, [state.items]);

  return (
    <div>
      <h3>
        Todo ({counts.done}/{counts.total}) • Left: {counts.left}
      </h3>

      <input
        value={text}
        onChange={event => setText(event.target.value)}
        onKeyDown={event => {
          if (event.key === "Enter") onAdd();
        }}
        placeholder="Add task"
      />
      <button onClick={onAdd}>Add</button>

      <ul>
        {state.items.map(({ id, text, done }) => (
          <TodoItem
            key={id}
            id={id}
            text={text}
            done={done}
            onToggle={onToggle}
            onRemove={onRemove}
          />
        ))}
      </ul>
    </div>
  );
}
```

**Why this can reduce re-renders:**

- useReducer centralizes state transitions and keeps updates immutable.
- React.memo can skip rendering a row when its props are shallowly equal.
- useCallback keeps toggle/remove handler references stable across renders.
- useMemo caches the derived counts until the items array changes.
- Stable keys let React match list items across updates.

**Important:** Memoization is an optimization, not a guarantee that a component never renders. A row still re-renders when its own props change. Profile before adding more memoization.

### Vanilla JavaScript — event delegation

For a plain JavaScript implementation, attach one click handler to the list container rather than attaching separate handlers to every row. Use textContent to insert user-provided task text safely; do not interpolate untrusted input into innerHTML.

```html
<div>
  <h3 id="stats">Todo (0/0) • Left: 0</h3>
  <input id="input" placeholder="Add task" />
  <button id="add">Add</button>
  <ul id="list"></ul>
</div>

<script>
(() => {
  let nextId = 1;
  const items = [];

  const input = document.getElementById("input");
  const addButton = document.getElementById("add");
  const list = document.getElementById("list");
  const stats = document.getElementById("stats");

  function renderStats() {
    const total = items.length;
    const done = items.filter(item => item.done).length;

    stats.textContent =
      "Todo (" + done + "/" + total + ") • Left: " + (total - done);
  }

  function addItem(value) {
    const text = value.trim();
    if (!text) return;

    const item = { id: nextId++, text, done: false };
    items.push(item);

    const li = document.createElement("li");
    li.dataset.id = String(item.id);

    const label = document.createElement("label");
    const checkbox = document.createElement("input");
    checkbox.type = "checkbox";

    const span = document.createElement("span");
    span.textContent = text;

    const removeButton = document.createElement("button");
    removeButton.type = "button";
    removeButton.dataset.remove = "true";
    removeButton.textContent = "Remove";

    label.append(checkbox, span);
    li.append(label, removeButton);
    list.append(li);

    renderStats();
  }

  list.addEventListener("click", event => {
    const li = event.target.closest("li");
    if (!li || !list.contains(li)) return;

    const id = Number(li.dataset.id);
    const item = items.find(value => value.id === id);
    if (!item) return;

    if (event.target.matches('input[type="checkbox"]')) {
      item.done = event.target.checked;
      li.querySelector("span").style.textDecoration =
        item.done ? "line-through" : "none";
      renderStats();
    } else if (event.target.matches("button[data-remove]")) {
      const index = items.findIndex(value => value.id === id);
      items.splice(index, 1);
      li.remove();
      renderStats();
    }
  });

  addButton.addEventListener("click", () => {
    addItem(input.value);
    input.value = "";
    input.focus();
  });

  input.addEventListener("keydown", event => {
    if (event.key === "Enter") addButton.click();
  });

  renderStats();
})();
</script>
```

**Interview points:** event delegation, event bubbling, immutable state updates, referential equality, memoization, stable keys, DOM node updates, XSS-safe text insertion. For very large lists, mention list virtualization so only visible rows are rendered.

---

---

## Implement Array.prototype.map

**Problem:** Implement the behaviour of map() for arrays without calling the built-in map() method.

**Expected behaviour:** Return a new array containing the callback result for each present element. Preserve the source array and preserve empty slots in sparse arrays.

\`\`\`js
function myMap(array, callback, thisArg) {
  if (!Array.isArray(array)) {
    throw new TypeError("Expected an array");
  }

  if (typeof callback !== "function") {
    throw new TypeError("Callback must be a function");
  }

  const length = array.length;
  const result = new Array(length);

  for (let index = 0; index < length; index++) {
    // map skips holes in sparse arrays.
    if (index in array) {
      result[index] = callback.call(
        thisArg,
        array[index],
        index,
        array
      );
    }
  }

  return result;
}

const numbers = [1, 2, 3, 4];
const doubled = myMap(numbers, value => value * 2);

console.log(doubled); // [2, 4, 6, 8]
console.log(numbers); // [1, 2, 3, 4]

const sparse = [1, , 3];
const mappedSparse = myMap(sparse, value => value * 2);
console.log(mappedSparse); // [2, empty, 6]
\`\`\`

**How it works:**

1. Validate the array and callback.
2. Allocate a result array with the same length.
3. Visit each index and check whether the property exists using index in array.
4. Invoke the callback with the value, index and original array; use thisArg as the callback's this.
5. Store each callback result at the same index.

**Complexity:** O(n) time and O(n) output space.

**Important:** An empty array is valid input and returns an empty array. Sparse-array holes are skipped rather than converted into explicit undefined values.

---

## Implement Array.prototype.filter

**Problem:** Implement filter() without calling the built-in method. Keep an element only when the callback returns a truthy value.

\`\`\`js
function myFilter(array, callback, thisArg) {
  if (!Array.isArray(array)) {
    throw new TypeError("Expected an array");
  }

  if (typeof callback !== "function") {
    throw new TypeError("Callback must be a function");
  }

  const length = array.length;
  const result = [];

  for (let index = 0; index < length; index++) {
    // filter also skips holes in sparse arrays.
    if (
      index in array &&
      callback.call(thisArg, array[index], index, array)
    ) {
      result.push(array[index]);
    }
  }

  return result;
}

const numbers = [1, 2, 3, 4, 5];
const evens = myFilter(numbers, value => value % 2 === 0);

console.log(evens); // [2, 4]
console.log(numbers); // [1, 2, 3, 4, 5]

const sparse = [1, , 2, 3];
console.log(myFilter(sparse, value => value > 1)); // [2, 3]
\`\`\`

**How it works:**

1. Validate the array and callback.
2. Iterate through existing array indexes.
3. Call the predicate with the value, index and original array.
4. Append the original element to the result when the predicate is truthy.
5. Return a new array; the source array is not changed by this implementation.

**Complexity:** O(n) time and O(k) output space, where k is the number of elements that pass the predicate.

**Key difference from map:** map transforms every present element while preserving its index positions; filter selects original elements and returns a compact array.

---

## Implement Array.prototype.reduce

**Problem:** Implement reduce() without calling the built-in method. Support both an explicitly supplied initial value and the no-initial-value form.

\`\`\`js
function myReduce(array, callback, initialValue) {
  if (!Array.isArray(array)) {
    throw new TypeError("Expected an array");
  }

  if (typeof callback !== "function") {
    throw new TypeError("Callback must be a function");
  }

  const hasInitialValue = arguments.length >= 3;
  const length = array.length;
  let accumulator = initialValue;
  let index = 0;

  if (!hasInitialValue) {
    // Find the first present element; sparse holes are skipped.
    while (index < length && !(index in array)) {
      index++;
    }

    if (index >= length) {
      throw new TypeError(
        "Reduce of empty array with no initial value"
      );
    }

    accumulator = array[index];
    index++;
  }

  for (; index < length; index++) {
    if (index in array) {
      accumulator = callback(
        accumulator,
        array[index],
        index,
        array
      );
    }
  }

  return accumulator;
}

const numbers = [1, 2, 3, 4];

const total = myReduce(
  numbers,
  (accumulator, current) => accumulator + current,
  0
);

console.log(total); // 10

const product = myReduce(
  numbers,
  (accumulator, current) => accumulator * current
);

console.log(product); // 24

console.log(myReduce([], (acc, value) => acc + value, 0)); // 0
// myReduce([], (acc, value) => acc + value) throws TypeError.
\`\`\`

**How it works:**

1. Validate the input array and reducer callback.
2. Determine whether an initial value was actually supplied using arguments.length. An explicit undefined still counts as a supplied initial value.
3. If there is no initial value, find the first present array element and use it as the accumulator.
4. If the array has no present elements and no initial value, throw a TypeError.
5. Process each remaining present element and replace the accumulator with the callback result.

**Complexity:** O(n) time and O(1) auxiliary space, excluding the accumulator value created by the callback.

**Important interview details:**

- reduce() does not return an array by default; the callback determines the accumulator's type.
- Without an initial value, the first present array element becomes the accumulator and is not passed to the callback.
- Sparse holes are skipped.
- arguments.length is used instead of checking whether initialValue !== undefined, because callers can explicitly pass undefined.

---

## Polyfill Array.prototype.includes

**Problem:** Add a fallback for Array.prototype.includes() when the target runtime does not support it.

A polyfill should approximate the standard method's important semantics: it compares using **SameValueZero** (so NaN matches NaN), accepts a starting index, handles negative indexes, and treats sparse holes as undefined values.

\`\`\`js
if (!Array.prototype.includes) {
  Object.defineProperty(Array.prototype, "includes", {
    configurable: true,
    writable: true,
    value: function (searchElement, fromIndex) {
      "use strict";

      if (this == null) {
        throw new TypeError("Array.prototype.includes called on null or undefined");
      }

      const object = Object(this);
      const rawLength = Number(object.length);
      const length = rawLength !== rawLength || rawLength <= 0
        ? 0
        : Math.min(Math.floor(rawLength), 9007199254740991);

      if (length === 0) return false;

      const numericFrom = Number(fromIndex) || 0;
      let index = numericFrom >= 0
        ? Math.floor(numericFrom)
        : Math.max(length + Math.ceil(numericFrom), 0);

      while (index < length) {
        const value = object[index];

        // SameValueZero: strict equality, with NaN equal to NaN.
        if (
          value === searchElement ||
          (value !== value && searchElement !== searchElement)
        ) {
          return true;
        }

        index++;
      }

      return false;
    }
  });
}

console.log([1, 2, 3].includes(2)); // true
console.log([1, 2, 3].includes(4)); // false
console.log([NaN].includes(NaN)); // true
console.log(["a", "b", "c"].includes("a", -3)); // true
\`\`\`

**How it works:**

1. Feature detection ensures the native implementation is not overwritten.
2. Object(this) allows the method to work on array-like receivers as well as arrays.
3. The starting index is normalized; negative values count backward from the end.
4. The loop compares with SameValueZero semantics.
5. Unlike indexOf(), includes() treats a sparse hole as undefined and can match NaN.

**Important:** This is an educational compatibility implementation. Production polyfills should be taken from a maintained compatibility library and tested against the exact ECMAScript specification and target browsers.

---

## Debounce input handling

**Problem:** Delay a search/logging function until the user has stopped typing for a configured interval.

\`\`\`js
function debounce(callback, delay) {
  let timerId;

  function debounced(...args) {
    const context = this;

    clearTimeout(timerId);

    timerId = setTimeout(() => {
      callback.apply(context, args);
    }, delay);
  }

  debounced.cancel = function () {
    clearTimeout(timerId);
    timerId = undefined;
  };

  return debounced;
}

const printInput = text => {
  console.log("Searching for:", text);
};

const debouncedSearch = debounce(printInput, 500);

// Browser usage:
// const input = document.getElementById("search");
// input.addEventListener("input", event => {
//   debouncedSearch(event.target.value);
// });
\`\`\`

**How it works:**

1. The returned function closes over timerId.
2. Each new call clears the previous timeout.
3. A new timeout is scheduled.
4. Only when no later call resets the timer for the full delay does the callback execute.
5. apply() preserves the original this value and forwards all arguments.

**Complexity:** O(1) work per call, excluding the callback itself; O(1) timer state.

**Use cases:** search suggestions, autosave after typing pauses, validation after input settles, and resize work after resizing stops.

**Key point:** This is trailing-edge debounce. It runs after the final call, not immediately on the first call.

---

## Throttle scroll handling

**Problem:** Limit how frequently a callback runs during frequent events such as scrolling. This implementation supports a leading call and a trailing call with the latest arguments.

\`\`\`js
function throttle(callback, wait) {
  let lastExecution = 0;
  let timerId = null;
  let lastArgs;
  let lastThis;

  function invoke(time) {
    lastExecution = time;
    timerId = null;

    callback.apply(lastThis, lastArgs);

    lastArgs = undefined;
    lastThis = undefined;
  }

  return function (...args) {
    const now = Date.now();
    const remaining = wait - (now - lastExecution);

    if (lastExecution === 0 || remaining <= 0) {
      if (timerId !== null) {
        clearTimeout(timerId);
        timerId = null;
      }

      lastExecution = now;
      callback.apply(this, args);

      lastArgs = undefined;
      lastThis = undefined;
      return;
    }

    lastArgs = args;
    lastThis = this;

    if (timerId === null) {
      timerId = setTimeout(() => {
        invoke(Date.now());
      }, remaining);
    }
  };
}

const handleScroll = throttle(() => {
  console.log("Scroll position:", window.scrollY);
}, 200);

// Browser usage:
// window.addEventListener("scroll", handleScroll);
\`\`\`

**How it works:**

1. The first call executes immediately (leading edge).
2. Calls inside the wait interval do not execute immediately.
3. The most recent arguments and this value are retained.
4. One trailing timeout runs the callback at the end of the remaining interval.
5. Additional calls do not create multiple pending timers.

**Complexity:** O(1) scheduling work per event, excluding the callback; O(1) state.

**Note:** Throttle implementations differ. Some are leading-only, some trailing-only, and some support both. State which behaviour you implemented during an interview.

---

## Sequence async tasks with callbacks, Promises and async/await

**Problem:** Animate three items sequentially, waiting for one operation to finish before starting the next.

### Callback approach — nested asynchronous callbacks

\`\`\`js
function animate(fruit) {
  console.log("animating", fruit);
}

function animateAllWithCallbacks() {
  setTimeout(() => {
    animate("apple");

    setTimeout(() => {
      animate("banana");

      setTimeout(() => {
        animate("kiwi");
      }, 1000);

    }, 1000);

  }, 1000);
}

animateAllWithCallbacks();
\`\`\`

Each step is nested inside the previous callback. As the number of steps grows, the nesting can become difficult to read and maintain. This is commonly called **callback hell**.

### Promise approach — chain dependent operations

\`\`\`js
function animateOne(fruit) {
  return new Promise((resolve, reject) => {
    setTimeout(() => {
      try {
        animate(fruit);
        resolve();
      } catch (error) {
        reject(error);
      }
    }, 1000);
  });
}

function animateAllWithPromises(fruits) {
  return fruits.reduce(
    (chain, fruit) => chain.then(() => animateOne(fruit)),
    Promise.resolve()
  );
}

animateAllWithPromises(["apple", "banana", "kiwi"])
  .then(() => console.log("All animations complete"))
  .catch(error => console.error("Animation failed:", error));
\`\`\`

Each Promise represents one asynchronous step. Returning the next Promise from then() makes the chain wait for that step before continuing.

### async/await approach — sequential syntax

\`\`\`js
async function animateAllWithAsyncAwait(fruits) {
  for (const fruit of fruits) {
    await animateOne(fruit);
  }

  console.log("All animations complete");
}

animateAllWithAsyncAwait(["apple", "banana", "kiwi"])
  .catch(error => console.error("Animation failed:", error));
\`\`\`

**Important:** The loop is sequential because each iteration awaits its Promise before starting the next. Removing await or creating all Promises before awaiting them would change the concurrency behaviour.

**Interview comparison:**

| Approach | Main idea | Trade-off |
|---|---|---|
| Callback | Pass the next operation as a function. | Nested control flow can become hard to maintain. |
| Promise | Return a Promise and chain dependent steps. | Explicit chaining and error propagation. |
| async/await | Await each Promise in a sequential flow. | Readable syntax; errors still need handling with try/catch or a downstream catch. |

## Core Algorithms: Sorting, Number Theory and Strings

These implementations use modern JavaScript syntax and include input validation, edge cases and complexity notes.

### Bubble sort

**Problem:** Sort an array of numbers in ascending order by repeatedly comparing adjacent elements and swapping them when they are out of order.

**Solution — modern JavaScript:**

```js
function bubbleSort(values) {
  const sorted = [...values]; // Keep the caller's array unchanged.

  for (let end = sorted.length - 1; end > 0; end--) {
    let swapped = false;

    for (let index = 0; index < end; index++) {
      if (sorted[index] > sorted[index + 1]) {
        [sorted[index], sorted[index + 1]] =
          [sorted[index + 1], sorted[index]];

        swapped = true;
      }
    }

    // If a full pass makes no swaps, the array is already sorted.
    if (!swapped) break;
  }

  return sorted;
}

const numbers = [7, 3, 9, 2, 0, 4, 8, 1, 6, 5];

console.log(bubbleSort(numbers)); // [0, 1, 2, 3, 4, 5, 6, 7, 8, 9]
console.log(numbers);             // Original array is unchanged.
```

**How it works:**
1. Compare each pair of neighbouring values.
2. Swap the pair when the left value is greater.
3. After each pass, the largest remaining value reaches the end of the unsorted section.
4. Reduce the unsorted section on the next pass.
5. Stop early when a complete pass makes no swaps.

**Complexity:** Worst/average O(n²) time; best O(n) time when the input is already sorted because of the early-exit check. This implementation uses O(n) extra space for its copy. Bubble sort is mainly useful for learning; built-in `sort((a, b) => a - b)` is preferable in production.

### Greatest common divisor (GCD / HCF)

**Problem:** Find the greatest positive integer that divides both input integers without a remainder. GCD and HCF refer to the same concept.

**Solution — Euclidean algorithm:**

```js
function gcd(first, second) {
  if (!Number.isSafeInteger(first) || !Number.isSafeInteger(second)) {
    throw new TypeError("Inputs must be safe integers");
  }

  let a = Math.abs(first);
  let b = Math.abs(second);

  while (b !== 0) {
    [a, b] = [b, a % b];
  }

  return a;
}

console.log(gcd(54, 24)); // 6
console.log(gcd(12, 14)); // 2
console.log(gcd(7, 0));   // 7
console.log(gcd(0, 0));   // 0 (conventional programming result)
```

**How it works:** The GCD of `a` and `b` is the same as the GCD of `b` and `a % b`. Repeat until the remainder becomes zero; the last non-zero value is the GCD.

**Complexity:** O(log(min(a, b))) time and O(1) auxiliary space. Inputs are converted to absolute values, so negative integers are handled.

### Least common multiple (LCM)

**Problem:** Find the smallest non-negative integer that is divisible by both input integers.

The efficient relationship is:

`LCM(a, b) = |a × b| / GCD(a, b)`

**Solution — reuse the GCD function:**

```js
function lcm(first, second) {
  if (!Number.isSafeInteger(first) || !Number.isSafeInteger(second)) {
    throw new TypeError("Inputs must be safe integers");
  }

  if (first === 0 || second === 0) {
    return 0;
  }

  // Divide before multiplying to reduce the risk of overflow.
  const result = Math.abs((first / gcd(first, second)) * second);

  if (!Number.isSafeInteger(result)) {
    throw new RangeError("LCM exceeds the safe integer range");
  }

  return result;
}

console.log(lcm(12, 14)); // 84
console.log(lcm(4, 6));   // 12
console.log(lcm(0, 8));   // 0
```

**How it works:** Reuse the Euclidean GCD implementation. Dividing one input by the GCD before multiplying reduces the intermediate value.

**Complexity:** O(log(min(a, b))) time and O(1) auxiliary space. This implementation rejects results outside JavaScript's safe integer range.

### Reverse an integer

**Problem:** Reverse the digits of an integer using arithmetic operations.

**Solution — modern JavaScript:**

```js
function reverseInteger(value) {
  if (!Number.isSafeInteger(value)) {
    throw new TypeError("Input must be a safe integer");
  }

  const sign = Math.sign(value);
  let remaining = Math.abs(value);
  let reversed = 0;

  while (remaining > 0) {
    const digit = remaining % 10;
    reversed = reversed * 10 + digit;
    remaining = Math.floor(remaining / 10);
  }

  const result = sign * reversed;

  if (!Number.isSafeInteger(result)) {
    throw new RangeError("Reversed value exceeds the safe integer range");
  }

  return result;
}

console.log(reverseInteger(56789));  // 98765
console.log(reverseInteger(-120));   // -21
console.log(reverseInteger(1200));   // 21
console.log(reverseInteger(0));      // 0
```

**How it works:** Extract the final digit with modulo 10, append it to the reversed result, and remove the final digit with Math.floor(value / 10). The sign is restored at the end.

**Important:** Leading zeroes disappear when the reversed result is represented as a number. For example, reversing 1200 returns 21. Use string manipulation if the output must preserve leading zeroes.

**Complexity:** O(d) time and O(1) auxiliary space, where d is the number of digits.

### Check whether a string is a palindrome

**Problem:** Return true when a string reads the same from left to right and right to left.

**Solution 1 — two pointers:**

```js
function isPalindrome(value) {
  const characters = Array.from(value);
  let left = 0;
  let right = characters.length - 1;

  while (left < right) {
    if (characters[left] !== characters[right]) {
      return false;
    }

    left++;
    right--;
  }

  return true;
}

console.log(isPalindrome("level")); // true
console.log(isPalindrome("hello")); // false
console.log(isPalindrome(""));      // true
```

**Solution 2 — build the reversed string:**

```js
function isPalindromeByReverse(value) {
  const reversed = Array.from(value).reverse().join("");
  return value === reversed;
}

console.log(isPalindromeByReverse("madam")); // true
console.log(isPalindromeByReverse("hello")); // false
```

Both examples are case-sensitive and compare the exact input characters. For a typical phrase-style palindrome check that ignores ASCII case, spaces and punctuation, normalize first:

```js
function isNormalizedPalindrome(value) {
  const normalized = value.toLowerCase().replace(/[^a-z0-9]/g, "");
  return normalized === Array.from(normalized).reverse().join("");
}

console.log(isNormalizedPalindrome("A man, a plan, a canal: Panama")); // true
```

**How it works:** The two-pointer version compares characters from both ends and stops at the first mismatch. The reverse version creates a reversed copy and compares the two strings.

**Complexity:** O(n) time. The two-pointer version uses O(n) extra space here because Array.from creates a code-point array; the reverse-string version also uses O(n) extra space.

### Check whether a number is prime

**Problem:** A prime number is an integer greater than 1 whose only positive divisors are 1 and itself.

**Solution — check divisors up to the square root:**

```js
function isPrime(number) {
  if (!Number.isSafeInteger(number)) {
    throw new TypeError("Input must be a safe integer");
  }

  if (number <= 1) return false;
  if (number <= 3) return true;
  if (number % 2 === 0 || number % 3 === 0) return false;

  for (let divisor = 5; divisor <= Math.sqrt(number); divisor += 6) {
    if (number % divisor === 0 || number % (divisor + 2) === 0) {
      return false;
    }
  }

  return true;
}

console.log(isPrime(2));  // true
console.log(isPrime(17)); // true
console.log(isPrime(21)); // false
console.log(isPrime(1));  // false
```

The loop checks possible factors in pairs of the form 6k - 1 and 6k + 1 after handling divisibility by 2 and 3.

**Complexity:** O(√n) time and O(1) auxiliary space.

### Generate prime numbers in a range

**Problem:** Return every prime number between the supplied lower and upper bounds, inclusive.

**Solution — reuse isPrime():**

```js
function primesInRange(lower, upper) {
  if (!Number.isSafeInteger(lower) || !Number.isSafeInteger(upper)) {
    throw new TypeError("Range bounds must be safe integers");
  }

  if (lower > upper) {
    throw new RangeError("Lower bound must not exceed upper bound");
  }

  const primes = [];

  for (let number = Math.max(2, lower); number <= upper; number++) {
    if (isPrime(number)) {
      primes.push(number);
    }
  }

  return primes;
}

console.log(primesInRange(100, 200));
// [101, 103, 107, 109, 113, 127, 131, 137, 139,
//  149, 151, 157, 163, 167, 173, 179, 181, 191, 193, 197, 199]
```

**How it works:** Start at the greater of 2 and the lower bound. Test each candidate with isPrime() and collect the prime values.

**Complexity:** The simple implementation uses O((upper - lower + 1)√upper) worst-case time and O(p) output space, where p is the number of primes found. For large ranges, a Sieve of Eratosthenes is more efficient.

## Infinite sum with currying

**Problem:** Support chained calls and return the accumulated total when an empty call is made.

```js
function sum(initial = 0) {
  let total = initial;

  function inner(next) {
    if (next === undefined) {
      return total;
    }

    total += next;
    return inner;
  }

  return inner;
}

console.log(sum(10)(20)(30)()); // 60
console.log(sum(10)(20)(30)(40)(50)(60)()); // 210
console.log(sum(0)(5)(-2)()); // 3
```

**How it works:**

1. sum() creates the total variable in its lexical environment.
2. It returns inner, which closes over total.
3. Each call with a number updates the accumulated value and returns the same function, enabling chaining.
4. An empty call passes undefined, which acts as the termination signal and returns the total.

**Complexity:** O(k) time across k supplied numbers and O(1) auxiliary state, excluding the chain of function calls.

**Technical terms:** currying, closure, lexical environment, function returning a function, termination condition.
