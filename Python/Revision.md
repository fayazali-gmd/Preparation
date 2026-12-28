# Python Revision Handbook

A quick revision of Python loops, ranges, nested loops and formatted strings.

## Table of Contents

| Topic | Topics covered |
|---|---|
| [Loop Basics](#loop-basics) | `for`, `while` and when to use each. |
| [range()](#range) | Start, stop and step. |
| [Nested Loops](#nested-loops) | Loop order and total iterations. |
| [F-Strings](#f-strings) | Insert values into formatted strings. |
| [Flashcards](#flashcards) | Quick question-and-answer recall. |

---

## Loop Basics

| Concept | Remember |
|---|---|
| **for loop** | Iterates over items in an iterable. |
| **while loop** | Repeats while its condition is `True`. |
| **Iterable** | An object that can provide its items one at a time, such as a list, tuple, string or range. |
| **Loop body** | The indented statements executed for each iteration. |
| **Infinite loop** | A loop that does not reach its stopping condition. |

### for loop

<table>
<tr><th>Code</th><th>Output</th></tr>
<tr>
<td><pre><code>for item in range(3):
    print(f"Round:{item}")</code></pre></td>
<td><pre><code>Round:0
Round:1
Round:2</code></pre></td>
</tr>
</table>

### while loop

<table>
<tr><th>Code</th><th>Output</th></tr>
<tr>
<td><pre><code>i = 1

while i &lt; 4:
    print(i)
    i += 1</code></pre></td>
<td><pre><code>1
2
3</code></pre></td>
</tr>
</table>

### for vs while

| `for` | `while` |
|---|---|
| Processes items from an iterable. | Repeats while a condition is true. |
| Stops when the iterable is exhausted. | Stops when the condition becomes false or the loop exits. |
| Good for processing collections and ranges. | Good when repetition depends on a condition. |

**Do not memorize that `for` always has a known count and `while` always has an unknown count.** Either loop can have a known or unknown number of iterations.

## range()

| Form | Meaning |
|---|---|
| `range(stop)` | Starts at 0, stops before `stop`, step is 1. |
| `range(start, stop)` | Starts at `start`, stops before `stop`, step is 1. |
| `range(start, stop, step)` | Uses the provided start, exclusive stop and step. |

Example: odd numbers

<table>
<tr><th>Code</th><th>Output</th></tr>
<tr>
<td><pre><code>for item in range(1, 10, 2):
    print(f"Round:{item}")</code></pre></td>
<td><pre><code>Round:1
Round:3
Round:5
Round:7
Round:9</code></pre></td>
</tr>
</table>

## Nested Loops

**Rule:** The inner loop completes all its iterations before the outer loop moves to its next value.

<table>
<tr><th>Code</th><th>Output</th></tr>
<tr>
<td><pre><code>for x in range(3):
    for y in range(2):
        for z in range(2):
            print(f"({x}, {y}, {z})")</code></pre></td>
<td><pre><code>(0, 0, 0)
(0, 0, 1)
(0, 1, 0)
(0, 1, 1)
(1, 0, 0)
(1, 0, 1)
(1, 1, 0)
(1, 1, 1)
(2, 0, 0)
(2, 0, 1)
(2, 1, 0)
(2, 1, 1)</code></pre></td>
</tr>
</table>

Total iterations: `3 × 2 × 2 = 12`.

## F-Strings

- `f` means **formatted string literal**.
- Expressions inside `{}` are evaluated and their values are inserted into the string.
- Example: `name = "Ali"`; `print(f"Hello {name}")` outputs `Hello Ali`.

## Flashcards

| Question | Answer |
|---|---|
| What does a `for` loop do? | Iterates over items in an iterable. |
| What does a `while` loop do? | Repeats while its condition evaluates to `True`. |
| When should I use `for`? | When processing each item in an iterable or sequence. |
| When should I use `while`? | When repetition depends on a condition. |
| What does `range(3)` produce? | `0, 1, 2`; the stop value is excluded. |
| What does `range(1, 10, 2)` produce? | `1, 3, 5, 7, 9`. |
| What is a nested loop? | A loop placed inside another loop. |
| In nested loops, which loop completes first? | The innermost loop completes before the outer loop advances. |
| How many times does the three-loop example run? | `3 × 2 × 2 = 12` times. |
| What does the `f` in an f-string mean? | Formatted string literal; expressions in `{}` are evaluated and inserted. |
| What can cause an infinite `while` loop? | The condition never becomes false, often because the loop variable is not updated. |

