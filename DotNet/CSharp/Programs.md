# C# Practice Programs

Updated and corrected implementations of the 10 logical coding questions from the uploaded interview material. These examples use modern C# syntax and include edge-case handling.

## 1. Reverse a string with two pointers

~~~csharp
public static string? Reverse(string? input)
{
    if (input is null)
        return null;

    char[] chars = input.ToCharArray();
    int left = 0;
    int right = chars.Length - 1;

    while (left < right)
    {
        (chars[left], chars[right]) = (chars[right], chars[left]);
        left++;
        right--;
    }

    return new string(chars);
}
~~~

**Complexity:** O(n) time and O(n) extra space. This reverses UTF-16 code units. For full Unicode text-element/grapheme reversal (for example, combined emoji), use System.Globalization.StringInfo.

## 2. Check whether a string is a palindrome

This version ignores whitespace, punctuation and letter case.

~~~csharp
public static bool IsPalindrome(string? input)
{
    if (input is null)
        return false;

    int left = 0;
    int right = input.Length - 1;

    while (left < right)
    {
        while (left < right && !char.IsLetterOrDigit(input[left]))
            left++;

        while (left < right && !char.IsLetterOrDigit(input[right]))
            right--;

        if (char.ToUpperInvariant(input[left]) !=
            char.ToUpperInvariant(input[right]))
            return false;

        left++;
        right--;
    }

    return true;
}
~~~

**Complexity:** O(n) time and O(1) extra space.

## 3. Count each character using LINQ

~~~csharp
using System;
using System.Linq;

public static void PrintCharacterCounts(string? input)
{
    if (string.IsNullOrEmpty(input))
        return;

    var counts = input
        .GroupBy(character => character)
        .Select(group => new
        {
            Character = group.Key,
            Count = group.Count()
        });

    foreach (var item in counts)
        Console.WriteLine(item.Character + ": " + item.Count);
}
~~~

**Complexity:** O(n) expected time and O(k) space, where k is the number of distinct characters.

## 4. Find duplicate integers using LINQ

~~~csharp
using System.Collections.Generic;
using System.Linq;

public static List<int> FindDuplicates(IEnumerable<int> numbers)
{
    return numbers
        .GroupBy(number => number)
        .Where(group => group.Count() > 1)
        .Select(group => group.Key)
        .ToList();
}
~~~

**Complexity:** O(n) expected time and O(k) space. The returned values are unique duplicate values, not every repeated occurrence.

## 5. Check whether two strings are anagrams

This version ignores spaces, punctuation and case.

~~~csharp
using System.Linq;

public static bool AreAnagrams(string? first, string? second)
{
    if (first is null || second is null)
        return false;

    char[] left = first
        .Where(char.IsLetterOrDigit)
        .Select(char.ToUpperInvariant)
        .OrderBy(character => character)
        .ToArray();

    char[] right = second
        .Where(char.IsLetterOrDigit)
        .Select(char.ToUpperInvariant)
        .OrderBy(character => character)
        .ToArray();

    return left.SequenceEqual(right);
}
~~~

**Complexity:** O(n log n) due to sorting. For large inputs, a frequency-counting approach can achieve O(n) expected time.

## 6. FizzBuzz

~~~csharp
public static void FizzBuzz(int limit)
{
    for (int number = 1; number <= limit; number++)
    {
        if (number % 15 == 0)
            Console.WriteLine("FizzBuzz");
        else if (number % 3 == 0)
            Console.WriteLine("Fizz");
        else if (number % 5 == 0)
            Console.WriteLine("Buzz");
        else
            Console.WriteLine(number);
    }
}
~~~

**Complexity:** O(n) time and O(1) extra space.

## 7. Find the second-largest distinct number without sorting

~~~csharp
using System;

