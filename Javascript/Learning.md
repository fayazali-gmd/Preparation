# JavaScript Learning Handbook

Topic-wise notes for JavaScript interview preparation. Concepts, examples and diagrams are grouped for quick reading.

## Table of Contents

| Topic | Topics covered |
|---|---|
| [JavaScript Foundations](#javascript-foundations) | ECMAScript, engines, parsing, JIT, variables, ES6 syntax, conversions, destructuring, array methods, Set, Array.from, objects, memory, iteration, tooling and debugging. |
| [DOM and Browser Events](#dom-and-browser-events) | DOM selection, live/static collections, element updates, content APIs, event propagation, delegation, debouncing and throttling. |
| [Execution and Functions](#execution-and-functions) | `typeof`, scope, closures, function forms, pure functions, `this`, constructors, rest/spread, generators, event loop, callbacks, Promises, Fetch API and `async`/`await`. |

---

## JavaScript Foundations

### Runtime

#### JavaScript engines

A JavaScript engine processes and executes JavaScript code. An engine is not the whole browser.

The browser also provides host features such as the DOM, rendering, networking and Web APIs. Node.js embeds V8 and adds server-side APIs; V8 alone is not a complete browser or Node.js runtime.

| Engine | Common environment |
|---|---|
| V8 | Chromium-based browsers such as Chrome and Edge; also Node.js and other runtimes. |
| SpiderMonkey | Firefox. |
| JavaScriptCore (JSC) | Safari and WebKit-based environments. |

#### Parsing, AST and execution flow

Parsing analyzes source code and creates an **Abstract Syntax Tree (AST)**. An AST represents a program's structure as a hierarchy of nodes.

```mermaid
flowchart TD
    A["JavaScript source"] --> B["Parsing"]
    B --> C["AST"]
    C --> D["Bytecode / internal representation"]
    D --> E["Execution"]
    E --> F["Runtime optimization when appropriate"]
```

Parsing and execution are distinct stages; the engine does not simply execute each line as it parses it.

#### Interpretation, JIT compilation and optimization

Modern JavaScript engines combine interpretation and compilation techniques. JavaScript is not accurately described as only interpreted or only compiled.

In V8, JavaScript execution uses a **tiered pipeline**, not just one interpreter and one optimizing compiler.

| Component | Role |
|---|---|
| Ignition | Interpreter that executes V8 bytecode. |
| Sparkplug | Fast, non-optimizing baseline compiler that turns bytecode into machine code. |
| Maglev | Mid-tier optimizing JIT compiler; balances compilation speed and optimized execution. |
| TurboFan | Top-tier optimizing compiler used for more aggressively optimized code. |

A simplified mental model is:

```text
JavaScript source
      |
   Parsing
      |
   Bytecode
      |
 Ignition interpreter
      |
 Runtime feedback / hot code detection
      |
 Sparkplug baseline compilation
      |
 Maglev mid-tier optimization
      |
 TurboFan top-tier optimization (when appropriate)
```

This is a conceptual overview, not a promise that every function always passes through every tier in this exact sequence. The engine makes tiering decisions based on runtime behaviour, execution counts, feedback, platform and heuristics.

**Crankshaft** was an older V8 optimizing compiler and is no longer part of the modern JavaScript execution pipeline. Do not describe it as a current partner of TurboFan.

**Hot code** is code that executes frequently. V8 can collect runtime feedback, including observed types and object shapes, and use it to specialize frequently executed code. Optimizations may be speculative; if an assumption becomes invalid, V8 can deoptimize and resume through a more general path.


```js
function add(a, b) {
  return a + b;
}

add(1, 2);
add(3, 4);
add("hello", "hello");
```

The `+` operator can perform numeric addition or string concatenation. An optimized path based on numeric inputs may become unsuitable when a string is passed.

**Deoptimization** means abandoning a specialized optimized execution path when an assumption is no longer valid and returning to a more general path. It is not the same as caching a function result.

```mermaid
flowchart TD
    A["Function executes"] --> B["Engine observes behaviour"]
    B --> C{"Frequently executed?"}
    C -- No --> D["Continue normal execution"]
    C -- Yes --> E["Optimize using observed patterns"]
    E --> F{"Assumptions still valid?"}
    F -- Yes --> G["Use optimized path"]
    F -- No --> H["Deoptimize to general path"]
```

### ECMAScript, JavaScript and tooling

**ECMAScript** is the language specification that defines the core syntax and behaviour implemented by JavaScript engines. **JavaScript** is the best-known language implementation of the ECMAScript standard. The language name and the standard name differ for historical trademark reasons.

A browser or server runtime embeds a JavaScript engine and supplies additional **host APIs**. For example, the DOM is provided by browsers; it is not part of the ECMAScript language itself.

#### ECMAScript versions

| Name | Meaning |
|---|---|
| **ES5** | ECMAScript 5, published in 2009. |
| **ES2015 / ES6** | The sixth major edition, published in 2015; ES2015 is the formal year-based name. |
| **Later editions** | ECMAScript continues to evolve through annual editions. |

Modern browsers support many ES2015 and later features directly. A **transpiler** is not automatically required for every modern JavaScript project; it is used when the target environments need syntax or features transformed.

#### Babel, TypeScript and Webpack

| Tool / language | Main purpose |
|---|---|
| **Babel** | Transforms JavaScript syntax/features according to configured presets and plugins; it can target older environments. |
| **TypeScript** | A typed superset of JavaScript that adds static type-checking features and emits JavaScript. |
| **CoffeeScript** | An alternative syntax that compiles to JavaScript; it is less common in current projects. |
| **Webpack** | A module bundler that builds dependency graphs and bundles JavaScript and other assets. |

Babel and Webpack solve different problems: Babel transforms source code; Webpack bundles modules and assets. A project may use one, both, or other tools depending on its build setup.

#### Webpack loaders and plugins

Webpack builds a dependency graph from entry points and bundles the modules and assets required by the application. Loaders and plugins extend the build process in different ways.

| Feature | Loader | Plugin |
|---|---|---|
| Main role | Transforms the source of an individual module/file before it is included in the bundle. | Hooks into the broader compilation/build lifecycle to perform tasks. |
| Configuration | Usually configured through `module.rules`, using `test` and `use`. | Configured through the `plugins` array. |
| Typical work | Transform TypeScript/Sass, process CSS or load assets. | Generate HTML, define build-time constants, extract assets or optimize bundles. |
| Examples | `babel-loader`, `sass-loader`, `css-loader`. | `HtmlWebpackPlugin`, `DefinePlugin`, `MiniCssExtractPlugin`. |

**Loader example:**

```js
module.exports = {
  module: {
    rules: [
      {
        test: /\.css$/i,
        use: ['style-loader', 'css-loader']
      },
      {
        test: /\.js$/i,
        exclude: /node_modules/,
        use: 'babel-loader'
      }
    ]
  }
};
```

Webpack applies multiple loaders from right to left in the `use` array. In the CSS example, `css-loader` processes CSS imports and `style-loader` injects the resulting styles into the page at runtime. Project setup and plugin choices can vary by bundler and build target.

**Plugin example:**

```js
const HtmlWebpackPlugin = require('html-webpack-plugin');

module.exports = {
  plugins: [
    new HtmlWebpackPlugin({
      template: './src/index.html'
    })
  ]
};
```

A plugin can participate in compiler/compilation hooks and perform tasks beyond transforming one imported file.

**Interview memory aid:** Loaders transform modules; plugins extend the build process.

Official reference: [Webpack concepts](https://webpack.js.org/concepts/), [Loaders](https://webpack.js.org/concepts/loaders/) and [Plugins](https://webpack.js.org/concepts/plugins/).

**JavaScript vs TypeScript:**

- JavaScript is dynamically typed; values have types, and a variable can hold values of different types.
- TypeScript adds static type annotations and compile-time checks to help catch certain mistakes before runtime.
- TypeScript is transformed into JavaScript for execution. Type annotations are generally erased; TypeScript types do not automatically create runtime validation.
- TypeScript improves development-time checking, but it does not prove that all runtime inputs are valid.

```ts
let age: number = 30;

// Compile-time type error:
// age = "thirty";
```

**Key takeaway:** ECMAScript defines the language; a JavaScript engine executes it; browser/runtime APIs extend the environment; Babel transforms code, TypeScript adds static checking, and Webpack bundles modules.

#### Polyfills and feature detection

A **polyfill** is a fallback implementation that provides an API when the runtime does not support it natively. Use **feature detection** to check whether the capability already exists before adding a fallback:

```js
if (!Array.prototype.includes) {
  // Install a compatible fallback for older environments.
}
```

Good practices:

- Prefer feature detection over checking a browser name or version.
- Match the behaviour of the standard API as closely as practical, including edge cases.
- Avoid modifying built-in prototypes in application code unless compatibility requirements justify it.
- If extending a built-in prototype is required, define the property deliberately and avoid making it enumerable.

The PDF shows an indexOf-based Array.prototype.contains helper. That is a custom/legacy-style method, not a standards polyfill for Array.prototype.includes; indexOf also does not find NaN.

### Language Basics

#### Variables, declarations and assignment

A **variable** is a named binding used to access a value. A **declaration** introduces the name; an **assignment** gives the name a value. Declaration and assignment can happen in one statement or separately.

- `var` is function-scoped (or global-scoped when declared at the top level of a script). It can be reassigned and redeclared within the same scope.
- `let` is block-scoped. It can be reassigned, but cannot be redeclared in the same scope.
- `const` is block-scoped, must be initialized when declared, and its binding cannot be reassigned.

**Declaration and later assignment:**

```js
let name;           // Declaration
name = "John";      // Assignment

console.log(name);  // John
```

**Reassignment with `let`:**

```js
let nameOfUnicorn = "Sparkle";
console.log(nameOfUnicorn); // Sparkle

nameOfUnicorn = "Rainbow";
console.log(nameOfUnicorn); // Rainbow
```

**Declaration with `var`:**

```js
var a = 10;
console.log(a); // 10

a = 20;         // Reassignment is allowed
console.log(a); // 20
```

**Constant binding with `const`:**

```js
const greeting = "Hello";
console.log(greeting); // Hello

// greeting = "Hi"; // TypeError: Assignment to constant variable
```

A `const` declaration must receive an initial value. Unlike `let`, this is invalid:

```js
// const greeting; // SyntaxError: const declarations must be initialized
```

With `const`, an object or array binding cannot be reassigned, but its contents can still be mutated unless separately protected. `const` makes the binding non-reassignable; it does not automatically make the referenced object immutable.

#### Strict mode

**Strict mode** enables a stricter set of JavaScript rules that help expose mistakes instead of allowing some problematic behaviour to happen silently. It was introduced in ECMAScript 5.

Enable it with a directive at the beginning of a script or function body:

```js
"use strict";

function updateScore() {
  // Assigning to an undeclared identifier throws ReferenceError.
  score = 100;
}
```

Strict mode also changes the default this value for a standalone ordinary function call:

```js
"use strict";

function showThis() {
  return this;
}

console.log(showThis()); // undefined
```

Key points:

- A directive such as "use strict" must appear in the directive prologue, before ordinary statements in its script or function body.
- ES modules and class bodies are strict automatically; they do not need the directive.
- Strict mode turns certain silent mistakes into errors, including assignment to an undeclared identifier.
- It also removes some legacy language behaviours and imposes stricter rules on function parameters and other constructs.

#### JavaScript data types

JavaScript is **dynamically typed**: types belong to values, and a variable can hold values of different types over time. A variable is not permanently restricted to the type of the value it first receives.

The seven **primitive types** are:

| Primitive type | Example |
|---|---|
| **String** | `"John"` |
| **Number** | `20` |
| **Boolean** | `true` |
| **Undefined** | `undefined` |
| **Null** | `null` |
| **BigInt** | `123n` |
| **Symbol** | `Symbol("id")` |

**Non-primitive values** are objects. Ordinary objects, arrays and functions are object values; functions are callable objects.

```js
const name = "John";       // String
const lastName = "Doe";    // String
const age = 20;            // Number
const shouldBeAlive = true; // Boolean

const largeNumber = 123n;  // BigInt
const uniqueId = Symbol("id"); // Symbol

const person = {
  name: "John",
  age: 20,
  shouldBeAlive: true
};

const fruits = ["apple", "banana", "cherry"];
```

**Undefined vs null:**

A declared variable that has not been assigned a value reads as `undefined`. This does not mean every possible variable name automatically exists: reading an undeclared name causes a `ReferenceError`.

```js
let myName;
console.log(myName); // undefined

let myAge = 20;
console.log(myAge); // 20

myAge = null;        // Intentional absence of a value
console.log(myAge); // null
```

- **`undefined`:** The binding exists, but no value has been assigned (or a value is absent).
- **`null`:** A value explicitly assigned to represent intentional absence.

The classification of values as primitive or non-primitive is separate from the **stack and heap** memory model. Stack/heap is a useful conceptual model, not a rule that every primitive must physically live on the stack and every object must physically live on the heap. See [Memory: stack and heap](#memory-stack-and-heap).

#### Arrays and objects

An **object** stores data in properties, usually as key-value pairs. An **array** is an ordered collection accessed by numeric indexes. Both are object values in JavaScript.

```js
const person = {
  name: "John",
  age: 20,
  shouldBeAlive: true
};

const fruits = ["apple", "banana", "cherry"];
```

JavaScript arrays can contain values of different types, including nested arrays and objects. This is valid JavaScript, not a syntax error:

```js
const mixedValues = [
  1,
  2,
  "hello",
  null,
  undefined,
  true,
  false,
  [1, 2, 3],
  { name: "John", age: 20 }
];
```

A mixed array can be useful for demonstrating JavaScript's flexibility, but in application code, a consistent element shape usually makes data easier to reason about. TypeScript can help enforce expected element types.

### Missing nested properties and optional chaining

Reading a property that does not exist on an object normally returns undefined. Trying to read another property from that undefined value throws a TypeError.

```js
const obj = {};

console.log(obj.someprop); // undefined
console.log(obj.someprop.x); // TypeError: cannot read x from undefined
console.log(obj.someprop?.x); // undefined
```

Use optional chaining (?.) when an intermediate property may be absent. It prevents that property-access error at the guarded point.

### Console and debugging

The browser's `console` object provides methods for development-time logging and debugging.

| Method | Purpose |
|---|---|
| `console.log()` | General output. |
| `console.info()` | Informational message. |
| `console.warn()` | Warning message. |
| `console.error()` | Error message. |
| `console.table()` | Displays tabular data in a table-like view. |

```js
const users = [
  { name: "John", age: 30 },
  { name: "Jane", age: 28 }
];

console.log("Loaded users:", users);
console.warn("This is a warning");
console.error("Something failed");
console.table(users);
```

Console methods are useful debugging side effects; they are not substitutes for a function's return value or structured application logging.

### ES2015+ syntax patterns

This section collects the everyday ES6 features shown in the cheat sheet, with a few important edge cases.

#### Arrow functions

Arrow functions provide concise function syntax and capture `this` lexically from the surrounding scope.

```js
const sum = (a, b) => a + b;

console.log(sum(2, 6)); // 8
```

A concise body returns its expression implicitly. A block body needs an explicit return when returning a value:

```js
const multiply = (a, b) => {
  return a * b;
};
```

Arrow functions are not constructible and do not have their own `this` or `arguments`.

#### Default parameters

A default parameter is used when the argument is omitted or its value is `undefined`.

```js
function print(value = 5) {
  console.log(value);
}

print();          // 5
print(22);        // 22
print(undefined); // 5
print(null);      // null
```

**Remember:** `null` does not trigger the default. Default parameter expressions are evaluated when the function is called.

#### Template literal features

Template literals use backticks and support interpolation with `${...}`, multiline text and escaped backticks.

```js
const name = "Alice";
const age = 30;
console.log(`Hello, my name is ${name} and I am ${age} years old.`);
// Hello, my name is Alice and I am 30 years old.

const x = 10;
const y = 20;
console.log(`The sum is ${x + y}.`); // The sum is 30.

const multiline = `This is a multiline
string created using
template literals.`;

const message = `A backtick inside: \` `;
console.log(message); // A backtick inside: `
```

Expressions inside `${...}` are evaluated as JavaScript expressions. Template literals can also be used as **tagged templates**, where a tag function receives the literal string segments and interpolated values separately.
#### Template literals and multiline strings

Backticks create **template literals**. They support interpolation with `${expression}` and can span multiple lines.

```js
const name = "World";
const message = `Hello ${name}`;

console.log(message); // Hello World

const multiLine = `This is a
multiline string`;
console.log(multiLine);
```

#### Exponentiation operator

The exponentiation operator `**` raises the left operand to the power of the right operand.

```js
const byte = 2 ** 8;

console.log(byte); // 256
console.log(2 ** 8 === Math.pow(2, 8)); // true
```

It is right-associative: `2 ** 3 ** 2` is evaluated as `2 ** (3 ** 2)`.

#### Common string properties and methods

JavaScript strings are **immutable**: string methods return new strings rather than changing the original string.

| Property / method | Purpose | Example |
|---|---|---|
| `length` | Returns the number of UTF-16 code units. | `"Hello".length` → `5` |
| `toUpperCase()` | Returns an uppercase version. | `"hello".toUpperCase()` → `"HELLO"` |
| `toLowerCase()` | Returns a lowercase version. | `"HELLO".toLowerCase()` → `"hello"` |
| `charAt(index)` | Returns the character at an index, or `""` if out of range. | `"Hello".charAt(1)` → `"e"` |
| `indexOf(search)` | First matching position, or `-1`. | `"Hello".indexOf("l")` → `2` |
| `lastIndexOf(search)` | Last matching position, or `-1`. | `"Hello".lastIndexOf("l")` → `3` |
| `includes(search)` | Checks whether a substring exists. | `"Hello".includes("ell")` → `true` |
| `concat(...strings)` | Combines strings into a new string. | `"Hello".concat(" ", "World")` → `"Hello World"` |
| `slice(start, end)` | Extracts from start up to, but excluding, end. | `"Hello World".slice(6, 11)` → `"World"` |
| `replace(search, replacement)` | Replaces the first match (or matches selected by a regular expression). | `"Hello World".replace("World", "JS")` → `"Hello JS"` |

```js
const message = "Hello World";

console.log(message.length); // 11
console.log(message.toUpperCase()); // "HELLO WORLD"
console.log(message.toLowerCase()); // "hello world"
console.log(message.charAt(1)); // "e"
console.log(message.indexOf("l")); // 2
console.log(message.lastIndexOf("l")); // 9
console.log(message.includes("World")); // true
console.log("Hello".concat(" ", "World")); // "Hello World"
console.log(message.slice(6, 11)); // "World"
console.log(message.replace("World", "JavaScript")); // "Hello JavaScript"
console.log(message); // "Hello World" — original is unchanged
```

**Important details:**

- String indexes are zero-based. Like `length`, methods such as `charAt()` use UTF-16 code units; a visible Unicode character can consist of more than one code unit.
- `indexOf()` and `lastIndexOf()` return `-1` when there is no match. Searches are case-sensitive.
- `replace()` with a string search replaces only the first occurrence. Use a regular expression with the `g` flag to replace all matches, e.g. `"a-a-a".replace(/a/g, "b")`.
- `substr(start, length)` is deprecated legacy API. Prefer `slice(start, end)`; note that the second argument means an end position for `slice()`, but a character count for `substr()`.
- `concat()` works, but template literals or the `+` operator are often more readable for simple concatenation.

#### String helper methods

| Method | Purpose | Example |
|---|---|---|
| `includes(search)` | Checks whether a substring occurs. | `"apple".includes("pl")` → `true` |
| `startsWith(search)` | Checks whether a string begins with a substring. | `"apple".startsWith("ap")` → `true` |
| `repeat(count)` | Returns the string repeated the specified number of times. | `"ab".repeat(3)` → `"ababab"` |

These checks are case-sensitive. `repeat()` expects a non-negative count; a negative count throws a `RangeError`.

```js
console.log("apple".includes("pl")); // true
console.log("apple".includes("tt")); // false

console.log("apple".startsWith("ap")); // true
console.log("apple".startsWith("bb")); // false

console.log("ab".repeat(3)); // "ababab"
```

#### Array destructuring

Array destructuring assigns values by position:

```js
const numbers = [3, 7];

const [a, b] = numbers;

console.log(a); // 3
console.log(b); // 7
```

It can skip positions and collect remaining values with rest syntax:

```js
const values = [10, 20, 30, 40];
const [first, , third, ...rest] = values;

console.log(first); // 10
console.log(third); // 30
console.log(rest);  // [40]
```

Swapping two variables without a temporary variable:

```js
let a = 1;
let b = 2;

[a, b] = [b, a];

console.log(a); // 2
console.log(b); // 1
```

#### Object destructuring

Object destructuring matches property names rather than positions. It can also rename properties and provide defaults.

```js
const obj = { a: 55, b: 44 };

const { a, b } = obj;

console.log(a); // 55
console.log(b); // 44

const person = {
  name: "Harry Potter",
  address: {
    country: "USA",
    state: "Nevada",
    city: "Carson City",
    pinCode: "500014"
  }
};

const {
  name,
  address: { state, city, pinCode }
} = person;

console.log(name, state, city, pinCode);
// Harry Potter Nevada Carson City 500014
```

In a nested pattern, `address: { state, city }` extracts the nested properties; it does not create a variable named `address` unless that is also bound separately. A property not included in the pattern, such as `city` in a pattern that only extracts `state` and `pinCode`, is not available as a standalone variable.

#### Object property shorthand and method shorthand

When a variable name matches the property name, object literals can use **property shorthand**. Methods can also use concise method syntax.

```js
const a = 2;
const b = 5;

const obj = {
  a,
  b,
  printB() {
    console.log("b");
  }
};

obj.printB(); // b
console.log(obj); // { a: 2, b: 5, printB: [Function] }
```

A concise method's `this` is determined by its call site. `obj.printB()` invokes it with `obj` as `this`.

#### Object.assign(), Object.entries() and object spread

`Object.assign(target, ...sources)` copies enumerable own properties from each source to the target, from left to right. Later sources overwrite earlier values for the same key. It mutates the target and performs a **shallow** copy.

```js
const obj1 = { a: 1 };
const obj2 = { b: 2 };

const combined = Object.assign({}, obj1, obj2);

console.log(combined); // { a: 1, b: 2 }
console.log(obj1);     // { a: 1 }
```

`Object.entries(obj)` returns an array of the object's own enumerable string-keyed `[key, value]` pairs:

```js
const user = {
  firstName: "FirstName",
  lastName: "LastName",
  age: 24,
  country: "India"
};

console.log(Object.entries(user));
// [
//   ["firstName", "FirstName"],
//   ["lastName", "LastName"],
//   ["age", 24],
//   ["country", "India"]
// ]
```

**Object spread** creates a new shallow object. Properties written later override properties copied earlier, so it is useful for immutable top-level updates:

```js
const original = {
  firstName: "FirstName",
  lastName: "LastName"
};

const updated = {
  ...original,
  lastName: "LastName2",
  canSing: true
};

console.log(updated);
// { firstName: "FirstName", lastName: "LastName2", canSing: true }

console.log(original.lastName); // "LastName"
```

The original top-level object is not mutated, but nested object values are still shared references because the copy is shallow.

### Operators and type coercion

JavaScript operators can be grouped by the operation they perform.

| Category | Common operators |
|---|---|
| **Arithmetic** | `+`, `-`, `*`, `/`, `%`, `**`, `++`, `--` |
| **Assignment** | `=`, `+=`, `-=`, `*=`, `/=`, `%=` |
| **Comparison** | `==`, `!=`, `===`, `!==`, `>`, `<`, `>=`, `<=` |
| **Logical** | `&&`, `||`, `!` |
| **Bitwise** | `&`, `|`, `^`, `~`, `<<`, `>>`, `>>>` |
| **Other operators** | `typeof`, `delete`, `new`, `void`, `in`, `instanceof`, `?.`, `??` |

Use **strict equality** (`===` and `!==`) by default when you want to compare without implicit type conversion. Loose equality (`==`) may coerce operands before comparison.


#### Operator examples

**Arithmetic operators:**

```js
console.log(5 + 3);  // 8
console.log(10 - 4); // 6
console.log(6 * 2);  // 12
console.log(20 / 5); // 4
console.log(10 % 3); // 1 (remainder)

let count = 5;
count++;
console.log(count); // 6

let value = 8;
value--;
console.log(value); // 7
```

**Assignment operators:**

```js
let x = 10;
x += 5; // 15
x -= 3; // 12
x *= 2; // 24
x /= 4; // 6
```

**Comparison and logical operators:**

```js
const a = 5;
const b = 10;

console.log(a == "5");   // true: loose equality coerces
console.log(a === "5");  // false: different types
console.log(b !== "10"); // true
console.log(a > 3);      // true
console.log(b <= 10);    // true

const p = true;
const q = false;
console.log(p && q); // false
console.log(p || q); // true
console.log(!p);     // false
```

**Other operators:**

```js
const amount = 10;
console.log(typeof amount); // "number"

const user = { name: "John", age: 30 };
delete user.age;
console.log(user); // { name: "John" }

function Person(name) {
  this.name = name;
}
const person = new Person("John");
console.log(person.name); // "John"

const result = void 0;
console.log(result); // undefined
```

- `typeof` returns a string describing the operand's type. Historical quirk: `typeof null` is `"object"`.
- `delete` removes an object's configurable property; it does not delete a variable declaration.
- `new` constructs an object from a constructor function or class.
- `void expression` evaluates the expression and returns `undefined`.


#### Implicit type coercion

**Type coercion** is converting a value from one type to another. It can be explicit—for example, `Number("12")`—or implicit, where JavaScript performs conversion as part of an operation.

```js
console.log("5" + 2);  // "52"  (string concatenation)
console.log("5" - 2);  // 3     (numeric conversion)
console.log(5 == "5"); // true  (coercion before comparison)
console.log(5 === "5"); // false (different types)
```

The `+` operator can concatenate strings or add numbers. Other arithmetic operators generally convert operands to numbers. Understand the coercion rules rather than assuming every operator behaves the same way.

#### Explicit type conversion

**Explicit conversion** means intentionally converting a value from one type to another.

Number to string:

```js
const number = 4;

const text1 = number.toString(); // "4"
const text2 = String(number);    // "4"
const text3 = number + "";       // "4" (implicit coercion)
```

String to number:

```js
const text = "15";

const number1 = Number(text); // 15
const number2 = +text;        // 15 (unary plus)
```

- `String(value)` is a clear general-purpose conversion to string.
- `value.toString()` calls a method on the value; null and undefined do not have this method.
- `Number(value)` explicitly converts a value to a number.
- Unary plus (`+value`) performs numeric conversion in a concise form.
- `value + ""` works through implicit string coercion, but is less clear than String(value).

### Conditional statements: if-else and switch

Conditional statements let a program choose which code to execute based on a condition.

**if / else if / else:** use this when conditions involve ranges, comparisons or different Boolean expressions.

```js
const score = 72;

if (score >= 90) {
  console.log("Grade A");
} else if (score >= 60) {
  console.log("Pass");
} else {
  console.log("Try again");
}
// Output: Pass
```

**switch:** use this when one expression is compared against several possible values. A `case` uses strict equality (`===`) matching. Use `break` to exit after a match; without it, execution falls through into the following cases until a break or the end of the switch.

```js
const fruit = "apple";

switch (fruit) {
  case "apple":
    console.log("It's an apple");
    break;
  case "banana":
    console.log("It's a banana");
    break;
  default:
    console.log("It's something else");
}
// Output: It's an apple
```

Intentional fall-through can be used when multiple cases share the same action. Add a comment when doing so, so the behaviour is clear.

### Boolean conversion and truthy/falsy values

Use `Boolean(value)` or the double-negation operator `!!value` to convert any value to a Boolean.

```js
console.log(Boolean(1));       // true
console.log(Boolean(0));       // false

console.log(!!"hello");         // true
console.log(!!"");              // false
console.log(!![]);              // true
console.log(!!{});              // true
```

JavaScript has a small set of **falsy** values:

- `false`
- `0`, `-0`, `0n`
- `""` (empty string)
- `null`
- `undefined`
- `NaN`

All other ordinary values are truthy, including the strings `"false"` and `"0"`, empty arrays `[]` and empty objects `{}`.

**Remember:** `!!value` and `Boolean(value)` perform Boolean conversion. They do not check whether a value is exactly the Boolean literal `true`.

### Number conversion edge cases

```js
Number("42");      // 42
Number("42px");    // NaN
Number("");        // 0
Number("   ");     // 0
Number(null);      // 0
Number(undefined); // NaN
+"3.5";            // 3.5
```

Use `parseInt(text, 10)` or `parseFloat(text)` when you intentionally want to parse a numeric prefix from text such as `"42px"`. Use `Number()` when the entire input should represent a valid number. Check `Number.isNaN()` when validating conversion results.

### Math object

The built-in `Math` object provides mathematical constants and static methods. It is **not a constructor**; call its methods directly as `Math.method()`.

| Method | Purpose | Example / result |
|---|---|---|
| `Math.abs(x)` | Absolute value. | `Math.abs(-10)` → `10` |
| `Math.round(x)` | Nearest integer; exact halves round toward +Infinity. | `Math.round(4.8)` → `5`; `Math.round(-4.5)` → `-4` |
| `Math.ceil(x)` | Smallest integer greater than or equal to x. | `Math.ceil(4.2)` → `5` |
| `Math.floor(x)` | Largest integer less than or equal to x. | `Math.floor(4.8)` → `4` |
| `Math.min(...values)` | Smallest argument; no arguments returns `Infinity`. | `Math.min(1, 2, 3)` → `1` |
| `Math.max(...values)` | Largest argument; no arguments returns `-Infinity`. | `Math.max(1, 2, 3)` → `3` |
| `Math.random()` | Pseudo-random number in the range [0, 1). | `Math.random()` → e.g. `0.42` |

**Random integer in an inclusive range:**

```js
const min = 10;
const max = 20;

const randomInteger =
  Math.floor(Math.random() * (max - min + 1)) + min;

console.log(randomInteger); // An integer from 10 through 20
```

The formula assumes `min` and `max` are integers and `min <= max`. `Math.random()` is not cryptographically secure; use `crypto.getRandomValues()` for security-sensitive randomness.

### Number object and numeric methods

The `Number` function converts a value to the primitive number type. Calling `new Number(value)` instead creates a wrapper object and is generally best avoided.

```js
const primitive = Number("10");       // 10 (primitive)
const wrapped = new Number(10);       // Number object (avoid in normal code)

console.log(typeof primitive);        // "number"
console.log(typeof wrapped);          // "object"
console.log(wrapped.valueOf());       // 10 (primitive value)
```

**Number instance methods:**

| Method | Purpose | Example / result |
|---|---|---|
| `toString(radix)` | Converts a number to a string; radix is the base (2–36). | `(10).toString(2)` → `"1010"` |
| `toFixed(digits)` | Formats with a fixed number of digits after the decimal point; returns a string. | `(3.14159).toFixed(2)` → `"3.14"` |
| `toPrecision(precision)` | Formats to the requested number of significant digits; returns a string. | `(123.456).toPrecision(4)` → `"123.5"` |
| `toLocaleString(locales, options)` | Formats using locale-specific conventions. | `(1000000).toLocaleString("en-IN")` → commonly `"10,00,000"` |
| `valueOf()` | Returns the primitive numeric value from a Number object. | `new Number(10).valueOf()` → `10` |

**Static Number methods:**

| Method | Purpose | Example / result |
|---|---|---|
| `Number.isNaN(value)` | True only when the value is the numeric `NaN`; does not coerce. | `Number.isNaN("hello")` → `false` |
| `Number.isFinite(value)` | True only for finite number values; does not coerce. | `Number.isFinite(10)` → `true` |
| `Number.isInteger(value)` | Checks whether a value is an integer number. | `Number.isInteger(10)` → `true` |
| `Number.parseFloat(text)` | Parses a floating-point numeric prefix. | `Number.parseFloat("3.14px")` → `3.14` |
| `Number.parseInt(text, radix)` | Parses an integer using the specified base. | `Number.parseInt("10", 2)` → `2` |

The global `parseInt()` and `parseFloat()` functions are equivalent to `Number.parseInt()` and `Number.parseFloat()`.

**Understanding NaN (Not-a-Number):**

- `NaN` is a special value whose type is `"number"`. It can result from invalid numeric operations such as `0 / 0` or `Number("hello")`.
- Comparisons with `NaN` are false, including `NaN === NaN`.
- Prefer `Number.isNaN(value)` for strict detection. Global `isNaN(value)` first coerces its argument, so `isNaN("hello")` is true while `Number.isNaN("hello")` is false.
- `Number.isFinite(value)` similarly avoids coercion: `Number.isFinite("10")` is false.

```js
console.log(typeof NaN);                  // "number"
console.log(0 / 0);                       // NaN
console.log(Number("hello"));             // NaN
console.log(NaN === NaN);                 // false

console.log(Number.isNaN(NaN));           // true
console.log(Number.isNaN("hello"));       // false
console.log(isNaN("hello"));              // true (coerces first)

console.log(Number.isFinite(10));         // true
console.log(Number.isFinite(Infinity));   // false
console.log(Number.isInteger(10));        // true
```

**Important:** `toFixed()`, `toPrecision()` and `toLocaleString()` return formatted strings, not numbers. Formatting a floating-point number is not the same as performing exact decimal arithmetic; for currency calculations, consider integer minor units or a decimal arithmetic library.

#### Abstract equality and strict equality

Strict equality (===) compares without converting operands to a common type. Loose equality (==) applies the abstract equality rules, which can perform conversions before comparing.

Common cases to recognize:

- If both operands have the same type, their values/references are compared according to that type.
- null == undefined is true; this is a special rule.
- A string compared with a number is converted to a number.
- A Boolean operand is converted to a number (false to 0, true to 1).
- When a primitive is compared with an object, the object may be converted to a primitive value.

| Expression | Result | Reason |
|---|---:|---|
| 5 == "5" | true | String is converted to number. |
| null == undefined | true | Special loose-equality rule. |
| 0 == false | true | false converts to 0. |
| "1,2" == [1, 2] | true | Array converts to "1,2". |
| "[object Object]" == {} | true | Plain object converts to its default string form. |
| 5 === "5" | false | Different types; no coercion. |
| [] === [] | false | Distinct object references. |

For object-to-primitive conversion, JavaScript consults conversion methods such as valueOf() and toString() according to conversion hints. These are common patterns, not an exhaustive statement of the specification.

Prefer strict equality unless you intentionally need loose-equality behaviour.

#### Short-circuit evaluation

Logical `&&` and `||` evaluate from left to right and can stop as soon as the result is determined. They return one of the operand values, not necessarily a Boolean.

```js
console.log(false || 1 || 2); // 1
console.log(true || 1);       // true
console.log(0 && "hello");    // 0
console.log("yes" && 42);     // 42
```

- `A || B`: if `A` is truthy, return `A`; otherwise evaluate and return `B`.
- `A && B`: if `A` is falsy, return `A`; otherwise evaluate and return `B`.

This is commonly used for fallback values and conditional evaluation. For nullish-only fallback, consider `??` because `||` also treats `0`, `false` and `""` as falsy.

#### Bitwise operators

Bitwise operators work on the 32-bit integer representation of numeric operands (with unsigned behaviour for `>>>`). They are different from logical operators.

| Operator | Name | Meaning |
|---|---|---|
| `&` | AND | Bit is 1 only if both bits are 1. |
| `|` | OR | Bit is 1 if either bit is 1. |
| `^` | XOR | Bit is 1 when the two bits differ. |
| `~` | NOT | Flips the bits. |
| `<<` | Left shift | Shifts left; zero bits enter from the right. |
| `>>` | Signed right shift | Shifts right while preserving the sign bit. |
| `>>>` | Zero-fill right shift | Shifts right while filling from the left with zeros. |

#### Truncating a floating-point number

Use `Math.trunc()` when you want to remove the fractional part by rounding toward zero.

```js
console.log(Math.trunc(23.9));  // 23
console.log(Math.trunc(-23.9)); // -23
```

The rounding methods behave differently:

| Method | 23.9 | -23.9 | Meaning |
|---|---:|---:|---|
| Math.trunc() | 23 | -23 | Removes the fractional part, toward zero. |
| Math.floor() | 23 | -24 | Rounds down toward negative infinity. |
| Math.ceil() | 24 | -23 | Rounds up toward positive infinity. |
| Math.round() | 24 | -24 | Rounds to nearest integer (half values toward +∞). |

The bitwise shortcut `value | 0` also truncates many finite numbers toward zero:

```js
console.log(23.9 | 0);  // 23
console.log(-23.9 | 0); // -23
```

**Avoid using `| 0` as a general number conversion.** Bitwise operators convert the operand to a signed 32-bit integer, so large values can overflow/wrap and values such as `NaN` or `Infinity` convert to zero. Prefer `Math.trunc()` unless you specifically need 32-bit bitwise semantics.

#### Unary and related operators

```js
const value = 10;
console.log(typeof value); // "number"

const item = { x: 5, y: 10 };
delete item.x;
console.log(item); // { y: 10 }

function Person(name) {
  this.name = name;
}
const person = new Person("John");

const missingValue = void 0; // undefined
```

- `typeof` returns a string describing the type.
- `delete` removes a configurable object property; it does not delete a variable binding.
- `new` creates an instance and invokes a constructor with the new object as `this`.
- `void expression` evaluates the expression and returns `undefined`.

#### Avoid `eval()` with untrusted input

`eval()` executes a string as JavaScript code. Evaluating untrusted input can allow arbitrary code execution and creates security and optimization concerns. Prefer purpose-built alternatives such as `JSON.parse()` for JSON data, or ordinary functions and data structures.

```js
const jsonText = '{"name":"John","age":30}';
const user = JSON.parse(jsonText);

console.log(user.name); // John
```

Do not use `eval()` to parse JSON.

### Value semantics: primitives and objects

JavaScript function arguments are **always passed by value**. When an argument is an object, the value being copied is a reference to that object. This is sometimes informally called "pass by reference", but the reference itself is passed by value.

**Primitive argument:**

```js
function updateNumber(value) {
  value = 99;
}

let score = 10;
updateNumber(score);
console.log(score); // 10
```

The parameter receives a copy of the primitive value. Reassigning the parameter does not change the caller's variable.

**Object argument:**

```js
function updateUser(user) {
  user.name = "Jane";         // Mutates the shared object
  user = { name: "Different" }; // Reassigns only the local parameter
}

const person = { name: "John" };
updateUser(person);

console.log(person.name); // Jane
```

The function receives a copy of the reference, so it can mutate the referenced object. Reassigning the local parameter does not reassign the caller's variable.

**Key takeaway:** JavaScript uses pass-by-value. For objects, the copied value is an object reference.

### Creating, accessing and updating arrays

The array literal (`[]`) is the usual and clearest way to create an array. Indexes are zero-based, and `length` reports the number of positions up to the highest index plus one.

```js
const fruits = ["Apple", "Banana", "Orange"];

console.log(fruits[0]); // "Apple"
fruits[1] = "Grapes";
fruits.push("Mango");
const lastFruit = fruits.pop();

console.log(fruits); // ["Apple", "Grapes", "Orange"]
console.log(lastFruit); // "Mango"
console.log(fruits.length); // 3
```

You can also create arrays with `new Array()`, but be careful: a single numeric argument creates an array with that length (and empty slots), rather than an array containing that number.

```js
const a = new Array(3);       // three empty slots
const b = new Array(3, 4);    // [3, 4]
const c = [3];                // [3] — usually clearer
const empty = [];             // empty array
```

Assigning beyond the current end creates empty slots:

```js
const items = [];
items[2] = "Third";
console.log(items.length); // 3
console.log(items); // [empty × 2, "Third"]
```

**Iteration:** use `for...of` when you need values, `forEach()` for callback-based side effects, and an indexed `for` loop when you need the index or precise control. Avoid treating `for...in` as the normal array-value loop; it iterates property keys.

```js
for (const fruit of fruits) {
  console.log(fruit);
}

fruits.forEach((fruit, index) => {
  console.log(index, fruit);
});
```

### Array methods

Arrays provide methods for adding, removing, searching, transforming and aggregating elements.

| Method | Purpose | Mutates original? |
|---|---|---:|
| `push()` / `pop()` | Add/remove at the end. | Yes |
| `unshift()` / `shift()` | Add/remove at the beginning. | Yes |
| `splice()` | Insert, replace or remove elements at indexes. | Yes |
| `slice()` | Return a shallow copy of a selected range. | No |
| `concat()` | Return a new combined array. | No |
| `join()` | Join elements into a string. | No |
| `toString()` | Return a comma-separated string representation. | No |
| `indexOf()` / `includes()` | Search for a value. | No |
| `find()` | Return the first matching element. | No |
| `findIndex()` | Return the index of the first matching element, or -1 if none matches. | No |
| `at()` | Return the element at an index; negative indexes count from the end. | No |
| `lastIndexOf()` | Return the last index of a matching value, or -1 if absent. | No |
| `every()` | Return true when every present element passes the predicate. | No |
| `some()` | Return true when at least one present element passes the predicate. | No |
| `reverse()` | Reverse the elements in place. | Yes |
| `filter()` | Return all elements that pass a predicate. | No |
| `map()` | Transform each element into a new array. | No |
| `forEach()` | Run a callback for each present element. | No (unless callback mutates data) |
| `reduce()` | Accumulate elements into one result. | No (unless callback mutates data) |
| `sort()` | Sort elements in place. | Yes |

Examples:

```js
const values = [1, 2, 3, 4, 5];

console.log(values.join("-")); // "1-2-3-4-5"

console.log(values.toString()); // "1,2,3,4,5"
console.log(values.indexOf(3)); // 2
console.log(values.includes(3)); // true

const combined = values.concat([6, 7]); // new array; values unchanged

const first = values.shift();  // 1; values is now [2, 3, 4, 5]
values.unshift(1);             // values is [1, 2, 3, 4, 5]

const selected = values.slice(1, 4); // [2, 3, 4]; original unchanged
const removed = values.splice(1, 2); // removes [2, 3] from values

const even = values.filter(value => value % 2 === 0);
const doubled = values.map(value => value * 2);
const firstOverThree = values.find(value => value > 3);
const firstEvenIndex = values.findIndex(value => value % 2 === 0); // 1
const lastValue = values.at(-1); // 5
const hasEven = values.some(value => value % 2 === 0); // true
const allPositive = values.every(value => value > 0); // true
const reversed = [...values].reverse(); // copy first to avoid mutating values
const total = values.reduce((sum, value) => sum + value, 0);
```

**Return-value reminders:**

- `push(...items)` and `unshift(...items)` return the new array length.
- `pop()` and `shift()` return the removed element, or `undefined` for an empty array.
- `toString()` returns a comma-separated string; `join(separator)` lets you choose the separator.
- `indexOf(value)` returns the first matching index or `-1`; `includes(value)` returns a Boolean.
- `find(callback)` returns the first matching element or `undefined`; use `findIndex(callback)` when you need its index.
- `reverse()` and `sort()` mutate the original array and return that same array. Default `sort()` compares string representations; use a numeric comparator.

**Important differences:**

- `slice(start, end)` returns a shallow copy and does not mutate the source array; the end index is excluded.
- `splice(start, deleteCount, ...items)` mutates the array and returns the removed elements.
- `map()` returns a new array containing callback results.
- `forEach()` returns `undefined`; use it for side effects rather than creating a transformed array.
- `filter()` returns a new array containing elements whose predicate is truthy.
- `reduce()` combines elements into an accumulated result. Supplying an initial accumulator value avoids edge cases with empty arrays.
- `sort()` mutates the original array and sorts values as strings by default. Use a comparator for numeric sorting:

```js
const numbers = [3, 1, 20, 4];
numbers.sort((a, b) => a - b);
console.log(numbers); // [1, 3, 4, 20]
```

**Array length and sparse slots:**

The `length` property is one greater than the highest array index. Reducing it truncates the array; assigning a value beyond the current end extends the length and leaves unassigned positions as **empty slots (holes)**.

```js
const values = [1, 2, 3, 4, 5];
values.length = 3;
console.log(values); // [1, 2, 3]

const sparse = [1, 2, 3, 4];
sparse[10] = 5;

console.log(sparse.length); // 11
console.log(sparse); // [1, 2, 3, 4, empty × 6, 5]
console.log(8 in sparse); // false
```

A hole is not the same as an explicit `undefined` element. Many array iteration methods such as `map()` skip holes, while methods such as `includes()` treat a hole as `undefined`.

### Array.from() as a mapping alternative

`Array.from()` creates a new array from an iterable or array-like value. Its optional second argument is a mapping function, which is applied to each element as the new array is created.

```js
const dogs = [
  { name: "Rio", age: 2 },
  { name: "Mac", age: 3 },
  { name: "Bruno", age: 5 }
];

const dogNames = Array.from(dogs, ({ name }) => name);

console.log(dogNames); // ["Rio", "Mac", "Bruno"]
```

For an existing array, `dogs.map(({ name }) => name)` is usually the simpler and more idiomatic choice. `Array.from(iterable, mapFn)` is useful when the input is array-like or iterable and you want to create and transform the result in one step.

### Removing duplicate values with Set

A `Set` stores unique values. Converting an array to a Set and spreading it back into an array removes repeated values while preserving the first-seen insertion order.

```js
const values = [1, 3, 2, 3, 2, 1, true, false, true, "Ayush", 2, 3];

const uniqueValues = [...new Set(values)];

console.log(uniqueValues);
// [1, 3, 2, true, false, "Ayush"]
```

**Important:** Set compares objects by identity/reference, not by their property contents. Two separately created objects such as `{ id: 1 }` and `{ id: 1 }` are still different Set values. For object deduplication by a key, use a Map or another explicit key-based approach.

### Iteration and object enumeration

Different iteration constructs expose different things.

| Construct | Iterates over | Typical use |
|---|---|---|
| `for...in` | Enumerable property keys (including inherited enumerable keys). | Plain objects, with ownership checks when needed. |
| `for...of` | Values produced by an object's iterator. | Arrays, strings, Maps, Sets and other iterables. |
| `Object.keys(obj)` | Own enumerable string keys. | Get an array of own property names. |
| `Object.values(obj)` | Own enumerable string values. | Get an array of own property values. |
| `Object.entries(obj)` | Own enumerable `[key, value]` pairs. | Iterate both key and value. |

```js
const arr = [3, 5, 7];
arr.label = "numbers";

for (const key in arr) {
  console.log(key); // "0", "1", "2", "label"
}

for (const value of arr) {
  console.log(value); // 3, 5, 7
}
```

Avoid using `for...in` as the default way to loop over array values. It iterates enumerable keys and can include extra or inherited properties.

For objects:

```js
const circle = {
  radius: 1,
  draw() {
    console.log("draw");
  }
};

console.log(Object.keys(circle));   // ["radius", "draw"]
console.log(Object.values(circle)); // [1, function]
console.log(Object.entries(circle)); // [["radius", 1], ["draw", function]]

console.log("radius" in circle); // true
console.log(Object.hasOwn(circle, "radius")); // true
```

The `in` operator checks the object and its prototype chain. `Object.hasOwn(obj, key)` checks only an object's own property.

### Object APIs and property descriptors

Objects contain **properties** (data) and can also contain **methods** (functions stored as properties).

Common object APIs:

| API | Purpose |
|---|---|
| `Object.keys(obj)` | Own enumerable string keys. |
| `Object.values(obj)` | Own enumerable string-keyed values. |
| `Object.entries(obj)` | Own enumerable `[key, value]` pairs. |
| `Object.assign(target, source)` | Copies enumerable own properties into the target. |
| `Object.hasOwn(obj, key)` | Tests whether a property belongs directly to the object. |
| `Object.getOwnPropertyDescriptor(obj, key)` | Gets a property's descriptor. |

`Object.assign()` performs a **shallow copy**: nested objects remain shared references.

Each ordinary data property has three important descriptor flags:

- **writable:** whether the property's value can be changed through ordinary assignment.
- **enumerable:** whether it appears in common enumeration operations such as `Object.keys()` and `for...in`.
- **configurable:** whether the property can be deleted and its descriptor attributes can generally be changed.

```js
const user = { name: "John" };

const descriptor = Object.getOwnPropertyDescriptor(user, "name");
console.log(descriptor);
// { value: "John", writable: true, enumerable: true, configurable: true }

Object.defineProperty(user, "id", {
  value: 101,
  writable: false,
  enumerable: true,
  configurable: false
});
```

Properties created with an object literal normally have all three flags set to `true`. Properties added using `Object.defineProperty()` default to `false` for omitted flags.

#### Object assignment, entries and immutable updates

```js
const first = { a: 1 };
const second = { b: 2 };

const merged = Object.assign({}, first, second);
console.log(merged); // { a: 1, b: 2 }

const entries = Object.entries(merged);
console.log(entries); // [["a", 1], ["b", 2]]

const updated = { ...merged, b: 3 };
console.log(updated); // { a: 1, b: 3 }
console.log(merged);  // { a: 1, b: 2 }
```

- `Object.assign()` writes into its first argument (the target).
- `Object.entries()` returns own enumerable string-keyed pairs.
- Object spread copies enumerable own properties into a new object.
- Both `Object.assign()` and object spread are shallow; nested references remain shared.

### Symbols and inheritance

A **Symbol** is a primitive value that is unique. Symbols are often used as property keys when a library needs a key unlikely to collide with string property names.

```js
const internalId = Symbol("id");
const user = {
  name: "John",
  [internalId]: 101
};

console.log(user[internalId]); // 101
```

Symbol-keyed properties are not returned by `Object.keys()` or `Object.entries()`. Use `Object.getOwnPropertySymbols()` or `Reflect.ownKeys()` when they are needed.

The **`super`** keyword is used in a derived class to access parent-class behaviour. In a derived constructor, `super(...args)` must be called before using `this`.

```js
class Animal {
  constructor(name) {
    this.name = name;
  }

  speak() {
    return this.name + " makes a sound";
  }
}

class Dog extends Animal {
  constructor(name, breed) {
    super(name);
    this.breed = breed;
  }

  speak() {
    return super.speak() + " and barks";
  }
}
```

#### Prototype-chain lookup and constructor inheritance

When JavaScript cannot find a property directly on an object, it checks that object's prototype, then the prototype's prototype, continuing until the chain ends at `null`. This is **prototype-chain lookup**.

```js
function Person(name) {
  this.name = name;
}

Person.prototype.greet = function () {
  return `Hello, my name is ${this.name}`;
};

const john = new Person("John");

console.log(john.greet()); // Hello, my name is John
console.log(Object.hasOwn(john, "greet")); // false
console.log(Object.hasOwn(Person.prototype, "greet")); // true
```

The instance does not own `greet`; lookup finds it on `Person.prototype`.

A constructor-function inheritance pattern connects the instance's prototype to the parent's prototype while calling the parent constructor to initialize instance data:

```js
function A() {
  this.value = 42;
}

A.prototype.show = function () {
  return this.value;
};

function B() {
  A.call(this); // Initialize B's instance using A's constructor.
}

B.prototype = Object.create(A.prototype);
B.prototype.constructor = B;

const instance = new B();
console.log(instance.show()); // 42
```

- `A.call(this)` runs the parent constructor with the new child instance as `this`.
- `Object.create(A.prototype)` makes `B.prototype` inherit from `A.prototype`.
- Restoring `B.prototype.constructor` keeps the conventional constructor property pointing to `B`.
- The inherited method executes with the child instance as `this` when called as `instance.show()`.

To inspect the chain:

```js
function getPrototypeChain(value) {
  const chain = [];
  let current = Object.getPrototypeOf(value);

  while (current !== null) {
    chain.push(current);
    current = Object.getPrototypeOf(current);
  }

  return chain;
}

const chain = getPrototypeChain([]);
console.log(chain[0] === Array.prototype); // true
console.log(chain[1] === Object.prototype); // true
```

For an ordinary array, the chain is `Array.prototype` → `Object.prototype` → `null`. The array instance itself is not included in this returned list.

### Memory and Scope

#### Memory: stack and heap

The stack and heap are useful **conceptual models** for understanding memory.

- The **call stack** tracks active function calls and execution contexts.
- The **heap** is commonly used for dynamically allocated data such as objects.
- Do not assume that every primitive is physically stored on the stack and every object is always physically stored on the heap. The JavaScript language specification does not prescribe that simple physical layout.

```mermaid
flowchart LR
    subgraph S["Call stack (conceptual)"]
      A["Global context"]
      B["Function context"]
      A --> B
    end
    subgraph H["Heap (conceptual)"]
      C["Object: person"]
      D["Array: fruits"]
    end
    B -. "references" .-> C
    B -. "references" .-> D
```

A stack overflow is commonly associated with excessive or unbounded function recursion. A normal `while` loop by itself does not necessarily cause a stack overflow. The memory heap is also different from a heap data structure.

#### Lexical scope and variable lookup

**Scope** determines where a variable can be accessed. JavaScript uses **lexical scope**: inner code can access names from enclosing scopes, but enclosing code cannot access names declared only inside a nested scope.

The main scope types are:

- **Global scope:** Names available in the global execution context.
- **Function scope:** A `var` declared inside a function is available throughout that function.
- **Block scope:** `let` and `const` declared inside a block—such as an `if` block or loop—are available only within that block.

> **Remember:** `var` is function-scoped (or top-level global-scoped in a script); `let` and `const` are block-scoped.

When JavaScript evaluates a variable name, it searches the current scope and then continues outward through enclosing scopes.

- If a binding exists and its value is `undefined`, reading it returns `undefined`.
- If no accessible binding exists, reading it throws a `ReferenceError`.

```js
function foo() {
  var localValue = 10;
}

foo();
console.log(localValue); // ReferenceError: localValue is not defined
```

An assignment without a local declaration can update an existing outer binding:

```js
var d = 70;

function updateOuter() {
  d = 40;
}

updateOuter();
console.log(d); // 40
```

If no binding exists anywhere, assigning to that name throws a `ReferenceError` in strict mode. In non-strict mode, such an assignment can create a global property.

**Key takeaway:** Scope controls which bindings a function can read or update. A missing binding is not the same as a binding whose value is `undefined`.

### Global, function and block scope examples

#### 1. Global scope and `var` hoisting

A top-level declaration in a classic script is available from the global scope. A `var` binding is initialized to `undefined` during environment setup; its assignment happens later when execution reaches that line.

```js
console.log(a); // undefined
var a = 12;

console.log(a); // 12
```

This is related to **hoisting**. The declaration is established before the statements execute, but the assignment is not moved to the top.

#### 2. Function scope

A variable declared with `var` inside a function belongs to that function. It cannot be accessed from outside the function.

```js
function foo() {
  var a = 10;
  var b = 20;
  var c = 30;
}

foo();

console.log(a); // ReferenceError
console.log(b); // ReferenceError
```

The function's local bindings are not visible to the outer scope.

#### 3. Block scope and the temporal dead zone

`let` and `const` are block-scoped. Their bindings exist when the scope is created, but they remain uninitialized until execution reaches the declaration. Reading one before initialization throws a **ReferenceError**.

```js
console.log(a); // undefined
var a = 12;

// console.log(b); // ReferenceError: Cannot access 'b' before initialization
let b = 13;
```

The time between entering the scope and initializing `b` is the **temporal dead zone (TDZ)**.

#### 4. Assignment can update an outer binding

When a function assigns to a name without declaring a local variable, JavaScript resolves that name through the **lexical scope chain**. If an outer binding already exists, the assignment updates it.

```js
var d = 70;
var e = 80;
var f = 90;

function bar() {
  d = 40;
  e = 50;
  f = 60;

  console.log(d, e, f); // 40 50 60
}

bar();

console.log(d, e, f); // 40 50 60
```

There are no local declarations for `d`, `e` or `f` inside `bar`, so the assignments update the existing outer bindings.

**Important:** If no binding exists, an undeclared assignment throws a `ReferenceError` in strict mode. In non-strict classic scripts it may create a global property; this accidental-global behaviour should be avoided. Declare variables with `let`, `const` or `var` intentionally.

**Key takeaway:** Variable lookup starts in the current scope and searches outward. A local declaration creates a new binding; an assignment without a local declaration may update an existing outer binding.


#### Block scope: `let`, `const` and `var`

A block is code enclosed in curly braces `{}`. Variables declared with **`let`** and **`const`** are limited to the block where they are declared. **`var`** is function-scoped, so an `if` block does not limit its visibility.

```js
function scopeDemo() {
  if (true) {
    let blockLet = 10;
    const blockConst = 20;
    var functionVar = 30;
  }

  console.log(functionVar); // 30
  // console.log(blockLet);  // ReferenceError
  // console.log(blockConst); // ReferenceError
}

scopeDemo();
```

The key distinction is scope, not reassignment: `let` can be reassigned, `const` cannot be rebound, and both are block-scoped.

The following example demonstrates why `let` disappears outside the block while `var` remains available in the containing function:

```js
function blockDemo() {
  if (true) {
    let b = 20;
    var a = 10;

    console.log(a, "a"); // 10
    console.log(b, "b"); // 20
  }

  console.log(a, "a"); // 10: var is function-scoped
  // console.log(b, "b"); // ReferenceError: b is block-scoped
}

blockDemo();
```

When the same code is written at the top level of a classic script, top-level `var` is also accessible from the script's global scope. In an ES module, top-level `var` is module-scoped rather than a property on the global object.


#### Closures and lexical environments

**Lexical scope** is determined by where code is written. A function can access variables in its own scope and, through the environment chain, in its enclosing scopes.

A **closure** is a function together with the lexical environment it can access. If an outer function returns an inner function that refers to an outer variable, the inner function can keep using that variable after the outer function has returned. The outer function does not need to remain on the call stack.

```js
function createCounter() {
  let count = 0;

  return function increment() {
    count += 1;
    return count;
  };
}

const counter = createCounter();

console.log(counter()); // 1
console.log(counter()); // 2
```

Here, `increment` retains access to the `count` binding from `createCounter`. Each call updates the same retained binding.

Each call to a closure factory creates a distinct lexical environment. Two counters created by calling the same factory therefore maintain independent state:

```js
function buildCounter(start) {
  let count = start;
  return () => count++;
}

const counter1 = buildCounter(5);
const counter2 = buildCounter(5);

console.log(counter1()); // 5
console.log(counter1()); // 6
console.log(counter2()); // 5
```

Recursive calls to an inner function created in the same outer invocation share that outer lexical binding; recursion does not create a fresh copy of the closed-over variable.

**Call stack vs lexical environment:**
- The **call stack** tracks which functions are actively executing.
- **Lexical environments** hold bindings and link to enclosing environments for variable lookup.
- A function's execution can return and leave the call stack while a closure keeps the environment it needs available.

For nested functions, start variable lookup in the innermost environment and follow the lexical chain outward. A variable declared inside a nested function is not automatically visible in its parent.

**Key takeaway:** Closures preserve access to the lexical environments a function needs; the call stack alone does not determine variable accessibility.

### Nested functions and the returned function

A nested function can access bindings from all enclosing lexical environments:

```js
const a = 10;

function foo() {
  const b = 20;

  function bar() {
    const c = 30;
    console.log(a + b + c); // 60
  }

  console.log(a + b); // 30
  return bar;
}

const result = foo(); // foo runs and returns the function bar
result();              // bar runs later and logs 60
```

Here, `bar` can still read `b` after `foo` has returned because the returned function retains access to the lexical environment it needs.

**Important difference:**

- `return bar;` returns the function itself. The caller can invoke it later.
- `return bar();` invokes `bar` immediately and returns the value produced by that call.

The two forms are not interchangeable.




## Execution and Functions

### Type checks

The `typeof` operator returns the type of a value. Remember these behaviours:

```js
typeof "hello";       // "string"
typeof 42;            // "number"
typeof true;          // "boolean"
typeof undefined;     // "undefined"
typeof null;          // "object" (historical JavaScript quirk)
typeof [];            // "object"
typeof ({ name: "John" }); // "object"
typeof function () {}; // "function"
```

**Remember:** `typeof` reports arrays and ordinary objects as `"object"`. Functions are callable objects but `typeof function () {}` returns `"function"`. Use `Array.isArray(value)` when you specifically need to identify an array.

Use `Array.isArray(value)` to check whether a value is an array:

```js
Array.isArray([]);  // true
Array.isArray({});  // false
```

### Execution contexts and call stack

An **execution context** is the environment in which JavaScript code is evaluated.

Commonly discussed contexts:

- **Global execution context** for top-level code.
- **Function execution context** created when a function is called.

A function call adds an execution context to the call stack. When the function returns, that context is removed. The global environment remains available after top-level code finishes.

```mermaid
flowchart TD
    A["Global context"] --> B["Call function A"]
    B --> C["Function A context pushed"]
    C --> D["Call function B"]
    D --> E["Function B context pushed"]
    E --> F["Function B returns / popped"]
    F --> G["Function A continues"]
    G --> H["Function A returns / popped"]
    H --> I["Global context remains"]
```

### Browser event loop and queues

This is a **simplified model of the browser JavaScript event loop**. It explains how synchronous JavaScript, the call stack, Promise microtasks and timer/event tasks are coordinated.

![Simplified browser JavaScript event loop showing the call stack, Web APIs, Promise microtask queue and callback task queue](images/browser-event-loop.webp)

A useful step-by-step mental model:

1. **Run the current task:** Synchronous JavaScript executes on the call stack. A timer callback or event handler cannot interrupt code that is already running.
2. **Wait for the stack to become empty:** The event loop does not run another JavaScript callback on top of the current synchronous execution.
3. **Drain the microtask queue:** At the microtask checkpoint, Promise handlers and other microtasks are processed. Newly queued microtasks are also processed before moving to the next task.
4. **Select the next task:** When the microtask queue is empty, the host environment can select an eligible task, such as a timer callback or an event callback.
5. **Repeat:** The selected callback runs as JavaScript on the call stack; when it completes, the event loop reaches another microtask checkpoint.

**Priority:** Microtasks are processed before the event loop selects the next task. This is often shortened in teaching material to "microtasks have higher priority than macrotasks". More precisely, browsers have multiple task sources/queues and scheduling rules, not one single universal macrotask queue.

**Important:** If the call stack is not empty, the current JavaScript execution continues; queued work waits. "Do nothing" is only a shorthand for "do not start another JavaScript callback while the current synchronous task is still running".

**Terminology note:** Promise reactions are microtasks. Timer callbacks and many event callbacks are tasks (often called macrotasks in teaching material). The event-loop diagram is a learning aid rather than a complete specification of browser scheduling.

### Synchronous and asynchronous JavaScript

**Synchronous code** runs in sequence on the current call stack. The next statement waits until the current statement or function finishes.

```js
console.log("Before");
function syncTask() {
  console.log("Task 1");
  console.log("Task 2");
}
syncTask();
console.log("After");

// Before
// Task 1
// Task 2
// After
```

**Asynchronous operations** let JavaScript continue running other work while an operation is pending. A later callback or Promise continuation runs when the operation is ready and the event loop can process it.

```js
console.log("Before");

setTimeout(() => {
  console.log("Task 2 (later)");
}, 0);

console.log("After");

// Before
// After
// Task 2 (later)
```

The timer does not pause the thread, and a zero-delay timer is not immediate. Its callback becomes eligible after the delay and waits until the current synchronous task finishes. Asynchronous does not automatically mean parallel: browser JavaScript callbacks still run on the main thread unless work is moved to another execution context, such as a Web Worker.

**Common clues:** callback-based APIs, Promise-returning functions such as `fetch()`, and `async`/`await`. A callback itself is not necessarily asynchronous; it can be invoked immediately or later. See [Browser event loop and queues](#browser-event-loop-and-queues) for task and microtask scheduling.

### JSON rules and practical notes

JSON is a text data format, not a JavaScript object literal. Its syntax is deliberately stricter:

- Object property names and string values use **double quotes**.
- Values can be strings, numbers, objects, arrays, `true`, `false` or `null`.
- No comments, trailing commas, single-quoted strings, `undefined`, functions, symbols or `BigInt` values.
- JSON numbers do not support `NaN` or `Infinity`.
- Objects use `{}`; arrays use `[]`. Commas separate members/items.

```json
{
  "name": "John",
  "age": 30,
  "isStudent": false,
  "hobbies": ["reading", "gaming"],
  "address": {
    "city": "New York",
    "zipcode": "10001"
  },
  "isMarried": null
}
```

`JSON.parse(text)` converts valid JSON text into a JavaScript value. Invalid JSON throws a `SyntaxError`, so use `try/catch` when input may be malformed:

```js
try {
  const user = JSON.parse('{"name":"John","age":30}');
  console.log(user.name); // John
} catch (error) {
  console.error("Invalid JSON:", error);
}
```

`JSON.stringify(value)` serializes supported JavaScript values into JSON text. It can also pretty-print with the third `space` argument:

```js
const user = { name: "John", age: 30 };
console.log(JSON.stringify(user));
// {"name":"John","age":30}
console.log(JSON.stringify(user, null, 2));
// Indented JSON text
```

Important serialization behaviour:
- `undefined`, function and symbol properties are omitted from objects; corresponding array entries become `null`.
- A top-level `undefined`, function or symbol produces `undefined`, not a JSON string.
- `NaN` and `Infinity` serialize as `null`; `BigInt` throws unless explicitly handled.
- `Date` values normally serialize through `toJSON()` as ISO strings; circular references throw.
- JSON round-tripping is not a general deep-clone method because it loses or changes values that JSON cannot represent.

**JSON in APIs:** use `response.json()` to read a JSON response body. For a JSON request body, serialize the JavaScript value and set the content type:

```js
const response = await fetch("/api/users", {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({ name: "John", age: 30 })
});
```

The `response.json()` method is asynchronous and returns a Promise. Check `response.ok` separately because an HTTP 404 or 500 does not normally reject the Promise returned by `fetch()`.

**JSON Schema** describes and validates the expected structure and constraints of JSON data, such as required properties, types, ranges and allowed values. It is a validation vocabulary; it does not automatically validate data unless an application uses a JSON Schema validator.

**JSON vs XML:** JSON is commonly concise and convenient for API data exchange. XML uses explicit tags and supports document-oriented markup and related standards. Neither format is universally better; choose based on the system and integration requirements.

**JSONP:** JSON with Padding is a legacy technique that loads a cross-origin response through a `<script>` element and invokes a named callback. It is not ordinary JSON and has significant security and design limitations. Prefer CORS-enabled `fetch()`/HTTP APIs for modern applications; JSONP is not a general security-policy bypass.

**Security:** Treat received JSON as untrusted input. Validate its shape and business rules, enforce authorization on the server, and safely encode values when displaying them. `JSON.parse()` parses data; do not use `eval()` to parse JSON. Avoid exposing secrets in serialized payloads or logs.

### Callbacks

A **callback** is a function passed to another function so the receiving function can call it—often after completing some work. "Callback" describes how the function is used; it is not a special kind of function.

```js
function printResult(result) {
  console.log(result);
}

function calculateSum(a, b, callback) {
  const result = a + b;
  callback(result);
}

calculateSum(2, 3, printResult); // 5
```

Here, `printResult` is the callback. The receiving function performs the calculation and invokes the supplied callback with the result. A callback can be synchronous or asynchronous; the term itself does not guarantee asynchronous execution.

Callbacks can sequence dependent tasks. Deeply nested callbacks can form a **callback pyramid** (often called callback hell), making control flow harder to read and maintain.

**Key takeaway:** A callback hands follow-up work to a function, but deeply nested callback chains can become difficult to maintain.

### Asynchronous callback example

A callback can be invoked later, after an asynchronous operation completes. For example, a food-ordering function can notify the caller when the order is ready:

```js
function orderFood(callback) {
  console.log("Order received");

  setTimeout(() => {
    callback("Food is ready");
  }, 2000);
}

function notifyCustomer(message) {
  console.log(message);
}

orderFood(notifyCustomer);

console.log("You can continue doing other work");
```

**Output order:**

```text
Order received
You can continue doing other work
Food is ready
```

The `orderFood` function receives a function reference. It invokes that callback later, when the timer callback runs. This is an example of **inversion of control**: the caller supplies the follow-up function, and the receiving function decides when to invoke it.

The delay is illustrative; a real ordering system would usually notify the caller when its network or service operation completes rather than use a fixed timer.


### JSON: JavaScript Object Notation

**JSON** is a language-independent text format for exchanging structured data. Its syntax is inspired by JavaScript object-literal notation, but JSON is not a JavaScript object and supports a smaller set of value types.

Common JSON values are objects, arrays, strings, numbers, booleans and `null`. JSON does not support functions, `undefined`, symbols or comments.

```js
const user = { name: "John", age: 30 };

const jsonText = JSON.stringify(user); // Object -> JSON string
const parsedUser = JSON.parse(jsonText); // JSON string -> object

console.log(parsedUser.name); // John
```

Use `JSON.stringify()` to serialize supported JavaScript values and `JSON.parse()` to parse valid JSON text. Parsing can throw a `SyntaxError` when the input is invalid.

#### Formatting and filtering JSON output

`JSON.stringify(value, replacer, space)` accepts optional `replacer` and `space` parameters.

**Pretty-print with an indentation value:**

```js
const data = { alpha: "A", beta: "B" };

console.log(JSON.stringify(data, null, 2));
```

Output:

```json
{
  "alpha": "A",
  "beta": "B"
}
```

The third argument can also be a tab string:

```js
JSON.stringify(data, null, "\t");
```

**Replacer array:** include only the listed property names.

```js
const user = { id: 1, name: "Ava", password: "secret" };

console.log(JSON.stringify(user, ["id", "name"], 2));
// Includes id and name; omits password.
```

**Replacer function:** transform or omit values during serialization.

```js
const safeJson = JSON.stringify(user, (key, value) => {
  if (key === "password") return undefined;
  return value;
}, 2);
```

Use the replacer carefully: returning `undefined` omits an object property (or produces `null` for an array slot). JSON.stringify also omits function-valued and undefined-valued object properties by default.


### Promises and `fetch()`

A **Promise** represents the eventual outcome of an operation. It can be in one of three states:

- **Pending:** The operation has not finished.
- **Fulfilled:** It finished successfully and produced a value.
- **Rejected:** It failed.

Calling `fetch()` gives you a promise for a future result—not the result itself. `fetch()` starts the request and immediately returns a Promise; it does not make the rest of the program wait for the network response.

```js
console.log("A");

fetch(url).then((response) => {
  console.log(response);
});

console.log("B");
```

The broad order is:
1. `"A"` is logged.
2. `fetch()` starts the request and returns a Promise.
3. `"B"` is logged without waiting for the network.
4. Once the request completes, the registered Promise handler can run.

The first fulfillment handler receives a **`Response` object**, not the parsed data. Calling `response.json()` reads and parses the response body asynchronously and returns another Promise:

```js
fetch(url)
  .then(response => response.json())
  .then(data => {
    // Use the parsed data here.
  })
  .catch(error => {
    // Handle a rejection here.
  })
  .finally(() => {
    // Runs after the chain settles.
  });
```

**Important:** A non-2xx HTTP status, such as 404, usually does not by itself reject the Promise returned by `fetch()`. Network failures can reject it. Check the response status separately when it matters:

```js
fetch(url)
  .then(response => {
    if (!response.ok) {
      throw new Error(`HTTP error: ${response.status}`);
    }

    return response.json();
  })
  .then(data => console.log(data))
  .catch(error => console.error(error));
```

Promise handlers are scheduled as **microtasks** when their Promise settles. The browser handles the network request through its host APIs; the `.then()` callback itself runs later through the JavaScript event loop.

**Key takeaway:** `fetch()` gives you a Promise immediately. Its first handler receives a `Response`; parsing the body is a separate asynchronous step.

### Fetch API: request options and response handling

`fetch()` accepts a URL and an optional options object. Common options include:

- **method:** HTTP method, such as GET or POST.
- **headers:** Request metadata, such as content type or authorization.
- **body:** Data sent with methods that support request bodies; JSON should be serialized with `JSON.stringify()`.
- **mode / credentials / cache:** Control aspects of browser request behaviour.

```js
async function createUser(user) {
  const response = await fetch("/api/users", {
    method: "POST",
    headers: {
      "Content-Type": "application/json"
    },
    body: JSON.stringify(user)
  });

  if (!response.ok) {
    throw new Error(`HTTP error: ${response.status}`);
  }

  return response.json();
}
```

A `Response` exposes properties such as `status`, `ok`, `statusText` and `headers`. Consume the body using the method matching its representation:

| Method | Reads response as |
|---|---|
| `response.json()` | Parsed JSON value. |
| `response.text()` | Text string. |
| `response.blob()` | Blob, often useful for media/binary data. |
| `response.arrayBuffer()` | Raw binary data as an ArrayBuffer. |

The response body is generally consumed once; clone the response first if the body needs to be read more than once.

**CORS (Cross-Origin Resource Sharing):** Browsers restrict scripts from reading certain cross-origin responses unless the server allows the origin through the appropriate CORS response headers. Setting `mode: "no-cors"` is not a general workaround: it produces an opaque response that JavaScript cannot read normally.

For user-provided values in query strings, encode the value rather than concatenating raw text:

```js
const search = "John & Jane";
const url = `/api/users?query=${encodeURIComponent(search)}`;
```

**Key takeaway:** Check `response.ok`, then parse the response using the method that matches its content type. Browser CORS policy is controlled by the server's response headers and the browser.



### Fetch API: practical request patterns

The Fetch API is a browser interface for HTTP requests. It returns a Promise that fulfils with a `Response`; it normally rejects only for network-level failures, invalid request setup or similar failures—not simply because the server returned a 4xx or 5xx status. Check `response.ok` (true for status 200–299) before treating the response as successful.

**GET JSON with `.then()`:**

```js
fetch("https://jsonplaceholder.typicode.com/todos/1")
  .then(response => {
    if (!response.ok) {
      throw new Error(`HTTP error: ${response.status}`);
    }
    return response.json();
  })
  .then(data => console.log(data))
  .catch(error => console.error("Fetch error:", error));
```

**The same request with async/await:**

```js
async function fetchData(url) {
  try {
    const response = await fetch(url);

    if (!response.ok) {
      throw new Error(`HTTP error: ${response.status}`);
    }

    const data = await response.json();
    console.log(data);
    return data;
  } catch (error) {
    console.error("Fetch error:", error);
    throw error; // Preserve rejection for the caller.
  }
}

fetchData("https://jsonplaceholder.typicode.com/todos/1")
  .catch(error => console.error("Caller handled:", error.message));
```

**Customizing a request:** pass an options object as the second argument. For JSON POST requests, serialize the body and set the content type. Authorization headers should contain credentials obtained securely at runtime; never hard-code real tokens in source code.

```js
async function createPost(post) {
  const response = await fetch("https://jsonplaceholder.typicode.com/posts", {
    method: "POST",
    headers: {
      "Content-Type": "application/json"
    },
    body: JSON.stringify(post)
  });

  if (!response.ok) {
    throw new Error(`HTTP error: ${response.status}`);
  }

  return response.json();
}

createPost({ title: "Learning Fetch", body: "Practice API calls", userId: 1 })
  .then(data => console.log(data))
  .catch(error => console.error(error));
```

JSONPlaceholder is a **fake online REST API** intended for tutorials and testing. Its create/update/delete routes simulate REST behaviour; they do not persist changes to a real database. See the [JSONPlaceholder guide](https://jsonplaceholder.typicode.com/guide/).

**Request and response details:**

- Common request options include `method`, `headers`, `body`, `mode`, `credentials`, `cache` and `signal`.
- Common methods are GET, POST, PUT, PATCH and DELETE. GET and HEAD requests do not have request bodies.
- A response exposes `status`, `statusText`, `ok`, `headers` and body-reading methods such as `json()`, `text()`, `blob()` and `arrayBuffer()`.
- The response body is a stream and is normally consumed once. Use `response.clone()` before reading if two consumers genuinely need a copy.
- A successful HTTP response does not guarantee that its body is valid JSON; `response.json()` can still reject with a parsing error.

**CORS and request modes:**

- Cross-origin browser requests are governed by CORS. The server must return suitable CORS headers for the requesting origin and, where relevant, methods and headers.
- `mode: "cors"` allows a CORS-enabled cross-origin request.
- `mode: "same-origin"` restricts the request to the same origin.
- `mode: "no-cors"` is not a CORS bypass. It generally produces an opaque response whose status and body cannot be read by JavaScript.
- Cross-origin credentials (such as cookies) require appropriate client settings and server CORS/credential headers. Do not assume cookies are sent to another origin by default.

**Cancellation:** use an `AbortController` when a request should be cancelled, for example when a user leaves a search page or starts a newer search.

```js
const controller = new AbortController();

fetch("/api/search?q=javascript", {
  signal: controller.signal
})
  .then(response => {
    if (!response.ok) throw new Error(`HTTP ${response.status}`);
    return response.json();
  })
  .then(data => console.log(data))
  .catch(error => {
    if (error.name === "AbortError") {
      console.log("Request cancelled");
    } else {
      console.error(error);
    }
  });

// Cancel the request when it is no longer needed:
controller.abort();
```

**Concurrent requests:** use `Promise.all()` when independent requests can run together and every result is required. Check each response status before parsing; `fetch()` does not reject automatically for HTTP error statuses.

```js
async function loadDashboard() {
  const urls = [
    "https://jsonplaceholder.typicode.com/users/1",
    "https://jsonplaceholder.typicode.com/todos/1"
  ];

  const responses = await Promise.all(urls.map(url => fetch(url)));

  for (const response of responses) {
    if (!response.ok) {
      throw new Error(`HTTP error: ${response.status}`);
    }
  }

  return Promise.all(responses.map(response => response.json()));
}

loadDashboard()
  .then(([user, todo]) => console.log({ user, todo }))
  .catch(error => console.error("Dashboard request failed:", error));
```

**Security and compatibility reminders:**

- Prefer HTTPS; browsers may block insecure active mixed-content requests from HTTPS pages.
- Encode user-provided query values with `encodeURIComponent()` or build URLs with `URL` / `URLSearchParams`. Encoding helps preserve URL structure; it does not replace server-side validation or output encoding.
- Treat API data as untrusted. Validate expected fields and safely render text rather than injecting untrusted HTML.
- Fetch is supported by modern browsers. For legacy environments, check the target browser support and use a suitable polyfill if required. Axios is an alternative HTTP client, not a Fetch polyfill.

### Creating and consuming a Promise

Use the Promise constructor when you need to wrap an operation that will call you back with success or failure. Its executor function runs **synchronously** when the Promise is created; asynchronous work inside it, such as a timer or I/O operation, completes later.

```js
function fetchData() {
  return new Promise((resolve, reject) => {
    setTimeout(() => {
      const succeeded = Math.random() > 0.5;

      if (succeeded) {
        resolve("Data fetched successfully!");
      } else {
        reject(new Error("Failed to fetch data"));
      }
    }, 1000);
  });
}

fetchData()
  .then(data => console.log(data))
  .catch(error => console.error(error.message))
  .finally(() => console.log("Request finished"));
```

- `new Promise((resolve, reject) => { ... })` creates a Promise and runs the executor immediately.
- `resolve(value)` fulfills it with a value (or adopts the state of a supplied Promise/thenable).
- `reject(reason)` rejects it, commonly with an `Error` object.
- A Promise settles only once. Later calls to `resolve` or `reject` do not change its settled outcome.
- `.then()` registers fulfillment handling and returns a new Promise.
- `.catch()` registers rejection handling and returns a new Promise.
- `.finally()` runs after either outcome and normally preserves the original value or rejection reason.

**Important:** A Promise is not itself a background thread. The executor runs synchronously; the asynchronous operation is usually provided by a host API such as timers or network I/O. Promise handlers run later as microtasks.

### Promise workflow with async/await

`async` / `await` is syntax for consuming Promises in a sequential style. An `async` function always returns a Promise. `await` suspends that function's continuation until the awaited Promise settles; it does not block the JavaScript thread.

```js
async function fetchUserAndLogData(userId) {
  try {
    const userData = await fetchData(userId);
    console.log("User data:", userData);
  } catch (error) {
    console.error("Error:", error.message);
  } finally {
    console.log("Finished");
  }
}

fetchUserAndLogData(1);
```

For dependent operations, await them in sequence. For independent operations, start them together and await `Promise.all()`:

```js
async function checkout(cart) {
  try {
    await processPayment(cart);
    await fulfillOrder(cart); // Depends on payment succeeding.
    console.log("Order complete!");
  } catch (error) {
    console.error("Checkout failed:", error.message);
  }
}
```

The functions above are illustrative placeholders; real payment and order operations must return Promises and handle server-side validation and payment security.

### A Promise is a placeholder for a future result

A **Promise** is an object that represents the eventual success or failure of an asynchronous operation. When `fetch()` is first called, it returns a Promise immediately; the Promise may still be **pending** while the network request is in progress.

```js
console.log("a");

const url = "https://jsonplaceholder.typicode.com/posts/1";
const responsePromise = fetch(url);

console.log(responsePromise); // Promise (often pending at this point)
console.log("b");
```

The important distinction is that `responsePromise` is not the response data. It is the Promise that will eventually fulfill with a `Response` object or reject if the request fails at the network level.

### Promise chain stages and error propagation

Each `.then()` creates and returns a **new Promise**. A fulfilled value moves to the next fulfillment handler. A rejection or an error thrown inside a handler skips subsequent fulfillment handlers until a rejection handler is found.

```js
fetch(url)
  .then(response => {
    // Stage 1: receives the Response object.
    return response.json();
  })
  .then(data => {
    // Stage 2: receives the parsed data.
    throw new Error("Error in stage 2");
  })
  .then(data => {
    // Skipped because stage 2 threw.
    console.log("Stage 3 success:", data);
  })
  .catch(error => {
    // Handles the rejection from stage 2.
    console.error("Handled downstream:", error.message);
  })
  .finally(() => {
    // Runs after the chain settles.
    console.log("Finally");
  });
```

Remember these propagation rules:

- A rejection at one stage moves downstream until a rejection handler handles it.
- A thrown error in a fulfillment handler rejects the Promise returned by that `.then()`.
- The second argument of `.then(success, failure)` handles rejection of the Promise that the `.then()` is attached to. It does not catch an error thrown by that same `success` callback.
- When a `.catch()` handles an error and returns normally, the chain becomes fulfilled again. A later `.then()` can run, and receives the catch handler's return value (or `undefined` if it returns nothing).
- If a `.catch()` throws or returns a rejected Promise, the chain remains rejected and a later rejection handler can catch it.
- `.finally()` is for cleanup/final work; it normally preserves the previous fulfillment value or rejection unless it itself throws or returns a rejected Promise.

**Key takeaway:** A Promise chain is a sequence of new Promises. Success and failure flow forward, and the next matching handler determines what happens.


### Promise combinators

Promise combinators coordinate multiple Promise instances.

| Method | Fulfilment behaviour | Rejection behaviour | Common use |
|---|---|---|---|
| `Promise.all()` | Fulfils when every input fulfils; returns results in input order. | Rejects when an input rejects. | Every result is required. |
| `Promise.race()` | Settles with the first input to settle. | Rejects if the first settled input rejects. | First completion wins, such as a timeout race. |
| `Promise.allSettled()` | Waits for every input to settle and returns outcome objects. | Does not reject merely because an input rejects. | Collect all successes and failures. |
| `Promise.any()` | Fulfils with the first fulfilled input. | Rejects with `AggregateError` if all inputs reject. | Any one successful result is sufficient. |

```js
const results = await Promise.all([
  fetch("/api/users"),
  fetch("/api/orders")
]);
```

**Important:** These combinators do not automatically cancel the other operations when one input settles or rejects. They coordinate the Promises' outcomes; cancellation needs a separate mechanism, such as `AbortController` where supported.

### Sequential await vs concurrent Promise.all()

Use sequential `await` when the next operation depends on the result of the previous operation. When operations are independent, start them before awaiting the combined result so they can make progress concurrently.

**Sequential execution — independent calls wait one after another:**

```js
const user = await getUser();
const products = await getProducts();
```

The second call does not start until `getUser()` has completed.

**Concurrent execution — independent calls:**

```js
const [user, products] = await Promise.all([
  getUser(),
  getProducts()
]);
```

Both functions are called before Promise.all waits for their results. The returned values keep the same order as the input Promises, not the order in which the operations finish.

**When the calls depend on each other, keep them sequential:**

```js
const user = await getUser();
const orders = await getOrdersForUser(user.id);
```

Here, the second request needs the user ID, so it cannot safely start before the first result is available.

**Key points:**
- Use `Promise.all()` for independent asynchronous operations when every result is required.
- Use sequential `await` when a later step needs an earlier result.
- Promise.all coordinates asynchronous operations; it does not make CPU-heavy JavaScript run on multiple cores.
- If one input rejects, the aggregate Promise rejects, but other operations are not automatically cancelled. Use a cancellation mechanism such as AbortController when supported and appropriate.
- The speed improvement depends on the operations and runtime; it is not guaranteed to be exactly twice as fast.

### Promise chains and error handling

Use:
- **`.then()`** to handle a fulfilled result.
- **`.catch()`** to handle a rejection.
- **`.finally()`** for work that should happen after the Promise settles either way.

A chain connects asynchronous steps: each step's result determines what happens next.

A rejection travels **downstream** until it reaches a rejection handler. A rejection handler can be supplied as the second argument to `.then()`, or written as `.catch()`.

```js
promise.then(
  value => {
    // Handle success.
    return value;
  },
  error => {
    // Handle rejection of the promise this then follows.
    console.error(error);
  }
);
```

The second callback to `.then()` handles rejection of the Promise that `.then()` is attached to. It does **not** handle an error thrown by the fulfillment callback in that same `.then()`. An error thrown there rejects the Promise returned by `.then()`, so it must be handled farther down the chain:

```js
fetch(url)
  .then(response => {
    throw new Error("Error while processing the response");
  }, error => {
    // Handles rejection from fetch(url),
    // not an error thrown by the fulfillment callback above.
    console.error("Request failed:", error);
  })
  .catch(error => {
    // Can handle the error thrown by the fulfillment callback.
    console.error("Later chain error:", error);
  });
```

A `.catch()` handles a rejection that reaches it from earlier in the chain. If the catch handler completes normally, the chain becomes fulfilled again and later fulfillment handlers can run. If the catch handler returns no value, a later `.then()` receives `undefined`; if it throws or returns a rejected Promise, the chain remains rejected.

A catch at the end can handle many earlier failures. Separate handlers can make responsibilities clearer, such as distinguishing request failures from later processing errors.

**Key takeaway:** Rejections and thrown errors move forward through the chain until handled. After a catch, the chain continues according to what the catch returns or throws.

### Observables with RxJS

The interview document mentions Observables as an advanced option for asynchronous streams, commonly used with RxJS in Angular applications.

```js
import { of } from "rxjs";

of("Hello").subscribe(value => {
  console.log(value);
});
```

A Promise represents one eventual outcome; an Observable can emit multiple values over time and has an explicit subscription that can be unsubscribed. RxJS is a separate library, not a built-in ECMAScript Promise API.

### `async` / `await`

**`async` / `await`** is syntax for working with Promises in a more sequential style.

An `async` function **always returns a Promise**, even when it returns an ordinary value. Calling it without `await` gives you that Promise, not its eventual result:

```js
async function fetchData() {
  // Eventually returns data.
}

console.log("A");
const result = fetchData();
console.log(result); // A Promise
console.log("B");
```

`await` pauses the **async function containing it** until the awaited Promise settles. It does not block the JavaScript thread or stop unrelated code from running.

```js
async function run() {
  console.log("A");
  const result = await fetchData();
  console.log(result);
  console.log("B");
}
```

Within `run`, the resolved value is logged before `"B"`. Meanwhile, code outside `run` can continue while the Promise is pending.

A fetch flow can be written like this:

```js
async function fetchData(url) {
  const response = await fetch(url);

  if (!response.ok) {
    throw new Error(`HTTP error: ${response.status}`);
  }

  return response.json();
}

async function run() {
  try {
    const result = await fetchData(url);
    console.log(result);
  } catch (error) {
    console.error(error);
  }
}
```

Use `try` / `catch` when you need to handle errors in async code. Inside a try block, `return await somePromise` lets the local catch handle that Promise's rejection before it leaves the function.

Be careful with this pattern:

```js
async function fetchData() {
  try {
    const response = await fetch(url);
    return response.json();
  } catch (error) {
    return error;
  }
}
```

Returning the `Error` object from `catch` **handles the rejection and turns the async function's result into a fulfilled Promise containing that Error object**. The caller must then check whether the returned value is an Error.

When the caller should still see the operation as failed, rethrow the error instead:

```js
async function fetchData() {
  try {
    const response = await fetch(url);

    if (!response.ok) {
      throw new Error(`HTTP error: ${response.status}`);
    }

    return await response.json();
  } catch (error) {
    console.error("Fetch failed:", error);
    throw error; // Preserve the rejected state for the caller.
  }
}
```

**Remember:** Catch and recover when you can provide a fallback; log and rethrow when the calling code must handle the failure.


A useful mental model is that code after an `await` behaves like a continuation attached to the awaited Promise. This helps when reading and debugging Promise-based code; it does not mean JavaScript literally rewrites every async function into `.then()` calls.

`await` is valid inside an `async` function. **Top-level `await`** is also supported in JavaScript modules; it delays that module's continuation while the Promise settles, but does not block the JavaScript thread.

**Key takeaway:** `await` pauses one async function's continuation—not the whole program—and the async function itself still returns a Promise.


#### Timers schedule callbacks; they do not pause the script

```js
console.log("hello");

setTimeout(() => {
  console.log("world");
}, 2000);

console.log("done");
```

Output:

```text
hello
done
world
```

The synchronous script prints `"hello"`, schedules a timer callback, then continues and prints `"done"`. When the delay has elapsed, the callback becomes eligible to run, but it still has to wait until JavaScript can process it.

A simplified way to reason about browser event-loop scheduling is:

1. Synchronous JavaScript runs to completion; a queued callback does not interrupt it.
2. Once the current task finishes, pending **microtasks** are processed.
3. The event loop can then select an eligible task, such as a timer callback.

When a callback runs, it gets its own function execution context on the call stack. It runs to completion, and that context is removed when the callback finishes.

**Important:** A timer delay is a minimum wait before a callback becomes eligible—not a guarantee that it runs at exactly that time. A zero-delay timer also does not run immediately. Long-running synchronous JavaScript can delay timer callbacks.

**Asynchronous does not automatically mean parallel:** waiting on an asynchronous operation can let other work proceed, but it does not make CPU-intensive JavaScript run simultaneously on the main thread.

### A timer delayed by synchronous JavaScript

A timer callback becomes eligible after its delay, but it cannot run while the current JavaScript task is still executing.

```js
console.log("hello");

setTimeout(() => {
  console.log("world");
}, 1000);

// Simulate about 3 seconds of synchronous work.
const syncStart = Date.now();

while (Date.now() - syncStart < 3000) {
  // Busy wait: the main JavaScript thread is occupied.
}

console.log("done 500000");
```

**Output order:**

```text
hello
done 500000
world
```

What happens:

1. `"hello"` is logged.
2. `setTimeout()` schedules the callback with a 1-second minimum delay.
3. The `while` loop runs synchronously for about 3 seconds, keeping the call stack busy.
4. The timer becomes eligible after about 1 second, but its callback cannot interrupt the loop.
5. The loop finishes and `"done 500000"` is logged.
6. The event loop can then process the timer callback, so `"world"` is logged after the synchronous work.

The timer is not guaranteed to run exactly after 1 second. In this example, the callback runs only after the roughly 3-second blocking work completes.

**Practical impact:** Long synchronous work can delay timers, user-interface interactions, event handlers and other callbacks. A busy wait is useful as a demonstration, but it should not be used in normal application code.

### Zero-delay timer

A delay of `0` does not mean that the callback runs immediately. It schedules the callback to run after the current synchronous execution has completed and the event loop can process it.

```js
console.log("hello");

setTimeout(() => {
  console.log("world");
}, 0);

console.log("done");
```

**Output:**

```text
hello
done
world
```

The synchronous statements run first. The timer callback runs later as a task.

**Remember:** `setTimeout` schedules work; it does not pause the script, interrupt synchronous code or guarantee an exact execution time.


#### Concurrency and parallelism

A **process** is a running program. A **thread** is an execution path within a process and has its own call stack. A call stack and a thread are related, but they are not the same thing.

JavaScript normally runs code on a single main thread: one piece of JavaScript executes at a time on that thread's call stack. A runtime can coordinate asynchronous work without the JavaScript statements themselves executing in parallel. Some host operations may use other resources or threads.

- **Concurrency** means multiple tasks make progress over an overlapping period. On one core, the runtime can switch between tasks.
- **Parallelism** means tasks execute at the same time, typically on different cores.

```text
Concurrency (interleaved progress):
One core: A → B → A → C → B → …

Parallelism (simultaneous execution):
Core 1:   A ─────────────>
Core 2:   B ─────────────>
```

> **Remember:** Concurrency is interleaved progress; parallelism is simultaneous execution.

A synchronous blocking operation holds up the JavaScript thread while it waits. With asynchronous I/O, the thread can do other work while the operation is pending.

**Key takeaway:** Asynchronous work can support concurrency without making JavaScript parallel.


### Hoisting and temporal dead zone

A useful teaching model separates code processing into **parsing**, **environment setup (declaration instantiation)** and **execution**. These are related but not the same operation:

1. **Parsing:** The engine analyzes the source syntax and builds an internal representation such as an Abstract Syntax Tree (AST).
2. **Environment setup:** Before executing the statements in a scope, JavaScript establishes the relevant bindings. For example, `var` bindings are initialized to `undefined`, and function declarations are made available.
3. **Execution:** Statements run in order. Assignments and function calls take effect when execution reaches them.

Hoisting describes how declarations are handled during environment setup. It does **not** mean source code is literally moved to the top, and it is not accurate to say that parsing itself is simply the memory-allocation phase.

- A `var` binding is initialized to `undefined` during setup. Its assignment happens when execution reaches the assignment.
- Function declarations are available during setup.
- `let` and `const` bindings exist but remain uninitialized until execution reaches their declarations. Accessing them earlier throws a `ReferenceError`; this period is the **temporal dead zone (TDZ)**.

```js
console.log(count); // undefined
var count = 10;

sayHello(); // works
function sayHello() {
  console.log("Hello");
}

// console.log(score); // ReferenceError: TDZ
let score = 100;
```

Another way to see the difference between a declaration and its later assignment:

```js
var a;
console.log(a); // undefined

a = 10;
console.log(a); // 10

a = 13;
console.log(a); // 13
```

The `var a` binding is available before the assignment is reached. The value changes only when the assignment statements execute.

```mermaid
flowchart TD
    A["Environment setup"] --> B["var binding initialized to undefined"]
    A --> C["Function declaration available"]
    A --> D["let / const binding uninitialized"]
    D --> E["TDZ"]
    E --> F["Declaration is evaluated"]
    F --> G["Binding becomes initialized"]
```

### Functions

#### Function forms, IIFEs and factory functions

JavaScript supports several ways to define functions.

**Named function declaration:**

```js
function greet(name) {
  return "Hello, " + name + "!";
}
```

**Function expression (can be anonymous):**

A **parameter** is the variable named in a function definition; an **argument** is the actual value supplied when the function is called. In the examples below, `name` is a parameter and `"John"` is the argument.


```js
const greetExpression = function (name) {
  return "Hello, " + name + "!";
};
```

**Arrow function:**

```js
const greetArrow = name => "Hello, " + name + "!";
```

Arrow functions have lexical `this` and do not have their own `arguments` object or construct behaviour. They are not a drop-in replacement for every regular function.

**Callback function:**

A **callback** is a function passed to another function so the receiving function can invoke it. A callback can be a named function, anonymous function or arrow function.

```js
function greet(name, callback) {
  return callback(name);
}

function sayHello(name) {
  return "Hello, " + name + "!";
}

console.log(greet("John", sayHello)); // Hello, John!
```

Here, `sayHello` is passed as a callback; it is not called at the point where it is passed.

**Function constructor:**

The `Function` constructor creates a function from strings containing parameter names and function-body code:

```js
const greetWithConstructor = new Function(
  "name",
  "return 'Hello, ' + name + '!'"
);

console.log(greetWithConstructor("John")); // Hello, John!
```

Avoid this form in normal application code: the body is parsed dynamically, it has security implications similar to evaluating code, and it does not close over the local lexical scope where the constructor is called. Prefer function declarations, expressions or arrow functions.

**Immediately Invoked Function Expression (IIFE):**

An **IIFE** is a function expression that is invoked immediately after it is created. It can create a private scope for local variables.

```js
(function (name) {
  console.log("Hello, " + name + "!");
})("John");
```

**Factory function:**

A **factory function** is an ordinary function that creates and returns an object. It does not need to be called with `new`.

```js
function createPerson(firstName, lastName) {
  return {
    firstName,
    lastName,
    getFullName() {
      return firstName + " " + lastName;
    }
  };
}

const person1 = createPerson("John", "Doe");
const person2 = createPerson("Jane", "Doe");

console.log(person1.getFullName()); // John Doe
console.log(person2.getFullName()); // Jane Doe
```

#### Functional inheritance

**Functional inheritance** is a composition-based pattern in which one factory function creates an object and another function augments that object with additional properties or methods. The added methods can close over variables in the factory function, allowing private data to be retained.

```js
function createDrink(data) {
  const that = {
    name: data.name
  };

  return that;
}

function createCoffee(data) {
  const that = createDrink(data);

  that.getDescription = () => `This is ${that.name}`;

  return that;
}

const firstCoffee = createCoffee({ name: "Cappuccino" });

console.log(firstCoffee.getDescription());
// "This is Cappuccino"
```

This is not class/prototype inheritance. It is object composition through factory functions and augmentation. A closure can also keep state private:

```js
function createCounter() {
  let count = 0;

  return {
    increment() {
      count++;
    },
    getCount() {
      return count;
    }
  };
}
```

The returned methods can access `count`, but callers cannot access that local binding directly.

**Constructor function:**

A constructor function is conventionally named with an uppercase initial and called with `new`. The `new` operator creates the instance and supplies it as `this`. See [Constructors, classes and new binding](#constructors-classes-and-new-binding).

**Default parameters:**

A parameter can declare a fallback value that is used when the argument is omitted or `undefined`:

```js
function print(value = 5) {
  console.log(value);
}

print();          // 5
print(22);        // 22
print(undefined); // 5
print(null);      // null
```

#### Pure functions

A **pure function** has two main properties:

1. Given the same inputs, it returns the same output.
2. It has no observable side effects, such as modifying external state, changing its arguments or writing to the console.

```js
function add(a, b) {
  return a + b;
}
```

`add(2, 3)` always returns `5`, and it does not modify external state.

A function that reads the current time, uses randomness, mutates a global variable or logs to the console is not pure.

#### Rest parameters and spread syntax

Both use three dots (`...`), but their roles are different.

**Rest parameters collect** remaining arguments into an array:

```js
function sum(...numbers) {
  return numbers.reduce((total, number) => total + number, 0);
}

console.log(sum(1, 2, 3, 4)); // 10
```

**Spread syntax expands** an iterable or an object's enumerable properties in a supported context:

```js
const first = [1, 2, 3];
const second = [4, 5, 6];

const combined = [...first, ...second];
console.log(combined); // [1, 2, 3, 4, 5, 6]

const original = { x: 1, y: 2 };
const copied = { ...original };
console.log(copied); // { x: 1, y: 2 }
```

Spread copies arrays/objects **shallowly**. Nested objects remain shared references unless separately cloned.

#### Generator functions

A **generator function** is declared with `function*` and can pause and resume execution using `yield`. Calling it returns a generator object, which follows the iterator protocol.

```js
function* numbers() {
  yield 1;
  yield 2;
  yield 3;
}

const iterator = numbers();

console.log(iterator.next()); // { value: 1, done: false }
console.log(iterator.next()); // { value: 2, done: false }
console.log(iterator.next()); // { value: 3, done: false }
console.log(iterator.next()); // { value: undefined, done: true }
```

Each call to `next()` resumes the generator until the next `yield` or until the function completes.

#### Functions, return values and callbacks

A function that reaches its end without an explicit `return` returns `undefined`.

`console.log()` produces a side effect (console output); it is not the function's return value.

```js
function showMessage() {
  console.log("Hello");
}

const result = showMessage(); // logs Hello
console.log(result);          // undefined

function add(a, b) {
  return a + b;
}

const total = add(2, 3); // 5
```

An arrow function follows the same return-value rule. If it reaches the end of a block body without `return`, the result is `undefined`. With an explicit `return`, it returns that value:

```js
const sayHello = (name) => {
  console.log("Hello", name);
  return 1;
};

const result = sayHello("John"); // logs: Hello John
console.log(result);              // 1
```

With a concise arrow body, the expression is returned implicitly:

```js
const double = value => value * 2;
console.log(double(5)); // 10
```

**Important:** A block-bodied arrow function (`=> { ... }`) needs an explicit `return` when you want to return a value. A concise expression body returns that expression automatically.

**First-class functions:** functions can be assigned to variables, passed as arguments and returned from other functions.

These are the three capabilities demonstrated below:

**1. Assign a function to a variable**

```js
function foo() {
  return 1;
}

const functionReference = foo; // Stores the function reference
const result = functionReference(); // Invokes it
console.log(result); // 1
```

**2. Pass functions as arguments**

```js
function sum(a, b) {
  return a + b;
}

function multiply(a, b) {
  return a * b;
}

function applyOperation(operation, a, b) {
  return operation(a, b);
}

console.log(applyOperation(sum, 10, 20));      // 30
console.log(applyOperation(multiply, 10, 20)); // 200
```

A function that accepts another function as an argument is a **higher-order function**. Here, `sum` and `multiply` are passed as values; they are not invoked until `operation(a, b)` runs.

**3. Return a function from another function**

```js
function foo() {
  function bar() {
    return "bar is nice";
  }

  return bar;
}

const returnedFunction = foo(); // Receives the function bar
console.log(returnedFunction()); // "bar is nice"
```

The outer function returns the function itself. The returned function is invoked separately with `returnedFunction()`.

**Function reference vs invocation / call site**

```js
const reference = foo; // Function reference; no invocation here
const value = foo();   // Function invocation; this expression is a call site
```

A **call site** is the location where the function is actually invoked. Passing a function reference does not invoke it by itself.

- `foo` refers to the function.
- `foo()` invokes the function.

A **higher-order function** accepts a function as an argument or returns a function. A **callback** is a function passed to another function to be called by it.

```js
function greet(name) {
  console.log("Hello " + name);
}

function processUser(callback) {
  callback("Fayaz");
}

processUser(greet);
```

#### The arguments object and parameter mapping

Ordinary non-strict functions with a **simple parameter list** have a mapped `arguments` object: an indexed argument entry and its corresponding named parameter are linked.

```js
function sample(a, b) {
  arguments[1] = 5;
  console.log(b); // 5 in non-strict mode
}

sample(1, 2);
```

This mapping does **not** apply to strict-mode functions, arrow functions, or ordinary functions with non-simple parameter lists (such as default, rest or destructured parameters). In those cases, changing `arguments[1]` does not update the named parameter.

```js
function sampleStrict(a, b) {
  "use strict";
  arguments[1] = 5;
  console.log(b); // 2
}

sampleStrict(1, 2);
```

Arrow functions do not have their own `arguments`; they capture the surrounding function's binding when one exists. Prefer rest parameters (`...args`) in modern code when you need a real array of arguments.

#### The `this` keyword and binding

A **call site** is the place where a function is invoked. For an ordinary function, **`this` is determined by how the function is invoked**, not by where it was defined or stored. Analyze each invocation separately.

For example, `person.sayHello()` is a method call site. The function reference is invoked through the `person` object, so that object supplies the implicit `this` value. Merely reading or copying `person.sayHello` does not invoke it.

##### Implicit binding

When a function is called as an object method, the object immediately to the left of the dot supplies `this`:

```js
const person = {
  name: "John",
  greet() {
    console.log(this.name);
  }
};

person.greet(); // John
```

A method reference does not permanently retain its original object. Copying the function and calling it on its own is no longer a method call:

```js
const copiedGreet = person.greet;
copiedGreet(); // Original person is not automatically `this`
```

For a standalone call to an ordinary function, **default binding** applies: in non-strict code, `this` is the global object; in strict mode, it is `undefined`.

##### Explicit binding: call, apply and bind

With explicit binding, you choose the value of `this`.

**`call()`** invokes the function immediately and takes arguments individually:

```js
function greet(a, b) {
  console.log(this.name, a, b);
}

const aman = { name: "Aman" };

greet.call(aman, 1, 2); // Aman 1 2
```

**`apply()`** also invokes the function immediately with a chosen `this`, but receives the arguments as an array or array-like value:

```js
greet.apply(aman, [1, 2]); // Aman 1 2
```

**`bind()`** returns a new function with `this` set to the supplied value. It does not invoke the original function immediately:

```js
const greetAman = greet.bind(aman);

// Other work can happen here.

greetAman(90, 100); // Aman 90 100
```

The bound function remembers the supplied **object reference**. This is useful when passing a method elsewhere as a callback and preserving its object context.

| Method | What it does | Arguments |
|---|---|---|
| `call()` | Invokes immediately | Passed individually |
| `apply()` | Invokes immediately | Passed as an array or array-like value |
| `bind()` | Returns a new bound function | Passed individually when the bound function is called; optional arguments can also be preset |

##### `this` in DOM event handlers

For a listener registered with `addEventListener()`, a normal function listener receives the element as `this` (the same element as `event.currentTarget`). An arrow function does not create its own `this`; it captures `this` from the surrounding scope.

```js
button.addEventListener("click", function (event) {
  console.log(this === event.currentTarget); // true
});

button.addEventListener("click", (event) => {
  // this is inherited from the surrounding scope,
  // not automatically set to the button.
  console.log(event.currentTarget === button); // true
});
```

Avoid generalizing that every event callback gets the event element as `this`; the behaviour depends on the event registration and function form.

A practical checklist for an ordinary function call:

1. Is it called as `obj.method()`? Then `obj` supplies `this`.
2. Is `call()` or `apply()` used? The supplied value is `this` for that invocation.
3. Is it a function created by `bind()`? It uses the bound value when invoked.
4. If none applies, default binding applies.

When binding rules conflict, **`new` binding takes precedence** over explicit, implicit and default binding.

`const` does not change these rules: it prevents reassignment of the variable, not changes to a function's `this`.

**Top-level `this` depends on the script environment:**

| Environment | Top-level `this` |
|---|---|
| Browser classic script | `window` |
| JavaScript ES module | `undefined` |
| Node.js CommonJS module | `module.exports` (the module wrapper's exports object) |

Do not assume top-level `this` is always the global object. Also, Node.js CommonJS and ES modules have different top-level behaviour.

**Recommended reading:** [The `this` keyword in JavaScript — freeCodeCamp](https://www.freecodecamp.org/news/the-this-keyword-in-javascript/)

**Key takeaway:** Determine `this` from the invocation form, and repeat the analysis for every call.

### Constructors, classes and `new` binding

A **class** provides a repeatable pattern for creating instances. A constructor initializes properties for each instance:

```js
class Person {
  constructor(name, age) {
    this.name = name;
    this.age = age;
  }

  greet() {
    console.log(`Hello, ${this.name}`);
  }
}

const john = new Person("John", 30);
john.greet(); // Hello, John
```

JavaScript classes do not enforce a fixed schema. A constructor can initialize consistent properties, but JavaScript still allows properties to be missing or added later.

The **`new` keyword** creates a fresh object and calls the constructor with that object as `this`. A useful mental model is:

1. Create a fresh object.
2. Set up its prototype from the constructor's prototype.
3. Run the constructor with `this` referring to the new object.
4. Return the new object (unless the constructor explicitly returns another object).

The same idea applies to constructor functions:

```js
function PersonConstructor(name, age) {
  this.name = name;
  this.age = age;
}

const personInstance = new PersonConstructor("John", 30);
```

Class methods are generally shared through the class's **prototype** rather than copied onto every instance. Their `this` still depends on how they are called:

```js
john.greet();       // `this` refers to john
john.greet.call(aman); // Explicitly supplies aman as `this` (if the method's expected properties exist)
```

Properties can be added to an object after it has been created:

```js
const obj = { hello: "world" };
obj["what's up"] = "hey";
```

Common object and collection creation forms include `{}` or `new Object()`, array literals `[]` or `new Array()`, `new Map()`, and `new Set()`. These forms do not all represent class declarations.

**Key takeaway:** `new` creates an instance and supplies it as the constructor's `this`; ordinary method calls and explicit binding can supply different contexts to methods later.


### Class inheritance, extends, super and overriding

A class can inherit from another class using extends. The derived class uses super() to invoke the parent constructor. In a derived constructor, super() must run before using this.

```js
class Person {
  constructor(firstName, lastName, age, address) {
    this.firstName = firstName;
    this.lastName = lastName;
    this.age = age;
    this.address = address;
  }

  getFullName() {
    return this.firstName + " " + this.lastName;
  }

  toString() {
    return "[object Person]";
  }
}

class Employee extends Person {
  constructor(firstName, lastName, age, address, jobTitle, yearStarted) {
    super(firstName, lastName, age, address);
    this.jobTitle = jobTitle;
    this.yearStarted = yearStarted;
  }

  describe() {
    return "I am " + this.getFullName() +
      " and I work as " + this.jobTitle +
      " since " + this.yearStarted;
  }

  toString() {
    return "[object Employee]";
  }
}

const employee = new Employee("Ava", "Shah", 30, "Hyderabad", "Engineer", 2022);
console.log(employee.getFullName()); // Ava Shah
console.log(employee.describe());
console.log(employee.toString()); // [object Employee]
```

- extends declares a derived class and establishes prototype inheritance.
- super(...) calls the base-class constructor.
- A derived class can override an inherited method by defining a method with the same name.
- A method can call the base implementation with super.methodName().
- Class methods are stored on the prototype and shared by instances; they are not normally recreated as own methods on every instance.

Classes provide class syntax over JavaScript's prototype-based inheritance model.

## Browser storage: localStorage and sessionStorage

The Web Storage API provides origin-scoped key/value storage in the browser. Both `localStorage` and `sessionStorage` store **strings** and are synchronous APIs.

| Feature | `localStorage` | `sessionStorage` |
|---|---|---|
| Lifetime | Persists until cleared by the application/user or browser policy. | Lives for the page session; normally cleared when the tab session ends. |
| Scope | Same origin; shared by same-origin tabs/windows. | Same origin and a specific top-level browsing context (tab). |
| Typical use | Persistent preferences such as a theme. | Temporary per-tab state such as a multi-step form. |

**Common methods:** `setItem(key, value)` stores a string; `getItem(key)` returns a string or `null` when missing; `removeItem(key)` removes one key; `clear()` removes all keys for that storage area and origin.

```js
localStorage.setItem("theme", "dark");
const theme = localStorage.getItem("theme"); // "dark"
localStorage.removeItem("theme");

sessionStorage.setItem("step", "2");
const step = sessionStorage.getItem("step"); // "2"
sessionStorage.clear();
```

**Store objects and arrays using JSON:**

```js
const user = { name: "John", age: 30 };
localStorage.setItem("user", JSON.stringify(user));
const rawUser = localStorage.getItem("user");
const storedUser = rawUser === null ? null : JSON.parse(rawUser);

const colors = ["red", "green", "blue"];
sessionStorage.setItem("colors", JSON.stringify(colors));
const rawColors = sessionStorage.getItem("colors");
const storedColors = rawColors === null ? [] : JSON.parse(rawColors);
```

**Important considerations:**
- Storage values are strings. Use `JSON.stringify()` and `JSON.parse()` for serializable objects/arrays, and handle missing or malformed data.
- Storage quotas vary; writes can fail, for example with `QuotaExceededError`. Access may also be unavailable in restricted browser contexts.
- Do not store passwords, access tokens or other sensitive data in Web Storage: same-origin JavaScript can read it, including injected scripts after an XSS vulnerability.
- Storage is synchronous, so avoid large or frequent reads/writes on performance-critical paths.
- The `storage` event can notify other same-origin documents of changes; it does not fire in the same document that made the change.

## DOM and Browser Events

The **Document Object Model (DOM)** represents an HTML document as a tree of nodes. JavaScript can select elements and respond to user events through browser APIs.

### Browser popup dialogs: alert, confirm and prompt

Browsers provide three built-in, synchronous dialog functions:

| Dialog | Purpose | Return value |
|---|---|---|
| `alert(message)` | Displays an informational message with an OK button. | `undefined` |
| `confirm(message)` | Asks the user to confirm, with OK and Cancel. | `true` for OK; `false` for Cancel |
| `prompt(message, defaultValue)` | Requests text input, optionally showing a default value. | Entered string, or `null` if Cancel is clicked |

```js
alert("Hello, world!");

const approved = confirm("Do you want to continue?");
console.log(approved); // true or false

const name = prompt("Enter your name:", "John Doe");
if (name !== null) {
  alert("Hello, " + name + "!");
} else {
  alert("You cancelled the operation.");
}
```

**Important notes:**
- An empty prompt submission returns an empty string (`""`); Cancel returns `null`. Check for `null` when distinguishing cancellation from an empty answer.
- These dialogs are browser APIs, not part of core JavaScript. They may be unavailable in environments such as Node.js and can be suppressed or behave differently in embedded contexts.
- Dialogs block normal page interaction while open. Prefer custom accessible UI for richer or frequent application interactions.

### Selecting elements

- `document.querySelector(selector)` returns the first matching element or `null`.
- `document.querySelectorAll(selector)` returns a static NodeList of all matching elements.

```js
const heading = document.querySelector("h1");
const buttons = document.querySelectorAll(".action-button");
```

### DOM element creation, updates and content

| Method / property | Purpose |
|---|---|
| getElementById(id) | Selects an element by ID. |
| getElementsByClassName(name) | Returns a live HTMLCollection. |
| getElementsByTagName(name) | Returns a live HTMLCollection. |
| querySelector(selector) | Returns the first CSS-selector match or null. |
| querySelectorAll(selector) | Returns a static NodeList of matching elements. |
| document.createElement(tag) | Creates a new element node. |
| appendChild(node) | Appends a child at the end. |
| insertBefore(node, reference) | Inserts a node before a reference child. |
| insertAdjacentHTML(position, html) | Inserts markup at beforebegin, afterbegin, beforeend or afterend. |
| setAttribute() / getAttribute() / removeAttribute() | Set, read and remove attributes. |
| classList.add() / remove() / toggle() / contains() | Manage and inspect CSS classes. |
| element.style.property | Sets an inline style property. |
| element.remove() / parent.removeChild(child) | Remove a node. |
| innerHTML | Gets or sets markup inside an element. |
| textContent | Gets or sets text without parsing it as HTML. |
| innerText | Reads/writes rendered text and takes CSS styling into account. |
| value | Reads or sets a form control value. |

A live collection reflects matching DOM changes as they happen. A static NodeList returned by querySelectorAll() does not automatically refresh after the DOM changes.

```js
const button = document.createElement("button");
button.textContent = "Click Me";
button.classList.add("my-btn");
document.body.appendChild(button);
```

Prefer textContent for plain text, especially when content comes from users. Assigning untrusted content to innerHTML or insertAdjacentHTML() can introduce cross-site scripting (XSS).

### Event types and registering event handlers

An **event** is an action or occurrence detected by the browser that JavaScript can respond to. Events can come from user interaction, browser activity or other runtime actions.

Common event categories include:

| Category | Examples | Typical use |
|---|---|---|
| Mouse / pointer | `click`, `dblclick`, `mouseover`, `mouseout`, `mousedown`, `mouseup`, `mousemove` | Respond to pointer interaction. |
| Keyboard | `keydown`, `keyup` | Handle key presses and shortcuts. |
| Form / input | `input`, `change`, `submit`, `focus`, `blur` | Validate and process form interaction. |
| Document / window | `DOMContentLoaded`, `load`, `resize`, `scroll` | Respond to document and viewport lifecycle changes. |

**Inline event handler:** HTML can declare a handler attribute, but this mixes behaviour with markup and is generally less maintainable.

```html
<button onclick="handleClick()">Click me</button>
<script>
  function handleClick() {
    console.log("Button clicked!");
  }
</script>
```

**addEventListener():** Prefer registering behaviour from JavaScript. It supports multiple listeners for the same event and options such as capture and once.

```html
<button id="myButton" type="button">Click me</button>
<script>
  const button = document.getElementById("myButton");

  function handleClick(event) {
    console.log("Button clicked!", event.type, event.target);
  }

  button.addEventListener("click", handleClick);

  // Remove using the same event type and function reference:
  // button.removeEventListener("click", handleClick);
</script>
```

Calling `removeEventListener()` requires the same event type, listener function reference and matching capture setting used during registration. An anonymous function cannot be removed later unless its reference was saved.

### The event object, mouse and keyboard details

The browser passes an **event object** to the listener. It describes the event and provides methods to control its behaviour.

| Property / method | Purpose |
|---|---|
| `event.type` | Event name, such as `"click"` or `"keydown"`. |
| `event.target` | Element where the event originated. |
| `event.currentTarget` | Element whose listener is currently running. |
| `event.key` | Key value for keyboard events, such as `"Enter"` or `"a"`. |
| `event.code` | Physical key position identifier, such as `"KeyA"`. |
| `event.clientX` / `event.clientY` | Pointer coordinates relative to the viewport. |
| `event.preventDefault()` | Cancels the browser's default action when the event is cancelable. |
| `event.stopPropagation()` | Stops further propagation through the event path. |

```js
document.addEventListener("keydown", event => {
  console.log("Key:", event.key);
  console.log("Code:", event.code);

  if (event.key === "Escape") {
    console.log("Escape pressed");
  }
});

document.addEventListener("click", event => {
  console.log("Pointer position:", event.clientX, event.clientY);
});
```

Use `keydown` when the key is pressed and `keyup` when it is released. Modifier properties such as `event.ctrlKey`, `event.shiftKey`, `event.altKey` and `event.metaKey` indicate whether those keys were held.

**Default action vs propagation:** A link's navigation or a form's submission can be prevented with `preventDefault()`. This does not stop the event from bubbling. Use `stopPropagation()` only when you specifically need to stop propagation.

### Dispatching a custom event

`dispatchEvent()` synchronously dispatches an event to a target. Custom events can carry application-specific data in `detail`.

```js
const button = document.querySelector("#myButton");

button.addEventListener("app:ready", event => {
  console.log(event.detail.message);
});

button.dispatchEvent(
  new CustomEvent("app:ready", {
    detail: { message: "Application is ready" }
  })
);
```

The listener runs during the `dispatchEvent()` call. For built-in events, use the browser's normal interaction or APIs rather than manually dispatching them to imitate real user input; synthetic events do not grant trusted user-activation privileges.

### Event capturing and bubbling

When an event propagates through the DOM, it can pass through three phases:

1. **Capturing phase:** From the outer ancestors down toward the target.
2. **Target phase:** The event reaches the target element.
3. **Bubbling phase:** The event propagates from the target back up through its ancestors, for events that bubble.

Register a capturing listener using the `capture` option:

```js
parent.addEventListener("click", handleClick, { capture: true });
child.addEventListener("click", handleClick); // bubbling listener by default
```

- **Capturing** lets an ancestor listener run on the way down to the target.
- **Bubbling** lets an ancestor listener respond after the target's handler.
- `event.stopPropagation()` stops further propagation through the event path.
- `event.preventDefault()` prevents the browser's default action when the event is cancelable; it does not stop propagation.

**event.target** is the element on which the event originated. If a click listener is attached to an outer container and the user clicks a nested button, event.target refers to that button.

```js
container.addEventListener("click", event => {
  console.log(event.target); // The actual nested element clicked
});
```

This is useful for event delegation, where one listener on a parent handles events from multiple descendants. Use event.target.matches(selector) or event.target.closest(selector) to identify the relevant descendant.

**Event delegation:** Instead of adding a separate listener to every child, attach one listener to a common parent and inspect `event.target` or use `closest()`. This can simplify dynamic lists and reduce the number of listeners.

### Debouncing and throttling

Both techniques control how frequently an event-driven function is allowed to run. They are useful for high-frequency events such as text input, scrolling and resizing.

| Technique | Behaviour | Common use |
|---|---|---|
| **Debouncing** | Waits until calls stop for a specified quiet interval, then runs once. Each new call resets the timer. | Search suggestions after the user pauses typing. |
| **Throttling** | Limits execution to at most once per time window; an implementation may also run a trailing call with the latest arguments. | Scroll/resize handling and progress updates. |

**Debounce timeline:** calls arrive repeatedly; every call resets the timer; the function runs only after the final call has been followed by the full delay.

**Throttle timeline:** calls may continue arriving; the function is rate-limited so it cannot run on every event.

Choose debounce when the final value matters after activity settles. Choose throttle when periodic updates are useful during continuous activity.

## Learning and Interview Preparation

### Study and practice

**JavaScript.info** is a resource for studying JavaScript. Choose specific topics rather than trying to cover everything at once. Areas worth practising include:

- The DOM and traversing it.
- Attributes.
- Event bubbling and capturing.
- Event delegation.

Reading is only part of learning: recreate examples and make your own. Practise tracing unfamiliar code and asking what changes under different conditions; this builds the habit of reasoning through behaviour and consequences.

### Preparing for interviews

A practical preparation loop is:

1. Decide which area you are targeting: frontend, backend or full-stack.
2. Look up interview questions for companies and roles you are interested in.
3. Use those questions to identify topics to learn or practise.
4. Work through examples yourself, rather than only reading answers.
5. Use AI to clarify unfamiliar concepts, then make sure you can explain them independently.

LeetCode's discussion and interview-related sections were mentioned as places to find questions.

Interview styles vary. Large multinational companies such as Google and Amazon may emphasize **data structures and algorithms (DSA)**. Some remote-job interviews may focus more on project work: what you built, how you approached it, and what limitations or trade-offs you see. Prepare for the styles used by the companies and roles you are targeting.

A related next area to explore is **Node.js**, including its event loop and how application parts such as controllers, services, models and middleware fit together in a small project.

**Key takeaway:** Let target roles and interview questions guide your study, and practise explaining code and project decisions in your own words.


## Function Context and Event Loop Scheduling

### call(), apply() and bind()

All three methods let you control the `this` value used by a function. The key difference is when the function runs and how arguments are supplied.

| Method | Invokes the function immediately? | Arguments |
|---|---|---|
| `call(thisArg, arg1, arg2)` | Yes | Comma-separated |
| `apply(thisArg, [arg1, arg2])` | Yes | Array (or array-like object) |
| `bind(thisArg, arg1, arg2)` | No | Returns a new function; optional arguments can be pre-filled |

```js
function introduce(city, country) {
  return `${this.name} lives in ${city}, ${country}`;
}

const person = { name: "Fayaz" };

console.log(introduce.call(person, "Hyderabad", "India"));
console.log(introduce.apply(person, ["Hyderabad", "India"]));

const introduceFayaz = introduce.bind(person, "Hyderabad");
console.log(introduceFayaz("India"));
```

**Output:**
```text
Fayaz lives in Hyderabad, India
Fayaz lives in Hyderabad, India
Fayaz lives in Hyderabad, India
```

- `call()` and `apply()` execute the original function immediately.
- `bind()` returns a new function with `this` and optionally some arguments pre-bound.
- In strict mode, a supplied `null` or `undefined` remains the `this` value; in non-strict mode, it is substituted with the global object. Primitive `thisArg` values are boxed in non-strict calls.
- Arrow functions have lexical `this`; call, apply and bind cannot change it.

### Microtasks and macrotasks (tasks)

JavaScript runs synchronous code first. Asynchronous callbacks are scheduled into queues and run when the current execution stack is clear.

| Queue / category | Examples |
|---|---|
| **Microtasks** | Promise `then/catch/finally` callbacks, `queueMicrotask()`, and mutation observer callbacks in browsers |
| **Tasks (often called macrotasks)** | `setTimeout()`, `setInterval()`, UI events and message events |

The runtime drains the microtask queue after the current task's JavaScript finishes and before it moves on to another task. Newly queued microtasks are also processed before the next task. A long chain of microtasks can therefore delay rendering or other tasks.

```js
console.log("Start");

setTimeout(() => console.log("Timeout task"), 0);

Promise.resolve().then(() => console.log("Promise microtask"));
queueMicrotask(() => console.log("queueMicrotask"));

console.log("End");
```

**Typical browser output:**
```text
Start
End
Promise microtask
queueMicrotask
Timeout task
```

The two microtasks run in the order they were queued. A zero-millisecond timer does not run immediately; it becomes eligible as a later task.

### process.nextTick() vs setImmediate() in Node.js

These are Node.js scheduling APIs, not standard browser JavaScript APIs.

| API | When its callback runs |
|---|---|
| `process.nextTick()` | After the current operation completes, before the event loop continues to its next phase. Node drains the next-tick queue before continuing. |
| `setImmediate()` | In the event loop's check phase, after the poll phase. |

```js
console.log("Start");

setImmediate(() => console.log("setImmediate"));

process.nextTick(() => console.log("nextTick"));

console.log("End");
```

**Typical output:**
```text
Start
End
nextTick
setImmediate
```

- `process.nextTick()` is not technically an event-loop phase; its queue is processed before the loop proceeds.
- Excessive recursive `process.nextTick()` calls can starve I/O because the event loop cannot progress while the queue keeps refilling.
- Do not assume a universal ordering between `setTimeout(fn, 0)` and `setImmediate(fn)` when both are scheduled from the main module; context and runtime version can affect the order.


### Writing content to a web page

JavaScript can display information in the page by updating an existing DOM element. The common options include `textContent`, `innerHTML` and the older `document.write()` API.

**Update an element with text:**

```html
<div id="output"></div>

<script>
  document.getElementById("output").textContent =
    "Content printed using textContent.";
</script>
```

**Update an element with HTML markup:**

```js
document.getElementById("output").innerHTML =
  "<strong>Content printed using innerHTML.</strong>";
```

**Using document.write():**

```js
document.write("This content is written into the document.");
```

Important differences:

| Method | Behaviour |
|---|---|
| `textContent` | Inserts content as text; HTML tags are not interpreted. |
| `innerHTML` | Parses the supplied string as HTML and replaces the element's contents. |
| `document.write()` | Writes into the document stream; when called after a document has loaded, it can implicitly clear the existing document. |

**Best practice:** Prefer `textContent` for plain or user-provided text. Use `innerHTML` only when HTML markup is intended and properly trusted/sanitized, because untrusted HTML can cause XSS. Avoid `document.write()` in modern applications.
