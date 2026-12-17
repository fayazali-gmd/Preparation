# Python Learning Handbook

Topic-wise notes for Python fundamentals and coding interview preparation.

## Table of Contents

| Topic | Topics covered |
|---|---|
| [Python Lists, Indices and Loops](#python-lists-indices-and-loops) | Lists, zero-based indexing, len(), range() and tracing loop movement. |
| [Two Sum with Nested Loops](#two-sum-with-nested-loops) | Pair search, complements, inner-loop boundaries and implementation. |
| [Time Complexity Analysis](#time-complexity-analysis) | Counting nested-loop operations, arithmetic series, Big O, Theta and auxiliary space. |
| [Two Sum with a Hash Map](#two-sum-with-a-hash-map) | Dictionaries, complement lookup, enumerate(), hashing and time–space trade-offs. |
| [Practice and Preparation](#practice-and-preparation) | Tracing, implementing, explaining and reviewing solutions. |

---

## Python Lists, Indices and Loops

### Lists and zero-based indexing

A Python **list** stores elements at numbered positions called **indices**.

Python uses **zero-based indexing**:
- The first element is at index 0.
- A list of length n has valid indices from 0 through n - 1.
- len(nums) returns the number of elements in nums.

For example:

```python
nums = [5, 6, 2, 1, 5, 7]

print(len(nums))  # 6
print(nums[0])    # 5
print(nums[2])    # 2
print(nums[5])    # 7
```

### Accessing elements with a loop

```python
for i in range(len(nums)):
    print(nums[i])
```

- range(len(nums)) produces indices from 0 up to, but not including, len(nums).
- On each iteration, i is the current index.
- nums[i] accesses the element at that index.

When an algorithm needs to inspect elements one by one, a loop provides repeated access. Trace a loop by tracking the current index and identifying which element nums[i] refers to at each step.

**Key takeaway:** Be comfortable tracing indices and loop movement before tackling algorithms that compare multiple elements.

## Two Sum with Nested Loops

### Problem

In **Two Sum**, you are given a list nums and a target. Return the indices of two elements whose values add up to the target.

Example:

```python
nums = [5, 6, 2, 1, 5, 7]
target = 9
```

The values 2 and 7 add up to 9. Their indices are 2 and 5, so the answer is [2, 5].

### Brute-force approach: check each distinct pair

A direct method checks pairs of elements:
- The **outer loop** selects one element at index i.
- The **inner loop** checks the later elements at indices j.

For the current value, calculate the **complement** needed to reach the target:

```python
complement = target - nums[i]
```

These checks are equivalent:
- nums[i] + nums[j] == target
- nums[j] == target - nums[i]

### Implementation

```python
def two_sum_nested(nums, target):
    for i in range(len(nums) - 1):
        complement = target - nums[i]

        for j in range(i + 1, len(nums)):
            if nums[j] == complement:
                return [i, j]

    return [-1, -1]
```

### Why does the inner loop start at i + 1?

The inner loop starts at i + 1 because:
- It prevents pairing an element with itself.
- It avoids checking a pair again in reverse order.
- It checks every later index, so matching values do not need to be adjacent.

For target 9, when the current value is 6, the complement is 3. The inner loop searches the later elements for 3. If it is not found, the outer loop moves to the next element and calculates a new complement.

### When is the fallback needed?

If the problem guarantees that every input has exactly one solution, the fallback [-1, -1] is unnecessary for the problem's logic. Keep a fallback when the problem allows no solution and specifies what to return.

For a current value x, the matching value must be target - x.

**Key takeaway:** Nested loops are an easy way to check every distinct pair, but they may repeat a lot of work as the array grows.

## Time Complexity Analysis

### What does time complexity mean?

**Time complexity** describes how an algorithm's work grows with input size n. It is not a measured runtime in milliseconds. Actual elapsed time depends on factors such as the input and execution environment.

### Count the nested-loop work

For the nested-loop search, the inner loop does less work each time the outer loop advances.

With an array of length 7, the inner loop checks:

```text
6 + 5 + 4 + 3 + 2 + 1 = 21 checks
```

In general, the total number of checks is:

\[
(n-1) + (n-2) + \cdots + 1 = \frac{n(n-1)}{2}
\]

This grows proportionally to n squared, so the worst-case time complexity is **O(n²)**; more tightly, it is **Θ(n²)**.

The same complexity applies whether the inner loop checks the pair sum directly or searches for the complement.

### Simplifying asymptotic expressions

When simplifying asymptotic expressions, ignore constant factors and lower-order terms:

\[
\frac{n(n-1)}{2}
= \frac{n^2-n}{2}
\longrightarrow O(n^2)
\]

A for loop and a while loop have the same complexity if they perform the same number of iterations. What matters is how many times the work runs, not the loop syntax.

Even though the inner loop gets shorter, it still runs for many outer-loop positions. Count the total checks, not just one pass.

### Complexity of the nested-loop approach

| Measure | Complexity | Reason |
|---|---|---|
| Worst-case time | **O(n²)** | Checks up to n(n - 1)/2 distinct pairs. |
| Auxiliary space | **O(1)** | Uses a fixed number of extra variables. |

**Key takeaway:** A repeated scan across many outer-loop positions produces quadratic work, even if each successive scan is shorter.

## Two Sum with a Hash Map

### The faster approach

A **hash map**—a Python dict—can store values already seen and their indices.

For each current value:
1. Calculate its complement: target - num.
2. Check whether that complement is already stored.
3. If it is, return the stored index and the current index.
4. Otherwise, store the current number and its index.

### Implementation

```python
def two_sum(nums, target):
    seen = {}

    for i, num in enumerate(nums):
        complement = target - num

        if complement in seen:
            return [seen[complement], i]

        seen[num] = i

    return [-1, -1]
```

### Trace the example

For nums = [4, 5] and target = 9:

| Index | Current number | Complement | What happens to seen |
|---:|---:|---:|---|
| 0 | 4 | 5 | 5 is not present, so store {4: 0}. |
| 1 | 5 | 4 | 4 is present at index 0, so return [0, 1]. |

The lookup happens **before** storing the current value, so the algorithm does not use one element twice.

### Why use enumerate()?

enumerate(nums) provides both the current index and the current value during iteration:

```python
for i, num in enumerate(nums):
    print(i, num)
```

This avoids manually maintaining a separate index while iterating through the list.

### Dictionary behaviour and hashing

A Python **dictionary** maps each key to one value. If the same number appears again, assigning it again replaces the stored index. For this implementation, keeping the latest index still gives a valid earlier match when the complement is found.

Python dictionaries use a **hash table**:
- Hashing helps locate a key without scanning every stored item.
- Collisions are handled internally by checking keys for equality.
- Lookup is **average-case O(1)**, not a guarantee of literally instantaneous or always constant-time behaviour.

### Complexity of the hash-map approach

With one pass through the array and average-case constant-time dictionary operations:

| Measure | Complexity | Reason |
|---|---|---|
| Expected time | **O(n)** | One pass, with average-case O(1) dictionary operations. |
| Auxiliary space | **O(n)** | The dictionary may store nearly every array element. |

### Compare both approaches

| Approach | Time complexity | Auxiliary space |
|---|---:|---:|
| Nested loops | **O(n²)** worst case | **O(1)** |
| Hash map | **O(n)** expected | **O(n)** |

The nested-loop solution uses constant auxiliary space but quadratic worst-case time. The hash-map solution uses extra memory to avoid repeated scans: a classic **time–space trade-off**.

The map is like a diary: record what you have seen, then check whether the current number's partner is already there.

**Key takeaway:** Store each number and its index as you scan. Checking for the complement reduces the expected time from **O(n²)** to **O(n)**, at the cost of **O(n)** extra space.

## Practice and Preparation

To build confidence with this material:
1. Trace Python loops and indices by hand.
2. Review how hashing works and how Python dictionaries use it.
3. Practise implementing and explaining both Two Sum approaches.
4. Use a coding assistant such as Cursor to generate code, then work through and verify it yourself. Free usage may be limited; you can pause and continue later, or choose a paid subscription if you want more access.
5. Ask questions or discuss the approach with a peer; explaining your reasoning can strengthen your understanding.

Treat generated code as material to learn from, not as a substitute for working through the problem.

**Key takeaway:** Practise the reasoning behind a solution—not just its final code—and make sure you can explain how each step works.

### Quick Reference

| Topic | Remember |
|---|---|
| Interview preparation | DSA is common in product-company coding rounds; experienced roles may add system design and LLD. Stack-focused roles may probe technology-specific depth. |
| AI-enabled interview workflow | Ask → Plan → Agent → Check. Stay responsible for the result. |
| Python indexing | Indices run from 0 to len(nums) - 1. |
| Nested-loop Two Sum | Search later indices from i + 1; worst-case time **O(n²)**, auxiliary space **O(1)**. |
| Hash-map Two Sum | Check target - num in seen, then store num: index; expected time **O(n)**, auxiliary space **O(n)**. |
| Complexity analysis | Count how work grows with input size; elapsed milliseconds are not time complexity. |
| Time–space trade-off | Extra memory can reduce repeated work. |