public static int GetSecondLargestDistinct(int[] numbers)
{
    ArgumentNullException.ThrowIfNull(numbers);

    int? largest = null;
    int? secondLargest = null;

    foreach (int number in numbers)
    {
        if (largest is null || number > largest.Value)
        {
            secondLargest = largest;
            largest = number;
        }
        else if (number < largest.Value &&
                 (secondLargest is null || number > secondLargest.Value))
        {
            secondLargest = number;
        }
    }

    return secondLargest ??
        throw new InvalidOperationException(
            "At least two distinct values are required.");
}
~~~

**Complexity:** O(n) time and O(1) extra space. Duplicate maximum values do not count as the second-largest distinct value.

## 8. Remove duplicate characters while preserving order

~~~csharp
using System.Collections.Generic;
using System.Text;

public static string RemoveDuplicateCharacters(string? input)
{
    if (string.IsNullOrEmpty(input))
        return input ?? string.Empty;

    var seen = new HashSet<char>();
    var result = new StringBuilder();

    foreach (char character in input)
    {
        if (seen.Add(character))
            result.Append(character);
    }

    return result.ToString();
}
~~~

**Complexity:** O(n) expected time and O(k) extra space.

## 9. Generate the first N Fibonacci numbers

BigInteger avoids integer overflow for longer sequences.

~~~csharp
using System;
using System.Collections.Generic;
using System.Numerics;

public static IEnumerable<BigInteger> Fibonacci(int count)
{
    if (count < 0)
        throw new ArgumentOutOfRangeException(nameof(count));

    BigInteger first = 0;
    BigInteger second = 1;

    for (int index = 0; index < count; index++)
    {
        yield return first;
        (first, second) = (second, first + second);
    }
}
~~~

Example: Fibonacci(7) produces 0, 1, 1, 2, 3, 5, 8.

**Complexity:** O(n) generated values; each BigInteger addition costs more as the numbers grow.

## 10. Check whether a number is prime

~~~csharp
public static bool IsPrime(int number)
{
    if (number <= 1)
        return false;

    if (number == 2)
        return true;

    if (number % 2 == 0)
        return false;

    for (int divisor = 3; divisor <= number / divisor; divisor += 2)
    {
        if (number % divisor == 0)
            return false;
    }

    return true;
}
~~~

**Complexity:** O(√n) time and O(1) extra space. Checking divisor <= number / divisor avoids multiplication overflow from divisor * divisor.

## Practice checklist

- [ ] Reverse a string and discuss Unicode text elements.
- [ ] Check palindrome with and without punctuation.
- [ ] Count characters with a dictionary and LINQ.
- [ ] Find duplicates while preserving first-seen order.
- [ ] Check anagrams with sorting and frequency counts.
- [ ] FizzBuzz.
- [ ] Find the second-largest distinct number with negative values and duplicates.
- [ ] Remove duplicate characters while preserving order.
- [ ] Generate Fibonacci numbers without integer overflow.
- [ ] Check primes, including negative numbers, 0, 1, 2 and large odd composites.


## 11. Static and instance constructor output

```csharp
public class TestStatic
{
    public static int TestValue;

    static TestStatic()
    {
        if (TestValue == 0) TestValue = 2;
    }

    public TestStatic()
    {
        if (TestValue == 0) TestValue = 1;
    }

    public void Print()
    {
        if (TestValue == 1) TestValue = 3;
        Console.WriteLine("TestValue : " + TestValue);
    }
}

var item = new TestStatic();
item.Print();
```

**Output**
```text
TestValue : 2
```

**Logic:** The explicit static constructor sets the shared field to 2 before the instance constructor runs. The instance constructor and Print condition therefore do not change it.

## 12. ref parameter

```csharp
static void Print(ref int value)
{
    value = 20;
    Console.WriteLine(value);
}

int number = 10;
Print(ref number);
Console.WriteLine(number);
```

**Output**
```text
20
20
```

**Logic:** ref allows the method to update the caller's variable.

## 13. Accessing an instance field from Main

```csharp
class Program
{
    int x = 10;

    static void Main()
    {
        var program = new Program();
        if (program.x % 2 == 0)
            Console.WriteLine("Even");
    }
}
```

**Output:** `Even`

**Logic:** Main is static, so the instance field is accessed through a Program object. Accessing x directly from Main causes CS0120.

