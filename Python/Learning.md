# Python Learning Handbook

Topic-wise notes for Python fundamentals. DSA topics will be handled separately later.

## Table of Contents

| Topic | Topics covered |
|---|---|
| [For Loops](#for-loops) | Iterating over lists, ranges and other iterables. |
| [The range() Function](#the-range-function) | Start, stop, step and generating number sequences. |
| [While Loops](#while-loops) | Repeating code while a condition remains true. |
| [for vs while](#for-vs-while) | Choosing the right loop for a task. |
| [Nested Loops](#nested-loops) | Outer and inner loops, execution order and iteration count. |
| [F-Strings](#f-strings) | Formatted string literals and inserting variable values. |

---

## For Loops

A **for loop** iterates over the items supplied by an **iterable**, such as a list, tuple, string or `range` object. Python assigns each item to the loop variable and runs the indented block.

Use a `for` loop when you want to process each item in a collection or sequence.

### Example: iterate over a list

<table>
<tr><th>Code</th><th>Output</th></tr>
<tr>
<td><pre><code>numbers = [1, 2, 3]

for item in numbers:
    print(item)</code></pre></td>
<td><pre><code>1
2
3</code></pre></td>
</tr>
</table>

### Example: repeat a fixed number of times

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

**Remember:** `range(3)` produces `0, 1, 2`. The stop value `3` is not included.

## The range() Function

`range()` generates a sequence of integers. Its common form is:

```python
range(start, stop, step)
```

- **start:** first value; defaults to `0`.
- **stop:** stopping boundary; this value is excluded.
- **step:** difference between values; defaults to `1`.

### Example: print odd numbers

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

`range(1, 10, 2)` starts at 1, increases by 2 each time, and stops before 10.

## While Loops

A **while loop** repeats its indented block as long as its condition evaluates to `True`. Python checks the condition before each iteration.

Use a `while` loop when repetition depends on a condition rather than simply visiting every item in an iterable.

### Example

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

**Important:** Update the variable used by the condition when needed. Otherwise, the condition may remain `True` forever and create an **infinite loop**.

## for vs while

| `for` loop | `while` loop |
|---|---|
| Iterates over items in an iterable. | Repeats while a condition is `True`. |
| Useful for lists, strings, tuples and `range()`. | Useful when the stopping point depends on a condition. |
| Stops when the iterable is exhausted. | Stops when the condition becomes `False` or a control statement exits the loop. |
| Often simpler when processing a collection. | Requires care to make progress toward the stopping condition. |

**Important clarification:** A `for` loop does not always have a known number of iterations, and a `while` loop can have a known number too. Choose based on whether you are iterating over an iterable or repeating based on a condition.

## Nested Loops

A **nested loop** is a loop inside another loop.

- The **outer loop** starts one iteration.
- The **inner loop** completes all its iterations for the current outer-loop value.
- Only then does the outer loop move to its next value.

### Example: three nested loops

<table>
<tr><th>Code</th><th>Output</th></tr>
<tr>
<td><pre><code>for x in range(3):  # outer loop
    for y in range(2):  # middle loop
        for z in range(2):  # inner loop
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

### How many times does it run?

- `x` has 3 values: `0, 1, 2`.
- For each `x`, `y` has 2 values: `0, 1`.
- For each pair of `x` and `y`, `z` has 2 values: `0, 1`.
- Total print executions: `3 × 2 × 2 = 12`.

**Execution order:** `z` changes fastest, then `y`, then `x`. The inner loop completes before the next iteration of the outer loop.

## F-Strings

An **f-string** is a **formatted string literal**. The `f` prefix tells Python to evaluate expressions inside curly braces `{}` and insert their formatted values into the string.

```python
name = "Fayaz"
score = 95

print(f"Name: {name}, Score: {score}")
```

Output:

```text
Name: Fayaz, Score: 95
```

In the nested-loop example:

```python
print(f"({x}, {y}, {z})")
```

Python inserts the current values of `x`, `y` and `z` into the text. The parentheses and commas are simply characters in the displayed string.

**Key takeaway:** `for` processes items, `while` repeats on a condition, nested loops complete inner work for each outer value, and f-strings make output easier to format.

