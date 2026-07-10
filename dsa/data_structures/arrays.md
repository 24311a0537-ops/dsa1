# Arrays

### Definition

**An Array is a collection of same-type elements stored in contiguous memory locations, accessed using an index.**

**In one sentence:**
> An array is a row of same-size lockers numbered from 0, so you can jump straight to any locker without checking the others.

**Example:**

```
Index:   0    1    2    3    4
Value:  10   20   30   40   50
```

Each value sits right next to the other in memory — that's what makes index access instant.

---

## Key Features of Arrays

- Fixed size (can't grow/shrink once created in Java)
- All elements are the same type
- Contiguous memory → index access is O(1)
- Indexing starts at **0**, not 1
- Default values on creation: `int` → 0, `boolean` → false, `Object` → null

---

# Declaring Arrays in Java

> **📅 Written:** 11 Jul 2026

```java
int[] arr = new int[5];        // size 5, all values default to 0
int[] arr2 = {10, 20, 30};     // declared + initialized directly
```

Get the size:

```java
arr.length      // NOT arr.length() — that's for Strings
```

Print an array properly:

```java
Arrays.toString(arr);   // "[10, 20, 30]"
```
> **Common mistake:** `System.out.println(arr)` prints something like `[I@1b6d3586` — that's the memory reference, not the contents. Always use `Arrays.toString()`.

---

# Types of Arrays

> **📅 Written:** 11 Jul 2026

## 1D Array

A single row of elements.

```java
int[] marks = {90, 85, 76, 60, 99};
```

## 2D Array

An array of arrays — think rows and columns, like a table.

```java
int[][] grid = {
    {1, 2, 3},
    {4, 5, 6},
    {7, 8, 9}
};

grid[1][2]   // → 6 (row 1, column 2)
```

In Java, rows can even have different lengths (a **jagged array**), since a 2D array is really just an array of 1D arrays.

---

# Traversing an Array

> **📅 Written:** 11 Jul 2026

```java
// Use when you need the index
for (int i = 0; i < arr.length; i++) {
    System.out.println(arr[i]);
}

// Use when you only need the values
for (int num : arr) {
    System.out.println(num);
}
```
> **Rule of thumb:** need index math (swap, compare positions, two-pointer)? Use the normal `for` loop. Just reading values? Use for-each.

---

# Core Operations — Time Complexity ⭐

> **📅 Written:** 11 Jul 2026

| Operation                     | Time     |
| ------------------------------ | -------- |
| Access by index                | O(1)     |
| Search (unsorted)               | O(n)     |
| Search (sorted, binary search)  | O(log n) |
| Insert/Delete at end            | O(1)     |
| Insert/Delete at start/middle   | O(n)     |
| Traversal                       | O(n)     |

### Why is middle insertion O(n)?

Arrays are contiguous — there's no gap to drop a new element into. Everything after the insertion point has to physically shift right by one to make room.

```
Insert 99 at index 1:

Before:  [10] [20] [30] [40]
                ↑ shift right
After:   [10] [99] [20] [30] [40]
```
> **Interview point:** This is exactly the trade-off arrays make against Linked Lists — arrays win on access (O(1)), lose on insert/delete (O(n)). Linked Lists are the reverse.

---

# Patterns Built On Arrays

> **📅 Written:** 11 Jul 2026

## 1. Two Pointer

Two indices moving toward each other (or together), instead of nested loops. Turns O(n²) into O(n).

```java
int l = 0, r = arr.length - 1;
while (l < r) {
    // compare / process arr[l], arr[r]
    l++;
    r--;
}
```

**Signal in problem statement:** "sorted array", "pair sum", "palindrome"

## 2. Sliding Window

Maintain a window over a contiguous range instead of recomputing from scratch each time.

```java
int windowSum = 0;
for (int i = 0; i < k; i++) windowSum += arr[i];
int best = windowSum;

for (int i = k; i < arr.length; i++) {
    windowSum += arr[i] - arr[i - k];   // slide
    best = Math.max(best, windowSum);
}
```

**Signal in problem statement:** "contiguous subarray", "substring", "size k"

## 3. Prefix Sum

Precompute cumulative sums so range-sum queries become O(1).

```java
int[] prefix = new int[arr.length + 1];
for (int i = 0; i < arr.length; i++) {
    prefix[i + 1] = prefix[i] + arr[i];
}
// sum of [l, r] inclusive = prefix[r + 1] - prefix[l]
```

**Signal in problem statement:** "range sum queries", "multiple queries on subarrays"

## 4. Kadane's Algorithm (Maximum Subarray)

```java
int maxSoFar = arr[0], maxEndingHere = arr[0];
for (int i = 1; i < arr.length; i++) {
    maxEndingHere = Math.max(arr[i], maxEndingHere + arr[i]);
    maxSoFar = Math.max(maxSoFar, maxEndingHere);
}
```

**Signal in problem statement:** "maximum subarray sum"

---

## Quick Revision — Patterns

| Signal in problem            | Pattern        |
| ------------------------------ | -------------- |
| sorted array, pair sum, palindrome | Two Pointer    |
| contiguous subarray, size k     | Sliding Window |
| range sum queries                | Prefix Sum     |
| max subarray sum                 | Kadane's       |

---

# Rotate Array — The Reversal Trick ⭐

> **📅 Written:** 11 Jul 2026

Rotating an array right by `k` without extra space: reverse the whole array, then reverse the first `k`, then reverse the rest.

```java
void reverse(int[] arr, int start, int end) {
    while (start < end) {
        int temp = arr[start];
        arr[start++] = arr[end];
        arr[end--] = temp;
    }
}

void rotate(int[] arr, int k) {
    k %= arr.length;
    reverse(arr, 0, arr.length - 1);
    reverse(arr, 0, k - 1);
    reverse(arr, k, arr.length - 1);
}
```

```
arr = [1,2,3,4,5,6,7], k = 3

reverse all:        [7,6,5,4,3,2,1]
reverse first k:     [5,6,7,4,3,2,1]
reverse the rest:    [5,6,7,1,2,3,4]  ← rotated right by 3
```

---

# Must-Know Problems → Pattern Map ⭐

> **📅 Written:** 11 Jul 2026

| Problem                        | Pattern                     | Complexity |
| -------------------------------- | ---------------------------- | ---------- |
| Two Sum                          | HashMap                      | O(n)       |
| Best Time to Buy/Sell Stock       | Single pass, track min        | O(n)       |
| Maximum Subarray                  | Kadane's                      | O(n)       |
| Container With Most Water         | Two Pointer                   | O(n)       |
| Product of Array Except Self       | Prefix + Suffix product        | O(n)       |
| Merge Intervals                   | Sort + linear scan            | O(n log n) |
| Rotate Array                      | Reverse trick (3 reversals)   | O(n)       |
| Find Duplicate Number              | Floyd's cycle detection / Binary Search | O(n) |
| Trapping Rain Water                | Two Pointer                   | O(n)       |
| Remove Duplicates (sorted array)   | Two Pointer                   | O(n)       |

---

# Array vs ArrayList vs Linked List ⭐

> **📅 Written:** 11 Jul 2026

This is a classic interview question.

| | Array | ArrayList | Linked List |
|---|---|---|---|
| Size | Fixed | Dynamic (resizes ~1.5x when full) | Dynamic |
| Holds | Primitives + Objects | Objects only (autoboxing) | Objects only |
| Access | O(1) | O(1) | O(n) |
| Insert/Delete (middle) | O(n) | O(n) | O(1) once you have the node |
| Memory | Contiguous, cache-friendly | Contiguous (backed by array) | Scattered, extra pointer overhead |

> **Rule of thumb to say out loud:** "Array is fixed-size and fastest for access. ArrayList wraps an array to give dynamic resizing. Linked List trades access speed for fast insert/delete when you already have a reference to the node."

---

## Gotchas Interviewers Poke At

- Empty array / single-element edge cases — always mention handling these
- Integer overflow when summing large arrays — mention `long` if values are large
- Sorted vs unsorted — clarify before picking an approach
- In-place vs extra space — ask if O(1) space is required
- Duplicates in the array — can silently break two-pointer / binary search logic if unhandled

---

## Quick Revision — Full Topic

- **Array** → contiguous memory, same type, 0-indexed
- Access O(1); search O(n) or O(log n) sorted; insert/delete at ends O(1), middle O(n)
- `arr.length` not `arr.length()`; print with `Arrays.toString()`
- 2D array = array of arrays, can be jagged
- Patterns: Two Pointer, Sliding Window, Prefix Sum, Kadane's
- Array vs Linked List = access speed vs insert/delete speed trade-off

---

## Interview Definition ⭐

> **An array is a fixed-size, contiguous block of memory holding elements of the same type, offering O(1) index access at the cost of O(n) insertion and deletion when shifting is required.**

---

### One note to future me

If I'm back after a gap — re-read "Quick Revision — Full Topic" and the "Must-Know Problems" table, do 2-3 problems to warm up, then keep moving. That's the whole recovery process, every time.