## 14. Base and derived initialization order

```csharp
public class Base
{
    static int sb = Init("Static Base");
    int ib = Init("Instance Base");

    public Base() => Console.WriteLine("Ctor Base");

    protected static int Init(string message)
    {
        Console.WriteLine(message);
        return 0;
    }
}

public class Derived : Base
{
    static int sd = Init("Static Derived");
    int id = Init("Instance Derived");

    public Derived() => Console.WriteLine("Ctor Derived");
}

var item = new Derived();
```

**Output**
```text
Static Base
Static Derived
Instance Base
Ctor Base
Instance Derived
Ctor Derived
```

**Logic:** Base static, derived static, base instance fields/constructor, then derived instance fields/constructor.

## 15. Remove duplicate characters from a string

```csharp
string input = "aabcdafd";
var seen = new HashSet<char>();
var result = new StringBuilder();

foreach (char character in input)
{
    if (seen.Add(character))
        result.Append(character);
}

Console.WriteLine(result);
```

**Output:** `abcdf`

**Logic:** HashSet.Add returns true only for the first occurrence, preserving the original order in the StringBuilder.

## 16. Electricity bill using progressive slabs

Rates: first 100 units ₹10/unit, next 100 ₹15/unit, next 100 ₹20/unit, remaining units ₹25/unit.

```csharp
int units = 250;
int remaining = units;
int total = 0;

int first = Math.Min(remaining, 100);
total += first * 10;
remaining -= first;

int second = Math.Min(remaining, 100);
total += second * 15;
remaining -= second;

int third = Math.Min(remaining, 100);
total += third * 20;
remaining -= third;

if (remaining > 0)
    total += remaining * 25;

Console.WriteLine($"Total bill for {units} units = Rs.{total}");
```

**Output:** `Total bill for 250 units = Rs.3500`

**Logic:** Each rate applies only to the units inside its own slab.

## 17. Find words that are anagrams of the input

```csharp
string[] words = { "act", "apple", "tact", "grape" };
string input = "cat";

string sortedInput = new string(input.OrderBy(c => c).ToArray());

var matches = words
    .Where(word => new string(word.OrderBy(c => c).ToArray()) == sortedInput)
    .ToArray();

Console.WriteLine($"[{string.Join(", ", matches)}]");
```

**Output:** `[act, tact]`

**Logic:** Sort the characters in each word and compare with the sorted input word.

## 18. SQL: employee names with comma-separated addresses

```sql
SELECT
    e.EmployeeName,
    STRING_AGG(ea.Address, ', ') AS Addresses
FROM Employee AS e
INNER JOIN EmployeeAddress AS ea
    ON e.EmployeeId = ea.EmployeeId
GROUP BY e.EmployeeName;
```

**Logic:** JOIN matches employee rows to their addresses; STRING_AGG combines each employee's address values into one comma-separated string.



## 19. Demonstrate virtual method overriding

```csharp
class Program
{
    static void Main()
    {
        A obj = new B();
        obj.Show();

        A obj2 = new A();
        obj2.Show();
    }
}

class A
{
    public virtual void Show() => Console.WriteLine("A.Show()");
}

class B : A
{
    public override void Show() => Console.WriteLine("B.Show()");
}
```

**Output:**

```text
B.Show()
A.Show()
```

**Logic:** The first reference points to a B object, so the overridden B.Show() executes. The second object is an A, so A.Show() executes. `B obj1 = new A();` would not compile.

## 20. Run independent tasks with Task.WhenAll

```csharp
static async Task Main()
{
    Task<int> first = GetValueAsync(10);
    Task<int> second = GetValueAsync(20);

    int[] values = await Task.WhenAll(first, second);
    Console.WriteLine(string.Join(", ", values));
}

static async Task<int> GetValueAsync(int value)
{
    await Task.Delay(100);
    return value;
}
```

**Output:**

```text
10, 20
```

**Logic:** Both tasks are started before Task.WhenAll is awaited. The combined task completes after both operations finish.
