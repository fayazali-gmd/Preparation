# Python Revision Handbook

A quick brush-up of Python lists, loop tracing, Two Sum and complexity analysis. Focus on the **bold technical terms** and practise explaining each step in your own words.

**Topics covered:** Zero-based indexing, len(), range(), nested loops, Two Sum, complements, arithmetic-series counting, Big O, Theta, dictionaries, hash tables and time–space trade-offs.

## Table of Contents

| Topic | Topics covered |
|---|---|
| [Lists and Loops](#lists-and-loops) | Zero-based indexing, len(), range() and element access. |
| [Two Sum Approaches](#two-sum-approaches) | Nested-loop search, complement calculation, dictionary lookup and enumerate(). |
| [Complexity](#complexity) | Pair counting, O(n²), Θ(n²), expected O(n) and auxiliary space. |
| [Mind Map](#mind-map) | One-screen overview of the problem-solving flow. |
| [Flashcards](#flashcards) | Quick question-and-answer recall. |
| [Interview](#interview) | Concise questions on implementation and trade-offs. |

---

## Lists and Loops

### Quick Revision

| Concept | Remember |
|---|---|
| **Python list** | Stores elements in an ordered collection. |
| **Zero-based indexing** | First element is at index 0. |
| len(nums) | Returns the number of elements. |
| range(len(nums)) | Produces indices from 0 through len(nums) - 1. |
| nums[i] | Accesses the element at index i. |
| **Loop tracing** | Track the current index and the element it refers to. |

```python
for i in range(len(nums)):
    print(nums[i])
```

## Two Sum Approaches

### Nested loops

```python
def two_sum_nested(nums, target):
    for i in range(len(nums) - 1):
        complement = target - nums[i]

        for j in range(i + 1, len(nums)):
            if nums[j] == complement:
                return [i, j]

    return [-1, -1]
```

Remember:
- Outer loop selects index i.
- Inner loop checks only later indices, starting at i + 1.
- complement = target - nums[i].
- The fallback depends on whether the problem allows no solution.

### Hash map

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

Remember:
- enumerate(nums) gives both index and value.
- Look up the complement before storing the current value.
- seen maps a number to an index.
- The lookup-before-store order prevents using the same element twice.

### Compare

| Approach | Time | Auxiliary space |
|---|---:|---:|
| Nested loops | **O(n²)** worst case | **O(1)** |
| Hash map | **O(n)** expected | **O(n)** |

## Complexity

### Count the pair checks

For n = 7:

```text
6 + 5 + 4 + 3 + 2 + 1 = 21 checks
```

In general:

\[
(n-1) + (n-2) + \cdots + 1
= \frac{n(n-1)}{2}
\]

\[
\frac{n^2-n}{2} \longrightarrow O(n^2)
\]

- **O(n²):** Worst-case upper-bound description for the nested-loop work.
- **Θ(n²):** Tight asymptotic growth for the full pair-checking work.
- **Expected O(n):** Hash-map solution when dictionary operations are average-case O(1).
- **O(1) auxiliary space:** Fixed extra variables, as in the nested-loop approach.
- **O(n) auxiliary space:** The hash map may store nearly all elements.

**Important:** Time complexity describes growth in work as input size increases. It is not elapsed milliseconds. A for loop and a while loop have the same complexity when they perform the same number of operations.

## Mind Map

```text
Python Two Sum
├── Lists and indices
│   ├── Zero-based indexing
│   ├── len(nums)
│   └── range(len(nums))
├── Nested loops
│   ├── Outer index i
│   ├── Inner index j = i + 1
│   ├── Complement = target - nums[i]
│   └── O(n²) time / O(1) extra space
├── Hash map
│   ├── Dictionary: value → index
│   ├── Check complement first
│   ├── Store current value
│   └── Expected O(n) time / O(n) extra space
└── Analysis
    ├── Count total operations
    └── Time–space trade-off
```

## Flashcards

| Question | Answer |
|---|---|
| What is zero-based indexing? | The first element has index 0. |
| What does len(nums) return? | The number of elements in the list. |
| What indices does range(len(nums)) produce? | 0 through len(nums) - 1. |
| Why does the nested loop start at i + 1? | To avoid pairing an element with itself and checking pairs twice. |
| What is the complement in Two Sum? | target - nums[i] or target - num. |
| Why use enumerate(nums)? | It provides both the index and the value during iteration. |
| Why look up before storing in the hash-map solution? | To ensure the current element is not matched with itself. |
| How many pair checks can the nested-loop solution make? | n(n - 1)/2. |
| What is the nested-loop time complexity? | O(n²) worst case; Θ(n²) growth for the pair checks. |
| What is its auxiliary space complexity? | O(1). |
| What is the expected time complexity of the hash-map solution? | O(n), assuming average-case O(1) dictionary operations. |
| What is the hash-map auxiliary space complexity? | O(n). |
| What is a hash table? | A data structure that uses hashing to help locate keys efficiently. |
| What is a time–space trade-off? | Using additional memory to reduce computation or repeated work. |
| Is time complexity measured in milliseconds? | No. It describes how work grows as input size increases. |

## Interview

### Beginner

1. **Why does Python use zero-based indexing?**

   Python lists use indices beginning at 0. For a list of length n, valid indices run from 0 to n - 1. This is why range(len(nums)) visits every valid index.

2. **What is the difference between len(nums) and range(len(nums))?**

   len(nums) returns an integer representing the number of elements. range(len(nums)) produces the sequence of valid indices from 0 up to, but not including, that length.

3. **How does the nested-loop Two Sum solution work?**

   The outer loop selects an element. The inner loop checks every later element to see whether the pair adds up to the target. It returns the two indices when a matching pair is found.

### Intermediate

4. **Why does the inner loop start from i + 1?**

   It prevents an element from being paired with itself and avoids checking the same pair in reverse order. Every distinct pair is still checked once.

5. **Why is the nested-loop solution O(n²)?**

   The inner loop performs n - 1, then n - 2, and so on, down to 1 checks. The total is n(n - 1)/2, which grows quadratically.

6. **How does a hash map improve Two Sum?**

   It stores previously seen values and their indices. For each current value, the algorithm checks whether its complement is already in the dictionary. This avoids scanning all later elements for every position.

7. **Why must the hash-map lookup happen before storing the current value?**

   This ensures the current element cannot match itself. Only an element stored at an earlier index can be returned as the complement.

8. **What is the time–space trade-off between the two solutions?**

   The nested-loop solution uses O(1) auxiliary space but O(n²) worst-case time. The hash-map solution uses O(n) auxiliary space to achieve expected O(n) time.

### Explain your reasoning

When presenting either solution, make sure you can:
- Trace the values and indices for each iteration.
- Explain why the inner loop starts at i + 1.
- Derive the nested-loop count instead of memorizing O(n²).
- Explain why dictionary lookup is average-case O(1), not an unconditional guarantee.
- State both time and auxiliary space complexity.
