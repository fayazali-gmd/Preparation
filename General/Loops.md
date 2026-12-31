# Loops — C# Practice Examples

A collection of loop-based interview programs, especially number and star patterns. Each example includes the expected console output.

## Table of Contents

1. [Increasing star triangle](#1-increasing-star-triangle)
2. [Decreasing star triangle](#2-decreasing-star-triangle)
3. [Increasing number triangle](#3-increasing-number-triangle)
4. [Reverse number triangle](#4-reverse-number-triangle)
5. [Floyd's triangle](#5-floyds-triangle)
6. [Number pyramid](#6-number-pyramid)
7. [Odd and even number pattern](#7-odd-and-even-number-pattern)
8. [Inverted number pattern](#8-inverted-number-pattern)
9. [Star pyramid](#9-star-pyramid)
10. [Hollow star triangle](#10-hollow-star-triangle)
11. [Inverted hollow triangle](#11-inverted-hollow-triangle)
12. [Diamond pattern](#12-diamond-pattern)
13. [Hollow diamond](#13-hollow-diamond)

## Basic idea: nested loops

- **Outer loop:** controls the rows.
- **Inner loop:** controls what is printed in each row.
- **Console.Write():** prints on the same line.
- **Console.WriteLine():** moves to the next line after printing.
- **Spaces:** align the pattern or create indentation.

The examples below use `n = 5` unless another input is shown. Put the code inside the `Main` method of a C# console application.

## 1. Increasing star triangle

**Logic:** Row 1 prints one star, row 2 prints two, and so on.

```csharp
int n = 5;

for (int i = 1; i <= n; i++)
{
    for (int j = 1; j <= i; j++)
        Console.Write("* ");

    Console.WriteLine();
}
```

**Output:**

```text
*
* *
* * *
* * * *
* * * * *
```

## 2. Decreasing star triangle

**Logic:** Start with `n` stars and reduce the count by one on each row.

```csharp
int n = 5;

for (int i = n; i >= 1; i--)
{
    for (int j = 1; j <= i; j++)
        Console.Write("* ");

    Console.WriteLine();
}
```

**Output:**

```text
* * * * *
* * * *
* * *
* *
*
```

## 3. Increasing number triangle

**Logic:** Print numbers from 1 up to the current row number.

```csharp
int n = 5;

for (int i = 1; i <= n; i++)
{
    for (int j = 1; j <= i; j++)
        Console.Write(j + " ");

    Console.WriteLine();
}
```

**Output:**

```text
1
1 2
1 2 3
1 2 3 4
1 2 3 4 5
```

## 4. Reverse number triangle

**Logic:** Each row starts at the input value and prints down to that row's starting number.

```csharp
int n = 5;

for (int i = 0; i < n; i++)
{
    for (int j = n - i; j >= 1; j--)
        Console.Write(j);

    Console.WriteLine();
}
```

**Output:**

```text
54321
5432
543
54
5
```

## 5. Floyd's triangle

**Logic:** Maintain one counter outside the loops and increment it after every printed number.

```csharp
int n = 5;
int number = 1;

for (int i = 1; i <= n; i++)
{
    for (int j = 1; j <= i; j++)
    {
        Console.Write(number + " ");
        number++;
    }

    Console.WriteLine();
}
```

**Output:**

```text
1
2 3
4 5 6
7 8 9 10
11 12 13 14 15
```

## 6. Number pyramid

**Logic:** Print leading spaces, then print numbers from 1 to the row number and back down to 1.

```csharp
int n = 5;

for (int i = 1; i <= n; i++)
{
    for (int space = 1; space <= n - i; space++)
        Console.Write(" ");

    for (int j = 1; j <= i; j++)
        Console.Write(j);

    for (int j = i - 1; j >= 1; j--)
        Console.Write(j);

    Console.WriteLine();
}
```

**Output:**

```text
    1
   121
  12321
 1234321
123454321
```

## 7. Odd and even number pattern

**Logic:** Print odd numbers on odd rows and even numbers on even rows. The number sequence restarts on each row.

```csharp
int n = 5;

for (int i = 1; i <= n; i++)
{
    int value = (i % 2 == 1) ? 1 : 2;

    for (int j = 1; j <= i; j++)
    {
        Console.Write(value + " ");
        value += 2;
    }

    Console.WriteLine();
}
```

**Output:**

```text
1
2 4
1 3 5
2 4 6 8
1 3 5 7 9
```

## 8. Inverted number pattern

**Logic:** Print numbers from the input value down to 1, reducing the starting value on each row.

```csharp
int n = 5;

for (int i = n; i >= 1; i--)
{
    for (int j = i; j >= 1; j--)
        Console.Write(j + " ");

    Console.WriteLine();
}
```

**Output:**

```text
5 4 3 2 1
4 3 2 1
3 2 1
2 1
1
```

## 9. Star pyramid

**Logic:** Print leading spaces to center each row, followed by an odd number of stars.

```csharp
int n = 5;

for (int i = 1; i <= n; i++)
{
    for (int space = 1; space <= n - i; space++)
        Console.Write(" ");

    for (int star = 1; star <= 2 * i - 1; star++)
        Console.Write("*");

    Console.WriteLine();
}
```

**Output:**

```text
    *
   ***
  *****
 *******
*********
```

## 10. Hollow star triangle

**Logic:** Print a star on the left edge, right edge or bottom row; print spaces inside.

```csharp
int n = 5;

for (int i = 1; i <= n; i++)
{
    for (int j = 1; j <= i; j++)
    {
        if (j == 1 || j == i || i == n)
            Console.Write("* ");
        else
            Console.Write("  ");
    }

    Console.WriteLine();
}
```

**Output:**

```text
*
* *
*   *
*     *
* * * * *
```

## 11. Inverted hollow triangle

**Logic:** Print stars along the top edge and the two sloping edges.

```csharp
int n = 5;

for (int i = 1; i <= n; i++)
{
    for (int j = 1; j <= n - i + 1; j++)
    {
        if (i == 1 || j == 1 || j == n - i + 1)
            Console.Write("* ");
        else
            Console.Write("  ");
    }

    Console.WriteLine();
}
```

**Output:**

```text
* * * * *
*     *
*   *
* *
*
```

## 12. Diamond pattern

**Logic:** Build the upper pyramid and lower inverted pyramid. The middle row is printed only once.

```csharp
int n = 4;

// Upper half, including the middle row
for (int i = 1; i <= n; i++)
{
    for (int space = 1; space <= n - i; space++)
        Console.Write(" ");

    for (int star = 1; star <= 2 * i - 1; star++)
        Console.Write("*");

    Console.WriteLine();
}

// Lower half
for (int i = n - 1; i >= 1; i--)
{
    for (int space = 1; space <= n - i; space++)
        Console.Write(" ");

    for (int star = 1; star <= 2 * i - 1; star++)
        Console.Write("*");

    Console.WriteLine();
}
```

**Output:**

```text
   *
  ***
 *****
*******
 *****
  ***
   *
```

## 13. Hollow diamond

**Logic:** Print stars only at the two boundaries of each row. Use the same boundary rule for the upper and lower halves.

```csharp
int n = 4;

// Upper half
for (int i = 1; i <= n; i++)
{
    for (int space = 1; space <= n - i; space++)
        Console.Write(" ");

    for (int j = 1; j <= 2 * i - 1; j++)
    {
        if (j == 1 || j == 2 * i - 1)
            Console.Write("*");
        else
            Console.Write(" ");
    }

    Console.WriteLine();
}

// Lower half
for (int i = n - 1; i >= 1; i--)
{
    for (int space = 1; space <= n - i; space++)
        Console.Write(" ");

    for (int j = 1; j <= 2 * i - 1; j++)
    {
        if (j == 1 || j == 2 * i - 1)
            Console.Write("*");
        else
            Console.Write(" ");
    }

    Console.WriteLine();
}
```

**Output:**

```text
   *
  * *
 *   *
*     *
 *   *
  * *
   *
```

## Interview reminders

- Use the outer loop to decide how many rows to print.
- Use the inner loop to decide how many characters or values appear in a row.
- For a centered pyramid, leading spaces are usually `n - i` and star count is `2 * i - 1`.
- For a hollow pattern, print the boundary and use spaces for the inside.
- Trace a small input such as 3 before running with a larger value.
