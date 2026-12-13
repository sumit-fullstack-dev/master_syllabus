# 17.1 Complexity Analysis — DSA and SDE-2 Interview Notes

Complexity analysis is the process of estimating how an algorithm's execution time and memory requirements grow as input size increases.

For an SDE-2 Java Full Stack Engineer, complexity analysis is essential for:
- Writing efficient Java code.
- Choosing the right data structures.
- Optimizing database and API operations.
- Designing scalable systems.
- Solving coding interview problems.
- Identifying performance bottlenecks.

---

# 1. Big O Notation

## 1.1 What is Big O?

Big O notation describes the upper-bound growth rate of an algorithm as input size increases.

It helps answer:

**If the input becomes 10 or 100 times larger, how does the amount of work increase?**

Example:

```java
public void printElements(int[] arr) {
    for (int value : arr) {
        System.out.println(value);
    }
}
```

If the array contains:
- 10 elements → approximately 10 iterations.
- 100 elements → approximately 100 iterations.
- 1,000 elements → approximately 1,000 iterations.

The number of operations grows linearly with input size.

Therefore:

\[
T(n) = O(n)
\]

Here, `n` represents the number of input elements.

## 1.2 Common Big O Complexities

| Complexity | Name | Typical example |
|---|---|---|
| \(O(1)\) | Constant | Array access by index |
| \(O(\log n)\) | Logarithmic | Binary search |
| \(O(n)\) | Linear | Array traversal |
| \(O(n\log n)\) | Linearithmic | Merge sort |
| \(O(n^2)\) | Quadratic | Two nested loops |
| \(O(n^3)\) | Cubic | Three nested loops |
| \(O(2^n)\) | Exponential | Recursive subset generation |
| \(O(n!)\) | Factorial | Generating all permutations |

## 1.3 Complexity Growth Visualization

<LearningViz type_id="BIG_O_TIME_COMPLEXITY"/>

The important idea is that algorithms with smaller growth rates generally scale better for large inputs, although actual performance also depends on constants, hardware, memory access, and implementation details.

## 1.4 How to Calculate Big O

### Rule 1: Ignore constants

```java
public void process(int[] arr) {
    for (int value : arr) {
        System.out.println(value);
    }

    for (int value : arr) {
        System.out.println(value);
    }
}
```

The total work is approximately:

\[
T(n) = n+n=2n
\]

Remove the constant:

\[
O(n)
\]

### Rule 2: Ignore lower-order terms

```java
public void process(int[] arr) {

    for (int value : arr) {
        System.out.println(value);
    }

    for (int i = 0; i < arr.length; i++) {
        for (int j = 0; j < arr.length; j++) {
            System.out.println(i + " " + j);
        }
    }
}
```

Total complexity:

\[
T(n)=n+n^2
\]

The dominant term is \(n^2\).

Therefore:

\[
O(n^2)
\]

### Rule 3: Sequential loops are added

```java
for (int i = 0; i < n; i++) {
    // O(n)
}

for (int j = 0; j < n; j++) {
    // O(n)
}
```

\[
O(n+n)=O(n)
\]

### Rule 4: Nested loops are multiplied

```java
for (int i = 0; i < n; i++) {
    for (int j = 0; j < n; j++) {
        // operation
    }
}
```

\[
O(n \times n)=O(n^2)
\]

### Rule 5: Different input sizes

```java
public void process(int[] a, int[] b) {

    for (int x : a) {
        System.out.println(x);
    }

    for (int y : b) {
        System.out.println(y);
    }
}
```

Let:
- `n` = size of array `a`.
- `m` = size of array `b`.

Complexity:

\[
O(n+m)
\]

Do not simplify this to \(O(n)\) unless the relationship between `n` and `m` is known.

---

# 2. Time Complexity

## 2.1 Definition

Time complexity measures how the number of operations performed by an algorithm grows with input size.

It does not directly measure execution time in milliseconds.

For example:

```java
public int findMax(int[] arr) {

    int max = arr[0];

    for (int value : arr) {
        if (value > max) {
            max = value;
        }
    }

    return max;
}
```

The algorithm visits every element once.

Time complexity:

\[
O(n)
\]

The actual execution time depends on CPU speed, JVM optimizations, input data, and other runtime conditions.

## 2.2 Examples of Different Time Complexities

### O(1): Constant time

```java
public int getFirst(int[] arr) {
    return arr[0];
}
```

The operation does not depend on array size.

### O(log n): Logarithmic time

Binary search repeatedly divides the search range in half.

```java
public int binarySearch(int[] arr, int target) {

    int left = 0;
    int right = arr.length - 1;

    while (left <= right) {

        int mid = left + (right - left) / 2;

        if (arr[mid] == target) {
            return mid;
        }

        if (arr[mid] < target) {
            left = mid + 1;
        } else {
            right = mid - 1;
        }
    }

    return -1;
}
```

Every iteration eliminates approximately half the remaining elements.

\[
T(n)=T(n/2)+O(1)
\]

Therefore:

\[
O(\log n)
\]

**Important:** Binary search requires sorted data or another structure that supports the necessary ordered search.

### O(n): Linear time

```java
public boolean contains(int[] arr, int target) {

    for (int value : arr) {
        if (value == target) {
            return true;
        }
    }

    return false;
}
```

In the worst case, all elements are checked.

\[
O(n)
\]

### O(n log n): Linearithmic time

Merge sort:

```java
public void mergeSort(int[] arr) {
    // Divide array into halves
    // Recursively sort each half
    // Merge sorted halves
}
```

Recurrence:

\[
T(n)=2T(n/2)+O(n)
\]

Therefore:

\[
O(n\log n)
\]

### O(n²): Quadratic time

```java
public void printPairs(int[] arr) {

    for (int i = 0; i < arr.length; i++) {

        for (int j = 0; j < arr.length; j++) {

            System.out.println(arr[i] + "," + arr[j]);
        }
    }
}
```

For every element, the algorithm visits every other element.

\[
O(n^2)
\]

### O(2ⁿ): Exponential time

A simple recursive Fibonacci implementation:

```java
public int fibonacci(int n) {

    if (n <= 1) {
        return n;
    }

    return fibonacci(n - 1)
         + fibonacci(n - 2);
}
```

It repeatedly calculates overlapping subproblems.

Its time complexity is exponential:

\[
O(2^n)
\]

A memoized or iterative implementation can reduce the time complexity to \(O(n)\).

### O(n!): Factorial time

Generating every permutation of an array:

```java
// Conceptual example:
// Generate every possible ordering
// of n elements.
```

The number of possible permutations is:

\[
n!
\]

This becomes impractical very quickly as input size increases.

---

# 3. Space Complexity

## 3.1 Definition

Space complexity measures the memory required by an algorithm as input size increases.

It can include:
- Auxiliary data structures.
- Temporary variables.
- Recursion stack.
- Additional arrays.
- Dynamic memory allocations.

In interviews, distinguish between:

**Input space:** Memory occupied by the input.

**Auxiliary space:** Extra memory used by the algorithm.

When an interviewer asks for space complexity, clarify whether they expect auxiliary space or total space.

## 3.2 O(1): Constant Auxiliary Space

```java
public int sum(int[] arr) {

    int total = 0;

    for (int value : arr) {
        total += value;
    }

    return total;
}
```

Only one additional variable is used.

Auxiliary space:

\[
O(1)
\]

The input array itself occupies \(O(n)\) memory, but it is not additional algorithm space.

## 3.3 O(n): Linear Auxiliary Space

```java
public int[] copyArray(int[] arr) {

    int[] result = new int[arr.length];

    for (int i = 0; i < arr.length; i++) {
        result[i] = arr[i];
    }

    return result;
}
```

The additional array contains `n` elements.

Auxiliary space:

\[
O(n)
\]

## 3.4 O(n²): Quadratic Space

```java
int[][] matrix = new int[n][n];
```

The matrix contains \(n \times n\) elements.

Space complexity:

\[
O(n^2)
\]

## 3.5 Space Complexity Comparison

| Algorithm | Auxiliary space |
|---|---|
| Array traversal | O(1) |
| Two-pointer array search | O(1) |
| HashMap frequency counting | O(n) |
| Copying an array | O(n) |
| Merge sort | O(n) |
| Recursive factorial | O(n) stack |
| Creating an n × n matrix | O(n²) |

---

# 4. Best, Average and Worst Cases

An algorithm can perform differently depending on the input arrangement.

## 4.1 Best Case

The minimum amount of work for an input of size `n`.

Example: Linear search finds the target at the first position.

```java
int[] arr = {10, 20, 30, 40, 50};
int target = 10;
```

Only one comparison is needed.

Best-case time:

\[
O(1)
\]

## 4.2 Worst Case

The maximum amount of work for an input of size `n`.

Example: Linear search finds the target at the last position or does not find it.

Worst-case time:

\[
O(n)
\]

## 4.3 Average Case

The expected amount of work across a defined input distribution.

For a successful linear search where each position is equally likely:

\[
\frac{1+2+\cdots+n}{n}
=
\frac{n+1}{2}
\]

Therefore:

\[
O(n)
\]

The average-case result depends on the assumed input distribution.

## 4.4 Comparison

| Algorithm | Best | Average | Worst |
|---|---|---|---|
| Linear search | O(1) | O(n) | O(n) |
| Binary search | O(1) | O(log n) | O(log n) |
| HashMap lookup | O(1) expected | O(1) expected | O(n) under severe collisions |
| Merge sort | O(n log n) | O(n log n) | O(n log n) |
| Quick sort | O(n log n) | O(n log n) | O(n²) |
| Insertion sort | O(n) | O(n²) | O(n²) |

## 4.5 Important Interview Distinction

Big O is commonly used to describe an asymptotic upper bound. It is not automatically synonymous with worst-case complexity.

For example:
- Best-case complexity can be expressed using Big O.
- Average-case complexity can be expressed using Big O.
- Worst-case complexity can also be expressed using Big O.

Always state which case you are analyzing.

---

# 5. Amortized Complexity

## 5.1 What is Amortized Analysis?

Amortized analysis calculates the average cost per operation over a sequence of operations.

Some operations are expensive occasionally, but most operations are inexpensive.

Instead of analyzing one operation in isolation, we analyze the total cost of many operations.

## 5.2 Example: ArrayList Insertion

Java `ArrayList` uses a dynamically resizable array.

```java
List<Integer> list = new ArrayList<>();

list.add(10);
list.add(20);
list.add(30);
```

When there is enough capacity, adding an element is generally constant time.

However, when the internal array becomes full:
1. A larger array is allocated.
2. Existing elements are copied.
3. The new element is inserted.

That individual insertion can take \(O(n)\).

But this expensive operation does not happen on every insertion.

Therefore:

| Operation | Complexity |
|---|---|
| Append with available capacity | O(1) |
| Append when resizing is required | O(n) |
| Append over a long sequence | O(1) amortized |

## 5.3 Visual Example

Assume a simplified dynamic array doubles its capacity.

```text
Initial capacity: 1

Insert 10:
[10]
Capacity = 1

Insert 20:
[10, 20]
Capacity = 2
Copy 1 element

Insert 30:
[10, 20, 30]
Capacity = 4
Copy 2 elements

Insert 40:
[10, 20, 30, 40]
Capacity = 4

Insert 50:
[10, 20, 30, 40, 50]
Capacity = 8
Copy 4 elements
```

The capacity-doubling behavior is a simplified model of dynamic-array growth; exact implementation details can vary by Java version.

## 5.4 Why Is Append O(1) Amortized?

For `n` insertions, the total number of copied elements across capacity doublings is bounded by a geometric series.

\[
1+2+4+8+\cdots < 2n
\]

The total work is therefore proportional to `n`.

Average cost per insertion:

\[
\frac{O(n)}{n}=O(1)
\]

Thus, append has amortized \(O(1)\) complexity.

## 5.5 Other Amortized Examples

| Operation | Amortized complexity |
|---|---|
| ArrayList append | O(1) |
| HashMap insertion | O(1) expected/amortized under normal assumptions |
| Stack push using dynamic array | O(1) |
| Union-Find with path compression and union by rank | Nearly O(1) amortized |

## 5.6 Amortized vs Average Case

| Amortized analysis | Average-case analysis |
|---|---|
| Analyzes a sequence of operations | Analyzes expected work over an input distribution |
| Does not require probability assumptions | Usually depends on probability assumptions |
| Handles occasional expensive operations | Handles variability among possible inputs |
| Example: ArrayList append | Example: Expected HashMap lookup |

---

# 6. Recursion Complexity

## 6.1 What is Recursion?

Recursion occurs when a method calls itself to solve a smaller version of a problem.

Every recursive call creates a stack frame containing information such as:
- Parameters.
- Local variables.
- Return address.
- Method execution state.

The recursion stack contributes to space complexity.

## 6.2 Example: Factorial

```java
public int factorial(int n) {

    if (n <= 1) {
        return 1;
    }

    return n * factorial(n - 1);
}
```

Execution:

```text
factorial(4)
    |
    v
4 * factorial(3)
       |
       v
       3 * factorial(2)
              |
              v
              2 * factorial(1)
                     |
                     v
                     1
```

Each call performs constant work.

Recurrence:

\[
T(n)=T(n-1)+O(1)
\]

Time complexity:

\[
O(n)
\]

Maximum recursion depth is `n`.

Auxiliary stack space:

\[
O(n)
\]

## 6.3 Example: Binary Search Recursion

```java
public int binarySearch(
        int[] arr,
        int left,
        int right,
        int target) {

    if (left > right) {
        return -1;
    }

    int mid = left + (right - left) / 2;

    if (arr[mid] == target) {
        return mid;
    }

    if (arr[mid] < target) {
        return binarySearch(
            arr, mid + 1, right, target
        );
    }

    return binarySearch(
        arr, left, mid - 1, target
    );
}
```

Each call reduces the input by approximately half.

Recurrence:

\[
T(n)=T(n/2)+O(1)
\]

Time:

\[
O(\log n)
\]

Stack space:

\[
O(\log n)
\]

## 6.4 Example: Merge Sort

Merge sort divides the array into two halves and merges the sorted results.

Recurrence:

\[
T(n)=2T(n/2)+O(n)
\]

Using the Master Theorem:

\[
T(n)=O(n\log n)
\]

Space complexity:

\[
O(n)
\]

The auxiliary merge arrays require linear memory. The recursive stack itself is \(O(\log n)\).

## 6.5 Recursion Complexity Table

| Algorithm | Time | Auxiliary space |
|---|---|---|
| Factorial | O(n) | O(n) |
| Recursive binary search | O(log n) | O(log n) |
| Iterative binary search | O(log n) | O(1) |
| Merge sort | O(n log n) | O(n) |
| Naive Fibonacci | O(2ⁿ) | O(n) |
| DFS on graph | O(V + E) | O(V) worst-case traversal stack/state |

## 6.6 Recursion vs Iteration

| Recursion | Iteration |
|---|---|
| Uses method calls | Uses loops |
| Consumes call stack | Usually constant stack space |
| Often easier for trees and divide-and-conquer | Often easier for sequential processing |
| May cause StackOverflowError | Avoids recursion-depth problems |
| Can be less efficient due to call overhead | Often has lower overhead |

Java does not guarantee tail-call optimization. Do not assume a tail-recursive Java method will use constant stack space.

---

# 7. Complexity Analysis of Java Collections

Understanding Java collection complexity is especially important in coding interviews.

The actual complexity depends on:
- Data structure implementation.
- Input distribution.
- Hash collisions.
- Comparator behavior.
- Whether resizing occurs.
- Whether the operation is at the beginning, middle, or end.

## 7.1 Array

```java
int[] arr = new int[100];
```

| Operation | Complexity |
|---|---|
| Access by index | O(1) |
| Update by index | O(1) |
| Search unsorted array | O(n) |
| Insert at end when space exists | O(1) |
| Insert at middle with shifting | O(n) |
| Delete at middle with shifting | O(n) |

Arrays have fixed size.

## 7.2 ArrayList

```java
List<Integer> list = new ArrayList<>();
```

Internally uses a dynamically resizable array.

| Operation | Complexity |
|---|---|
| get(index) | O(1) |
| set(index, value) | O(1) |
| add(value) at end | O(1) amortized |
| add(index, value) | O(n) |
| remove(index) | O(n) |
| contains(value) | O(n) |
| indexOf(value) | O(n) |
| Iteration | O(n) |

Why is `remove(index)` O(n)?

Because elements after the removed position must be shifted.

Example:

```java
List<Integer> list =
    new ArrayList<>(List.of(10, 20, 30, 40));

list.remove(1);
```

Result:

```text
Before: [10, 20, 30, 40]
After:  [10, 30, 40]
```

## 7.3 LinkedList

```java
LinkedList<Integer> list = new LinkedList<>();
```

Java `LinkedList` is a doubly linked list.

Each node maintains references to the previous and next nodes.

| Operation | Complexity |
|---|---|
| get(index) | O(n) |
| Search | O(n) |
| addFirst(value) | O(1) |
| addLast(value) | O(1) |
| removeFirst() | O(1) |
| removeLast() | O(1) |
| Insert/remove using an already-positioned ListIterator | O(1) |
| Insert at arbitrary index | O(n) |

Important: Inserting or removing through an already-positioned iterator is constant time, but locating the position is generally linear.

## 7.4 HashMap

```java
Map<String, Integer> map = new HashMap<>();

map.put("Java", 5);
map.get("Java");
```

HashMap internally uses:
- Hash function.
- Bucket array.
- Linked nodes.
- Tree bins in certain collision-heavy buckets.

| Operation | Expected complexity | Worst-case consideration |
|---|---|---|
| put() | O(1) | O(n) in pathological cases |
| get() | O(1) | O(n) in pathological cases |
| remove() | O(1) | O(n) in pathological cases |
| containsKey() | O(1) | O(n) in pathological cases |
| Iteration | O(n + capacity) | Depends on table capacity |

Modern Java HashMap can convert sufficiently collision-heavy buckets into balanced trees under specific capacity and bucket-size conditions. Tree-bin lookup is generally \(O(\log n)\) when keys can be ordered appropriately, but do not assume every HashMap operation is guaranteed \(O(1)\).

## 7.5 HashSet

```java
Set<Integer> set = new HashSet<>();

set.add(10);
set.contains(10);
```

HashSet internally uses a HashMap.

| Operation | Expected complexity |
|---|---|
| add() | O(1) |
| remove() | O(1) |
| contains() | O(1) |
| Iteration | O(n + capacity) |

Useful for:
- Duplicate detection.
- Membership checks.
- Unique values.

Example:

```java
Set<Integer> seen = new HashSet<>();

for (int value : arr) {
    if (!seen.add(value)) {
        System.out.println("Duplicate: " + value);
    }
}
```

Expected time complexity:

\[
O(n)
\]

Auxiliary space:

\[
O(n)
\]

## 7.6 TreeMap

```java
Map<Integer, String> map = new TreeMap<>();
```

TreeMap uses a Red-Black Tree.

| Operation | Complexity |
|---|---|
| put() | O(log n) |
| get() | O(log n) |
| remove() | O(log n) |
| containsKey() | O(log n) |
| firstKey() | O(log n) |
| lastKey() | O(log n) |
| Ordered iteration | O(n) |

Useful when:
- Keys must remain sorted.
- Range queries are needed.
- You need floor, ceiling, lower, or higher key operations.

## 7.7 TreeSet

```java
Set<Integer> set = new TreeSet<>();
```

TreeSet is backed by a TreeMap.

| Operation | Complexity |
|---|---|
| add() | O(log n) |
| remove() | O(log n) |
| contains() | O(log n) |
| first() / last() | O(log n) |
| Iteration | O(n) |

## 7.8 PriorityQueue

```java
PriorityQueue<Integer> pq = new PriorityQueue<>();
```

Java PriorityQueue is implemented using a binary heap.

| Operation | Complexity |
|---|---|
| offer() / add() | O(log n) |
| poll() | O(log n) |
| peek() | O(1) |
| remove(Object) | O(n) |
| contains(Object) | O(n) |
| Build heap from collection | O(n) |

Useful for:
- Top K elements.
- Scheduling.
- Finding minimum or maximum repeatedly.
- Merging sorted lists.

Example:

```java
PriorityQueue<Integer> pq =
    new PriorityQueue<>();

pq.offer(30);
pq.offer(10);
pq.offer(20);

System.out.println(pq.poll()); // 10
```

## 7.9 ArrayDeque

```java
Deque<Integer> deque = new ArrayDeque<>();
```

Useful for implementing stacks and queues.

| Operation | Complexity |
|---|---|
| addFirst() | O(1) amortized |
| addLast() | O(1) amortized |
| removeFirst() | O(1) amortized |
| removeLast() | O(1) amortized |
| peekFirst() | O(1) |
| peekLast() | O(1) |
| contains() | O(n) |

It is generally preferred over the legacy `Stack` class for stack behavior.

## 7.10 ConcurrentHashMap

```java
ConcurrentHashMap<String, Integer> map =
    new ConcurrentHashMap<>();
```

Designed for concurrent access by multiple threads.

| Operation | Typical complexity |
|---|---|
| get() | O(1) expected |
| put() | O(1) expected |
| remove() | O(1) expected |
| containsKey() | O(1) expected |

Actual performance depends on contention and collision patterns.

ConcurrentHashMap provides thread-safe operations, but a sequence of multiple independent operations is not automatically atomic.

Use methods such as `computeIfAbsent()` when the operation needs to be performed atomically for a key.

---

# 8. Java Collections Complexity Cheat Sheet

| Collection | Access | Search | Insert | Delete |
|---|---:|---:|---:|---:|
| Array | O(1) | O(n) | O(n) middle | O(n) middle |
| ArrayList | O(1) | O(n) | O(1) amortized at end | O(n) by index |
| LinkedList | O(n) | O(n) | O(1) at ends | O(1) at ends |
| HashMap | N/A | O(1) expected | O(1) expected | O(1) expected |
| HashSet | N/A | O(1) expected | O(1) expected | O(1) expected |
| TreeMap | N/A | O(log n) | O(log n) | O(log n) |
| TreeSet | N/A | O(log n) | O(log n) | O(log n) |
| PriorityQueue | O(1) peek | O(n) | O(log n) | O(log n) poll |
| ArrayDeque | N/A | O(n) | O(1) amortized at ends | O(1) amortized at ends |

The table describes typical operations. Hash-based structures rely on good hash distribution, while ordered tree structures rely on comparison operations.

---

# 9. Complexity Analysis of Common DSA Patterns

## 9.1 Two Pointers

Example: Find whether a sorted array contains two values whose sum equals a target.

```java
public boolean hasPair(int[] arr, int target) {

    int left = 0;
    int right = arr.length - 1;

    while (left < right) {

        int sum = arr[left] + arr[right];

        if (sum == target) {
            return true;
        }

        if (sum < target) {
            left++;
        } else {
            right--;
        }
    }

    return false;
}
```

Time:

\[
O(n)
\]

Space:

\[
O(1)
\]

Each pointer moves in only one direction.

## 9.2 Sliding Window

Example: Maximum sum of a subarray of fixed size `k`.

```java
public int maxSum(int[] arr, int k) {

    int windowSum = 0;

    for (int i = 0; i < k; i++) {
        windowSum += arr[i];
    }

    int maxSum = windowSum;

    for (int i = k; i < arr.length; i++) {

        windowSum += arr[i];
        windowSum -= arr[i - k];

        maxSum = Math.max(maxSum, windowSum);
    }

    return maxSum;
}
```

Time:

\[
O(n)
\]

Space:

\[
O(1)
\]

The window is updated incrementally instead of recalculating every subarray.

## 9.3 HashMap Frequency Counting

```java
public Map<Integer, Integer> frequency(int[] arr) {

    Map<Integer, Integer> map = new HashMap<>();

    for (int value : arr) {
        map.put(value, map.getOrDefault(value, 0) + 1);
    }

    return map;
}
```

Expected time:

\[
O(n)
\]

Auxiliary space:

\[
O(n)
\]

Assuming expected constant-time HashMap operations.

## 9.4 Sorting

```java
Arrays.sort(arr);
```

For primitive arrays, Java uses an implementation based on Dual-Pivot Quicksort. For object arrays, Java uses a stable TimSort-based implementation.

For typical interview analysis, comparison sorting is commonly described as:

\[
O(n\log n)
\]

Always distinguish the algorithm and input type when exact implementation guarantees matter.

## 9.5 Graph Traversal

Breadth-first search and depth-first search:

\[
O(V+E)
\]

Where:
- `V` = number of vertices.
- `E` = number of edges.

With an adjacency list, each vertex and edge is processed a bounded number of times.

Auxiliary space is generally:

\[
O(V)
\]

for visited state and the traversal queue or stack, excluding graph storage.

---

# 10. Recurrence Relations and Master Theorem

Recurrence relations describe the cost of recursive algorithms.

General divide-and-conquer form:

\[
T(n)=aT(n/b)+f(n)
\]

Where:
- `a` = number of recursive subproblems.
- `n/b` = approximate size of each subproblem.
- `f(n)` = work performed outside recursive calls.

## 10.1 Master Theorem

Compare:

\[
f(n)
\]

with:

\[
n^{\log_b a}
\]

### Case 1: Recursive work dominates

If:

\[
f(n)=O(n^{\log_b a-\epsilon})
\]

Then:

\[
T(n)=\Theta(n^{\log_b a})
\]

### Case 2: Both are balanced

If:

\[
f(n)=\Theta(n^{\log_b a}\log^k n)
\]

Then:

\[
T(n)=\Theta(n^{\log_b a}\log^{k+1}n)
\]

### Case 3: Non-recursive work dominates

If:

\[
f(n)=\Omega(n^{\log_b a+\epsilon})
\]

and the regularity condition holds, then:

\[
T(n)=\Theta(f(n))
\]

## 10.2 Common Examples

| Algorithm | Recurrence | Complexity |
|---|---|---|
| Binary search | T(n) = T(n/2) + O(1) | O(log n) |
| Merge sort | T(n) = 2T(n/2) + O(n) | O(n log n) |
| Binary tree traversal | T(n) = T(left) + T(right) + O(1) | O(n) |
| Naive Fibonacci | T(n) = T(n-1) + T(n-2) + O(1) | O(2ⁿ) upper bound |

The Master Theorem applies to specific divide-and-conquer recurrences; it does not directly solve every recurrence.

---

# 11. Common Complexity Analysis Mistakes

| Mistake | Correct understanding |
|---|---|
| Assuming every nested loop is O(n²) | Analyze the actual loop bounds |
| Assuming every HashMap operation is guaranteed O(1) | O(1) is expected under normal assumptions |
| Ignoring recursion stack | Include recursive call depth |
| Counting input array as auxiliary space | State the space convention clearly |
| Assuming two sequential loops mean O(n²) | They usually add to O(n) |
| Assuming binary search works on any array | It requires an appropriate sorted search space |
| Treating O(2n) as different from O(n) | Ignore constant factors |
| Treating Big O as exact execution time | It describes asymptotic growth |
| Ignoring output storage | Include it when total space is requested |
| Assuming more threads always improve performance | Synchronization and contention can increase cost |

---

# 12. Enterprise Java Examples

## 12.1 Searching Compliance Controls

Suppose a service has 100,000 compliance controls.

Using an ArrayList:

```java
controls.stream()
    .filter(control -> control.getId().equals(id))
    .findFirst();
```

Worst-case search:

\[
O(n)
\]

If lookups by ID happen frequently, build a HashMap:

```java
Map<String, Control> controlMap =
    controls.stream()
        .collect(Collectors.toMap(
            Control::getId,
            Function.identity()
        ));
```

Expected lookup:

\[
O(1)
\]

Trade-off:
- Additional memory: \(O(n)\).
- Faster repeated lookups.
- Requires maintaining consistency when controls change.

## 12.2 Processing Kafka Messages

Suppose a consumer receives 10,000 messages.

Inefficient approach:

```java
for (Event event : events) {
    List<Control> controls = repository.findAll();

    // Search for a matching control
}
```

If each message scans `n` controls, total search work is approximately:

\[
O(mn)
\]

Where:
- `m` = number of messages.
- `n` = number of controls.

Improved approach:

1. Load the controls once.
2. Build an in-memory HashMap.
3. Perform expected constant-time lookups.

Expected total lookup work:

\[
O(n+m)
\]

This trades additional memory for fewer repeated searches.

In production, the cache must also handle invalidation, freshness, and memory limits.

## 12.3 API Pagination

Problematic approach:

```java
List<Control> controls = repository.findAll();
return controls.subList(0, 100);
```

This may load a large result set into memory before returning only 100 records.

Better approach:

```java
Page<Control> page =
    repository.findAll(
        PageRequest.of(0, 100)
    );
```

Database pagination reduces application-side memory use and can reduce transferred data.

However, database pagination still needs appropriate indexes and query planning. Deep offset pagination can become expensive; keyset pagination may be better for large datasets.

## 12.4 Choosing the Right Data Structure

| Requirement | Suitable structure |
|---|---|
| Fast indexed access | ArrayList |
| Fast expected key lookup | HashMap |
| Unique values | HashSet |
| Sorted keys | TreeMap |
| Sorted unique values | TreeSet |
| Repeated minimum/maximum retrieval | PriorityQueue |
| FIFO queue | ArrayDeque |
| LIFO stack | ArrayDeque |
| Concurrent key-value access | ConcurrentHashMap |

---

# 13. Interview Questions and Answers

### Q1. What is Big O notation?

Big O describes the asymptotic growth of an algorithm's resource usage as input size increases. It helps compare algorithm scalability.

### Q2. What is the difference between time and space complexity?

Time complexity describes how computational work grows. Space complexity describes how memory requirements grow.

### Q3. What is the complexity of accessing an ArrayList element by index?

O(1), because ArrayList uses an underlying array.

### Q4. Why is insertion in the middle of an ArrayList O(n)?

Because elements after the insertion position must be shifted.

### Q5. Why is HashMap lookup expected O(1)?

HashMap calculates a hash to locate a bucket instead of scanning every entry. Collisions and resizing affect actual behavior.

### Q6. What is the worst-case lookup complexity of HashMap?

A pathological collision pattern can lead to O(n) behavior. Modern Java uses tree bins in certain collision-heavy buckets, which can improve lookup behavior.

### Q7. What is amortized O(1)?

It means the average cost per operation over a sequence of operations is constant, even if occasional individual operations are expensive.

### Q8. Why is ArrayList append amortized O(1)?

Most appends use existing capacity. Occasionally, the internal array grows and elements are copied. The total copying cost over many appends remains linear.

### Q9. What is the time complexity of binary search?

O(log n), because the search range is approximately halved in each iteration.

### Q10. What is the space complexity of recursive binary search?

O(log n) due to recursive call-stack depth.

### Q11. What is the difference between recursion and iteration in terms of space?

Recursive methods use call-stack frames. Iterative algorithms often use O(1) auxiliary space unless they explicitly allocate other data structures.

### Q12. What is the complexity of merge sort?

O(n log n) time and O(n) auxiliary space for the standard array-based implementation.

### Q13. What is the complexity of DFS?

O(V + E) with an adjacency-list representation.

### Q14. Is O(n log n) always faster than O(n²)?

For sufficiently large inputs, it generally scales better. For small inputs, constants, implementation, and hardware can influence actual performance.

### Q15. Can an algorithm have O(n) time and O(1) space?

Yes. For example, finding the maximum element in an array using a single traversal.

### Q16. What is the difference between worst-case and amortized complexity?

Worst-case complexity describes the maximum cost of an individual operation or input case. Amortized complexity describes the average cost per operation across a sequence, without relying on probability assumptions.

### Q17. Why can LinkedList be slower than ArrayList even when insertion is O(1)?

LinkedList requires node allocation, pointer traversal, and has poorer cache locality. Finding the insertion position can also take O(n).

### Q18. What is the complexity of PriorityQueue?

Insertion and removal of the head are O(log n), while retrieving the head with `peek()` is O(1).

### Q19. How do you optimize an O(n²) algorithm?

Look for repeated work. Depending on the problem, use:
- HashMap or HashSet.
- Sorting.
- Two pointers.
- Sliding window.
- Prefix sums.
- Binary search.

### Q20. How do you analyze nested loops with different bounds?

Multiply the number of iterations of each loop, then simplify the resulting expression.

Example:

```java
for (int i = 0; i < n; i++) {
    for (int j = 0; j < m; j++) {
        // operation
    }
}
```

Complexity:

\[
O(nm)
\]

---

# 14. Quick Revision Cheat Sheet

## Time Complexity

| Pattern | Complexity |
|---|---|
| Single statement | O(1) |
| One loop over n | O(n) |
| Two independent loops | O(n) |
| Two nested loops | O(n²) |
| Three nested loops | O(n³) |
| Repeatedly divide by 2 | O(log n) |
| Divide and merge | O(n log n) |
| Generate all subsets | O(2ⁿ) |
| Generate all permutations | O(n!) |

## Space Complexity

| Pattern | Complexity |
|---|---|
| Fixed variables | O(1) |
| Additional array of n elements | O(n) |
| HashMap with n entries | O(n) |
| Matrix n × n | O(n²) |
| Recursive depth n | O(n) |
| Recursive depth log n | O(log n) |

## Collection Selection

| Need | Choose |
|---|---|
| Fast indexed access | ArrayList |
| Fast key lookup | HashMap |
| Unique values | HashSet |
| Sorted map | TreeMap |
| Sorted set | TreeSet |
| Minimum/maximum repeatedly | PriorityQueue |
| Stack/queue | ArrayDeque |
| Thread-safe map | ConcurrentHashMap |

---

# 15. SDE-2 Complexity Analysis Checklist

You should be able to:

- [ ] Explain Big O notation.
- [ ] Calculate time complexity from Java code.
- [ ] Calculate auxiliary space complexity.
- [ ] Analyze nested loops with different bounds.
- [ ] Explain best, average, and worst cases.
- [ ] Explain amortized complexity using ArrayList.
- [ ] Analyze recursive algorithms.
- [ ] Solve basic recurrence relations.
- [ ] Apply the Master Theorem to standard divide-and-conquer algorithms.
- [ ] Explain the internal complexity of Java collections.
- [ ] Compare ArrayList and LinkedList.
- [ ] Explain HashMap collision behavior.
- [ ] Compare HashMap and TreeMap.
- [ ] Analyze PriorityQueue operations.
- [ ] Optimize O(n²) solutions using hashing or two pointers.
- [ ] Explain time-space trade-offs.
- [ ] Choose suitable data structures for production workloads.

## Final Interview Strategy

Whenever you solve a coding problem, explain these four things:

1. **Approach:** What algorithm and data structure are you using?
2. **Time complexity:** How many operations are performed as input grows?
3. **Space complexity:** How much additional memory is required?
4. **Trade-off:** Why is this approach better than the alternatives?

A strong SDE-2 candidate does not just produce working code. They can explain why the solution scales, where its bottlenecks are, and what trade-offs they are making.


# 17.2 Arrays and Strings — DSA and SDE-2 Interview Notes

Arrays and strings are among the most frequently tested topics in Java coding interviews. Many problems involving searching, sorting, subarrays, frequency counting, and optimization can be solved using a small set of reusable patterns.

For SDE-2 interviews, focus on:
- Recognizing the right pattern from the problem statement.
- Writing clean, optimized Java code.
- Avoiding unnecessary nested loops.
- Understanding time and space complexity.
- Handling edge cases such as empty inputs, duplicates, negative numbers, and integer overflow.

---

# 1. Array Fundamentals

## 1.1 What is an Array?

An array is a fixed-size data structure that stores elements of the same type in indexed positions.

```java
int[] numbers = {10, 20, 30, 40, 50};
```

Indexing starts from zero.

```text
Index:    0    1    2    3    4
Value:   10   20   30   40   50
```

Accessing an element by index takes constant time.

```java
System.out.println(numbers[2]); // 30
```

Time complexity: \(O(1)\).

## 1.2 Array Declaration and Initialization

```java
// Declaration
int[] arr;

// Initialization
arr = new int[5];

// Declaration and initialization
int[] values = {10, 20, 30, 40};

// Alternative syntax
int[] nums = new int[]{1, 2, 3};
```

Default values:

| Type | Default value |
|---|---|
| int | 0 |
| long | 0L |
| double | 0.0 |
| boolean | false |
| char | '\u0000' |
| Object/reference | null |

## 1.3 Array Traversal

### Traditional for loop

```java
int[] arr = {10, 20, 30, 40};

for (int i = 0; i < arr.length; i++) {
    System.out.println(arr[i]);
}
```

Use when you need:
- Index information.
- Element updates.
- Forward or backward traversal.

### Enhanced for loop

```java
for (int value : arr) {
    System.out.println(value);
}
```

Use when you only need to read elements.

Important: Updating the enhanced-for-loop variable does not update the original primitive array element.

```java
for (int value : arr) {
    value = value * 2; // Does not modify arr
}
```

### Reverse traversal

```java
for (int i = arr.length - 1; i >= 0; i--) {
    System.out.println(arr[i]);
}
```

Time: \(O(n)\)

Auxiliary space: \(O(1)\)

## 1.4 Find Maximum and Minimum

```java
public int findMax(int[] arr) {

    if (arr == null || arr.length == 0) {
        throw new IllegalArgumentException("Array cannot be empty");
    }

    int max = arr[0];

    for (int value : arr) {
        max = Math.max(max, value);
    }

    return max;
}
```

Time: \(O(n)\)

Space: \(O(1)\)

## 1.5 Reverse an Array In-Place

```java
public void reverse(int[] arr) {

    int left = 0;
    int right = arr.length - 1;

    while (left < right) {

        int temp = arr[left];
        arr[left] = arr[right];
        arr[right] = temp;

        left++;
        right--;
    }
}
```

Time: \(O(n)\)

Space: \(O(1)\)

## 1.6 Rotate an Array

Problem: Rotate an array to the right by `k` positions.

Input:

```text
[1, 2, 3, 4, 5, 6, 7]
k = 3
```

Output:

```text
[5, 6, 7, 1, 2, 3, 4]
```

Optimized approach: Reverse the whole array, then reverse the first `k` elements and the remaining elements.

```java
public void rotate(int[] arr, int k) {

    int n = arr.length;

    if (n == 0) {
        return;
    }

    k = k % n;

    reverse(arr, 0, n - 1);
    reverse(arr, 0, k - 1);
    reverse(arr, k, n - 1);
}

private void reverse(int[] arr, int left, int right) {

    while (left < right) {

        int temp = arr[left];
        arr[left] = arr[right];
        arr[right] = temp;

        left++;
        right--;
    }
}
```

Time: \(O(n)\)

Space: \(O(1)\)

---

# 2. Two Pointers Technique

## 2.1 What is Two Pointers?

Two pointers means maintaining two indexes to process an array or string efficiently.

Instead of repeatedly scanning the entire input, we move pointers based on conditions.

Common variations:

1. Opposite-direction pointers.
2. Same-direction pointers.
3. Fast and slow pointers.

Typical use cases:
- Pair sum in a sorted array.
- Reversing arrays and strings.
- Removing duplicates.
- Moving zeroes.
- Palindrome checking.
- Partitioning arrays.

## 2.2 Opposite-Direction Pointers

One pointer starts at the beginning and another at the end.

```text
[10, 20, 30, 40, 50]
  L              R
```

### Problem 1: Find Pair With Target Sum

Given a sorted array, find whether two elements add up to a target.

Input:

```text
arr = [1, 2, 4, 6, 8, 9]
target = 10
```

Output:

```text
true
Pair = 2 + 8
```

Java solution:

```java
public boolean hasPairWithSum(int[] arr, int target) {

    int left = 0;
    int right = arr.length - 1;

    while (left < right) {

        long sum = (long) arr[left] + arr[right];

        if (sum == target) {
            return true;
        }

        if (sum < target) {
            left++;
        } else {
            right--;
        }
    }

    return false;
}
```

Why does it work?

- If the sum is too small, move the left pointer to a larger value.
- If the sum is too large, move the right pointer to a smaller value.
- Stop when the pointers meet.

Time: \(O(n)\)

Space: \(O(1)\)

Important: The array must be sorted for this pointer movement logic to be valid.

### Problem 2: Reverse a String

```java
public String reverseString(String input) {

    char[] chars = input.toCharArray();

    int left = 0;
    int right = chars.length - 1;

    while (left < right) {

        char temp = chars[left];
        chars[left] = chars[right];
        chars[right] = temp;

        left++;
        right--;
    }

    return new String(chars);
}
```

Time: \(O(n)\)

Space: \(O(n)\) for the character array and returned string.

## 2.3 Same-Direction Pointers

Both pointers move from left to right.

### Problem: Remove Duplicates From a Sorted Array

Input:

```text
[1, 1, 2, 2, 3, 4, 4]
```

Output:

```text
[1, 2, 3, 4, _, _, _]
```

Return the number of unique elements.

```java
public int removeDuplicates(int[] arr) {

    if (arr.length == 0) {
        return 0;
    }

    int slow = 0;

    for (int fast = 1; fast < arr.length; fast++) {

        if (arr[fast] != arr[slow]) {
            slow++;
            arr[slow] = arr[fast];
        }
    }

    return slow + 1;
}
```

Explanation:

- `fast` explores elements.
- `slow` tracks the last unique element.
- When a new unique value appears, move `slow` and overwrite the next position.

Time: \(O(n)\)

Space: \(O(1)\)

## 2.4 Fast and Slow Pointers

This pattern is commonly used in linked lists, but it is also useful for array problems.

Example: Detect a cycle in a linked list.

- Slow pointer moves one step.
- Fast pointer moves two steps.
- If they meet, a cycle exists.

This technique is known as Floyd's Cycle Detection Algorithm.

## 2.5 Move Zeroes to the End

Input:

```text
[0, 1, 0, 3, 12]
```

Output:

```text
[1, 3, 12, 0, 0]
```

```java
public void moveZeroes(int[] arr) {

    int insertPosition = 0;

    for (int value : arr) {

        if (value != 0) {
            arr[insertPosition++] = value;
        }
    }

    while (insertPosition < arr.length) {
        arr[insertPosition++] = 0;
    }
}
```

Time: \(O(n)\)

Space: \(O(1)\)

---

# 3. Sliding Window

## 3.1 What is Sliding Window?

Sliding window is used to process contiguous portions of an array or string.

Instead of recalculating every window from scratch, maintain a window and update it as it moves.

Common use cases:
- Maximum sum of a subarray of size `k`.
- Longest substring without repeating characters.
- Minimum window substring.
- Longest subarray satisfying a condition.
- Counting matching windows.

There are two major types:

1. Fixed-size sliding window.
2. Variable-size sliding window.

## 3.2 Fixed-Size Sliding Window

Problem: Find the maximum sum of any contiguous subarray of size `k`.

Input:

```text
arr = [2, 1, 5, 1, 3, 2]
k = 3
```

Windows:

```text
[2, 1, 5] = 8
[1, 5, 1] = 7
[5, 1, 3] = 9
[1, 3, 2] = 6
```

Output:

```text
9
```

Java solution:

```java
public int maxSubarraySum(int[] arr, int k) {

    if (arr == null || k <= 0 || k > arr.length) {
        throw new IllegalArgumentException("Invalid input");
    }

    int windowSum = 0;

    for (int i = 0; i < k; i++) {
        windowSum += arr[i];
    }

    int maxSum = windowSum;

    for (int right = k; right < arr.length; right++) {

        windowSum += arr[right];
        windowSum -= arr[right - k];

        maxSum = Math.max(maxSum, windowSum);
    }

    return maxSum;
}
```

Time: \(O(n)\)

Space: \(O(1)\)

Why is it efficient?

A naive solution calculates each window independently, which can take \(O(nk)\).

Sliding window removes the outgoing element and adds the incoming element, reducing the work to \(O(n)\).

## 3.3 Variable-Size Sliding Window

Problem: Find the minimum length of a contiguous subarray whose sum is at least a target.

Assumption: All array elements are positive.

Input:

```text
arr = [2, 3, 1, 2, 4, 3]
target = 7
```

Output:

```text
2
```

Because `[4, 3]` has sum 7.

Java solution:

```java
public int minSubArrayLength(int target, int[] arr) {

    int left = 0;
    int sum = 0;
    int minLength = Integer.MAX_VALUE;

    for (int right = 0; right < arr.length; right++) {

        sum += arr[right];

        while (sum >= target) {

            minLength = Math.min(
                minLength,
                right - left + 1
            );

            sum -= arr[left];
            left++;
        }
    }

    return minLength == Integer.MAX_VALUE
            ? 0
            : minLength;
}
```

Time: \(O(n)\)

Space: \(O(1)\)

Why does it work?

- Expand the window by moving `right`.
- When the condition is satisfied, shrink the window from the left.
- Continue until the condition is no longer satisfied.

Important: This solution relies on positive elements. With negative numbers, shrinking the window does not guarantee that the sum decreases. Prefix sums or other techniques may be needed.

## 3.4 Longest Substring Without Repeating Characters

Input:

```text
"abcabcbb"
```

Output:

```text
3
```

The longest substring without repeated characters is `"abc"`.

```java
public int lengthOfLongestSubstring(String s) {

    Map<Character, Integer> lastSeen = new HashMap<>();

    int left = 0;
    int maxLength = 0;

    for (int right = 0; right < s.length(); right++) {

        char current = s.charAt(right);

        if (lastSeen.containsKey(current)) {
            left = Math.max(
                left,
                lastSeen.get(current) + 1
            );
        }

        lastSeen.put(current, right);

        maxLength = Math.max(
            maxLength,
            right - left + 1
        );
    }

    return maxLength;
}
```

Time: \(O(n)\) expected.

Space: \(O(\min(n, \text{character-set size}))\).

## 3.5 Sliding Window Template

```java
int left = 0;

for (int right = 0; right < n; right++) {

    // Add arr[right] to the window

    while (windowIsInvalid()) {

        // Remove arr[left]
        left++;
    }

    // Update answer
}
```

Do not apply this template blindly. The condition must support the chosen expansion and shrinking strategy.

---

# 4. Prefix Sums

## 4.1 What is a Prefix Sum?

A prefix sum stores the cumulative sum of array elements.

For an array:

```text
arr = [2, 4, 1, 5, 3]
```

Prefix sum:

```text
prefix = [2, 6, 7, 12, 15]
```

Definition:

\[
prefix[i]=arr[0]+arr[1]+\cdots+arr[i]
\]

Prefix sums allow efficient range-sum queries.

## 4.2 Build Prefix Sum

```java
public long[] buildPrefixSum(int[] arr) {

    long[] prefix = new long[arr.length];

    if (arr.length == 0) {
        return prefix;
    }

    prefix[0] = arr[0];

    for (int i = 1; i < arr.length; i++) {
        prefix[i] = prefix[i - 1] + arr[i];
    }

    return prefix;
}
```

Time: \(O(n)\)

Space: \(O(n)\)

## 4.3 Range Sum Query

Find the sum from index `left` to index `right`, inclusive.

\[
sum(left,right)=prefix[right]-prefix[left-1]
\]

When `left = 0`:

\[
sum(0,right)=prefix[right]
\]

Java:

```java
public long rangeSum(long[] prefix, int left, int right) {

    if (left < 0 || right >= prefix.length || left > right) {
        throw new IllegalArgumentException("Invalid range");
    }

    if (left == 0) {
        return prefix[right];
    }

    return prefix[right] - prefix[left - 1];
}
```

After preprocessing:

- Build time: \(O(n)\)
- Each range query: \(O(1)\)
- Additional space: \(O(n)\)

## 4.4 Subarray Sum Equals K

Problem: Count the number of contiguous subarrays whose sum equals `k`.

Input:

```text
arr = [1, 2, 3]
k = 3
```

Output:

```text
2
```

Matching subarrays:

```text
[1, 2]
[3]
```

### Brute Force

Check every possible subarray.

Time: \(O(n^2)\) with incremental sums.

### Optimized Prefix Sum + HashMap

Key idea:

If the current prefix sum is `currentSum`, we need an earlier prefix sum equal to:

\[
currentSum-k
\]

Java solution:

```java
public int subarraySum(int[] arr, int k) {

    Map<Long, Integer> frequency = new HashMap<>();

    frequency.put(0L, 1);

    long prefixSum = 0;
    int count = 0;

    for (int value : arr) {

        prefixSum += value;

        long required = prefixSum - k;

        count += frequency.getOrDefault(required, 0);

        frequency.merge(prefixSum, 1, Integer::sum);
    }

    return count;
}
```

Time: \(O(n)\) expected.

Space: \(O(n)\).

Why initialize `frequency.put(0L, 1)`?

It allows subarrays beginning at index zero to be counted.

This algorithm works with positive, zero, and negative numbers.

Use a `long` prefix sum to reduce overflow risk. For extremely large counts, use a `long` return type instead of `int`.

---

# 5. Kadane's Algorithm

## 5.1 What is Kadane's Algorithm?

Kadane's algorithm finds the maximum sum of a contiguous, non-empty subarray in linear time.

Input:

```text
[-2, 1, -3, 4, -1, 2, 1, -5, 4]
```

Output:

```text
6
```

Maximum-sum subarray:

```text
[4, -1, 2, 1]
```

Sum:

```text
6
```

## 5.2 Core Idea

At every position, decide:

1. Should I extend the previous subarray?
2. Or should I start a new subarray from the current element?

\[
currentMax=\max(arr[i],currentMax+arr[i])
\]

\[
globalMax=\max(globalMax,currentMax)
\]

## 5.3 Java Implementation

```java
public int maxSubArray(int[] arr) {

    if (arr == null || arr.length == 0) {
        throw new IllegalArgumentException("Array cannot be empty");
    }

    int currentMax = arr[0];
    int globalMax = arr[0];

    for (int i = 1; i < arr.length; i++) {

        currentMax = Math.max(
            arr[i],
            currentMax + arr[i]
        );

        globalMax = Math.max(
            globalMax,
            currentMax
        );
    }

    return globalMax;
}
```

Time: \(O(n)\)

Space: \(O(1)\)

## 5.4 Why Initialize With arr[0]?

Consider:

```text
[-5, -2, -8]
```

The maximum non-empty subarray is:

```text
[-2]
```

Answer:

```text
-2
```

Initializing with zero would incorrectly return zero, which represents an empty subarray.

## 5.5 Return the Actual Subarray

```java
public int[] maxSubArrayRange(int[] arr) {

    int currentSum = arr[0];
    int maxSum = arr[0];

    int start = 0;
    int end = 0;
    int tempStart = 0;

    for (int i = 1; i < arr.length; i++) {

        if (arr[i] > currentSum + arr[i]) {
            currentSum = arr[i];
            tempStart = i;
        } else {
            currentSum += arr[i];
        }

        if (currentSum > maxSum) {
            maxSum = currentSum;
            start = tempStart;
            end = i;
        }
    }

    return new int[]{maxSum, start, end};
}
```

Time: \(O(n)\)

Space: \(O(1)\)

## 5.6 When to Use Kadane's Algorithm

- Maximum subarray sum.
- Maximum contiguous profit-like cumulative gain.
- Maximum sum over a contiguous segment.

Do not confuse maximum subarray with maximum subsequence. A subarray must be contiguous; a subsequence does not have to be.

---

# 6. Binary Search

## 6.1 What is Binary Search?

Binary search repeatedly reduces a sorted search space by approximately half.

Time complexity:

\[
O(\log n)
\]

It is useful for:
- Searching sorted arrays.
- Finding first and last occurrence.
- Finding insertion position.
- Searching rotated sorted arrays.
- Finding minimum feasible values.
- Binary search on answer.

## 6.2 Standard Binary Search

```java
public int binarySearch(int[] arr, int target) {

    int left = 0;
    int right = arr.length - 1;

    while (left <= right) {

        int mid = left + (right - left) / 2;

        if (arr[mid] == target) {
            return mid;
        }

        if (arr[mid] < target) {
            left = mid + 1;
        } else {
            right = mid - 1;
        }
    }

    return -1;
}
```

Time: \(O(\log n)\)

Space: \(O(1)\)

Using `left + (right - left) / 2` avoids the possible overflow of `(left + right) / 2`.

## 6.3 First Occurrence

Input:

```text
arr = [1, 2, 2, 2, 3, 4]
target = 2
```

Output:

```text
1
```

```java
public int firstOccurrence(int[] arr, int target) {

    int left = 0;
    int right = arr.length - 1;
    int answer = -1;

    while (left <= right) {

        int mid = left + (right - left) / 2;

        if (arr[mid] == target) {
            answer = mid;
            right = mid - 1;
        } else if (arr[mid] < target) {
            left = mid + 1;
        } else {
            right = mid - 1;
        }
    }

    return answer;
}
```

Time: \(O(\log n)\)

## 6.4 Last Occurrence

```java
public int lastOccurrence(int[] arr, int target) {

    int left = 0;
    int right = arr.length - 1;
    int answer = -1;

    while (left <= right) {

        int mid = left + (right - left) / 2;

        if (arr[mid] == target) {
            answer = mid;
            left = mid + 1;
        } else if (arr[mid] < target) {
            left = mid + 1;
        } else {
            right = mid - 1;
        }
    }

    return answer;
}
```

## 6.5 Search Insert Position

Find the index where the target should be inserted into a sorted array.

```java
public int searchInsert(int[] arr, int target) {

    int left = 0;
    int right = arr.length;

    while (left < right) {

        int mid = left + (right - left) / 2;

        if (arr[mid] < target) {
            left = mid + 1;
        } else {
            right = mid;
        }
    }

    return left;
}
```

This is a lower-bound search: the first position where the element is greater than or equal to the target.

## 6.6 Binary Search on Answer

Sometimes the answer is not directly present in the array.

Example: Find the minimum capacity needed to ship packages within `days`.

Instead of testing every capacity, binary search the answer.

General pattern:

```java
int left = minimumPossible;
int right = maximumPossible;

while (left < right) {

    int mid = left + (right - left) / 2;

    if (isFeasible(mid)) {
        right = mid;
    } else {
        left = mid + 1;
    }
}

return left;
```

This works when feasibility is monotonic:

```text
Capacity too small  -> Not feasible
Capacity sufficient -> Feasible
```

Interview tip: Explain why the feasibility condition is monotonic before applying binary search.

---

# 7. Sorting Algorithms

## 7.1 Why Sorting?

Sorting arranges elements in ascending or descending order.

It helps with:
- Searching.
- Duplicate detection.
- Pair-sum problems.
- Interval merging.
- Greedy algorithms.
- Top K problems.

Java:

```java
Arrays.sort(arr);
```

For object collections:

```java
list.sort(Comparator.naturalOrder());
```

Descending order:

```java
list.sort(Comparator.reverseOrder());
```

## 7.2 Sorting Algorithm Comparison

| Algorithm | Best | Average | Worst | Auxiliary space |
|---|---:|---:|---:|---:|
| Bubble sort | O(n) optimized | O(n²) | O(n²) | O(1) |
| Selection sort | O(n²) | O(n²) | O(n²) | O(1) |
| Insertion sort | O(n) | O(n²) | O(n²) | O(1) |
| Merge sort | O(n log n) | O(n log n) | O(n log n) | O(n) |
| Quick sort | O(n log n) | O(n log n) | O(n²) | O(log n) expected stack |
| Heap sort | O(n log n) | O(n log n) | O(n log n) | O(1) auxiliary |

Exact space usage can depend on implementation.

## 7.3 Bubble Sort

Repeatedly compare adjacent elements and swap them if they are in the wrong order.

```java
public void bubbleSort(int[] arr) {

    int n = arr.length;

    for (int i = 0; i < n - 1; i++) {

        boolean swapped = false;

        for (int j = 0; j < n - 1 - i; j++) {

            if (arr[j] > arr[j + 1]) {

                int temp = arr[j];
                arr[j] = arr[j + 1];
                arr[j + 1] = temp;

                swapped = true;
            }
        }

        if (!swapped) {
            break;
        }
    }
}
```

Best: \(O(n)\)

Average/Worst: \(O(n^2)\)

Space: \(O(1)\)

## 7.4 Selection Sort

Find the minimum element and place it at the current position.

```java
public void selectionSort(int[] arr) {

    for (int i = 0; i < arr.length - 1; i++) {

        int minIndex = i;

        for (int j = i + 1; j < arr.length; j++) {

            if (arr[j] < arr[minIndex]) {
                minIndex = j;
            }
        }

        int temp = arr[i];
        arr[i] = arr[minIndex];
        arr[minIndex] = temp;
    }
}
```

Time: \(O(n^2)\)

Space: \(O(1)\)

## 7.5 Insertion Sort

Build a sorted section by inserting each new element into its correct position.

```java
public void insertionSort(int[] arr) {

    for (int i = 1; i < arr.length; i++) {

        int key = arr[i];
        int j = i - 1;

        while (j >= 0 && arr[j] > key) {

            arr[j + 1] = arr[j];
            j--;
        }

        arr[j + 1] = key;
    }
}
```

Best: \(O(n)\)

Average/Worst: \(O(n^2)\)

Space: \(O(1)\)

## 7.6 Merge Sort

Divide the array into halves, sort each half, then merge them.

```text
             [8, 3, 5, 2]
               /      \
          [8, 3]      [5, 2]
           /  \        /  \
          [8] [3]     [5] [2]
           \  /        \  /
          [3, 8]      [2, 5]
               \      /
             [2, 3, 5, 8]
```

Time: \(O(n\log n)\)

Auxiliary space: \(O(n)\)

Merge sort is stable when implemented with a stable merge operation.

## 7.7 Quick Sort

Select a pivot and partition the array around it.

- Elements smaller than pivot go to one side.
- Elements larger than pivot go to the other side.
- Recursively sort partitions.

Average: \(O(n\log n)\)

Worst: \(O(n^2)\)

Stack space: typically \(O(\log n)\) expected, \(O(n)\) worst-case for a straightforward recursive implementation.

## 7.8 Java Sorting Notes

```java
int[] arr = {5, 2, 8, 1};

Arrays.sort(arr);
```

For object arrays:

```java
String[] names = {"Ravi", "Amit", "Zoya"};

Arrays.sort(names);
```

For custom objects:

```java
employees.sort(
    Comparator.comparing(Employee::getSalary)
);
```

Multiple sorting conditions:

```java
employees.sort(
    Comparator.comparing(Employee::getDepartment)
        .thenComparing(Employee::getSalary)
);
```

For descending salary:

```java
employees.sort(
    Comparator.comparing(
        Employee::getSalary,
        Comparator.reverseOrder()
    )
);
```

Be careful with integer comparator subtraction:

```java
(a, b) -> a.getSalary() - b.getSalary()
```

It can overflow. Prefer `Comparator.comparingInt()` or `Integer.compare()`.

---

# 8. String Manipulation

## 8.1 What is a String?

In Java, `String` is an immutable sequence of characters.

```java
String name = "Java";
```

Immutability means that modifying a String creates a new String rather than changing the existing object.

```java
String s = "Hello";
s.concat(" World");

System.out.println(s); // Hello
```

The result of `concat()` was not assigned back to `s`.

Correct:

```java
s = s.concat(" World");
```

## 8.2 String vs StringBuilder vs StringBuffer

| Feature | String | StringBuilder | StringBuffer |
|---|---|---|---|
| Mutable | No | Yes | Yes |
| Thread-safe | Immutable | No | Synchronized methods |
| Performance for repeated append | Poorer | Generally faster | Synchronization overhead |
| Typical use | Fixed text | Single-threaded construction | Shared synchronized mutable text |

Example:

```java
StringBuilder builder = new StringBuilder();

builder.append("Java");
builder.append(" ");
builder.append("Developer");

String result = builder.toString();
```

## 8.3 Reverse a String

```java
public String reverse(String input) {

    return new StringBuilder(input)
            .reverse()
            .toString();
}
```

Time: \(O(n)\)

Space: \(O(n)\)

## 8.4 Check Palindrome

A palindrome reads the same forward and backward.

Examples:
- madam
- level
- racecar

```java
public boolean isPalindrome(String s) {

    int left = 0;
    int right = s.length() - 1;

    while (left < right) {

        if (s.charAt(left) != s.charAt(right)) {
            return false;
        }

        left++;
        right--;
    }

    return true;
}
```

Time: \(O(n)\)

Space: \(O(1)\)

This version is case-sensitive and includes spaces and punctuation. If the problem requires ignoring them, normalize or filter characters first.

## 8.5 Reverse Words in a String

Input:

```text
"Java is powerful"
```

Output:

```text
"powerful is Java"
```

```java
public String reverseWords(String s) {

    String[] words = s.trim().split("\\s+");

    StringBuilder result = new StringBuilder();

    for (int i = words.length - 1; i >= 0; i--) {

        result.append(words[i]);

        if (i > 0) {
            result.append(" ");
        }
    }

    return result.toString();
}
```

Time: \(O(n)\)

Space: \(O(n)\)

## 8.6 Check Anagrams

Two strings are anagrams if they contain the same characters with the same frequencies.

Example:

```text
listen
silent
```

```java
public boolean isAnagram(String s, String t) {

    if (s.length() != t.length()) {
        return false;
    }

    int[] frequency = new int[26];

    for (int i = 0; i < s.length(); i++) {
        frequency[s.charAt(i) - 'a']++;
        frequency[t.charAt(i) - 'a']--;
    }

    for (int count : frequency) {
        if (count != 0) {
            return false;
        }
    }

    return true;
}
```

Time: \(O(n)\)

Space: \(O(1)\), because the frequency array has a fixed size of 26.

This implementation assumes lowercase English letters. For general Unicode text, use a suitable code-point-based approach and a frequency map.

## 8.7 String Immutability and Performance

Problematic:

```java
String result = "";

for (int i = 0; i < 1000; i++) {
    result += i;
}
```

Repeated concatenation can create many intermediate String objects.

Better:

```java
StringBuilder result = new StringBuilder();

for (int i = 0; i < 1000; i++) {
    result.append(i);
}
```

Use `StringBuilder` for repeated string construction.

## 8.8 Important Java String Concepts

- `equals()` compares content.
- `==` compares object references.
- `equalsIgnoreCase()` compares without case sensitivity for the supported character rules.
- `substring()` creates a substring.
- `toCharArray()` creates a character array.
- `split()` uses a regular expression.
- `trim()` removes characters up to U+0020 at the ends.
- `strip()` uses Unicode-aware whitespace handling.
- `StringBuilder.reverse()` reverses a mutable character sequence.

For international text, remember that Java `char` represents a UTF-16 code unit, not necessarily a complete Unicode character. Some characters require two `char` values.

---

# 9. Frequency Counting

## 9.1 What is Frequency Counting?

Frequency counting tracks how many times each value occurs.

Useful for:
- Duplicate detection.
- Anagram checking.
- First non-repeating character.
- Majority element.
- Top K frequent elements.
- Counting occurrences.

## 9.2 Frequency Using HashMap

```java
public Map<Integer, Integer> frequency(int[] arr) {

    Map<Integer, Integer> map = new HashMap<>();

    for (int value : arr) {
        map.merge(value, 1, Integer::sum);
    }

    return map;
}
```

Example:

```text
Input:  [1, 2, 2, 3, 1, 2]

Output:
1 -> 2
2 -> 3
3 -> 1
```

Expected time: \(O(n)\)

Space: \(O(n)\)

## 9.3 First Non-Repeating Character

Input:

```text
"swiss"
```

Output:

```text
'w'
```

```java
public Character firstNonRepeating(String s) {

    Map<Character, Integer> frequency = new LinkedHashMap<>();

    for (char ch : s.toCharArray()) {
        frequency.merge(ch, 1, Integer::sum);
    }

    for (Map.Entry<Character, Integer> entry : frequency.entrySet()) {

        if (entry.getValue() == 1) {
            return entry.getKey();
        }
    }

    return null;
}
```

Time: \(O(n)\) expected.

Space: \(O(n)\).

`LinkedHashMap` preserves insertion order, which makes the second traversal follow the original character order.

## 9.4 Majority Element

A majority element appears more than `n / 2` times.

Boyer-Moore Voting Algorithm:

```java
public int majorityElement(int[] arr) {

    int candidate = 0;
    int count = 0;

    for (int value : arr) {

        if (count == 0) {
            candidate = value;
        }

        if (value == candidate) {
            count++;
        } else {
            count--;
        }
    }

    return candidate;
}
```

Time: \(O(n)\)

Space: \(O(1)\)

Important: This algorithm finds a candidate. If the problem does not guarantee that a majority element exists, verify the candidate with a second pass.

## 9.5 Top K Frequent Elements

Approach:
1. Count frequencies with HashMap.
2. Use a min-heap of size `k`.
3. Remove the least frequent entry when heap size exceeds `k`.

Expected time:

\[
O(n+k\log k)
\]

when processing the distinct entries with a heap of size `k`, assuming `k` is not larger than the number of distinct values.

Space: \(O(n)\).

---

# 10. Subarray Problems

## 10.1 What is a Subarray?

A subarray is a contiguous portion of an array.

For:

```text
[1, 2, 3]
```

Subarrays include:

```text
[1]
[2]
[3]
[1, 2]
[2, 3]
[1, 2, 3]
```

A subsequence does not need to be contiguous.

For example, `[1, 3]` is a subsequence but not a subarray of `[1, 2, 3]`.

The total number of non-empty contiguous subarrays is:

\[
\frac{n(n+1)}{2}
\]

## 10.2 Generate All Subarrays

```java
public void printSubarrays(int[] arr) {

    for (int start = 0; start < arr.length; start++) {

        for (int end = start; end < arr.length; end++) {

            for (int i = start; i <= end; i++) {
                System.out.print(arr[i] + " ");
            }

            System.out.println();
        }
    }
}
```

Time: \(O(n^3)\) when accounting for printing all elements.

The number of generated subarrays is \(O(n^2)\).

## 10.3 Maximum Subarray Sum

Use Kadane's algorithm.

Time: \(O(n)\)

Space: \(O(1)\)

## 10.4 Subarray Sum Equals K

Use prefix sum and HashMap.

Expected time: \(O(n)\)

Space: \(O(n)\)

## 10.5 Longest Subarray With Sum K — Positive Elements

When all values are positive, variable-size sliding window can find the longest subarray whose sum equals `k`.

```java
public int longestSubarrayPositive(int[] arr, int k) {

    int left = 0;
    long sum = 0;
    int maxLength = 0;

    for (int right = 0; right < arr.length; right++) {

        sum += arr[right];

        while (left <= right && sum > k) {
            sum -= arr[left++];
        }

        if (sum == k) {
            maxLength = Math.max(
                maxLength,
                right - left + 1
            );
        }
    }

    return maxLength;
}
```

Time: \(O(n)\)

Space: \(O(1)\)

This approach depends on all elements being positive.

## 10.6 Longest Subarray With Sum K — Negative Values Allowed

Use prefix sums and a map storing the earliest index for each prefix sum.

```java
public int longestSubarraySumK(int[] arr, int k) {

    Map<Long, Integer> firstIndex = new HashMap<>();

    firstIndex.put(0L, -1);

    long prefixSum = 0;
    int maxLength = 0;

    for (int i = 0; i < arr.length; i++) {

        prefixSum += arr[i];

        long required = prefixSum - k;

        if (firstIndex.containsKey(required)) {

            maxLength = Math.max(
                maxLength,
                i - firstIndex.get(required)
            );
        }

        firstIndex.putIfAbsent(prefixSum, i);
    }

    return maxLength;
}
```

Expected time: \(O(n)\)

Space: \(O(n)\)

Why store the earliest index?

A longer subarray is obtained when the matching prefix sum occurs as early as possible.

## 10.7 Product of Array Except Self

Problem: For each index, calculate the product of all elements except the current one, without using division.

Input:

```text
[1, 2, 3, 4]
```

Output:

```text
[24, 12, 8, 6]
```

```java
public int[] productExceptSelf(int[] nums) {

    int n = nums.length;

    int[] result = new int[n];

    int prefix = 1;

    for (int i = 0; i < n; i++) {

        result[i] = prefix;
        prefix *= nums[i];
    }

    int suffix = 1;

    for (int i = n - 1; i >= 0; i--) {

        result[i] *= suffix;
        suffix *= nums[i];
    }

    return result;
}
```

Time: \(O(n)\)

Auxiliary space: \(O(1)\), excluding the output array.

For general integer inputs, consider overflow constraints. Use `long` if the problem's limits require it.

---

# 11. Matrix Traversal

## 11.1 What is a Matrix?

A matrix is a two-dimensional array.

```java
int[][] matrix = {
    {1, 2, 3},
    {4, 5, 6},
    {7, 8, 9}
};
```

Representation:

```text
1  2  3
4  5  6
7  8  9
```

Access:

```java
matrix[row][column];
```

Java supports jagged arrays, where rows can have different lengths.

## 11.2 Standard Matrix Traversal

```java
public void traverse(int[][] matrix) {

    for (int row = 0; row < matrix.length; row++) {

        for (int col = 0; col < matrix[row].length; col++) {

            System.out.print(matrix[row][col] + " ");
        }

        System.out.println();
    }
}
```

For an `m × n` matrix:

Time: \(O(mn)\)

Auxiliary space: \(O(1)\)

## 11.3 Row-Wise Sum

```java
public int[] rowSums(int[][] matrix) {

    int[] result = new int[matrix.length];

    for (int i = 0; i < matrix.length; i++) {

        for (int j = 0; j < matrix[i].length; j++) {
            result[i] += matrix[i][j];
        }
    }

    return result;
}
```

Time: \(O(mn)\)

Output space: \(O(m)\)

## 11.4 Column-Wise Traversal

```java
public void columnTraversal(int[][] matrix) {

    if (matrix.length == 0) {
        return;
    }

    int columns = matrix[0].length;

    for (int col = 0; col < columns; col++) {

        for (int row = 0; row < matrix.length; row++) {

            System.out.println(matrix[row][col]);
        }
    }
}
```

This example assumes a rectangular matrix.

## 11.5 Diagonal Traversal

For a square matrix, the primary diagonal uses:

```text
matrix[0][0]
matrix[1][1]
matrix[2][2]
```

```java
public int diagonalSum(int[][] matrix) {

    int sum = 0;

    for (int i = 0; i < matrix.length; i++) {
        sum += matrix[i][i];
    }

    return sum;
}
```

Time: \(O(n)\)

Space: \(O(1)\)

## 11.6 Transpose a Matrix

The transpose converts rows into columns.

Input:

```text
1 2 3
4 5 6
```

Output:

```text
1 4
2 5
3 6
```

```java
public int[][] transpose(int[][] matrix) {

    int rows = matrix.length;
    int cols = rows == 0 ? 0 : matrix[0].length;

    int[][] result = new int[cols][rows];

    for (int i = 0; i < rows; i++) {

        for (int j = 0; j < cols; j++) {

            result[j][i] = matrix[i][j];
        }
    }

    return result;
}
```

Time: \(O(mn)\)

Space: \(O(mn)\) for the output matrix.

## 11.7 Rotate Matrix 90 Degrees Clockwise

For a square matrix:

1. Transpose the matrix.
2. Reverse every row.

```java
public void rotate(int[][] matrix) {

    int n = matrix.length;

    // Transpose
    for (int i = 0; i < n; i++) {

        for (int j = i + 1; j < n; j++) {

            int temp = matrix[i][j];
            matrix[i][j] = matrix[j][i];
            matrix[j][i] = temp;
        }
    }

    // Reverse each row
    for (int[] row : matrix) {

        int left = 0;
        int right = row.length - 1;

        while (left < right) {

            int temp = row[left];
            row[left] = row[right];
            row[right] = temp;

            left++;
            right--;
        }
    }
}
```

Time: \(O(n^2)\)

Auxiliary space: \(O(1)\)

This implementation assumes a square matrix.

## 11.8 Spiral Matrix Traversal

Input:

```text
1  2  3
4  5  6
7  8  9
```

Output:

```text
[1, 2, 3, 6, 9, 8, 7, 4, 5]
```

```java
public List<Integer> spiralOrder(int[][] matrix) {

    List<Integer> result = new ArrayList<>();

    if (matrix == null || matrix.length == 0) {
        return result;
    }

    int top = 0;
    int bottom = matrix.length - 1;
    int left = 0;
    int right = matrix[0].length - 1;

    while (top <= bottom && left <= right) {

        // Left to right
        for (int col = left; col <= right; col++) {
            result.add(matrix[top][col]);
        }
        top++;

        // Top to bottom
        for (int row = top; row <= bottom; row++) {
            result.add(matrix[row][right]);
        }
        right--;

        // Right to left
        if (top <= bottom) {

            for (int col = right; col >= left; col--) {
                result.add(matrix[bottom][col]);
            }

            bottom--;
        }

        // Bottom to top
        if (left <= right) {

            for (int row = bottom; row >= top; row--) {
                result.add(matrix[row][left]);
            }

            left++;
        }
    }

    return result;
}
```

Time: \(O(mn)\)

Space: \(O(mn)\) for the returned list.

---

# 12. Pattern Recognition — Which Technique Should I Use?

| Problem statement clue | Likely technique |
|---|---|
| Sorted array, pair sum | Two pointers |
| Reverse an array | Two pointers |
| Remove duplicates in sorted array | Slow and fast pointers |
| Contiguous subarray of fixed size | Fixed sliding window |
| Longest/shortest valid contiguous range | Variable sliding window, if condition supports it |
| Many range-sum queries | Prefix sums |
| Count subarrays with sum K | Prefix sum + HashMap |
| Maximum contiguous sum | Kadane's algorithm |
| Search sorted array | Binary search |
| Find first/last occurrence | Boundary binary search |
| Minimum feasible capacity | Binary search on answer |
| Need ordered values | Sorting |
| Repeated character/value counts | Frequency map |
| Unique values or membership | HashSet |
| Traverse rows and columns | Matrix traversal |
| Traverse matrix in layers | Spiral traversal |

---

# 13. Common Interview Mistakes

1. **Using sliding window with negative numbers without justification.**  
   Window expansion and shrinking may no longer be monotonic.

2. **Using two pointers on an unsorted array without a valid invariant.**  
   The usual pair-sum movement logic requires sorted data.

3. **Forgetting negative values in Kadane's algorithm.**  
   Initialize from the first element when finding a non-empty maximum subarray.

4. **Not initializing prefix frequency with zero.**  
   This misses subarrays starting at index zero.

5. **Using `int` for potentially large prefix sums.**  
   Prefer `long` when input limits can overflow an integer.

6. **Confusing subarray and subsequence.**  
   A subarray must be contiguous.

7. **Ignoring duplicates in binary search.**  
   Standard binary search may return any matching index; first/last occurrence needs boundary logic.

8. **Incorrect binary-search boundaries.**  
   Be consistent about whether the interval is inclusive or half-open.

9. **Using `==` to compare String contents.**  
   Use `equals()`.

10. **Using repeated String concatenation in a loop.**  
    Prefer `StringBuilder`.

11. **Forgetting matrix edge cases.**  
    Empty, one-row, one-column, and rectangular matrices require careful handling.

12. **Ignoring integer overflow.**  
    Use `long` where intermediate sums or products may exceed `int`.

---

# 14. SDE-2 Interview Practice Problems

## Easy

- Find maximum and minimum in an array.
- Reverse an array.
- Check whether an array is sorted.
- Remove duplicates from a sorted array.
- Move zeroes to the end.
- Check whether a string is a palindrome.
- Reverse words in a string.
- Find the first non-repeating character.
- Find the missing number.
- Merge two sorted arrays.

## Medium

- Two Sum.
- 3Sum.
- Container With Most Water.
- Maximum Subarray.
- Best Time to Buy and Sell Stock.
- Longest Substring Without Repeating Characters.
- Minimum Size Subarray Sum.
- Subarray Sum Equals K.
- Product of Array Except Self.
- Search in Rotated Sorted Array.
- Find First and Last Position of Element.
- Top K Frequent Elements.
- Longest Consecutive Sequence.
- Spiral Matrix.
- Rotate Image.
- Set Matrix Zeroes.
- Group Anagrams.

## Advanced

- Minimum Window Substring.
- Trapping Rain Water.
- Sliding Window Maximum.
- Median of Two Sorted Arrays.
- First Missing Positive.
- Maximum Sum Circular Subarray.
- Subarrays with K Different Integers.
- Search a 2D Matrix.
- Count of Smaller Numbers After Self.

---

# 15. Coding Interview Explanation Template

When solving an array or string problem, explain your solution in this order:

**1. Brute-force approach**

Explain the simplest solution and its complexity.

**2. Bottleneck**

Identify repeated work or unnecessary traversal.

**3. Optimization**

Explain why two pointers, sliding window, prefix sums, hashing, sorting, or binary search is appropriate.

**4. Correctness**

Explain the invariant or reasoning that makes the algorithm work.

**5. Complexity**

State time and auxiliary space complexity.

**6. Edge cases**

Check:
- Empty input.
- Single element.
- Duplicate elements.
- Negative numbers.
- Zero values.
- Very large values.
- Already sorted or reverse-sorted input.

---

# 16. Final Quick Revision Sheet

| Pattern | Time | Auxiliary space | Main use |
|---|---:|---:|---|
| Array traversal | O(n) | O(1) | Visit every element |
| Two pointers | O(n) | O(1) | Pair search, reversal |
| Fixed sliding window | O(n) | O(1) | Fixed-size contiguous range |
| Variable sliding window | O(n) | O(1) | Valid range optimization under suitable conditions |
| Prefix sum build | O(n) | O(n) | Repeated range queries |
| Prefix sum + HashMap | O(n) expected | O(n) | Subarray sum equals K |
| Kadane's algorithm | O(n) | O(1) | Maximum subarray sum |
| Binary search | O(log n) | O(1) iterative | Sorted search space |
| Comparison sorting | O(n log n) typical | Depends on algorithm | Ordering |
| Frequency counting | O(n) expected | O(n) | Duplicates and counts |
| Matrix traversal | O(mn) | O(1) | Process all cells |
| Spiral traversal | O(mn) | O(mn) output | Layer-by-layer traversal |

---

# 17. SDE-2 Readiness Checklist

- [ ] Traverse arrays forward and backward.
- [ ] Reverse an array in-place.
- [ ] Rotate an array efficiently.
- [ ] Apply opposite-direction two pointers.
- [ ] Apply slow and fast pointers.
- [ ] Solve pair-sum problems.
- [ ] Implement fixed and variable sliding windows.
- [ ] Explain when sliding window does not work.
- [ ] Build and query prefix sums.
- [ ] Count subarrays with a target sum.
- [ ] Implement Kadane's algorithm.
- [ ] Implement standard and boundary binary searches.
- [ ] Understand binary search on answer.
- [ ] Understand basic sorting algorithms.
- [ ] Use Java Comparator correctly.
- [ ] Manipulate strings with StringBuilder.
- [ ] Solve anagram and frequency-counting problems.
- [ ] Distinguish subarray from subsequence.
- [ ] Solve matrix traversal and rotation problems.
- [ ] Explain time and space complexity without guessing.

**Core interview principle:** Most array and string problems are not about writing complicated code. They are about recognizing repeated work and replacing it with an efficient pattern. Learn the pattern, understand why it works, and practice implementing it without relying on memorized code.




# 17.3 Linked Lists — Complete DSA Interview Notes

## 1. Linked List Fundamentals

A **Linked List** is a linear data structure in which elements are stored in separate objects called nodes. Each node contains data and one or more references to other nodes.

Unlike arrays, linked-list nodes do not need contiguous memory locations.

### 1.1 Node Structure

A singly linked-list node contains:

- `data`: Stores the value.
- `next`: Reference to the next node.

```text
Head
 |
 v
[10 | next] -> [20 | next] -> [30 | null]
                                  |
                                  v
                                  End
```

### Java implementation

```java
class Node {
    int data;
    Node next;

    Node(int data) {
        this.data = data;
    }
}
```

### Linked List vs Array

| Feature | Array | Linked List |
|---|---|---|
| Memory | Contiguous | Non-contiguous |
| Random access | O(1) | O(n) |
| Search | O(n) unsorted | O(n) |
| Insert at beginning | O(n) | O(1) |
| Delete at beginning | O(n) | O(1) |
| Insert after known node | Depends on shifting | O(1) |
| Memory overhead | Low | Extra references |
| Cache locality | Generally better | Generally worse |

**Interview point:** Linked lists provide efficient insertion and deletion when the relevant node or its predecessor is already known. They are not automatically faster than arrays.

---

## 2. Singly Linked Lists

A singly linked list allows traversal in only one direction.

Each node points to the next node.

```text
Head
 |
 v
10 -> 20 -> 30 -> 40 -> null
```

### 2.1 Implementation

```java
class SinglyLinkedList {

    static class Node {
        int data;
        Node next;

        Node(int data) {
            this.data = data;
        }
    }

    private Node head;

    public void addFirst(int data) {
        Node newNode = new Node(data);

        newNode.next = head;
        head = newNode;
    }

    public void addLast(int data) {
        Node newNode = new Node(data);

        if (head == null) {
            head = newNode;
            return;
        }

        Node current = head;

        while (current.next != null) {
            current = current.next;
        }

        current.next = newNode;
    }

    public void display() {
        Node current = head;

        while (current != null) {
            System.out.print(current.data + " -> ");
            current = current.next;
        }

        System.out.println("null");
    }

    public boolean search(int target) {
        Node current = head;

        while (current != null) {
            if (current.data == target) {
                return true;
            }

            current = current.next;
        }

        return false;
    }

    public void deleteFirst() {
        if (head != null) {
            head = head.next;
        }
    }
}
```

### 2.2 Important Operations

| Operation | Time Complexity |
|---|---:|
| Access by index | O(n) |
| Search | O(n) |
| Insert at head | O(1) |
| Delete at head | O(1) |
| Insert at tail without tail pointer | O(n) |
| Insert at tail with tail pointer | O(1) |
| Delete by value | O(n) |

**Important:** Deleting a node in a singly linked list generally requires finding its previous node first.

---

## 3. Doubly Linked Lists

A doubly linked list allows traversal in both directions.

Each node contains:

- `data`
- `next`
- `prev`

```text
null <- 10 <-> 20 <-> 30 -> null
        Head          Tail
```

### 3.1 Implementation

```java
class DoublyLinkedList {

    static class Node {
        int data;
        Node prev;
        Node next;

        Node(int data) {
            this.data = data;
        }
    }

    private Node head;
    private Node tail;

    public void addFirst(int data) {
        Node newNode = new Node(data);

        if (head == null) {
            head = tail = newNode;
            return;
        }

        newNode.next = head;
        head.prev = newNode;
        head = newNode;
    }

    public void addLast(int data) {
        Node newNode = new Node(data);

        if (tail == null) {
            head = tail = newNode;
            return;
        }

        tail.next = newNode;
        newNode.prev = tail;
        tail = newNode;
    }

    public void delete(Node node) {
        if (node == null) {
            return;
        }

        if (node.prev != null) {
            node.prev.next = node.next;
        } else {
            head = node.next;
        }

        if (node.next != null) {
            node.next.prev = node.prev;
        } else {
            tail = node.prev;
        }
    }
}
```

### 3.2 Advantages

- Forward and backward traversal.
- O(1) deletion when the node reference is already available.
- Efficient insertion before or after a known node.
- Useful for implementing an LRU cache.

### 3.3 Disadvantages

- Requires additional memory for `prev`.
- More pointer updates.
- Greater risk of broken references.

### Singly vs Doubly Linked List

| Feature | Singly | Doubly |
|---|---|---|
| References per node | 1 | 2 |
| Forward traversal | Yes | Yes |
| Backward traversal | No | Yes |
| Delete known node | Usually needs predecessor | O(1) |
| Memory overhead | Lower | Higher |
| Implementation | Simpler | More complex |

---

## 4. Circular Linked Lists

In a circular linked list, the last node points back to the first node instead of pointing to `null`.

### 4.1 Circular Singly Linked List

```text
       +-----------------------+
       |                       |
       v                       |
10 -> 20 -> 30 -> 40 ----------+
```

The last node's `next` points to `head`.

### 4.2 Circular Doubly Linked List

```text
       +-------------------------------+
       |                               |
       v                               |
10 <-> 20 <-> 30 <-> 40
 ^                             |
 |                             |
 +-----------------------------+
```

Both directions are circular:

- `tail.next = head`
- `head.prev = tail`

### 4.3 Implementation

```java
class CircularLinkedList {

    static class Node {
        int data;
        Node next;

        Node(int data) {
            this.data = data;
        }
    }

    private Node head;

    public void add(int data) {
        Node newNode = new Node(data);

        if (head == null) {
            head = newNode;
            newNode.next = head;
            return;
        }

        Node current = head;

        while (current.next != head) {
            current = current.next;
        }

        current.next = newNode;
        newNode.next = head;
    }

    public void display() {
        if (head == null) {
            return;
        }

        Node current = head;

        do {
            System.out.print(current.data + " ");
            current = current.next;
        } while (current != head);

        System.out.println();
    }
}
```

### 4.4 Applications

- Round-robin CPU scheduling.
- Multiplayer turn management.
- Circular queues.
- Repeating task schedulers.
- Music playlist navigation.

**Interview point:** A normal linked list traversal stops at `null`. Circular linked-list traversal must stop when it reaches the starting node again, otherwise it can run forever.

---

## 5. Linked List Reversal

Reversing a linked list means changing the direction of its links.

### Before

```text
10 -> 20 -> 30 -> 40 -> null
```

### After

```text
40 -> 30 -> 20 -> 10 -> null
```

This is one of the most frequently asked linked-list interview problems.

### 5.1 Iterative Reversal

Use three pointers:

- `prev`: Previous node.
- `current`: Current node.
- `next`: Temporarily stores the next node.

```java
public Node reverse(Node head) {

    Node prev = null;
    Node current = head;

    while (current != null) {

        Node next = current.next;

        current.next = prev;

        prev = current;
        current = next;
    }

    return prev;
}
```

### Understanding the pointer movement

```text
Initial:

prev = null
current = 10 -> 20 -> 30 -> null

After first iteration:

null <- 10     20 -> 30 -> null
       ^
      prev

After second iteration:

null <- 10 <- 20     30 -> null

Final:

null <- 10 <- 20 <- 30
                     ^
                    head
```

The returned `prev` becomes the new head.

**Complexity:**

- Time: O(n)
- Space: O(1)

### 5.2 Recursive Reversal

```java
public Node reverseRecursive(Node head) {

    if (head == null || head.next == null) {
        return head;
    }

    Node newHead = reverseRecursive(head.next);

    head.next.next = head;
    head.next = null;

    return newHead;
}
```

**Complexity:**

- Time: O(n)
- Auxiliary space: O(n) because of the recursive call stack.

### Iterative vs Recursive

| Feature | Iterative | Recursive |
|---|---|---|
| Time | O(n) | O(n) |
| Extra space | O(1) | O(n) |
| Stack overflow risk | No recursion risk | Possible for large lists |
| Practical preference | Usually preferred | Useful for understanding recursion |

**Interview tip:** Explain why `head.next.next = head` reverses the connection between two consecutive nodes, and why `head.next = null` is necessary to prevent a cycle.

---

## 6. Cycle Detection — Floyd's Cycle Detection Algorithm

A linked list contains a cycle when a node points back to an earlier node instead of eventually reaching `null`.

### Example

```text
10 -> 20 -> 30 -> 40
           ^         |
           |_________|
```

Here, node `40` points back to node `30`.

### 6.1 Floyd's Tortoise and Hare Algorithm

Use two pointers:

- Slow pointer moves one step.
- Fast pointer moves two steps.

If there is a cycle, the two pointers will eventually meet.

```java
public boolean hasCycle(Node head) {

    Node slow = head;
    Node fast = head;

    while (fast != null && fast.next != null) {

        slow = slow.next;
        fast = fast.next.next;

        if (slow == fast) {
            return true;
        }
    }

    return false;
}
```

**Complexity:**

- Time: O(n)
- Space: O(1)

### Why does it work?

When both pointers enter a cycle:

- Slow moves one step per iteration.
- Fast moves two steps per iteration.
- Fast gains one position on slow in every iteration.
- Eventually, fast catches slow inside the cycle.

### 6.2 Find the Starting Node of a Cycle

After detecting a meeting point:

1. Keep one pointer at the meeting point.
2. Move another pointer to the head.
3. Move both pointers one step at a time.
4. Their next meeting point is the cycle's starting node.

```java
public Node detectCycleStart(Node head) {

    Node slow = head;
    Node fast = head;

    while (fast != null && fast.next != null) {

        slow = slow.next;
        fast = fast.next.next;

        if (slow == fast) {

            Node start = head;

            while (start != slow) {
                start = start.next;
                slow = slow.next;
            }

            return start;
        }
    }

    return null;
}
```

### 6.3 Find the Length of a Cycle

```java
public int cycleLength(Node head) {

    Node slow = head;
    Node fast = head;

    while (fast != null && fast.next != null) {

        slow = slow.next;
        fast = fast.next.next;

        if (slow == fast) {

            int length = 1;
            Node current = slow.next;

            while (current != slow) {
                length++;
                current = current.next;
            }

            return length;
        }
    }

    return 0;
}
```

### Important Interview Questions

- Detect whether a cycle exists.
- Find the cycle's starting node.
- Find the cycle's length.
- Remove a cycle.
- Find the middle node.

---

## 7. Fast and Slow Pointers

The fast-and-slow pointer technique is also called the **tortoise and hare technique**.

Two pointers traverse the linked list at different speeds.

| Pointer | Movement |
|---|---|
| Slow | One node |
| Fast | Two nodes |

### Common applications

1. Find the middle node.
2. Detect a cycle.
3. Find the cycle starting point.
4. Check whether a linked list is a palindrome.
5. Find the start of the second half.
6. Detect special cyclic structures.

### 7.1 Find the Middle Node

```java
public Node findMiddle(Node head) {

    Node slow = head;
    Node fast = head;

    while (fast != null && fast.next != null) {

        slow = slow.next;
        fast = fast.next.next;
    }

    return slow;
}
```

Example:

```text
10 -> 20 -> 30 -> 40 -> 50
              ^
             slow
```

The middle node is `30`.

**Even-length behavior:** For `10 -> 20 -> 30 -> 40`, this implementation returns `30`, the second middle node.

**Complexity:**

- Time: O(n)
- Space: O(1)

### 7.2 Why use fast and slow pointers instead of counting?

An alternative is:

1. Traverse the entire list to count nodes.
2. Traverse again to reach `n / 2`.

Fast and slow pointers find the middle in one traversal without needing a counter.

---

## 8. Merge Two Sorted Linked Lists

Given two sorted linked lists, merge them into one sorted linked list.

### Input

```text
List 1: 1 -> 3 -> 5

List 2: 2 -> 4 -> 6
```

### Output

```text
1 -> 2 -> 3 -> 4 -> 5 -> 6
```

### 8.1 Iterative Approach

Use a dummy node to simplify insertion.

```java
public Node mergeTwoLists(Node list1, Node list2) {

    Node dummy = new Node(-1);
    Node current = dummy;

    while (list1 != null && list2 != null) {

        if (list1.data <= list2.data) {
            current.next = list1;
            list1 = list1.next;
        } else {
            current.next = list2;
            list2 = list2.next;
        }

        current = current.next;
    }

    if (list1 != null) {
        current.next = list1;
    }

    if (list2 != null) {
        current.next = list2;
    }

    return dummy.next;
}
```

### Why use a dummy node?

Without a dummy node, we need special handling for the first node of the result.

A dummy node provides a fixed starting point and simplifies pointer manipulation.

### Complexity

Let:

- n = length of first list.
- m = length of second list.

| Metric | Complexity |
|---|---|
| Time | O(n + m) |
| Auxiliary space | O(1) |

The algorithm reuses the existing nodes instead of allocating a new node for each element.

### 8.2 Recursive Approach

```java
public Node mergeRecursive(Node list1, Node list2) {

    if (list1 == null) {
        return list2;
    }

    if (list2 == null) {
        return list1;
    }

    if (list1.data <= list2.data) {
        list1.next = mergeRecursive(list1.next, list2);
        return list1;
    }

    list2.next = mergeRecursive(list1, list2.next);
    return list2;
}
```

**Complexity:**

- Time: O(n + m)
- Auxiliary space: O(n + m) due to recursion.

---

## 9. Middle Node of a Linked List

This is a common standalone interview problem.

### Approach 1: Count Nodes

```java
public Node middleByCount(Node head) {

    int count = 0;
    Node current = head;

    while (current != null) {
        count++;
        current = current.next;
    }

    int middle = count / 2;

    current = head;

    for (int i = 0; i < middle; i++) {
        current = current.next;
    }

    return current;
}
```

Time: O(n)

Space: O(1)

### Approach 2: Fast and Slow Pointers

```java
public Node middle(Node head) {

    Node slow = head;
    Node fast = head;

    while (fast != null && fast.next != null) {
        slow = slow.next;
        fast = fast.next.next;
    }

    return slow;
}
```

Time: O(n)

Space: O(1)

**Preferred approach:** Fast and slow pointers because they require only one traversal.

### Interview follow-up: Return the first middle node for even-length lists

Change the loop condition:

```java
while (fast.next != null && fast.next.next != null) {
    slow = slow.next;
    fast = fast.next.next;
}
```

Handle an empty list before accessing `fast.next`.

For `10 -> 20 -> 30 -> 40`, this returns `20`.

---

## 10. LRU Cache Implementation

LRU stands for **Least Recently Used**.

An LRU cache removes the least recently accessed entry when the cache reaches its maximum capacity and a new entry must be inserted.

### 10.1 Real-world example

Suppose a cache has a capacity of 3.

Operations:

```text
put(1, A)
put(2, B)
put(3, C)
```

Cache:

```text
Most Recently Used       Least Recently Used

3 <-> 2 <-> 1
```

Now access key `1`:

```text
get(1)
```

Key `1` becomes the most recently used:

```text
1 <-> 3 <-> 2
```

Insert key `4`:

```text
put(4, D)
```

Key `2` is evicted because it is the least recently used.

```text
4 <-> 1 <-> 3
```

### 10.2 Why combine HashMap and Doubly Linked List?

An efficient LRU cache needs:

- O(1) lookup by key.
- O(1) movement of an existing node to the front.
- O(1) removal of the least recently used node.
- O(1) insertion of a new node.

A HashMap provides O(1) average lookup.

A doubly linked list provides O(1) insertion and deletion when the node reference is known.

### Architecture

```text
                 HashMap
             Key -> Node
                  |
                  v
       +-----------------------+
       |                       |
       v                       v
    Doubly Linked List

   HEAD <-> A <-> B <-> C <-> TAIL

   MRU                         LRU
```

Use sentinel head and tail nodes to simplify boundary handling.

### 10.3 Java Implementation

```java
import java.util.HashMap;
import java.util.Map;

class LRUCache {

    static class Node {
        int key;
        int value;

        Node prev;
        Node next;

        Node(int key, int value) {
            this.key = key;
            this.value = value;
        }
    }

    private final int capacity;

    private final Map<Integer, Node> map;

    private final Node head;
    private final Node tail;

    public LRUCache(int capacity) {

        if (capacity <= 0) {
            throw new IllegalArgumentException(
                "Capacity must be positive"
            );
        }

        this.capacity = capacity;
        this.map = new HashMap<>();

        head = new Node(0, 0);
        tail = new Node(0, 0);

        head.next = tail;
        tail.prev = head;
    }

    public int get(int key) {

        Node node = map.get(key);

        if (node == null) {
            return -1;
        }

        moveToFront(node);

        return node.value;
    }

    public void put(int key, int value) {

        Node node = map.get(key);

        if (node != null) {

            node.value = value;
            moveToFront(node);

            return;
        }

        Node newNode = new Node(key, value);

        map.put(key, newNode);
        addToFront(newNode);

        if (map.size() > capacity) {

            Node lru = removeLast();

            map.remove(lru.key);
        }
    }

    private void addToFront(Node node) {

        node.next = head.next;
        node.prev = head;

        head.next.prev = node;
        head.next = node;
    }

    private void remove(Node node) {

        node.prev.next = node.next;
        node.next.prev = node.prev;
    }

    private void moveToFront(Node node) {

        remove(node);
        addToFront(node);
    }

    private Node removeLast() {

        Node lru = tail.prev;

        remove(lru);

        return lru;
    }
}
```

### 10.4 Complexity Analysis

| Operation | Average Time Complexity |
|---|---:|
| get(key) | O(1) |
| put(key, value) | O(1) |
| Move node to front | O(1) |
| Remove least recently used | O(1) |
| HashMap lookup | O(1) |

Space complexity: O(capacity).

HashMap operations are O(1) on average, not an unconditional worst-case guarantee.

### 10.5 LRU Cache in Enterprise Applications

Examples:

- Frequently accessed user configuration.
- API response caching.
- Product metadata caching.
- Database query result caching.
- Session-related metadata.
- Frequently accessed telecom device information.

In production systems, consider:

- Thread safety.
- Maximum memory usage.
- TTL expiration.
- Cache invalidation.
- Metrics and hit ratio.
- Distributed caching using Redis.

**Important interview distinction:** This implementation is not thread-safe. For a concurrent production cache, synchronization or a suitable concurrent caching library is required. Redis can provide shared caching across multiple application instances, but distributed eviction and consistency are separate concerns.

---

## 11. Common Linked List Interview Problems

| Problem | Recommended Technique | Time | Space |
|---|---|---:|---:|
| Reverse linked list | Three pointers | O(n) | O(1) |
| Detect cycle | Fast and slow | O(n) | O(1) |
| Find cycle start | Floyd's algorithm | O(n) | O(1) |
| Find cycle length | Floyd's algorithm | O(n) | O(1) |
| Find middle node | Fast and slow | O(n) | O(1) |
| Merge two sorted lists | Dummy node | O(n + m) | O(1) |
| Remove duplicates | Traversal / HashSet | O(n) expected | O(1) or O(n) |
| Find nth node from end | Two pointers | O(n) | O(1) |
| Check palindrome | Reverse second half | O(n) | O(1) |
| Remove cycle | Floyd's algorithm | O(n) | O(1) |
| Add two numbers | Carry-based traversal | O(max(n,m)) | O(1) auxiliary* |
| Sort linked list | Merge sort | O(n log n) | O(log n) recursive |

*For addition, output nodes require space proportional to the result length.*

---

## 12. Important Additional Patterns

### 12.1 Remove Nth Node From End

Use two pointers separated by `n` nodes.

```java
public Node removeNthFromEnd(Node head, int n) {

    Node dummy = new Node(0);
    dummy.next = head;

    Node fast = dummy;
    Node slow = dummy;

    for (int i = 0; i < n; i++) {
        if (fast.next == null) {
            throw new IllegalArgumentException("Invalid n");
        }

        fast = fast.next;
    }

    while (fast.next != null) {
        fast = fast.next;
        slow = slow.next;
    }

    slow.next = slow.next.next;

    return dummy.next;
}
```

**Why dummy node?** It handles deleting the head node without special-case pointer logic.

Time: O(n)

Space: O(1)

### 12.2 Check Whether a Linked List Is a Palindrome

A palindrome reads the same forward and backward.

Example:

```text
1 -> 2 -> 2 -> 1
```

Approach:

1. Find the middle using fast and slow pointers.
2. Reverse the second half.
3. Compare both halves.
4. Optionally restore the second half.

```java
public boolean isPalindrome(Node head) {

    if (head == null || head.next == null) {
        return true;
    }

    Node slow = head;
    Node fast = head;

    while (fast.next != null && fast.next.next != null) {
        slow = slow.next;
        fast = fast.next.next;
    }

    Node secondHalf = reverse(slow.next);

    Node first = head;
    Node second = secondHalf;

    boolean result = true;

    while (second != null) {

        if (first.data != second.data) {
            result = false;
            break;
        }

        first = first.next;
        second = second.next;
    }

    slow.next = reverse(secondHalf);

    return result;
}
```

Assumes `reverse(Node)` is the iterative reversal method defined earlier.

Time: O(n)

Auxiliary space: O(1)

**Interview point:** Restoring the second half is important when the caller expects the original list structure to remain unchanged.

### 12.3 Remove Duplicates From a Sorted List

```java
public Node removeDuplicates(Node head) {

    Node current = head;

    while (current != null && current.next != null) {

        if (current.data == current.next.data) {
            current.next = current.next.next;
        } else {
            current = current.next;
        }
    }

    return head;
}
```

Time: O(n)

Space: O(1)

### 12.4 Sort a Linked List Using Merge Sort

Merge sort is suitable for linked lists because it does not require random access.

Steps:

1. Find the middle.
2. Split the list into two halves.
3. Recursively sort both halves.
4. Merge the sorted halves.

```java
public Node sortList(Node head) {

    if (head == null || head.next == null) {
        return head;
    }

    Node slow = head;
    Node fast = head.next;

    while (fast != null && fast.next != null) {
        slow = slow.next;
        fast = fast.next.next;
    }

    Node second = slow.next;
    slow.next = null;

    Node left = sortList(head);
    Node right = sortList(second);

    return mergeTwoLists(left, right);
}
```

Time: O(n log n)

Auxiliary space: O(log n) due to recursion.

The merge operation reuses the nodes.

---

## 13. Java Collections: LinkedList

Java provides a built-in implementation:

```java
import java.util.LinkedList;

LinkedList<Integer> list = new LinkedList<>();

list.add(10);
list.add(20);
list.add(30);

list.addFirst(5);
list.addLast(40);

System.out.println(list.getFirst());
System.out.println(list.getLast());

list.removeFirst();
list.removeLast();

System.out.println(list.contains(20));
```

Java's `LinkedList` implements:

- `List`
- `Deque`
- `Queue`

It is implemented as a doubly linked list.

### Important complexity

| Operation | Complexity |
|---|---:|
| addFirst() | O(1) |
| addLast() | O(1) |
| removeFirst() | O(1) |
| removeLast() | O(1) |
| get(index) | O(n) |
| contains(value) | O(n) |
| add(index, value) | O(n) |
| remove(index) | O(n) |

**Important:** `LinkedList.get(index)` is O(n), unlike `ArrayList.get(index)`, which is O(1).

### LinkedList vs ArrayList

| Scenario | Better Choice |
|---|---|
| Frequent random access | ArrayList |
| Iteration-heavy workloads | Usually ArrayList |
| Queue operations at both ends | ArrayDeque |
| Insert/delete using an existing node reference | Custom linked list or LinkedList iterator |
| General-purpose list | Usually ArrayList |

In Java applications, `ArrayDeque` is often a better default than `LinkedList` for queue and stack operations because it avoids per-node allocation and generally has better cache locality.

---

## 14. Common Mistakes in Linked List Problems

1. Forgetting to handle an empty list.
2. Not handling a list containing only one node.
3. Losing the reference to the remaining list during reversal.
4. Creating an accidental cycle.
5. Forgetting to update `head` after deleting the first node.
6. Not updating both `prev` and `next` in a doubly linked list.
7. Using `fast.next.next` without checking that `fast.next` exists.
8. Forgetting to connect the remaining nodes after merging.
9. Not handling even-length lists correctly when finding the middle.
10. Incorrectly removing a node when the target is the head.
11. Forgetting to update the HashMap when evicting an LRU entry.
12. Not restoring the second half after checking a palindrome.

### Safe pointer traversal

```java
while (fast != null && fast.next != null) {
    slow = slow.next;
    fast = fast.next.next;
}
```

Check `fast` first because Java evaluates `&&` from left to right and short-circuits.

---

## 15. Interview Questions and Answers

### Q1. What is a linked list?

A linked list is a linear data structure where each element is stored in a node containing data and references to other nodes.

### Q2. Why is linked-list random access O(n)?

Because nodes are not stored contiguously. We must start at the head and follow references until we reach the required position.

### Q3. What is the difference between singly and doubly linked lists?

A singly linked list stores a reference to the next node. A doubly linked list stores references to both the previous and next nodes.

### Q4. How do you reverse a linked list?

Use three pointers: previous, current, and next. Save the next node, reverse the current link, and move both pointers forward.

### Q5. How do you detect a cycle?

Use Floyd's algorithm with slow and fast pointers. If they meet, a cycle exists.

### Q6. Why does Floyd's algorithm use two speeds?

The fast pointer gains one position on the slow pointer per iteration inside the cycle. Therefore, they eventually meet.

### Q7. How do you find the middle node in one traversal?

Use slow and fast pointers. Move slow by one node and fast by two nodes. When fast reaches the end, slow is at the middle.

### Q8. Why is a dummy node useful?

It eliminates special handling for the first insertion or deletion and simplifies pointer manipulation.

### Q9. Why is merge sort preferred for linked lists?

Linked lists do not support efficient random access, but merge sort only requires sequential traversal and pointer manipulation. Its time complexity is O(n log n).

### Q10. How does an LRU cache work?

It combines a HashMap and a doubly linked list. The HashMap finds entries quickly, while the linked list tracks access order. The least recently used node is removed when capacity is exceeded.

### Q11. Can a singly linked list be reversed in O(1) space?

Yes. Iterative reversal uses three pointers and constant auxiliary memory.

### Q12. What is the difference between a circular and a normal linked list?

In a normal list, the last node points to `null`. In a circular list, the last node points back to the first node.

### Q13. Can two pointers find the nth node from the end?

Yes. Move the first pointer `n` steps ahead, then move both pointers together. When the first reaches the end, the second points to the nth node from the end, with appropriate boundary handling.

### Q14. Is Java's LinkedList thread-safe?

No. Java's standard `LinkedList` is not synchronized and does not provide thread safety automatically.

### Q15. Why might ArrayList outperform LinkedList?

ArrayList offers contiguous storage, efficient random access, fewer object allocations, and better CPU cache locality. LinkedList's theoretical insertion advantages often do not outweigh these costs in typical workloads.

---

## 16. Practical Enterprise Scenarios

### Scenario 1: LRU Cache for Telecom Device Metadata

A telecom monitoring service frequently reads device configuration.

- HashMap provides quick lookup by device ID.
- Doubly linked list tracks recent access.
- Least recently used device metadata is evicted when capacity is reached.

### Scenario 2: Processing a Sequential Event Chain

A system maintains a chain of related processing steps.

A linked structure can represent the sequence when insertion and removal around known nodes are important.

For durable distributed event processing, however, Kafka or a persistent event store is generally more appropriate than an in-memory linked list.

### Scenario 3: Queue-Based Processing

A service needs FIFO processing.

A queue abstraction is preferable to manually implementing linked-list operations. In Java, `ArrayDeque` is often a good in-memory choice; Kafka is more appropriate for durable, distributed messaging.

### Scenario 4: Maintaining Recently Accessed Records

A service frequently accesses compliance configuration records.

An LRU cache can reduce repeated database reads, but invalidation and consistency must be handled when records change.

---

## 17. Quick Revision Cheat Sheet

| Concept | Key Idea | Complexity |
|---|---|---|
| Singly linked list | One `next` reference | — |
| Doubly linked list | `prev` and `next` | — |
| Circular list | Last node links to head | — |
| Traversal | Follow `next` references | O(n) |
| Insert at head | Update head reference | O(1) |
| Reverse list | Three-pointer technique | O(n) |
| Cycle detection | Floyd's algorithm | O(n) |
| Find middle | Slow and fast pointers | O(n) |
| Merge sorted lists | Dummy node + comparison | O(n + m) |
| Find cycle start | Reset one pointer to head | O(n) |
| Palindrome | Reverse and compare second half | O(n) |
| LRU cache lookup | HashMap | O(1) average |
| LRU eviction | Doubly linked list | O(1) |
| Linked-list sorting | Merge sort | O(n log n) |

### Pointer patterns to remember

```text
Reverse:
prev, current, next

Cycle detection:
slow = 1 step
fast = 2 steps

Middle:
slow = 1 step
fast = 2 steps

Merge:
dummy, current, list1, list2

Nth from end:
fast pointer, slow pointer

LRU:
HashMap + Doubly Linked List
```

---

## 18. SDE-2 Interview Preparation Checklist

### Fundamentals

- [ ] Explain singly, doubly, and circular linked lists.
- [ ] Compare linked lists with arrays and ArrayList.
- [ ] Understand insertion, deletion, and traversal.
- [ ] Explain time and space complexity.

### Must-practice coding problems

- [ ] Reverse a linked list iteratively.
- [ ] Reverse a linked list recursively.
- [ ] Find the middle node.
- [ ] Detect a cycle.
- [ ] Find the cycle's starting node.
- [ ] Find the length of a cycle.
- [ ] Merge two sorted linked lists.
- [ ] Remove the nth node from the end.
- [ ] Check whether a linked list is a palindrome.
- [ ] Remove duplicates from a sorted list.
- [ ] Find the intersection of two linked lists.
- [ ] Sort a linked list using merge sort.
- [ ] Add two numbers represented by linked lists.
- [ ] Implement an LRU cache.

### Advanced interview expectations

- [ ] Explain Floyd's cycle detection mathematically.
- [ ] Reverse a linked list without extra memory.
- [ ] Handle empty and single-node lists.
- [ ] Explain dummy-node usage.
- [ ] Implement LRU cache with O(1) average operations.
- [ ] Explain why HashMap and doubly linked list work together.
- [ ] Discuss thread safety and production cache design.

**Priority for a Java SDE-2 interview:** Master reversal, fast/slow pointers, cycle detection, merge sorted lists, nth node from end, palindrome checking, and LRU cache. These problems test pointer manipulation, complexity analysis, edge-case handling, and data-structure selection.



# 17.4 Stack and Queue — Complete DSA Interview Notes

## 1. Stack Fundamentals

A **Stack** is a linear data structure that follows the **LIFO (Last In, First Out)** principle.

The element inserted last is removed first.

### Real-world examples

- Stack of plates.
- Browser back navigation.
- Undo/redo functionality.
- Function call stack.
- Expression evaluation.
- DFS (Depth-First Search).

### Stack visualization

```text
       TOP
        |
      +----+
      | 30 |  <- Last inserted
      +----+
      | 20 |
      +----+
      | 10 |
      +----+
```

Operations:

- `push()`: Insert an element.
- `pop()`: Remove the top element.
- `peek()`: Read the top element without removing it.
- `isEmpty()`: Check whether the stack is empty.
- `size()`: Return the number of elements.

### 1.1 Stack Operations

| Operation | Description | Complexity |
|---|---|---:|
| push | Insert element | O(1) |
| pop | Remove top element | O(1) |
| peek | Read top element | O(1) |
| isEmpty | Check empty state | O(1) |
| Search | Find an element | O(n) |

### 1.2 Stack Implementation Using Array

```java
class ArrayStack {

    private int[] arr;
    private int top;
    private int capacity;

    public ArrayStack(int capacity) {
        this.capacity = capacity;
        this.arr = new int[capacity];
        this.top = -1;
    }

    public void push(int value) {

        if (top == capacity - 1) {
            throw new RuntimeException("Stack Overflow");
        }

        arr[++top] = value;
    }

    public int pop() {

        if (isEmpty()) {
            throw new RuntimeException("Stack Underflow");
        }

        return arr[top--];
    }

    public int peek() {

        if (isEmpty()) {
            throw new RuntimeException("Stack is Empty");
        }

        return arr[top];
    }

    public boolean isEmpty() {
        return top == -1;
    }

    public int size() {
        return top + 1;
    }
}
```

### Understanding top

Initially:

```text
top = -1
```

After inserting 10:

```text
top = 0
[10]
```

After inserting 20:

```text
top = 1
[10, 20]
```

After `pop()`:

```text
top = 0
[10]
```

### 1.3 Stack Implementation Using Linked List

```java
class LinkedStack {

    static class Node {
        int data;
        Node next;

        Node(int data) {
            this.data = data;
        }
    }

    private Node top;

    public void push(int value) {

        Node newNode = new Node(value);

        newNode.next = top;
        top = newNode;
    }

    public int pop() {

        if (top == null) {
            throw new RuntimeException("Stack is Empty");
        }

        int value = top.data;

        top = top.next;

        return value;
    }

    public int peek() {

        if (top == null) {
            throw new RuntimeException("Stack is Empty");
        }

        return top.data;
    }

    public boolean isEmpty() {
        return top == null;
    }
}
```

### Array vs Linked List Stack

| Feature | Array Stack | Linked List Stack |
|---|---|---|
| Memory | Contiguous | Non-contiguous |
| Push | O(1) | O(1) |
| Pop | O(1) | O(1) |
| Capacity | Fixed in this implementation | Dynamic |
| Memory overhead | Lower | Extra node references |
| Overflow | When capacity is reached | When memory allocation fails |

Dynamic arrays can grow automatically, so an array-backed stack need not have a fixed capacity.

---

## 2. Queue Fundamentals

A **Queue** is a linear data structure that follows the **FIFO (First In, First Out)** principle.

The element inserted first is removed first.

### Real-world examples

- Printer job scheduling.
- Customer service waiting lines.
- Request processing.
- Message processing.
- Task scheduling.
- Breadth-First Search (BFS).

### Queue visualization

```text
FRONT                         REAR
  |                             |
  v                             v
+----+----+----+----+
| 10 | 20 | 30 | 40 |
+----+----+----+----+

Dequeue removes 10.
Enqueue adds a new element after 40.
```

### Queue operations

- `enqueue()`: Insert an element at the rear.
- `dequeue()`: Remove an element from the front.
- `peek()`: Read the front element.
- `isEmpty()`: Check whether the queue is empty.
- `size()`: Return the number of elements.

| Operation | Complexity |
|---|---:|
| Enqueue | O(1) |
| Dequeue | O(1) |
| Peek | O(1) |
| isEmpty | O(1) |
| Search | O(n) |

## 3. Queue Implementation

### 3.1 Queue Using Linked List

Maintain two references:

- `front`: First node.
- `rear`: Last node.

```text
FRONT                         REAR
  |                             |
  v                             v
 10 -> 20 -> 30 -> 40 -> null
```

### Java implementation

```java
class LinkedQueue {

    static class Node {
        int data;
        Node next;

        Node(int data) {
            this.data = data;
        }
    }

    private Node front;
    private Node rear;

    public void enqueue(int value) {

        Node newNode = new Node(value);

        if (rear == null) {
            front = rear = newNode;
            return;
        }

        rear.next = newNode;
        rear = newNode;
    }

    public int dequeue() {

        if (front == null) {
            throw new RuntimeException("Queue is Empty");
        }

        int value = front.data;

        front = front.next;

        if (front == null) {
            rear = null;
        }

        return value;
    }

    public int peek() {

        if (front == null) {
            throw new RuntimeException("Queue is Empty");
        }

        return front.data;
    }

    public boolean isEmpty() {
        return front == null;
    }
}
```

**Important:** When removing the last node, both `front` and `rear` must become `null`.

### 3.2 Queue Using Array

A simple linear array queue maintains:

- `front`: Index of the first element.
- `rear`: Index of the last element.

A basic linear queue can waste space after repeated dequeue operations because empty positions at the beginning cannot be reused without shifting or resetting the array.

This problem is solved by a circular queue.

---

## 4. Circular Queue

A **Circular Queue** is a queue in which the last array position connects logically to the first position.

It reuses empty array positions.

### Why do we need a circular queue?

Consider an array with capacity 5:

```text
[10, 20, 30, 40, 50]
```

After removing the first three elements:

```text
[_, _, _, 40, 50]
```

A linear queue may not be able to use the empty positions at the beginning without shifting elements.

A circular queue wraps the rear index back to the beginning.

<LearningViz type_id="ARRAY_QUEUE_FRONT_REAR" initial_values={{"mode":"circular"}} />

### 4.1 Circular Queue Index Calculation

The key formula is:

```java
rear = (rear + 1) % capacity;
```

For capacity 5:

```text
Current rear = 4

Next rear = (4 + 1) % 5
          = 0
```

The rear wraps back to index 0.

### 4.2 Circular Queue Implementation

```java
class CircularQueue {

    private int[] arr;
    private int front;
    private int rear;
    private int size;
    private int capacity;

    public CircularQueue(int capacity) {

        this.capacity = capacity;
        this.arr = new int[capacity];

        front = 0;
        rear = -1;
        size = 0;
    }

    public void enqueue(int value) {

        if (isFull()) {
            throw new RuntimeException("Queue is Full");
        }

        rear = (rear + 1) % capacity;

        arr[rear] = value;

        size++;
    }

    public int dequeue() {

        if (isEmpty()) {
            throw new RuntimeException("Queue is Empty");
        }

        int value = arr[front];

        front = (front + 1) % capacity;

        size--;

        return value;
    }

    public int peek() {

        if (isEmpty()) {
            throw new RuntimeException("Queue is Empty");
        }

        return arr[front];
    }

    public boolean isEmpty() {
        return size == 0;
    }

    public boolean isFull() {
        return size == capacity;
    }

    public int size() {
        return size;
    }
}
```

### 4.3 Circular Queue Complexity

| Operation | Complexity |
|---|---:|
| Enqueue | O(1) |
| Dequeue | O(1) |
| Peek | O(1) |
| isFull | O(1) |
| isEmpty | O(1) |

Space complexity: O(n), where n is the queue capacity.

**Interview tip:** Using a `size` variable makes it easy to distinguish between an empty queue and a full queue when `front` and `rear` can wrap around.

---

## 5. Deque — Double Ended Queue

A **Deque** (pronounced deck) is a data structure that allows insertion and deletion at both ends.

Unlike a normal queue, which inserts at the rear and removes from the front, a deque supports both directions.

### Visualization

```text
FRONT                         REAR
  |                             |
  v                             v
+----+----+----+----+
| 10 | 20 | 30 | 40 |
+----+----+----+----+

Insert Front
Insert Rear
Remove Front
Remove Rear
```

### 5.1 Deque Operations

| Operation | Description |
|---|---|
| addFirst() | Insert at front |
| addLast() | Insert at rear |
| removeFirst() | Remove from front |
| removeLast() | Remove from rear |
| peekFirst() | Read front |
| peekLast() | Read rear |

All these operations are O(1) for Java's `ArrayDeque`, amortized where resizing is needed.

### 5.2 Java Deque Implementation

Java provides the `Deque` interface.

```java
import java.util.ArrayDeque;
import java.util.Deque;

public class DequeExample {

    public static void main(String[] args) {

        Deque<Integer> deque = new ArrayDeque<>();

        deque.addFirst(20);
        deque.addFirst(10);

        deque.addLast(30);
        deque.addLast(40);

        System.out.println(deque);

        System.out.println(deque.peekFirst());
        System.out.println(deque.peekLast());

        deque.removeFirst();
        deque.removeLast();

        System.out.println(deque);
    }
}
```

Output:

```text
[10, 20, 30, 40]
10
40
[20, 30]
```

### 5.3 Stack Using Deque

```java
Deque<Integer> stack = new ArrayDeque<>();

stack.push(10);
stack.push(20);
stack.push(30);

System.out.println(stack.pop());  // 30
System.out.println(stack.peek()); // 20
```

### 5.4 Queue Using Deque

```java
Deque<Integer> queue = new ArrayDeque<>();

queue.offerLast(10);
queue.offerLast(20);
queue.offerLast(30);

System.out.println(queue.pollFirst()); // 10
System.out.println(queue.peekFirst()); // 20
```

### Stack vs Queue vs Deque

| Feature | Stack | Queue | Deque |
|---|---|---|---|
| Principle | LIFO | FIFO | Both |
| Insert | Top | Rear | Both ends |
| Remove | Top | Front | Both ends |
| Main applications | Undo, DFS | Scheduling, BFS | Sliding window, stack/queue |

---

## 6. Monotonic Stack

A **Monotonic Stack** is a stack that maintains elements in a specific sorted order.

It is useful when a problem asks for the next or previous greater or smaller element.

There are two common forms:

1. Monotonically increasing stack.
2. Monotonically decreasing stack.

### 6.1 Monotonically Increasing Stack

Elements are maintained in increasing order from bottom to top.

When a new element arrives, remove elements from the top that are greater than or equal to the new element, if the problem requires a strictly increasing stack.

Example:

```text
Input:  [2, 1, 5, 3, 4]

Process 2:
Stack: [2]

Process 1:
Remove 2
Stack: [1]

Process 5:
Stack: [1, 5]

Process 3:
Remove 5
Stack: [1, 3]

Process 4:
Stack: [1, 3, 4]
```

### 6.2 Monotonically Decreasing Stack

Elements are maintained in decreasing order from bottom to top.

When a new element arrives, remove elements from the top that are smaller than or equal to the new element, if a strictly decreasing stack is required.

### 6.3 When to Use Monotonic Stack?

Use it when the question involves:

- Next greater element.
- Next smaller element.
- Previous greater element.
- Previous smaller element.
- Stock span.
- Largest rectangle in histogram.
- Daily temperatures.
- Trapping rain water (some approaches).

### Key insight

A normal nested-loop approach may take O(n²).

A monotonic stack can often solve these problems in O(n) because every element is pushed once and popped at most once.

---

## 7. Next Greater Element

Given an array, find the next element to the right that is greater than the current element.

### Example

```text
Input:
[4, 5, 2, 10, 8]

Output:
[5, 10, 10, -1, -1]
```

Explanation:

| Element | Next Greater Element |
|---|---|
| 4 | 5 |
| 5 | 10 |
| 2 | 10 |
| 10 | -1 |
| 8 | -1 |

### 7.1 Brute Force Approach

For every element, search all elements to its right.

```java
public int[] nextGreaterElementBrute(int[] arr) {

    int n = arr.length;
    int[] result = new int[n];

    for (int i = 0; i < n; i++) {

        result[i] = -1;

        for (int j = i + 1; j < n; j++) {

            if (arr[j] > arr[i]) {
                result[i] = arr[j];
                break;
            }
        }
    }

    return result;
}
```

Time complexity: O(n²)

Space complexity: O(n) for the result.

### 7.2 Optimized Approach Using Monotonic Stack

```java
import java.util.*;

public int[] nextGreaterElement(int[] arr) {

    int n = arr.length;

    int[] result = new int[n];

    Deque<Integer> stack = new ArrayDeque<>();

    for (int i = n - 1; i >= 0; i--) {

        while (!stack.isEmpty() &&
               stack.peek() <= arr[i]) {

            stack.pop();
        }

        result[i] = stack.isEmpty()
                ? -1
                : stack.peek();

        stack.push(arr[i]);
    }

    return result;
}
```

### Understanding the algorithm

We traverse from right to left because the next greater element must be on the right side.

For every element:

1. Remove smaller or equal elements from the stack.
2. If the stack is empty, no greater element exists.
3. Otherwise, the top element is the next greater element.
4. Push the current element.

Time complexity: O(n)

Auxiliary space: O(n)

**Important:** This implementation stores values. If the problem requires the index of the next greater element, store indices instead.

### 7.3 Next Greater Element Using Indices

```java
public int[] nextGreaterIndices(int[] arr) {

    int n = arr.length;
    int[] result = new int[n];

    Arrays.fill(result, -1);

    Deque<Integer> stack = new ArrayDeque<>();

    for (int i = n - 1; i >= 0; i--) {

        while (!stack.isEmpty() &&
               arr[stack.peek()] <= arr[i]) {

            stack.pop();
        }

        if (!stack.isEmpty()) {
            result[i] = stack.peek();
        }

        stack.push(i);
    }

    return result;
}
```

This returns indices, not values.

---

## 8. Monotonic Queue

A **Monotonic Queue** is a deque that maintains elements in increasing or decreasing order.

It is especially useful for finding maximum or minimum values in a sliding window.

### Example: Sliding Window Maximum

Input:

```text
arr = [1, 3, -1, -3, 5, 3, 6, 7]
k = 3
```

Find the maximum element in every window of size 3.

```text
Window 1: [1, 3, -1]  -> 3

Window 2: [3, -1, -3] -> 3

Window 3: [-1, -3, 5] -> 5

Window 4: [-3, 5, 3] -> 5

Window 5: [5, 3, 6] -> 6

Window 6: [3, 6, 7] -> 7
```

Output:

```text
[3, 3, 5, 5, 6, 7]
```

### 8.1 Optimized Solution Using Deque

Maintain indices in decreasing order of their corresponding array values.

```java
import java.util.*;

public int[] maxSlidingWindow(int[] nums, int k) {

    if (nums == null || k <= 0 || k > nums.length) {
        return new int[0];
    }

    int n = nums.length;

    int[] result = new int[n - k + 1];

    Deque<Integer> deque = new ArrayDeque<>();

    for (int i = 0; i < n; i++) {

        // Remove indices outside the current window.
        while (!deque.isEmpty() &&
               deque.peekFirst() <= i - k) {

            deque.pollFirst();
        }

        // Maintain decreasing order.
        while (!deque.isEmpty() &&
               nums[deque.peekLast()] <= nums[i]) {

            deque.pollLast();
        }

        deque.offerLast(i);

        // Record maximum after the first full window.
        if (i >= k - 1) {
            result[i - k + 1] = nums[deque.peekFirst()];
        }
    }

    return result;
}
```

### 8.2 Why does this work?

The deque stores useful candidate indices.

- The front always contains the maximum for the current window.
- Indices outside the window are removed from the front.
- Smaller elements are removed from the rear because a newer, larger element dominates them for future windows.

Time complexity: O(n)

Space complexity: O(k)

### Monotonic Stack vs Monotonic Queue

| Feature | Monotonic Stack | Monotonic Queue |
|---|---|---|
| Structure | Stack | Deque |
| Insert | Top | Rear |
| Remove | Top | Both ends |
| Typical problems | Next greater element | Sliding window maximum |
| Maintains order | Increasing/decreasing | Increasing/decreasing |
| Complexity | Often O(n) | Often O(n) |

---

## 9. Parentheses Validation

Given a string containing brackets, determine whether the brackets are balanced.

Supported brackets:

- `()`
- `{}`
- `[]`

### Valid examples

```text
()
[]{} 
({[]})
((()))
```

### Invalid examples

```text
(]
([)]
((()
```

### 9.1 Why Use a Stack?

When an opening bracket appears, we need to remember it.

When a closing bracket appears, it must match the most recently opened bracket.

This is exactly LIFO behavior.

### 9.2 Java Implementation

```java
import java.util.*;

public boolean isValid(String s) {

    Deque<Character> stack = new ArrayDeque<>();

    for (char ch : s.toCharArray()) {

        if (ch == '(' || ch == '{' || ch == '[') {

            stack.push(ch);

        } else {

            if (stack.isEmpty()) {
                return false;
            }

            char top = stack.pop();

            if (ch == ')' && top != '(') {
                return false;
            }

            if (ch == '}' && top != '{') {
                return false;
            }

            if (ch == ']' && top != '[') {
                return false;
            }
        }
    }

    return stack.isEmpty();
}
```

Time complexity: O(n)

Space complexity: O(n)

### 9.3 Understanding the execution

Input:

```text
({[]})
```

| Character | Operation | Stack |
|---|---|---|
| `(` | Push | `(` |
| `{` | Push | `({` |
| `[` | Push | `({[` |
| `]` | Pop `[` | `({` |
| `}` | Pop `{` | `(` |
| `)` | Pop `(` | Empty |

The stack is empty at the end, so the string is valid.

### Important edge cases

- Empty string: valid under the usual balanced-brackets definition.
- Only closing brackets: invalid.
- Only opening brackets: invalid.
- Incorrect order: invalid.
- Extra closing bracket: invalid.

If the input can contain characters other than brackets, decide whether to ignore them or reject them based on the problem statement.

---

## 10. Expression Evaluation

Stacks are commonly used to evaluate arithmetic expressions.

Important expression formats:

1. Infix.
2. Prefix.
3. Postfix.

### 10.1 Infix Expression

Operators appear between operands.

```text
A + B
```

Example:

```text
(10 + 5) * 2
```

Humans commonly use infix notation.

### 10.2 Prefix Expression

Operators appear before operands.

```text
+ A B
```

Example:

```text
* + 10 5 2
```

### 10.3 Postfix Expression

Operators appear after operands.

```text
A B +
```

Example:

```text
10 5 + 2 *
```

Result:

```text
30
```

### Comparison

| Notation | Example | Operator Position |
|---|---|---|
| Infix | A + B | Between operands |
| Prefix | + A B | Before operands |
| Postfix | A B + | After operands |

### 10.4 Evaluate Postfix Expression

Algorithm:

1. Read tokens from left to right.
2. If the token is a number, push it.
3. If the token is an operator, pop two operands.
4. Apply the operator.
5. Push the result.
6. At the end, the stack contains the answer.

Example:

```text
Expression: 10 5 + 2 *
```

| Token | Operation | Stack |
|---|---|---|
| 10 | Push | 10 |
| 5 | Push | 10, 5 |
| + | 10 + 5 | 15 |
| 2 | Push | 15, 2 |
| * | 15 * 2 | 30 |

### Java implementation

This version supports integer operands and the operators `+`, `-`, `*`, and `/`. It expects space-separated tokens.

```java
import java.util.*;

public int evaluatePostfix(String expression) {

    Deque<Integer> stack = new ArrayDeque<>();

    String[] tokens = expression.trim().split("\\s+");

    for (String token : tokens) {

        switch (token) {

            case "+":
            case "-":
            case "*":
            case "/":

                if (stack.size() < 2) {
                    throw new IllegalArgumentException(
                        "Invalid expression"
                    );
                }

                int b = stack.pop();
                int a = stack.pop();

                int result;

                switch (token) {
                    case "+":
                        result = a + b;
                        break;

                    case "-":
                        result = a - b;
                        break;

                    case "*":
                        result = a * b;
                        break;

                    default:
                        if (b == 0) {
                            throw new ArithmeticException(
                                "Division by zero"
                            );
                        }

                        result = a / b;
                }

                stack.push(result);
                break;

            default:
                stack.push(Integer.parseInt(token));
        }
    }

    if (stack.size() != 1) {
        throw new IllegalArgumentException(
            "Invalid expression"
        );
    }

    return stack.pop();
}
```

**Important:** Operand order matters.

For subtraction and division:

```text
a - b
a / b
```

Do not reverse the operands.

### 10.5 Infix to Postfix Conversion

Example:

```text
Infix:   A + B * C

Postfix: A B C * +
```

Why?

Multiplication has higher precedence than addition.

### Operator precedence

| Operator | Precedence | Associativity |
|---|---:|---|
| `^` | 3 | Right to left |
| `*`, `/`, `%` | 2 | Left to right |
| `+`, `-` | 1 | Left to right |

Parentheses have special handling.

### Algorithm

1. If the token is an operand, append it to output.
2. If it is `(`, push it.
3. If it is `)`, pop operators until `(` is found.
4. If it is an operator, pop higher-precedence operators from the stack.
5. Push the current operator.
6. At the end, pop all remaining operators.

For right-associative operators such as exponentiation, equal-precedence handling must differ from left-associative operators.

**Interview note:** A complete expression parser must also consider unary operators, multi-digit numbers, whitespace, invalid tokens, and parentheses validation. Do not assume a simple character-by-character implementation handles all of these.

---

## 11. Java Stack and Queue Collections

Java provides several built-in classes and interfaces.

### 11.1 Stack Class

```java
import java.util.Stack;

Stack<Integer> stack = new Stack<>();

stack.push(10);
stack.push(20);
stack.push(30);

System.out.println(stack.peek()); // 30

System.out.println(stack.pop());  // 30

System.out.println(stack.empty());
```

`Stack` is a legacy class that extends `Vector` and has synchronization overhead.

For most new code, prefer `ArrayDeque`.

### 11.2 Recommended Stack Implementation

```java
Deque<Integer> stack = new ArrayDeque<>();

stack.push(10);
stack.push(20);
stack.push(30);

System.out.println(stack.pop());  // 30
System.out.println(stack.peek()); // 20
```

### 11.3 Queue Interface

```java
import java.util.*;

Queue<Integer> queue = new LinkedList<>();

queue.offer(10);
queue.offer(20);
queue.offer(30);

System.out.println(queue.peek()); // 10

System.out.println(queue.poll()); // 10

System.out.println(queue.peek()); // 20
```

### 11.4 ArrayDeque as Queue

```java
Queue<Integer> queue = new ArrayDeque<>();

queue.offer(10);
queue.offer(20);
queue.offer(30);

System.out.println(queue.poll());
```

`ArrayDeque` is generally a good choice for in-memory stack and queue operations.

It does not permit `null` elements and is not thread-safe.

### 11.5 Queue vs BlockingQueue

| Feature | Queue | BlockingQueue |
|---|---|---|
| Purpose | General queue abstraction | Thread-safe producer-consumer coordination |
| Blocking operations | Not required | Supports blocking methods |
| Thread safety | Depends on implementation | Designed for concurrent use |
| Common use | DSA, application logic | Multithreaded task processing |

Example:

```java
import java.util.concurrent.*;

BlockingQueue<String> queue =
        new ArrayBlockingQueue<>(100);

queue.put("TASK-101");

String task = queue.take();
```

- `put()` waits if the queue is full.
- `take()` waits if the queue is empty.

This is useful in producer-consumer systems.

---

## 12. Important Stack and Queue Problems

| Problem | Technique | Time |
|---|---|---:|
| Valid parentheses | Stack | O(n) |
| Next greater element | Monotonic stack | O(n) |
| Next smaller element | Monotonic stack | O(n) |
| Previous greater element | Monotonic stack | O(n) |
| Stock span | Monotonic stack | O(n) |
| Largest rectangle in histogram | Monotonic stack | O(n) |
| Sliding window maximum | Monotonic deque | O(n) |
| Sliding window minimum | Monotonic deque | O(n) |
| Evaluate postfix | Stack | O(n) |
| Infix to postfix | Stack | O(n) |
| Reverse a string | Stack | O(n) |
| Queue using stacks | Two stacks | Amortized O(1) |
| Stack using queues | Queue operations | Depends on approach |
| First non-repeating character in stream | Queue + frequency array/map | O(n) |
| BFS traversal | Queue | O(V + E) |

---

## 13. Queue Using Two Stacks

This is a common interview problem.

A queue follows FIFO, but stacks follow LIFO.

We can implement FIFO behavior using two stacks.

### Approach

- `inputStack`: Receives new elements.
- `outputStack`: Provides elements for removal.

When `outputStack` is empty, transfer all elements from `inputStack` to `outputStack`.

### Java implementation

```java
import java.util.*;

class QueueUsingStacks {

    private Deque<Integer> inputStack =
            new ArrayDeque<>();

    private Deque<Integer> outputStack =
            new ArrayDeque<>();

    public void enqueue(int value) {
        inputStack.push(value);
    }

    public int dequeue() {

        moveElements();

        if (outputStack.isEmpty()) {
            throw new RuntimeException("Queue is Empty");
        }

        return outputStack.pop();
    }

    public int peek() {

        moveElements();

        if (outputStack.isEmpty()) {
            throw new RuntimeException("Queue is Empty");
        }

        return outputStack.peek();
    }

    private void moveElements() {

        if (outputStack.isEmpty()) {

            while (!inputStack.isEmpty()) {
                outputStack.push(inputStack.pop());
            }
        }
    }
}
```

### Complexity

| Operation | Complexity |
|---|---:|
| Enqueue | O(1) |
| Dequeue | O(1) amortized |
| Peek | O(1) amortized |

Why amortized O(1)?

Each element moves from the input stack to the output stack at most once. Therefore, the total transfer cost across many operations is linear in the number of elements processed.

---

## 14. Stack Using Two Queues

Another common interview problem.

The objective is to implement LIFO behavior using FIFO queues.

One approach:

1. Insert the new element into an empty temporary queue.
2. Move all existing elements behind it.
3. Swap the queue references.

```java
import java.util.*;

class StackUsingQueues {

    private Queue<Integer> q1 = new LinkedList<>();
    private Queue<Integer> q2 = new LinkedList<>();

    public void push(int value) {

        q2.offer(value);

        while (!q1.isEmpty()) {
            q2.offer(q1.poll());
        }

        Queue<Integer> temp = q1;
        q1 = q2;
        q2 = temp;
    }

    public int pop() {

        if (q1.isEmpty()) {
            throw new RuntimeException("Stack is Empty");
        }

        return q1.poll();
    }

    public int top() {

        if (q1.isEmpty()) {
            throw new RuntimeException("Stack is Empty");
        }

        return q1.peek();
    }

    public boolean isEmpty() {
        return q1.isEmpty();
    }
}
```

### Complexity

| Operation | Complexity |
|---|---:|
| Push | O(n) |
| Pop | O(1) |
| Top | O(1) |

This is the push-expensive approach. Another valid approach makes pop expensive.

---

## 15. Production and Enterprise Use Cases

### 15.1 Stack — Undo Operations

A UI application can store previous actions in a stack.

```text
User actions:

Create record
Update record
Delete record

Undo:
Restore deleted record
Restore previous record
Remove created record
```

Each operation is pushed onto an undo stack.

### 15.2 Queue — Background Task Processing

A Spring Boot application receives requests and submits work to a processing queue.

```text
API Request
    |
    v
Task Producer
    |
    v
BlockingQueue
    |
    v
Worker Threads
    |
    v
Database / External API
```

Useful for:

- Email sending.
- Report generation.
- File processing.
- Notifications.
- Background calculations.

For distributed, durable task processing, use a message broker such as Kafka or RabbitMQ rather than an in-memory queue.

### 15.3 Kafka vs Java Queue

| Feature | Java Queue | Kafka |
|---|---|---|
| Scope | Usually one process | Distributed |
| Persistence | Usually in-memory | Durable log |
| Multiple consumers | Implementation-dependent | Consumer groups |
| Replay | Not inherent | Supported |
| Scalability | Limited by application | Distributed partitions |
| Typical usage | Local task coordination | Distributed event processing |

### 15.4 BlockingQueue Producer-Consumer Architecture

```text
Producer Threads
       |
       v
+------------------+
| BlockingQueue    |
| Bounded Capacity |
+------------------+
       |
       v
Worker Thread Pool
       |
       v
Business Processing
       |
       v
Database / External APIs
```

Benefits:

- Decouples producers and consumers.
- Controls memory usage through bounded capacity.
- Supports blocking when full or empty.
- Helps coordinate concurrent workers.

**SDE-2 consideration:** A bounded queue needs a deliberate rejection or backpressure policy. An unbounded queue can cause memory exhaustion when producers consistently outpace consumers.

---

## 16. Common Interview Mistakes

1. Confusing LIFO and FIFO.
2. Using `pop()` without checking whether a stack is empty.
3. Forgetting to distinguish queue front and rear.
4. Incorrect circular queue index calculations.
5. Not handling a full circular queue.
6. Using a normal stack when a deque is needed.
7. Popping the wrong element in postfix evaluation.
8. Ignoring operator precedence in expression conversion.
9. Confusing increasing and decreasing monotonic stacks.
10. Removing equal values incorrectly when duplicate handling matters.
11. Storing values instead of indices in sliding-window problems.
12. Forgetting to remove expired indices from the deque.
13. Assuming every Java Queue implementation is thread-safe.
14. Using an unbounded task queue without considering memory pressure.

---

## 17. Interview Questions and Answers

### Q1. What is a stack?

A stack is a linear data structure that follows LIFO. The last inserted element is removed first.

### Q2. What is a queue?

A queue follows FIFO. The first inserted element is removed first.

### Q3. What is stack overflow?

Stack overflow occurs when an insertion is attempted on a stack that has reached its capacity in a bounded implementation.

In recursive programs, `StackOverflowError` can also occur when the call stack exceeds its available capacity.

### Q4. What is stack underflow?

It occurs when attempting to remove an element from an empty stack.

### Q5. Why do we need a circular queue?

It reuses empty array positions and avoids unnecessary shifting of elements.

### Q6. What is a deque?

A double-ended queue supports insertion and deletion at both the front and rear.

### Q7. What is a monotonic stack?

A stack that maintains elements in increasing or decreasing order to efficiently solve next/previous greater or smaller element problems.

### Q8. What is a monotonic queue?

A deque that maintains a monotonic order and is commonly used for sliding-window maximum and minimum problems.

### Q9. What is the complexity of next greater element using a monotonic stack?

O(n), because every element is pushed once and popped at most once.

### Q10. Why do we use a stack for parentheses validation?

Because every closing bracket must match the most recently opened unmatched bracket.

### Q11. What is postfix expression evaluation?

It evaluates expressions where operators follow operands. A stack stores operands until an operator is encountered.

### Q12. What is the difference between Queue and BlockingQueue?

A BlockingQueue supports thread-safe producer-consumer coordination and blocking operations when the queue is full or empty.

### Q13. Why is ArrayDeque preferred over Stack?

ArrayDeque generally has lower overhead and provides efficient stack operations without inheriting the legacy Vector implementation.

### Q14. How can a queue be implemented using stacks?

Use two stacks. Push into the input stack and transfer elements to the output stack when it is empty. The output stack provides FIFO behavior.

### Q15. How can a stack be implemented using queues?

Reorder elements during push or pop so that the newest element is always available at the front.

---

## 18. Quick Revision Cheat Sheet

| Concept | Key Idea | Complexity |
|---|---|---:|
| Stack | LIFO | O(1) push/pop |
| Queue | FIFO | O(1) enqueue/dequeue |
| Circular Queue | Reuse array positions | O(1) operations |
| Deque | Operations at both ends | O(1) amortized |
| Monotonic Stack | Maintain sorted stack order | Often O(n) |
| Monotonic Queue | Maintain sorted deque order | Often O(n) |
| Parentheses Validation | Stack matching | O(n) |
| Postfix Evaluation | Stack of operands | O(n) |
| Next Greater Element | Monotonic stack | O(n) |
| Sliding Window Maximum | Monotonic deque | O(n) |
| Queue Using Stacks | Two-stack transfer | O(1) amortized |
| Stack Using Queues | Reordering elements | O(n) or O(1) per operation depending on approach |

### Java methods to remember

```java
// Stack using Deque
Deque<Integer> stack = new ArrayDeque<>();

stack.push(10);
stack.pop();
stack.peek();
stack.isEmpty();

// Queue
Queue<Integer> queue = new ArrayDeque<>();

queue.offer(10);
queue.poll();
queue.peek();
queue.isEmpty();

// Deque
Deque<Integer> deque = new ArrayDeque<>();

deque.offerFirst(10);
deque.offerLast(20);

deque.pollFirst();
deque.pollLast();

deque.peekFirst();
deque.peekLast();
```

---

## 19. SDE-2 Interview Preparation Checklist

### Fundamentals

- [ ] Understand LIFO and FIFO.
- [ ] Implement stack using arrays.
- [ ] Implement stack using linked lists.
- [ ] Implement queue using linked lists.
- [ ] Understand circular queue.
- [ ] Understand deque.
- [ ] Know Java Stack, Queue, Deque, ArrayDeque and BlockingQueue.

### Must-practice problems

- [ ] Valid Parentheses.
- [ ] Min Stack.
- [ ] Next Greater Element.
- [ ] Next Smaller Element.
- [ ] Previous Greater Element.
- [ ] Previous Smaller Element.
- [ ] Daily Temperatures.
- [ ] Stock Span.
- [ ] Largest Rectangle in Histogram.
- [ ] Sliding Window Maximum.
- [ ] Sliding Window Minimum.
- [ ] Evaluate Postfix Expression.
- [ ] Infix to Postfix Conversion.
- [ ] Queue Using Two Stacks.
- [ ] Stack Using Two Queues.
- [ ] First Non-Repeating Character in a Stream.

### Advanced expectations

- [ ] Explain why monotonic stack reduces O(n²) to O(n).
- [ ] Explain amortized complexity.
- [ ] Identify when to use a stack versus a deque.
- [ ] Handle duplicates correctly in monotonic problems.
- [ ] Use indices for sliding-window problems.
- [ ] Understand producer-consumer architecture.
- [ ] Explain bounded queues and backpressure.
- [ ] Compare in-memory Java queues with Kafka.

**Priority for Java SDE-2 interviews:** Master parentheses validation, next greater element, monotonic stack, sliding-window maximum, expression evaluation, queue using stacks, and producer-consumer patterns. These cover the most important stack and queue techniques.



# 17.5 Hashing — Complete DSA Interview Notes

## 1. Hashing Fundamentals

**Hashing** is a technique used to store and retrieve data efficiently using a key.

A hash function converts a key into an integer called a hash code. This hash code is then used to determine where the key-value pair should be stored in a hash table.

Hashing is commonly used in:

- Fast lookups.
- Duplicate detection.
- Frequency counting.
- Caching.
- Indexing.
- Grouping data.
- Finding pairs and subarrays.

### 1.1 How Hashing Works

Suppose we want to store employee information using employee ID as the key.

```text
Employee ID -> Employee Details

101 -> Employee A
102 -> Employee B
103 -> Employee C
```

A hash function calculates an index from the key.

```text
              Key
               |
               v
          Hash Function
               |
               v
          Hash Code
               |
               v
        Bucket Calculation
               |
               v
          Hash Table
```

Example:

```text
Key = 102

Hash Code = hash(102)

Bucket Index = hashCode % capacity
```

The exact bucket calculation in Java's HashMap is more sophisticated than a simple modulo operation.

### 1.2 Why Hashing Is Important

Consider searching for an employee ID in a list of one million employees.

**Without hashing:**

- Search elements one by one.
- Time complexity: O(n).

**With hashing:**

- Calculate the hash.
- Locate the bucket.
- Find the matching key.

Average lookup complexity: O(1).

| Operation | Array/List | HashMap Average |
|---|---:|---:|
| Search | O(n) | O(1) |
| Insert | O(1) at end, excluding resizing | O(1) |
| Delete by value/key | O(n) | O(1) |

HashMap's O(1) is an average-case expectation, not a guarantee for every operation.

---

## 2. HashMap Internals in Java

`HashMap` is one of the most important Java collections for interviews.

It stores data as key-value pairs.

```java
Map<Integer, String> employees = new HashMap<>();

employees.put(101, "Amit");
employees.put(102, "Rahul");
employees.put(103, "Sumit");

System.out.println(employees.get(102));
```

Output:

```text
Rahul
```

### 2.1 Internal Data Structure

Java HashMap uses:

- An array of buckets.
- Hash codes.
- Linked lists for handling bucket collisions.
- Red-black trees for certain heavily populated buckets.

Conceptually:

```text
HashMap
   |
   v
Bucket Array
   |
   +---- Bucket 0 -> Node -> Node
   |
   +---- Bucket 1 -> Node
   |
   +---- Bucket 2 -> null
   |
   +---- Bucket 3 -> Node -> Node -> Node
   |
   +---- Bucket 4 -> null
```

Each node conceptually contains:

```java
static class Node<K, V> {

    final int hash;
    final K key;

    V value;

    Node<K, V> next;
}
```

The actual implementation is managed internally by Java.

### 2.2 How HashMap Stores Data

When we execute:

```java
map.put("employee101", "Amit");
```

The following steps happen conceptually:

1. Java calculates the key's hash code.
2. HashMap spreads the hash bits.
3. It calculates the bucket index.
4. It checks whether the bucket is empty.
5. If empty, it inserts the new node.
6. If occupied, it checks for an existing matching key.
7. If the key already exists, its value is updated.
8. Otherwise, a collision-handling mechanism stores the new entry.

### 2.3 Hash Function and Bucket Index

Java uses a hash-spreading operation conceptually similar to:

```java
static int hash(Object key) {

    int h = key.hashCode();

    return h ^ (h >>> 16);
}
```

For a non-null key, this mixes higher-order bits into lower-order bits.

The bucket index is calculated approximately as:

```java
index = (capacity - 1) & hash;
```

This works because HashMap capacities are powers of two.

Example:

```text
Capacity = 16

Mask = 16 - 1
     = 15

Index = 15 & hash
```

This is not the same as directly using `hash % capacity`, although it serves the bucket-selection purpose.

### 2.4 HashMap Internal Flow

```text
map.put(key, value)
        |
        v
   key.hashCode()
        |
        v
    Hash Spreading
        |
        v
   Calculate Index
        |
        v
   Check Bucket
        |
        +----------------------+
        |                      |
      Empty                 Occupied
        |                      |
        v                      v
    Insert Node          Compare Keys
                               |
                       +-------+-------+
                       |               |
                    Same Key        Different Key
                       |               |
                       v               v
                 Update Value      Handle Collision
```

### 2.5 HashMap Lookup

When we execute:

```java
map.get("employee101");
```

Java:

1. Calculates the hash of the key.
2. Finds the corresponding bucket.
3. Checks the first node.
4. Compares the hash and key equality.
5. Traverses the linked list or tree if necessary.
6. Returns the associated value.

**Important:** HashMap uses both `hashCode()` and `equals()` to identify keys.

A matching hash code does not mean two keys are equal.

---

## 3. Collision Handling

A **Hash Collision** occurs when two different keys map to the same bucket.

Example:

```text
Key A -> Bucket 5
Key B -> Bucket 5
Key C -> Bucket 5
```

Even if keys are different, their bucket index may be the same.

### 3.1 Separate Chaining

Java HashMap uses separate chaining.

Multiple entries can be stored in the same bucket using a linked structure.

```text
Bucket 0 -> null

Bucket 1 -> Node A -> Node B -> Node C

Bucket 2 -> Node D

Bucket 3 -> null
```

Each node stores its own key, value, hash, and reference to the next node.

### 3.2 Collision Example

```java
Map<Integer, String> map = new HashMap<>();

map.put(1, "A");
map.put(17, "B");
map.put(33, "C");
```

Assuming a bucket capacity of 16 and these keys' hashes map directly to the same bucket:

```text
1  % 16 = 1
17 % 16 = 1
33 % 16 = 1
```

Conceptually:

```text
Bucket 1

[1, A] -> [17, B] -> [33, C]
```

Java's actual bucket calculation uses hash spreading and bit masking, so the modulo example is only an illustration.

### 3.3 Treeification

In modern Java HashMap implementations, a heavily populated bucket can be converted from a linked list into a red-black tree.

This improves lookup performance in collision-heavy buckets.

Important implementation details for Java 8 and later:

| Constant | Value |
|---|---:|
| Default initial capacity | 16 |
| Default load factor | 0.75 |
| Resize threshold at capacity 16 | 12 |
| Treeification threshold | 8 |
| Minimum capacity for treeification | 64 |
| Untreeification threshold | 6 |

These are implementation details, not guarantees of the `Map` interface.

Treeification is subject to conditions. For example, when the table is smaller than the minimum treeification capacity, HashMap generally resizes instead of treeifying.

### 3.4 Linked List vs Red-Black Tree

| Structure | Average Lookup | Worst-case Lookup |
|---|---:|---:|
| Linked List | O(n) | O(n) |
| Balanced Red-Black Tree | O(log n) | O(log n) |

HashMap's overall expected lookup is O(1) under a good hash distribution.

Tree bins improve behavior in collision-heavy buckets, although exact performance can also depend on key comparison and implementation details.

---

## 4. Load Factor and Resizing

The **Load Factor** controls how full the HashMap can become before resizing.

Formula:

\[
LoadFactor = \frac{NumberOfEntries}{Capacity}
\]

Default load factor:

\[
0.75
\]

Suppose:

```text
Initial Capacity = 16
Load Factor = 0.75
```

Resize threshold:

\[
16 \times 0.75 = 12
\]

When the number of entries exceeds the threshold, HashMap resizes its bucket array.

### 4.1 Resizing Process

Conceptually:

```text
Before:

Capacity = 16

[0] -> Node
[1] -> Node -> Node
[2] -> null
...
[15] -> Node

After resize:

Capacity = 32

[0] -> Node
[1] -> Node
[2] -> Node
...
[31] -> Node
```

Entries are redistributed according to the new capacity.

Java 8+ HashMap uses an optimized redistribution process rather than always recalculating every hash from scratch.

### 4.2 Why Resizing Is Expensive

During resizing:

- A new bucket array is allocated.
- Existing entries are redistributed.
- References are updated.

A resize operation can take O(n) time.

However, insertions are O(1) on average over a sequence of operations because resizing does not happen on every insertion.

This is an example of **amortized complexity**.

### 4.3 Initial Capacity Optimization

If we know approximately how many entries will be stored, we can initialize the HashMap with an appropriate capacity to reduce resizing.

```java
Map<Integer, String> map = new HashMap<>(1000);
```

This constructor requests an initial capacity, but the internal table is lazily allocated and rounded to an appropriate power of two when needed.

For performance-sensitive code, account for the load factor when estimating capacity.

---

## 5. equals() and hashCode() Contract

This is one of the most important Java interview topics.

Java HashMap uses:

- `hashCode()` to identify the bucket.
- `equals()` to identify the actual key.

### 5.1 Contract

The important rules are:

1. If two objects are equal according to `equals()`, they must have the same hash code.
2. Two objects with the same hash code do not have to be equal.
3. If an object's equality-relevant fields change, its hash code must remain consistent with its equality behavior while it is used as a key.

### 5.2 Custom Key Example

```java
import java.util.Objects;

class Employee {

    private final int id;
    private final String name;

    Employee(int id, String name) {
        this.id = id;
        this.name = name;
    }

    @Override
    public boolean equals(Object obj) {

        if (this == obj) {
            return true;
        }

        if (!(obj instanceof Employee)) {
            return false;
        }

        Employee other = (Employee) obj;

        return id == other.id &&
               Objects.equals(name, other.name);
    }

    @Override
    public int hashCode() {
        return Objects.hash(id, name);
    }
}
```

Usage:

```java
Map<Employee, String> map = new HashMap<>();

Employee e1 = new Employee(101, "Amit");
Employee e2 = new Employee(101, "Amit");

map.put(e1, "Developer");

System.out.println(map.get(e2));
```

Output:

```text
Developer
```

Although `e1` and `e2` are different object references, they are logically equal.

### 5.3 What Happens If We Override Only equals()?

If `hashCode()` is not overridden consistently, two logically equal objects may map to different buckets.

HashMap might fail to find the existing entry using the second object.

**Interview answer:** Whenever we override `equals()`, we should also override `hashCode()` to maintain the contract.

### 5.4 Mutable HashMap Keys

Avoid modifying fields used in `equals()` or `hashCode()` after inserting an object into a HashMap.

Example of a risky key:

```java
class EmployeeKey {

    int id;

    EmployeeKey(int id) {
        this.id = id;
    }

    @Override
    public int hashCode() {
        return Integer.hashCode(id);
    }

    @Override
    public boolean equals(Object obj) {

        return obj instanceof EmployeeKey &&
               ((EmployeeKey) obj).id == id;
    }
}
```

If `id` changes after insertion, a later lookup may search a different bucket.

**Best practice:** Prefer immutable key objects.

---

## 6. HashSet

A **HashSet** stores unique elements.

It does not allow duplicate elements according to `equals()` and `hashCode()`.

### 6.1 Basic Example

```java
Set<Integer> set = new HashSet<>();

set.add(10);
set.add(20);
set.add(30);
set.add(10);

System.out.println(set);
```

The value `10` is stored only once.

The iteration order is not guaranteed.

### 6.2 Internal Working

Java HashSet is internally backed by a HashMap.

Conceptually:

```java
public class HashSet<E> {

    private transient HashMap<E, Object> map;

    private static final Object PRESENT = new Object();

    public boolean add(E value) {
        return map.put(value, PRESENT) == null;
    }
}
```

This is a simplified representation of the implementation.

Each set element is stored as a HashMap key, with a shared dummy object as its value.

### 6.3 HashSet Operations

| Operation | Average Complexity |
|---|---:|
| add() | O(1) |
| remove() | O(1) |
| contains() | O(1) |
| size() | O(1) |
| Iteration | O(n) |

### 6.4 HashSet vs HashMap

| Feature | HashSet | HashMap |
|---|---|---|
| Stores | Unique values | Key-value pairs |
| Duplicate keys | Not applicable | Not allowed |
| Duplicate values | Not applicable | Allowed |
| Internal implementation | HashMap | Hash table |
| Main usage | Uniqueness and membership | Lookup and mapping |

### 6.5 Other Set Implementations

| Collection | Ordering | Average Lookup |
|---|---|---:|
| HashSet | No guaranteed order | O(1) |
| LinkedHashSet | Insertion order | O(1) |
| TreeSet | Sorted order | O(log n) |

Use HashSet when you need fast membership checking without requiring a particular iteration order.

---

## 7. Frequency Maps

A frequency map stores how many times each element occurs.

This is one of the most common hashing patterns in DSA.

### Example

Input:

```text
[1, 2, 2, 3, 1, 1, 4]
```

Frequency map:

```text
1 -> 3
2 -> 2
3 -> 1
4 -> 1
```

### 7.1 Using HashMap

```java
public Map<Integer, Integer> frequency(int[] arr) {

    Map<Integer, Integer> map = new HashMap<>();

    for (int num : arr) {

        map.put(
            num,
            map.getOrDefault(num, 0) + 1
        );
    }

    return map;
}
```

### 7.2 Using merge()

A shorter implementation:

```java
Map<Integer, Integer> frequency = new HashMap<>();

for (int num : arr) {
    frequency.merge(num, 1, Integer::sum);
}
```

### 7.3 Character Frequency

```java
public Map<Character, Integer> charFrequency(String str) {

    Map<Character, Integer> map = new HashMap<>();

    for (char ch : str.toCharArray()) {
        map.put(ch, map.getOrDefault(ch, 0) + 1);
    }

    return map;
}
```

Example:

```text
Input: "banana"

b -> 1
a -> 3
n -> 2
```

### 7.4 When to Use Frequency Maps?

- Find duplicates.
- Find first non-repeating character.
- Check anagrams.
- Count word occurrences.
- Find majority elements.
- Count pairs with a particular sum.
- Compare two arrays.
- Group similar strings.

Time complexity: O(n) expected.

Space complexity: O(k), where k is the number of distinct elements.

---

## 8. Two Sum Problem

Given an array and a target, find two numbers whose sum equals the target.

### Example

```text
Input:

arr = [2, 7, 11, 15]
target = 9

Output:

[0, 1]
```

Because:

\[
2 + 7 = 9
\]

### 8.1 Brute Force Approach

Check every pair.

```java
public int[] twoSumBrute(int[] nums, int target) {

    for (int i = 0; i < nums.length; i++) {

        for (int j = i + 1; j < nums.length; j++) {

            if (nums[i] + nums[j] == target) {
                return new int[]{i, j};
            }
        }
    }

    return new int[]{-1, -1};
}
```

Complexity:

- Time: O(n²)
- Space: O(1)

### 8.2 Optimized Approach Using HashMap

Instead of checking every pair, store previously visited numbers.

For each number:

\[
Required = Target - CurrentNumber
\]

Check whether the required number already exists in the map.

```java
public int[] twoSum(int[] nums, int target) {

    Map<Integer, Integer> map = new HashMap<>();

    for (int i = 0; i < nums.length; i++) {

        int complement = target - nums[i];

        if (map.containsKey(complement)) {
            return new int[]{
                map.get(complement),
                i
            };
        }

        map.put(nums[i], i);
    }

    return new int[]{-1, -1};
}
```

### Step-by-step execution

```text
Array = [2, 7, 11, 15]
Target = 9
```

| Current | Complement | Map Before | Action |
|---|---:|---|---|
| 2 | 7 | {} | Store 2 -> 0 |
| 7 | 2 | {2=0} | Found complement |
| 11 | -2 | Not processed | Stop |
| 15 | -6 | Not processed | Stop |

Output:

```text
[0, 1]
```

Complexity:

- Time: O(n) expected.
- Space: O(n).

**Important:** We check for the complement before inserting the current value. This prevents using the same array element twice.

### 8.3 Common Variations

- Return indices.
- Return values.
- Return all unique pairs.
- Find whether a pair exists.
- Two Sum in a sorted array.
- Three Sum.
- Four Sum.
- Count pairs with a given sum.

For a sorted array, the two-pointer approach can solve Two Sum in O(n) time and O(1) auxiliary space.

---

## 9. Group Anagrams

Two strings are anagrams if they contain the same characters with the same frequencies, regardless of order.

Examples:

```text
listen
silent

eat
tea
ate
```

### Problem

Group strings that are anagrams of each other.

Input:

```text
["eat", "tea", "tan", "ate", "nat", "bat"]
```

Possible output:

```text
[
  ["eat", "tea", "ate"],
  ["tan", "nat"],
  ["bat"]
]
```

The order of groups is not important.

### 9.1 Approach 1: Sorting as the Key

Sort each word's characters.

```text
eat -> aet
tea -> aet
ate -> aet

tan -> ant
nat -> ant

bat -> abt
```

Words with the same sorted representation belong to the same group.

### Java implementation

```java
import java.util.*;

public List<List<String>> groupAnagrams(String[] strs) {

    Map<String, List<String>> map = new HashMap<>();

    for (String str : strs) {

        char[] chars = str.toCharArray();

        Arrays.sort(chars);

        String key = new String(chars);

        map.computeIfAbsent(
            key,
            k -> new ArrayList<>()
        ).add(str);
    }

    return new ArrayList<>(map.values());
}
```

### Complexity

Let:

- n = number of strings.
- k = maximum length of a string.

Sorting each string costs O(k log k).

Total time:

\[
O(n \times k \log k)
\]

Space: O(n × k) for the stored keys and grouped strings, excluding input storage.

### 9.2 Approach 2: Character Frequency as the Key

For lowercase English letters, use an array of size 26.

```java
public List<List<String>> groupAnagrams(String[] strs) {

    Map<String, List<String>> map = new HashMap<>();

    for (String str : strs) {

        int[] count = new int[26];

        for (char ch : str.toCharArray()) {
            count[ch - 'a']++;
        }

        StringBuilder key = new StringBuilder();

        for (int value : count) {
            key.append('#').append(value);
        }

        map.computeIfAbsent(
            key.toString(),
            k -> new ArrayList<>()
        ).add(str);
    }

    return new ArrayList<>(map.values());
}
```

Time complexity:

\[
O(n \times k)
\]

The frequency approach is more efficient for long strings over a fixed lowercase alphabet.

**Important:** This implementation assumes lowercase English letters `a` to `z`. For Unicode or arbitrary character sets, use an appropriate character-frequency representation.

### Comparison

| Approach | Time | Suitable For |
|---|---:|---|
| Sorting | O(n × k log k) | General character sets |
| Frequency counting | O(n × k) | Fixed alphabet |

---

## 10. Subarray Sum Equals K

This is one of the most important hashing interview problems.

### Problem

Given an integer array and an integer `k`, find the number of continuous subarrays whose sum equals `k`.

Example:

```text
Input:

nums = [1, 1, 1]
k = 2

Output:

2
```

Valid subarrays:

```text
[1, 1] -> sum 2
[1, 1] -> sum 2
```

### 10.1 Brute Force Approach

Generate all possible subarrays and calculate their sums.

```java
public int subarraySumBrute(int[] nums, int k) {

    int count = 0;

    for (int i = 0; i < nums.length; i++) {

        int sum = 0;

        for (int j = i; j < nums.length; j++) {

            sum += nums[j];

            if (sum == k) {
                count++;
            }
        }
    }

    return count;
}
```

Time complexity: O(n²)

Space complexity: O(1).

### 10.2 Optimized Approach: Prefix Sum + HashMap

A prefix sum represents the sum of elements from the beginning of the array up to the current index.

Definition:

\[
PrefixSum[i] = nums[0] + nums[1] + \cdots + nums[i]
\]

The sum of a subarray from index `j + 1` to `i` is:

\[
PrefixSum[i] - PrefixSum[j]
\]

We need:

\[
PrefixSum[i] - PrefixSum[j] = k
\]

Rearranging:

\[
PrefixSum[j] = PrefixSum[i] - k
\]

Therefore, while traversing the array, we check how many times the prefix sum `currentSum - k` has occurred.

### 10.3 Java Implementation

```java
public int subarraySum(int[] nums, int k) {

    Map<Integer, Integer> prefixMap = new HashMap<>();

    prefixMap.put(0, 1);

    int prefixSum = 0;
    int count = 0;

    for (int num : nums) {

        prefixSum += num;

        int required = prefixSum - k;

        count += prefixMap.getOrDefault(required, 0);

        prefixMap.put(
            prefixSum,
            prefixMap.getOrDefault(prefixSum, 0) + 1
        );
    }

    return count;
}
```

### 10.4 Step-by-Step Execution

Input:

```text
nums = [1, 2, 3]
k = 3
```

Initially:

```text
prefixMap = {0=1}
prefixSum = 0
count = 0
```

| Number | Prefix Sum | Required Prefix | Count Added | Total Count |
|---|---:|---:|---:|---:|
| 1 | 1 | -2 | 0 | 0 |
| 2 | 3 | 0 | 1 | 1 |
| 3 | 6 | 3 | 1 | 2 |

Output:

```text
2
```

Valid subarrays:

```text
[1, 2]
[3]
```

### 10.5 Why Initialize the Map With `{0: 1}`?

It handles subarrays that start from index 0.

Example:

```text
nums = [3]
k = 3
```

Current prefix sum = 3.

Required prefix sum:

```text
3 - 3 = 0
```

The initial entry `{0=1}` allows the algorithm to count the subarray `[3]`.

### 10.6 Why Is HashMap Needed?

The map stores how many times each prefix sum has occurred.

If a particular prefix sum appears multiple times, every occurrence can represent a different starting position for a valid subarray.

### Complexity

- Time: O(n) expected.
- Space: O(n).

**Important:** Use `long` for prefix sums and counts if the input size or element magnitudes can cause integer overflow. The return type may also need to be `long`.

### 10.7 Why Sliding Window Is Not Always Suitable

For arrays containing only non-negative numbers, some subarray-sum problems can be solved using sliding windows.

But when negative numbers are allowed, increasing the window does not necessarily increase the sum, and shrinking it does not necessarily decrease the sum.

Prefix sum + HashMap works with positive, negative, and zero values.

---

## 11. Longest Consecutive Sequence

### Problem

Given an unsorted array, find the length of the longest sequence of consecutive integers.

Example:

```text
Input:

[100, 4, 200, 1, 3, 2]

Output:

4
```

The longest consecutive sequence is:

```text
1, 2, 3, 4
```

### 11.1 Brute Force

For every element, repeatedly search for the next consecutive number.

This can take O(n²).

### 11.2 Optimized Approach Using HashSet

Store all elements in a HashSet.

Only start counting when the current number is the beginning of a sequence.

A number is a sequence start when:

```java
!set.contains(num - 1)
```

Then keep checking:

```java
set.contains(num + 1)
```

### Java implementation

```java
public int longestConsecutive(int[] nums) {

    Set<Integer> set = new HashSet<>();

    for (int num : nums) {
        set.add(num);
    }

    int longest = 0;

    for (int num : set) {

        if (!set.contains(num - 1)) {

            int current = num;
            int length = 1;

            while (set.contains(current + 1)) {

                current++;
                length++;
            }

            longest = Math.max(longest, length);
        }
    }

    return longest;
}
```

### 11.3 Understanding the Algorithm

Input:

```text
[100, 4, 200, 1, 3, 2]
```

HashSet:

```text
{100, 4, 200, 1, 3, 2}
```

Check each number:

- 100: No 99, so sequence starts at 100. Length = 1.
- 4: 3 exists, so it is not a sequence start.
- 200: No 199, so sequence starts at 200. Length = 1.
- 1: No 0, so start sequence.
- 1, 2, 3, 4 are present. Length = 4.

Result:

```text
4
```

### Complexity

- Time: O(n) expected.
- Space: O(n).

Although there is a nested-looking `while` loop, each sequence is expanded only from its starting number. Elements are not repeatedly traversed as sequence starts.

**Interview tip:** Explain why checking `num - 1` avoids repeatedly calculating the same sequence.

For robust handling of integer boundary values, avoid overflow when checking `num - 1` and `current + 1`, for example by using `long` for the sequence calculations.

---

## 12. Duplicate Detection

Hashing is one of the easiest ways to detect duplicates.

### Problem

Given an array, determine whether any element appears more than once.

Example:

```text
Input:

[1, 2, 3, 1]

Output:

true
```

Because `1` appears twice.

### 12.1 Brute Force

```java
public boolean containsDuplicateBrute(int[] nums) {

    for (int i = 0; i < nums.length; i++) {

        for (int j = i + 1; j < nums.length; j++) {

            if (nums[i] == nums[j]) {
                return true;
            }
        }
    }

    return false;
}
```

Time: O(n²)

Space: O(1)

### 12.2 Optimized Approach Using HashSet

```java
public boolean containsDuplicate(int[] nums) {

    Set<Integer> set = new HashSet<>();

    for (int num : nums) {

        if (!set.add(num)) {
            return true;
        }
    }

    return false;
}
```

`HashSet.add()` returns:

- `true` when the element is inserted.
- `false` when the element already exists.

Time: O(n) expected.

Space: O(n).

### 12.3 Find All Duplicate Values

```java
public Set<Integer> findDuplicates(int[] nums) {

    Set<Integer> seen = new HashSet<>();
    Set<Integer> duplicates = new HashSet<>();

    for (int num : nums) {

        if (!seen.add(num)) {
            duplicates.add(num);
        }
    }

    return duplicates;
}
```

Example:

```text
Input: [1, 2, 3, 2, 4, 1, 1]

Output: [1, 2]
```

### 12.4 Find the First Duplicate

```java
public Integer firstDuplicate(int[] nums) {

    Set<Integer> seen = new HashSet<>();

    for (int num : nums) {

        if (!seen.add(num)) {
            return num;
        }
    }

    return null;
}
```

This returns the first duplicate encountered during the left-to-right traversal.

### 12.5 Find Elements Appearing More Than Once

Use a frequency map:

```java
public Map<Integer, Integer> findDuplicateCounts(int[] nums) {

    Map<Integer, Integer> frequency = new HashMap<>();

    for (int num : nums) {
        frequency.merge(num, 1, Integer::sum);
    }

    Map<Integer, Integer> result = new HashMap<>();

    for (Map.Entry<Integer, Integer> entry :
            frequency.entrySet()) {

        if (entry.getValue() > 1) {
            result.put(entry.getKey(), entry.getValue());
        }
    }

    return result;
}
```

Example:

```text
Input:
[1, 2, 2, 3, 1, 1]

Output:
1 -> 3
2 -> 2
```

---

## 13. Important Hashing Patterns

These patterns are extremely useful for solving unseen DSA problems.

### Pattern 1: Lookup Using HashMap

Use when you need to find whether a complement or previously seen element exists.

Example:
- Two Sum.
- Pair with target difference.
- Find matching IDs.

```java
if (map.containsKey(requiredValue)) {
    // Process matching element
}
```

### Pattern 2: Frequency Counting

Use when you need occurrence counts.

Example:
- Anagrams.
- Duplicate elements.
- Majority element.
- Character frequency.

```java
map.put(value, map.getOrDefault(value, 0) + 1);
```

### Pattern 3: Prefix Sum + HashMap

Use for continuous subarray problems.

Example:
- Subarray sum equals K.
- Count subarrays with a particular sum.
- Longest subarray with a target sum.

```java
prefixSum += num;

int required = prefixSum - k;

count += map.getOrDefault(required, 0);

map.merge(prefixSum, 1, Integer::sum);
```

### Pattern 4: HashSet Membership

Use when you need to check existence or uniqueness.

Example:
- Duplicate detection.
- Longest consecutive sequence.
- Intersection of arrays.

```java
if (set.contains(value)) {
    // Element already exists
}
```

### Pattern 5: Grouping Using Computed Keys

Use when multiple elements belong to the same category.

Example:
- Group anagrams.
- Group employees by department.
- Group records by normalized identifier.

```java
map.computeIfAbsent(
    key,
    k -> new ArrayList<>()
).add(value);
```

---

## 14. HashMap vs ConcurrentHashMap

This is an important Java backend interview topic.

| Feature | HashMap | ConcurrentHashMap |
|---|---|---|
| Thread safety | No | Yes, for supported concurrent operations |
| Null key | One allowed | Not allowed |
| Null values | Allowed | Not allowed |
| Concurrent reads/writes | Not safe without coordination | Designed for concurrent access |
| Iterators | Fail-fast, best effort | Weakly consistent |
| Typical use | Single-threaded or externally synchronized | Concurrent applications |

### 14.1 HashMap Example

```java
Map<String, Integer> map = new HashMap<>();

map.put("A", 10);
map.put("B", 20);
```

Do not share a mutable HashMap across multiple threads without proper synchronization.

### 14.2 ConcurrentHashMap Example

```java
import java.util.concurrent.ConcurrentHashMap;

Map<String, Integer> map =
        new ConcurrentHashMap<>();

map.put("A", 10);
map.put("B", 20);

map.merge("A", 1, Integer::sum);
```

### 14.3 Atomic Frequency Counting

For concurrent counting:

```java
ConcurrentHashMap<String, Integer> frequency =
        new ConcurrentHashMap<>();

frequency.merge("LOGIN", 1, Integer::sum);
```

This is safer than performing separate `get()` and `put()` operations.

For high-throughput metrics counters, `LongAdder` can be more efficient under contention.

```java
ConcurrentHashMap<String, LongAdder> counters =
        new ConcurrentHashMap<>();

counters.computeIfAbsent(
    "API_REQUEST",
    key -> new LongAdder()
).increment();
```

### 14.4 How ConcurrentHashMap Works

In modern Java implementations:

- Reads are generally non-blocking.
- Updates use a combination of CAS and synchronization at the bucket level.
- Multiple threads can update different buckets concurrently.
- Tree bins are supported for heavily collided buckets.

**Interview point:** ConcurrentHashMap does not simply lock the entire map for every operation.

---

## 15. Time Complexity Summary

| Operation | HashMap / HashSet Average | Worst-case Considerations |
|---|---:|---|
| Insert | O(1) | O(n) in pathological collision scenarios |
| Search | O(1) | O(n) in pathological collision scenarios |
| Delete | O(1) | O(n) in pathological collision scenarios |
| Frequency count | O(n) total expected | Depends on hash distribution |
| Two Sum | O(n) expected | O(n²) pathological |
| Group Anagrams | O(n × k log k) with sorting | Depends on hashing and key comparison |
| Subarray Sum K | O(n) expected | O(n²) pathological |
| Longest Consecutive | O(n) expected | O(n²) pathological |
| Duplicate Detection | O(n) expected | O(n²) pathological |

For interview answers, state expected average-case complexity and mention relevant worst-case behavior where appropriate.

---

## 16. Common Mistakes in Hashing Problems

1. Assuming HashMap always guarantees O(1).
2. Forgetting to override `hashCode()` when overriding `equals()`.
3. Modifying mutable key fields after inserting into HashMap.
4. Assuming HashMap maintains insertion order.
5. Using HashMap when only uniqueness checking is needed.
6. Forgetting to initialize prefix sum map with `{0: 1}`.
7. Updating prefix frequency before checking the required prefix.
8. Using sliding window for subarray sum with arbitrary negative values.
9. Forgetting that group-anagram output order is not guaranteed.
10. Assuming HashSet permits duplicates.
11. Using an `int` for prefix sums when overflow is possible.
12. Forgetting to check the complement before inserting the current element in Two Sum.
13. Using a shared HashMap concurrently without synchronization.
14. Comparing objects with `==` when logical equality requires `equals()`.

---

## 17. Interview Questions and Answers

### Q1. What is hashing?

Hashing converts a key into a hash code, which helps locate data efficiently in a hash table.

### Q2. How does HashMap work internally?

HashMap calculates the key's hash, determines a bucket index, and stores the key-value entry in that bucket. Collisions are handled using linked structures and, in suitable conditions, red-black trees.

### Q3. What is a hash collision?

A collision occurs when different keys map to the same bucket.

### Q4. How does Java HashMap handle collisions?

It uses separate chaining. Entries in a bucket are linked together, and heavily populated buckets can be converted into red-black trees.

### Q5. What is the default load factor of HashMap?

The default load factor is 0.75.

### Q6. What happens when HashMap reaches its resize threshold?

It expands its internal table and redistributes entries into the new bucket array.

### Q7. Why should equals() and hashCode() be overridden together?

Equal objects must have equal hash codes. If the contract is broken, HashMap and HashSet may fail to locate logically equal objects correctly.

### Q8. Can HashMap have duplicate keys?

No. Inserting an existing key updates its associated value.

### Q9. Can HashMap have duplicate values?

Yes. Multiple keys can map to the same value.

### Q10. What is HashSet internally?

HashSet uses a HashMap internally. Set elements become map keys, with a shared dummy value.

### Q11. What is the difference between HashMap and HashSet?

HashMap stores key-value pairs, whereas HashSet stores unique values.

### Q12. How do you solve Two Sum efficiently?

Use a HashMap to store previously visited values and their indices. For each element, check whether its complement exists.

### Q13. How do you group anagrams?

Use a canonical key for each word, such as its sorted characters or character-frequency representation. Group words sharing the same key.

### Q14. How do you solve Subarray Sum Equals K?

Use prefix sums and a HashMap containing the frequency of previously seen prefix sums.

### Q15. Why is `{0: 1}` initialized in the prefix sum map?

It allows the algorithm to count subarrays starting at index zero.

### Q16. How do you find the longest consecutive sequence in O(n)?

Insert all numbers into a HashSet. Start counting only when the previous consecutive number is absent.

### Q17. How do you detect duplicates efficiently?

Insert elements into a HashSet. If `add()` returns false, the element has already appeared.

### Q18. What is the difference between HashMap and ConcurrentHashMap?

HashMap is not thread-safe. ConcurrentHashMap supports concurrent access through internal synchronization and CAS-based techniques.

### Q19. Does HashMap maintain insertion order?

No. Use LinkedHashMap when insertion order must be maintained.

### Q20. Can HashMap store null?

Yes. It supports one null key and multiple null values. ConcurrentHashMap does not permit null keys or values.

---

## 18. Enterprise and Backend Engineering Scenarios

### Scenario 1: Employee Lookup

A Spring Boot service needs to map employee IDs to employee details.

```java
Map<Long, Employee> employeeCache = new HashMap<>();

employeeCache.put(101L, employee);
```

Lookup is O(1) on average.

For a shared cache across multiple application instances, use a distributed caching solution such as Redis rather than a local HashMap.

### Scenario 2: Kafka Event Frequency

Suppose we need to count the number of events by event type.

```java
Map<String, Integer> eventCount = new HashMap<>();

for (String eventType : eventTypes) {
    eventCount.merge(eventType, 1, Integer::sum);
}
```

For parallel consumers or shared concurrent counters, use appropriate concurrency control rather than an ordinary HashMap.

### Scenario 3: Duplicate Compliance Control Detection

Suppose an incoming request contains compliance control IDs.

```java
Set<String> uniqueControls = new HashSet<>();

for (String controlId : controlIds) {

    if (!uniqueControls.add(controlId)) {
        System.out.println(
            "Duplicate control: " + controlId
        );
    }
}
```

This avoids repeatedly scanning the list.

### Scenario 4: Grouping Network Devices

Group network devices by region.

```java
Map<String, List<Device>> devicesByRegion =
        new HashMap<>();

for (Device device : devices) {

    devicesByRegion.computeIfAbsent(
        device.getRegion(),
        key -> new ArrayList<>()
    ).add(device);
}
```

### Scenario 5: API Idempotency

A service receives a request containing an idempotency key.

A map can be used in a simplified local implementation to check whether a request has already been processed.

```text
Idempotency Key
       |
       v
    HashMap
       |
       +---- Exists ----> Return Stored Result
       |
       +---- Missing ---> Process Request
```

In production distributed systems, use durable shared storage with atomic uniqueness constraints or conditional writes. A local HashMap is not sufficient across multiple instances or restarts.

---

## 19. Quick Revision Cheat Sheet

| Concept | Remember |
|---|---|
| Hashing | Key to hash code to bucket |
| HashMap | Key-value pairs |
| HashSet | Unique elements |
| Collision | Different keys map to same bucket |
| Collision handling | Separate chaining |
| Treeification | Linked bucket becomes red-black tree under suitable conditions |
| Default capacity | 16 |
| Default load factor | 0.75 |
| Resize threshold | Capacity × load factor |
| equals() | Checks logical equality |
| hashCode() | Helps determine bucket |
| Frequency map | Count occurrences |
| Two Sum | Complement lookup |
| Group Anagrams | Canonical key |
| Subarray Sum K | Prefix sum + frequency map |
| Longest Consecutive | HashSet + sequence start |
| Duplicate Detection | HashSet |
| ConcurrentHashMap | Concurrent key-value access |

### Important Java methods

```java
// HashMap
map.put(key, value);
map.get(key);
map.getOrDefault(key, defaultValue);
map.containsKey(key);
map.remove(key);
map.merge(key, value, Integer::sum);
map.computeIfAbsent(key, k -> new ArrayList<>());

// HashSet
set.add(value);
set.contains(value);
set.remove(value);
set.size();

// Iteration
for (Map.Entry<String, Integer> entry : map.entrySet()) {
    System.out.println(
        entry.getKey() + " = " + entry.getValue()
    );
}
```

---

## 20. SDE-2 Interview Preparation Checklist

### HashMap Internals

- [ ] Understand hashing and bucket indexing.
- [ ] Explain HashMap internal structure.
- [ ] Explain hash spreading.
- [ ] Understand collision handling.
- [ ] Explain linked-list buckets and treeification.
- [ ] Understand load factor and resizing.
- [ ] Explain equals() and hashCode() contracts.
- [ ] Understand why mutable keys are dangerous.
- [ ] Compare HashMap and ConcurrentHashMap.

### Must-practice Coding Problems

- [ ] Two Sum.
- [ ] Contains Duplicate.
- [ ] Find All Duplicates.
- [ ] First Repeating Element.
- [ ] First Non-Repeating Character.
- [ ] Character Frequency.
- [ ] Group Anagrams.
- [ ] Subarray Sum Equals K.
- [ ] Longest Consecutive Sequence.
- [ ] Intersection of Two Arrays.
- [ ] Top K Frequent Elements.
- [ ] Majority Element.
- [ ] Longest Subarray With Sum K.
- [ ] Count Pairs With Given Sum.
- [ ] Isomorphic Strings.

### Advanced Interview Expectations

- [ ] Explain why hashing improves lookup performance.
- [ ] Analyze collision-heavy scenarios.
- [ ] Explain amortized resizing complexity.
- [ ] Solve prefix sum problems with negative numbers.
- [ ] Choose between HashMap and HashSet correctly.
- [ ] Handle integer overflow.
- [ ] Write correct custom key classes.
- [ ] Understand concurrent map operations.
- [ ] Explain local caching versus distributed caching.

### Priority for Java SDE-2 Interviews

Master these five problems first:

1. **Two Sum** — complement lookup using HashMap.
2. **Group Anagrams** — grouping using computed keys.
3. **Subarray Sum Equals K** — prefix sum and frequency map.
4. **Longest Consecutive Sequence** — HashSet membership.
5. **Duplicate Detection** — efficient uniqueness checking.

These five problems cover most of the important hashing patterns used in array, string, and subarray interview questions.




# 17.6 Trees — Complete DSA Interview Notes

Trees are one of the most important data structures for Java SDE-2 interviews. They are widely used in searching, indexing, hierarchical data representation, databases, file systems, and application architecture.

For interviews, focus especially on:
- Binary tree structure and terminology.
- Recursive and iterative tree traversal.
- DFS and BFS.
- Binary Search Tree operations.
- Height, depth, and balanced trees.
- Lowest Common Ancestor.
- Tree serialization and deserialization.
- AVL and Red-Black Tree concepts.

---

## 1. Tree Fundamentals

A **Tree** is a non-linear hierarchical data structure consisting of nodes connected through edges.

Unlike arrays and linked lists, trees represent hierarchical relationships.

Examples:
- File system directories.
- Organization hierarchy.
- HTML DOM.
- Database indexes.
- Decision trees.
- Network routing structures.

### 1.1 Basic Tree Structure

Consider this tree:

```text
             10
           /    \
          5      20
         / \    /  \
        3   7  15   25
```

Each element is called a node.

### 1.2 Important Terminology

| Term | Meaning |
|---|---|
| Node | Individual element in a tree |
| Root | Topmost node |
| Edge | Connection between two nodes |
| Parent | Node having child nodes |
| Child | Node directly below another node |
| Sibling | Nodes having the same parent |
| Leaf | Node with no children |
| Internal Node | Node having at least one child |
| Ancestor | Any node above a particular node |
| Descendant | Any node below a particular node |
| Subtree | A node and all its descendants |
| Height | Longest downward path from a node to a leaf |
| Depth | Number of edges from root to a node |
| Level | Position of a node in the hierarchy |

Example:

```text
             10           <- Root
           /    \
          5      20       <- Children of root
         / \
        3   7              <- Leaf nodes: 3, 7, 20
```

### 1.3 Tree Properties

For a tree containing `n` nodes:

- Number of edges = n - 1.
- Every node except the root has exactly one parent.
- A tree is connected and has no cycles.
- There is exactly one simple path between any two nodes.

---

## 2. Binary Trees

A **Binary Tree** is a tree in which each node can have at most two children:

- Left child.
- Right child.

Example:

```text
             10
           /    \
          5      20
         / \       \
        3   7       25
```

### 2.1 Binary Tree Node in Java

```java
class TreeNode {

    int val;

    TreeNode left;
    TreeNode right;

    TreeNode(int val) {
        this.val = val;
    }
}
```

A binary tree node stores:
- Its value.
- Reference to its left child.
- Reference to its right child.

### 2.2 Types of Binary Trees

**1. Full Binary Tree**

Every node has either zero or two children.

```text
          10
         /  \
        5    20
       / \
      3   7
```

**2. Complete Binary Tree**

Every level is completely filled except possibly the last level, and the last level is filled from left to right.

```text
          10
         /  \
        5    20
       / \   /
      3   7 15
```

**3. Perfect Binary Tree**

All internal nodes have exactly two children, and all leaf nodes are at the same level.

```text
          10
         /  \
        5    20
       / \   / \
      3   7 15 25
```

**4. Balanced Binary Tree**

The height of the left and right subtrees remains sufficiently balanced according to the tree's balancing definition.

For AVL trees, the height difference at every node must be at most one.

**5. Skewed Binary Tree**

Each node has only one child.

Left-skewed:

```text
        10
       /
      8
     /
    6
   /
  4
```

Right-skewed:

```text
    10
      \
       15
         \
          20
            \
             25
```

A skewed binary tree can behave like a linked list.

### 2.3 Binary Tree Properties

If the root is at level 0:

- Maximum nodes at level `L` = \(2^L\).
- Maximum nodes in a binary tree of height `h` = \(2^{h+1}-1\), when height is measured in edges.
- Minimum possible height for `n` nodes is approximately \(\log_2(n)\).
- Maximum height for `n` nodes is `n - 1` edges in a completely skewed tree.

---

## 3. Tree Traversal

Tree traversal means visiting every node in a particular order.

There are two major traversal categories:

1. Depth-First Search (DFS).
2. Breadth-First Search (BFS).

DFS includes:
- Preorder.
- Inorder.
- Postorder.

BFS includes:
- Level-order traversal.

Consider this tree:

```text
             10
           /    \
          5      20
         / \    /  \
        3   7  15   25
```

### 3.1 Preorder Traversal

Order:

**Root → Left → Right**

Output:

```text
10, 5, 3, 7, 20, 15, 25
```

Java implementation:

```java
public void preorder(TreeNode root) {

    if (root == null) {
        return;
    }

    System.out.println(root.val);

    preorder(root.left);

    preorder(root.right);
}
```

Use cases:
- Copying a tree.
- Tree serialization.
- Prefix expression generation.
- Processing a node before its children.

### 3.2 Inorder Traversal

Order:

**Left → Root → Right**

Output:

```text
3, 5, 7, 10, 15, 20, 25
```

Java implementation:

```java
public void inorder(TreeNode root) {

    if (root == null) {
        return;
    }

    inorder(root.left);

    System.out.println(root.val);

    inorder(root.right);
}
```

Important property:

Inorder traversal of a Binary Search Tree produces values in sorted order.

Use cases:
- Retrieve sorted BST values.
- Validate BST ordering.
- Find kth smallest element.

### 3.3 Postorder Traversal

Order:

**Left → Right → Root**

Output:

```text
3, 7, 5, 15, 25, 20, 10
```

Java implementation:

```java
public void postorder(TreeNode root) {

    if (root == null) {
        return;
    }

    postorder(root.left);

    postorder(root.right);

    System.out.println(root.val);
}
```

Use cases:
- Delete a tree.
- Calculate subtree information.
- Evaluate expression trees.
- Process children before parents.

### 3.4 Traversal Comparison

| Traversal | Order | Typical Use |
|---|---|---|
| Preorder | Root, Left, Right | Copy and serialize |
| Inorder | Left, Root, Right | Sorted BST values |
| Postorder | Left, Right, Root | Subtree calculations |
| Level Order | Level by level | BFS and shortest-level exploration |

---

## 4. Iterative Tree Traversal

Recursive traversal is easy to understand, but iterative traversal is also important for interviews.

Iterative approaches use explicit data structures such as Stack and Queue.

### 4.1 Iterative Preorder

Use a stack.

```java
public List<Integer> preorderIterative(TreeNode root) {

    List<Integer> result = new ArrayList<>();

    if (root == null) {
        return result;
    }

    Stack<TreeNode> stack = new Stack<>();

    stack.push(root);

    while (!stack.isEmpty()) {

        TreeNode node = stack.pop();

        result.add(node.val);

        // Push right first.
        if (node.right != null) {
            stack.push(node.right);
        }

        // Push left second.
        if (node.left != null) {
            stack.push(node.left);
        }
    }

    return result;
}
```

Why push right first?

Because Stack follows LIFO. Pushing right first ensures the left child is processed first.

### 4.2 Iterative Inorder

```java
public List<Integer> inorderIterative(TreeNode root) {

    List<Integer> result = new ArrayList<>();

    Stack<TreeNode> stack = new Stack<>();

    TreeNode current = root;

    while (current != null || !stack.isEmpty()) {

        while (current != null) {

            stack.push(current);

            current = current.left;
        }

        current = stack.pop();

        result.add(current.val);

        current = current.right;
    }

    return result;
}
```

### 4.3 Iterative Postorder

One practical approach uses two stacks.

```java
public List<Integer> postorderIterative(TreeNode root) {

    List<Integer> result = new ArrayList<>();

    if (root == null) {
        return result;
    }

    Stack<TreeNode> first = new Stack<>();
    Stack<TreeNode> second = new Stack<>();

    first.push(root);

    while (!first.isEmpty()) {

        TreeNode node = first.pop();

        second.push(node);

        if (node.left != null) {
            first.push(node.left);
        }

        if (node.right != null) {
            first.push(node.right);
        }
    }

    while (!second.isEmpty()) {
        result.add(second.pop().val);
    }

    return result;
}
```

---

## 5. DFS — Depth-First Search

DFS explores one branch as deeply as possible before backtracking.

It can be implemented using:

- Recursion.
- Stack.

### 5.1 DFS Visualization

```text
             10
           /    \
          5      20
         / \    /  \
        3   7  15   25
```

One possible DFS preorder visit:

```text
10 -> 5 -> 3 -> 7 -> 20 -> 15 -> 25
```

### 5.2 Generic DFS

```java
public void dfs(TreeNode root) {

    if (root == null) {
        return;
    }

    // Process current node.

    dfs(root.left);

    dfs(root.right);
}
```

### 5.3 DFS Applications

- Tree traversal.
- Finding tree height.
- Searching for a value.
- Finding paths.
- Checking tree properties.
- Lowest Common Ancestor.
- Detecting structural conditions.

### 5.4 DFS Complexity

For a tree with `n` nodes:

- Time: O(n), because each node is visited once.
- Auxiliary space: O(h) for recursive call stack, where `h` is tree height.

For a balanced tree, recursion depth is O(log n).

For a skewed tree, recursion depth can be O(n).

---

## 6. BFS — Breadth-First Search

BFS explores nodes level by level.

It uses a Queue.

### 6.1 BFS Visualization

```text
             10             Level 0
           /    \
          5      20         Level 1
         / \    /  \
        3   7  15   25       Level 2
```

Traversal:

```text
10 -> 5 -> 20 -> 3 -> 7 -> 15 -> 25
```

### 6.2 Java Implementation

Prefer `ArrayDeque` as a queue implementation for ordinary BFS.

```java
public List<Integer> levelOrder(TreeNode root) {

    List<Integer> result = new ArrayList<>();

    if (root == null) {
        return result;
    }

    Queue<TreeNode> queue = new ArrayDeque<>();

    queue.offer(root);

    while (!queue.isEmpty()) {

        TreeNode node = queue.poll();

        result.add(node.val);

        if (node.left != null) {
            queue.offer(node.left);
        }

        if (node.right != null) {
            queue.offer(node.right);
        }
    }

    return result;
}
```

### 6.3 Level-by-Level Traversal

Sometimes the interviewer asks for each level separately.

Expected output:

```text
[
  [10],
  [5, 20],
  [3, 7, 15, 25]
]
```

Implementation:

```java
public List<List<Integer>> levelOrderByLevel(TreeNode root) {

    List<List<Integer>> result = new ArrayList<>();

    if (root == null) {
        return result;
    }

    Queue<TreeNode> queue = new ArrayDeque<>();

    queue.offer(root);

    while (!queue.isEmpty()) {

        int size = queue.size();

        List<Integer> level = new ArrayList<>();

        for (int i = 0; i < size; i++) {

            TreeNode node = queue.poll();

            level.add(node.val);

            if (node.left != null) {
                queue.offer(node.left);
            }

            if (node.right != null) {
                queue.offer(node.right);
            }
        }

        result.add(level);
    }

    return result;
}
```

### 6.4 DFS vs BFS

| Feature | DFS | BFS |
|---|---|---|
| Data structure | Stack | Queue |
| Common implementation | Recursion or Stack | Queue |
| Exploration | Deep first | Level by level |
| Space | O(h) recursive stack | O(w), where w is maximum level width |
| Useful for | Paths, subtree calculations | Level order, nearest level |
| Shortest path | Not generally guaranteed | Finds shortest path in unweighted graphs |

---

## 7. Height and Depth

Height and depth are frequently asked in tree interviews.

### 7.1 Depth

Depth is the number of edges from the root to a particular node.

```text
             10         Depth = 0
           /    \
          5      20     Depth = 1
         /
        3              Depth = 2
```

Root depth = 0.

### 7.2 Height

Height is the number of edges in the longest downward path from a node to a leaf.

```text
             10
           /    \
          5      20
         / \
        3   7
```

- Height of node 3 = 0.
- Height of node 5 = 1.
- Height of node 10 = 2.

For a null tree, this convention defines height as -1.

Some interview problems define height as the number of nodes instead. Under that convention, a leaf has height 1 and an empty tree has height 0.

Always clarify the convention.

### 7.3 Calculate Tree Height

```java
public int height(TreeNode root) {

    if (root == null) {
        return -1;
    }

    int leftHeight = height(root.left);

    int rightHeight = height(root.right);

    return 1 + Math.max(leftHeight, rightHeight);
}
```

Time complexity: O(n).

Space complexity: O(h) due to recursion.

### 7.4 Calculate Node Depth

```java
public int findDepth(
        TreeNode root,
        int target,
        int depth) {

    if (root == null) {
        return -1;
    }

    if (root.val == target) {
        return depth;
    }

    int left = findDepth(root.left, target, depth + 1);

    if (left != -1) {
        return left;
    }

    return findDepth(root.right, target, depth + 1);
}
```

Call:

```java
int depth = findDepth(root, 7, 0);
```

Time: O(n).

### 7.5 Diameter of a Binary Tree

The diameter is the longest path between any two nodes.

The path does not necessarily pass through the root.

For each node:

```text
Diameter through node =
    Left Subtree Height
  + Right Subtree Height
```

Implementation:

```java
private int diameter = 0;

public int diameterOfBinaryTree(TreeNode root) {

    diameter = 0;

    heightForDiameter(root);

    return diameter;
}

private int heightForDiameter(TreeNode node) {

    if (node == null) {
        return 0;
    }

    int left = heightForDiameter(node.left);

    int right = heightForDiameter(node.right);

    diameter = Math.max(diameter, left + right);

    return 1 + Math.max(left, right);
}
```

Here, height is measured in nodes, and the diameter is returned as a number of edges.

Time: O(n).

Space: O(h).

---

## 8. Binary Search Trees (BST)

A **Binary Search Tree** is a binary tree that maintains an ordering property.

For a strict BST with unique values:

- All values in the left subtree are smaller than the current node.
- All values in the right subtree are greater than the current node.
- Both subtrees must also satisfy the BST property.

Example:

```text
             50
           /    \
          30     70
         / \    / \
        20 40  60  80
```

### 8.1 BST Search

To search for a value:

- If target equals current node, return it.
- If target is smaller, move left.
- If target is greater, move right.

```java
public TreeNode searchBST(TreeNode root, int target) {

    if (root == null || root.val == target) {
        return root;
    }

    if (target < root.val) {
        return searchBST(root.left, target);
    }

    return searchBST(root.right, target);
}
```

Complexity:

| Case | Time |
|---|---:|
| Balanced BST | O(log n) |
| Skewed BST | O(n) |

### 8.2 Iterative BST Search

```java
public TreeNode searchBSTIterative(
        TreeNode root,
        int target) {

    TreeNode current = root;

    while (current != null) {

        if (current.val == target) {
            return current;
        }

        if (target < current.val) {
            current = current.left;
        } else {
            current = current.right;
        }
    }

    return null;
}
```

### 8.3 BST Insertion

```java
public TreeNode insertBST(TreeNode root, int value) {

    if (root == null) {
        return new TreeNode(value);
    }

    if (value < root.val) {

        root.left = insertBST(root.left, value);

    } else if (value > root.val) {

        root.right = insertBST(root.right, value);
    }

    return root;
}
```

This implementation ignores duplicate values.

### 8.4 BST Deletion

Deletion has three cases.

**Case 1: Node is a leaf**

Simply remove it.

```text
Before:

       50
      /
     30

Delete 30:

       50
```

**Case 2: Node has one child**

Replace the node with its child.

```text
Before:

       50
      /
     30
       \
        40

Delete 30:

       50
      /
     40
```

**Case 3: Node has two children**

Replace the node with its inorder successor or inorder predecessor.

- Inorder successor = smallest value in the right subtree.
- Inorder predecessor = largest value in the left subtree.

Then delete the replacement value from its original location.

### Java Implementation

```java
public TreeNode deleteBST(TreeNode root, int key) {

    if (root == null) {
        return null;
    }

    if (key < root.val) {

        root.left = deleteBST(root.left, key);

    } else if (key > root.val) {

        root.right = deleteBST(root.right, key);

    } else {

        // Case 1: No child.
        if (root.left == null && root.right == null) {
            return null;
        }

        // Case 2: One child.
        if (root.left == null) {
            return root.right;
        }

        if (root.right == null) {
            return root.left;
        }

        // Case 3: Two children.
        TreeNode successor = findMin(root.right);

        root.val = successor.val;

        root.right = deleteBST(
            root.right,
            successor.val
        );
    }

    return root;
}

private TreeNode findMin(TreeNode root) {

    while (root.left != null) {
        root = root.left;
    }

    return root;
}
```

### 8.5 Validate a BST

A common mistake is checking only whether each node is greater than its immediate left child and smaller than its immediate right child.

That is not enough.

Every node must satisfy the bounds inherited from all its ancestors.

Example of an invalid BST:

```text
          10
         /  \
        5    20
            /
           8
```

Node 8 is in the right subtree of 10, so it must be greater than 10. The tree is invalid.

Correct implementation:

```java
public boolean isValidBST(TreeNode root) {

    return validate(
        root,
        Long.MIN_VALUE,
        Long.MAX_VALUE
    );
}

private boolean validate(
        TreeNode node,
        long min,
        long max) {

    if (node == null) {
        return true;
    }

    if (node.val <= min || node.val >= max) {
        return false;
    }

    return validate(node.left, min, node.val) &&
           validate(node.right, node.val, max);
}
```

This implementation assumes duplicate values are not allowed.

### 8.6 BST Complexity

| Operation | Balanced BST | Skewed BST |
|---|---:|---:|
| Search | O(log n) | O(n) |
| Insert | O(log n) | O(n) |
| Delete | O(log n) | O(n) |
| Inorder Traversal | O(n) | O(n) |

A regular BST does not automatically guarantee balance.

---

## 9. Lowest Common Ancestor (LCA)

The **Lowest Common Ancestor** of two nodes is the deepest node that is an ancestor of both nodes.

Example:

```text
             10
           /    \
          5      20
         / \    /  \
        3   7  15   25
```

For nodes 3 and 7:

```text
LCA = 5
```

For nodes 3 and 15:

```text
LCA = 10
```

### 9.1 LCA in a General Binary Tree

Recursive approach:

```java
public TreeNode lowestCommonAncestor(
        TreeNode root,
        TreeNode p,
        TreeNode q) {

    if (root == null || root == p || root == q) {
        return root;
    }

    TreeNode left = lowestCommonAncestor(
        root.left, p, q
    );

    TreeNode right = lowestCommonAncestor(
        root.right, p, q
    );

    if (left != null && right != null) {
        return root;
    }

    return left != null ? left : right;
}
```

How it works:

1. If the current node is null, return null.
2. If the current node is either target, return it.
3. Search the left subtree.
4. Search the right subtree.
5. If both return non-null results, current node is the LCA.
6. Otherwise, return the non-null result.

Time complexity: O(n).

Space complexity: O(h).

**Important assumption:** This common implementation assumes both target nodes exist in the tree. If the problem does not guarantee their existence, use an additional presence check or return presence information during recursion.

### 9.2 LCA in a BST

BST ordering makes the problem easier.

If both targets are smaller than the current node, move left.

If both are greater, move right.

Otherwise, current node is the LCA.

```java
public TreeNode lowestCommonAncestorBST(
        TreeNode root,
        TreeNode p,
        TreeNode q) {

    while (root != null) {

        if (p.val < root.val && q.val < root.val) {

            root = root.left;

        } else if (
            p.val > root.val && q.val > root.val
        ) {

            root = root.right;

        } else {

            return root;
        }
    }

    return null;
}
```

Time:
- Balanced BST: O(log n).
- Skewed BST: O(n).

---

## 10. Tree Serialization and Deserialization

Serialization converts a tree into a string or another storable representation.

Deserialization reconstructs the tree from that representation.

Useful applications:
- Storing hierarchical data.
- Network communication.
- Caching.
- Persisting application state.
- Transferring trees between services.

### 10.1 Serialization Using Preorder

Consider:

```text
          10
         /  \
        5    20
       / \
      3   7
```

Preorder with null markers:

```text
10,5,3,#,#,7,#,#,20,#,#
```

Here `#` represents a null child.

Null markers are important because they preserve the exact tree structure.

### 10.2 Java Serialization Implementation

```java
public String serialize(TreeNode root) {

    StringBuilder result = new StringBuilder();

    serializeHelper(root, result);

    return result.toString();
}

private void serializeHelper(
        TreeNode node,
        StringBuilder result) {

    if (node == null) {

        result.append("#,");
        return;
    }

    result.append(node.val).append(",");

    serializeHelper(node.left, result);

    serializeHelper(node.right, result);
}
```

### 10.3 Deserialization

```java
public TreeNode deserialize(String data) {

    String[] values = data.split(",");

    Queue<String> queue = new ArrayDeque<>(
        Arrays.asList(values)
    );

    return deserializeHelper(queue);
}

private TreeNode deserializeHelper(
        Queue<String> queue) {

    String value = queue.poll();

    if (value == null || value.equals("#")) {
        return null;
    }

    TreeNode node = new TreeNode(
        Integer.parseInt(value)
    );

    node.left = deserializeHelper(queue);

    node.right = deserializeHelper(queue);

    return node;
}
```

The input format is assumed to be generated by the matching `serialize()` method.

### 10.4 Complexity

For `n` nodes:

- Serialization time: O(n).
- Deserialization time: O(n).
- Serialized output size: O(n).
- Recursive auxiliary space: O(h), excluding output and parsed input storage.

**Interview tip:** Explain why preorder without null markers is insufficient to uniquely reconstruct every arbitrary binary tree.

---

## 11. Balanced Trees

A balanced tree maintains a controlled height so that searching, insertion, and deletion remain efficient.

### 11.1 Why Balancing Is Required

Consider inserting sorted values into a regular BST:

```text
10, 20, 30, 40, 50
```

The tree may become:

```text
10
  \
   20
     \
      30
        \
         40
           \
            50
```

Height becomes O(n).

Search complexity becomes O(n), similar to a linked list.

A balanced tree keeps height approximately O(log n).

### 11.2 Balanced Tree Example

```text
             30
           /    \
          20     40
         /         \
        10          50
```

The height is much smaller than that of a skewed tree.

### 11.3 Benefits

- Faster search.
- Predictable performance.
- Efficient insertion and deletion.
- Better worst-case guarantees.

### 11.4 Important Balanced Tree Types

| Tree | Balancing Technique | Typical Use |
|---|---|---|
| AVL Tree | Strict height balancing | Lookup-heavy workloads |
| Red-Black Tree | Color properties and rotations | General-purpose ordered maps and sets |
| B-Tree | Multiway balanced structure | Database and storage indexes |
| B+ Tree | Data/index organization with linked leaves | Database and filesystem indexes |

---

## 12. AVL Trees

An **AVL Tree** is a self-balancing Binary Search Tree.

It maintains the height difference between the left and right subtrees of every node to be at most one.

### 12.1 Balance Factor

Formula:

\[
BalanceFactor = Height(Left) - Height(Right)
\]

Valid balance factors:

```text
-1, 0, +1
```

If the balance factor becomes less than -1 or greater than +1, rebalancing is required.

### 12.2 AVL Tree Example

Balanced:

```text
          30
         /  \
        20   40
       /
      10
```

At node 30:

```text
Left height  = 1
Right height = 0

Balance Factor = 1
```

The node is balanced.

### 12.3 Four AVL Rotation Cases

There are four cases:

1. LL — Left Left.
2. RR — Right Right.
3. LR — Left Right.
4. RL — Right Left.

**LL Case**

Insert:

```text
30, 20, 10
```

Before rotation:

```text
       30
      /
     20
    /
   10
```

Perform right rotation:

```text
       20
      /  \
     10   30
```

**RR Case**

Insert:

```text
10, 20, 30
```

Before rotation:

```text
10
  \
   20
     \
      30
```

Perform left rotation:

```text
       20
      /  \
     10   30
```

**LR Case**

Insert:

```text
30, 10, 20
```

Before rotation:

```text
       30
      /
     10
       \
        20
```

Steps:

1. Left rotation on node 10.
2. Right rotation on node 30.

Result:

```text
       20
      /  \
     10   30
```

**RL Case**

Insert:

```text
10, 30, 20
```

Before rotation:

```text
10
  \
   30
  /
 20
```

Steps:

1. Right rotation on node 30.
2. Left rotation on node 10.

Result:

```text
       20
      /  \
     10   30
```

### 12.4 AVL Complexity

| Operation | Complexity |
|---|---:|
| Search | O(log n) |
| Insert | O(log n) |
| Delete | O(log n) |
| Traversal | O(n) |

AVL trees maintain a strict height bound, which is why lookup is efficient.

---

## 13. Red-Black Trees

A **Red-Black Tree** is a self-balancing Binary Search Tree where each node has a color:

- Red.
- Black.

It uses color properties, rotations, and recoloring to maintain balance.

Java's `TreeMap` and `TreeSet` are implemented using Red-Black Trees.

### 13.1 Red-Black Tree Properties

The important rules are:

1. Every node is either red or black.
2. The root is black.
3. All null leaves (NIL leaves) are considered black.
4. A red node cannot have a red child.
5. Every path from a node to its descendant NIL leaves has the same number of black nodes.

These properties prevent the tree from becoming excessively unbalanced.

### 13.2 Example

```text
              20(B)
             /     \
          10(R)    30(R)
          /  \      /  \
       NIL  NIL   NIL  NIL
```

`B` means black and `R` means red.

The diagram is a simplified illustration of a valid Red-Black Tree.

### 13.3 How Balancing Works

After insertion or deletion, the tree may violate one or more red-black properties.

The implementation restores validity using:

- Recoloring.
- Left rotation.
- Right rotation.

### 13.4 Red-Black Tree Complexity

| Operation | Complexity |
|---|---:|
| Search | O(log n) |
| Insert | O(log n) |
| Delete | O(log n) |
| Traversal | O(n) |

### 13.5 AVL vs Red-Black Tree

| Feature | AVL Tree | Red-Black Tree |
|---|---|---|
| Balancing | Strict | Less strict |
| Height | Generally shorter | Can be somewhat taller |
| Search | Often faster in lookup-heavy cases | O(log n) |
| Insert/Delete | May require more rebalancing | Often fewer rotations in practice |
| Balance mechanism | Height/balance factor | Color properties |
| Typical use | Lookup-heavy structures | General-purpose ordered collections |

**Interview point:** Both guarantee O(log n) search, insertion, and deletion. Neither is universally faster; workload and implementation matter.

---

## 14. Java TreeMap and TreeSet

These are important Java collections that use sorted tree-based storage.

### 14.1 TreeMap

TreeMap stores key-value pairs in sorted key order.

```java
Map<Integer, String> map = new TreeMap<>();

map.put(30, "C");
map.put(10, "A");
map.put(20, "B");

System.out.println(map);
```

Output:

```text
{10=A, 20=B, 30=C}
```

### 14.2 TreeSet

TreeSet stores unique elements in sorted order.

```java
Set<Integer> set = new TreeSet<>();

set.add(30);
set.add(10);
set.add(20);

System.out.println(set);
```

Output:

```text
[10, 20, 30]
```

### 14.3 HashMap vs TreeMap

| Feature | HashMap | TreeMap |
|---|---|---|
| Internal structure | Hash table | Red-Black Tree |
| Ordering | No guaranteed order | Sorted keys |
| Lookup | O(1) average | O(log n) |
| Insert | O(1) average | O(log n) |
| Null keys | One null key allowed | Natural ordering does not support null keys |
| Use case | Fast lookup | Sorted key operations |

Use TreeMap when you need:
- Sorted keys.
- First or last key.
- Range queries.
- Floor and ceiling entries.
- Ordered iteration.

Example:

```java
TreeMap<Integer, String> map = new TreeMap<>();

map.put(10, "A");
map.put(20, "B");
map.put(30, "C");

System.out.println(map.firstKey());
System.out.println(map.lastKey());

System.out.println(map.floorKey(25));
System.out.println(map.ceilingKey(25));
```

Output:

```text
10
30
20
30
```

---

## 15. Important Tree Coding Problems

These are common problems that help build interview confidence.

### Problem 1: Maximum Depth of Binary Tree

```java
public int maxDepth(TreeNode root) {

    if (root == null) {
        return 0;
    }

    return 1 + Math.max(
        maxDepth(root.left),
        maxDepth(root.right)
    );
}
```

Here, depth is measured in nodes.

- Time: O(n).
- Space: O(h).

### Problem 2: Invert Binary Tree

Swap the left and right children recursively.

```java
public TreeNode invertTree(TreeNode root) {

    if (root == null) {
        return null;
    }

    TreeNode temp = root.left;

    root.left = root.right;

    root.right = temp;

    invertTree(root.left);

    invertTree(root.right);

    return root;
}
```

- Time: O(n).
- Space: O(h).

### Problem 3: Same Tree

Check whether two trees have identical structure and values.

```java
public boolean isSameTree(
        TreeNode p,
        TreeNode q) {

    if (p == null && q == null) {
        return true;
    }

    if (p == null || q == null) {
        return false;
    }

    if (p.val != q.val) {
        return false;
    }

    return isSameTree(p.left, q.left) &&
           isSameTree(p.right, q.right);
}
```

- Time: O(n), where n is the number of corresponding nodes visited.
- Space: O(h) for recursive calls.

### Problem 4: Symmetric Tree

Check whether a tree is a mirror image of itself.

```java
public boolean isSymmetric(TreeNode root) {

    if (root == null) {
        return true;
    }

    return isMirror(root.left, root.right);
}

private boolean isMirror(
        TreeNode left,
        TreeNode right) {

    if (left == null && right == null) {
        return true;
    }

    if (left == null || right == null) {
        return false;
    }

    return left.val == right.val &&
           isMirror(left.left, right.right) &&
           isMirror(left.right, right.left);
}
```

- Time: O(n).
- Space: O(h).

### Problem 5: Kth Smallest Element in BST

Inorder traversal of a BST produces sorted values.

```java
private int count = 0;
private int answer = -1;

public int kthSmallest(TreeNode root, int k) {

    count = 0;
    answer = -1;

    inorderKth(root, k);

    return answer;
}

private void inorderKth(TreeNode node, int k) {

    if (node == null || count >= k) {
        return;
    }

    inorderKth(node.left, k);

    count++;

    if (count == k) {
        answer = node.val;
        return;
    }

    inorderKth(node.right, k);
}
```

- Time: O(h + k) in a typical early-termination traversal, bounded by O(n).
- Space: O(h).

For reusable production code, prefer passing the count and answer through a local result object instead of mutable instance fields.

### Problem 6: Path Sum

Determine whether a root-to-leaf path has a specified sum.

```java
public boolean hasPathSum(
        TreeNode root,
        int targetSum) {

    if (root == null) {
        return false;
    }

    if (root.left == null && root.right == null) {
        return root.val == targetSum;
    }

    int remaining = targetSum - root.val;

    return hasPathSum(root.left, remaining) ||
           hasPathSum(root.right, remaining);
}
```

- Time: O(n).
- Space: O(h).

Use a wider numeric type if the sum can exceed the `int` range.

### Problem 7: Check Balanced Binary Tree

A straightforward solution calculates height repeatedly and can take O(n²) in the worst case.

An optimized solution calculates height and balance together.

```java
public boolean isBalanced(TreeNode root) {

    return checkHeight(root) != -1;
}

private int checkHeight(TreeNode node) {

    if (node == null) {
        return 0;
    }

    int left = checkHeight(node.left);

    if (left == -1) {
        return -1;
    }

    int right = checkHeight(node.right);

    if (right == -1) {
        return -1;
    }

    if (Math.abs(left - right) > 1) {
        return -1;
    }

    return 1 + Math.max(left, right);
}
```

- Time: O(n).
- Space: O(h).

### Problem 8: Zigzag Level Order Traversal

Traverse alternate levels from left to right and right to left.

Expected output:

```text
[
  [10],
  [20, 5],
  [3, 7, 15, 25]
]
```

```java
public List<List<Integer>> zigzagLevelOrder(TreeNode root) {

    List<List<Integer>> result = new ArrayList<>();

    if (root == null) {
        return result;
    }

    Queue<TreeNode> queue = new ArrayDeque<>();

    queue.offer(root);

    boolean leftToRight = true;

    while (!queue.isEmpty()) {

        int size = queue.size();

        List<Integer> level = new ArrayList<>();

        for (int i = 0; i < size; i++) {

            TreeNode node = queue.poll();

            if (leftToRight) {
                level.add(node.val);
            } else {
                level.add(0, node.val);
            }

            if (node.left != null) {
                queue.offer(node.left);
            }

            if (node.right != null) {
                queue.offer(node.right);
            }
        }

        result.add(level);

        leftToRight = !leftToRight;
    }

    return result;
}
```

- Time: O(n²) in the worst case because insertion at index zero in an ArrayList shifts existing elements.
- Space: O(n).

For O(n) time, use a Deque or preallocate the level list and fill indices in the appropriate direction.

---

## 16. Tree Complexity Cheat Sheet

Let:
- `n` = number of nodes.
- `h` = tree height.
- `w` = maximum width.

| Operation | Time | Auxiliary Space |
|---|---:|---:|
| Preorder traversal | O(n) | O(h) |
| Inorder traversal | O(n) | O(h) |
| Postorder traversal | O(n) | O(h) |
| BFS | O(n) | O(w) |
| Calculate height | O(n) | O(h) |
| Calculate diameter | O(n) | O(h) |
| Search in regular BST | O(h) | O(h) recursive |
| Insert in regular BST | O(h) | O(h) recursive |
| Delete in regular BST | O(h) | O(h) recursive |
| Search in balanced BST | O(log n) | O(1) iterative |
| LCA in general binary tree | O(n) | O(h) |
| LCA in BST | O(h) | O(1) iterative |
| Serialize tree | O(n) | O(n) output |
| Deserialize tree | O(n) | O(n) output/tree storage |
| AVL operations | O(log n) | O(log n) recursive |
| Red-Black Tree operations | O(log n) | O(log n) recursive |

---

## 17. Common Tree Interview Mistakes

1. Confusing height with depth.
2. Forgetting the null base case in recursion.
3. Mixing up preorder, inorder, and postorder.
4. Forgetting to push right before left in iterative preorder.
5. Using a Stack for BFS instead of a Queue.
6. Checking only immediate children while validating a BST.
7. Forgetting that a regular BST can become skewed.
8. Assuming every binary tree is a BST.
9. Confusing the number of nodes with the number of edges in height calculations.
10. Calculating diameter only through the root.
11. Assuming LCA code works when one or both target nodes are missing.
12. Serializing without null markers and losing tree structure.
13. Recomputing subtree heights repeatedly and accidentally producing O(n²) solutions.
14. Ignoring recursion stack overflow risks on extremely deep trees.
15. Using mutable instance variables in recursive methods without resetting them between calls.

---

## 18. Interview Questions and Answers

**Q1. What is a binary tree?**

A binary tree is a tree where each node has at most two children, a left child and a right child.

**Q2. What is the difference between a binary tree and a BST?**

A binary tree only restricts the number of children. A BST additionally maintains an ordering property between left and right subtrees.

**Q3. What are the three DFS traversals?**

Preorder, inorder, and postorder.

**Q4. Which traversal produces sorted values in a BST?**

Inorder traversal.

**Q5. What is the difference between DFS and BFS?**

DFS explores deeper branches first using recursion or a stack. BFS explores nodes level by level using a queue.

**Q6. Why does BFS use a Queue?**

A queue follows FIFO, ensuring nodes are processed in the same order they are discovered, which produces level-order traversal.

**Q7. What is the height of a tree?**

The height is the longest downward path from the root to a leaf, measured according to the chosen node-or-edge convention.

**Q8. What is the depth of a node?**

The number of edges from the root to that node.

**Q9. What is a balanced tree?**

A balanced tree controls its height so that search, insertion, and deletion can remain efficient.

**Q10. What is the time complexity of searching in a BST?**

O(h), where h is tree height. It is O(log n) when balanced and O(n) when skewed.

**Q11. How do you validate a BST?**

Use minimum and maximum bounds for each node, ensuring every node satisfies the ordering constraints imposed by its ancestors.

**Q12. What is the diameter of a binary tree?**

The longest path between any two nodes. It may or may not pass through the root.

**Q13. What is Lowest Common Ancestor?**

The deepest node that is an ancestor of both target nodes.

**Q14. How do you find LCA in a BST?**

Use BST ordering. Move left if both targets are smaller, right if both are larger; otherwise, the current node is the LCA.

**Q15. Why do we need tree serialization?**

To convert a tree into a storable or transferable representation and reconstruct it later.

**Q16. Why are null markers important during serialization?**

They preserve the exact tree structure, including missing left and right children.

**Q17. What is an AVL Tree?**

A self-balancing BST where every node has a balance factor of -1, 0, or +1.

**Q18. What are AVL rotations?**

LL, RR, LR, and RL rotations, used to restore AVL balance after insertion or deletion.

**Q19. What is a Red-Black Tree?**

A self-balancing BST that uses node colors and structural rules to maintain logarithmic height.

**Q20. What is the difference between AVL and Red-Black Trees?**

AVL trees maintain stricter height balance. Red-Black Trees allow more flexibility and are commonly used in general-purpose ordered collections.

**Q21. Which tree is used internally by Java TreeMap?**

A Red-Black Tree.

**Q22. What is the difference between HashMap and TreeMap?**

HashMap provides average O(1) lookup without sorted ordering. TreeMap maintains sorted keys and provides O(log n) operations.

**Q23. Can a binary tree have duplicate values?**

Yes. A binary tree can contain duplicates. A BST's duplicate policy must be explicitly defined.

**Q24. What is a complete binary tree?**

A binary tree where every level except possibly the last is completely filled, and the last level is filled from left to right.

**Q25. What is a perfect binary tree?**

A binary tree where every internal node has exactly two children and all leaves are at the same depth.

---

## 19. Enterprise Applications of Trees

### Scenario 1: Organization Hierarchy

An enterprise application may represent employees and reporting managers as a tree.

```text
             CEO
           /     \
        CTO       CFO
       /   \       / \
   Backend Frontend HR Finance
```

Possible operations:
- Find all employees under a manager.
- Calculate reporting depth.
- Display organization hierarchy.
- Find a common reporting manager.

### Scenario 2: File System

A file system represents folders and files hierarchically.

```text
             /
           /   \
        home    var
        /        \
      user       logs
      /  \
    docs images
```

DFS can traverse all files, while BFS can display directories level by level.

### Scenario 3: Telecom NMS/EMS Network Hierarchy

A network management application can represent infrastructure hierarchically.

```text
              Network
                 |
          Regional Controller
                 |
           EMS Controller
            /         \
        Router       Switch
        /   \           |
      Port  Port       Port
```

Possible operations:
- Find all devices under a region.
- Calculate hierarchy depth.
- Find a common parent controller.
- Generate a hierarchical network inventory.
- Traverse all managed devices.

### Scenario 4: Database Indexes

Databases use balanced multiway trees such as B-Trees and B+ Trees for indexing.

They are designed to reduce disk I/O and support efficient range queries.

Important distinction:

- Java TreeMap uses a Red-Black Tree.
- Database indexes commonly use B-Tree or B+ Tree variants.
- They are different structures optimized for different storage environments.

### Scenario 5: Expression Trees

An arithmetic expression can be represented as a binary tree.

Expression:

```text
(5 + 3) * 2
```

Tree:

```text
          *
         / \
        +   2
       / \
      5   3
```

Traversals:

```text
Preorder:  * + 5 3 2
Inorder:   5 + 3 * 2   (parentheses needed for exact grouping)
Postorder: 5 3 + 2 *
```

Expression trees are useful in:
- Compilers.
- Query processing.
- Mathematical expression evaluation.
- Rule engines.

---

## 20. SDE-2 Interview Preparation Checklist

### Fundamentals

- [ ] Understand tree terminology.
- [ ] Understand binary tree types.
- [ ] Know full, complete, perfect, balanced, and skewed trees.
- [ ] Implement a TreeNode class in Java.
- [ ] Understand tree height and depth.

### Traversal

- [ ] Implement recursive preorder.
- [ ] Implement recursive inorder.
- [ ] Implement recursive postorder.
- [ ] Implement iterative preorder.
- [ ] Implement iterative inorder.
- [ ] Implement iterative postorder.
- [ ] Implement BFS.
- [ ] Implement level-by-level traversal.
- [ ] Understand DFS vs BFS.

### Binary Search Trees

- [ ] Implement BST search.
- [ ] Implement BST insertion.
- [ ] Implement BST deletion.
- [ ] Validate a BST.
- [ ] Find minimum and maximum.
- [ ] Find kth smallest element.
- [ ] Understand balanced and skewed BST complexity.

### Advanced Tree Problems

- [ ] Maximum depth.
- [ ] Diameter.
- [ ] Invert binary tree.
- [ ] Same tree.
- [ ] Symmetric tree.
- [ ] Balanced binary tree.
- [ ] Lowest Common Ancestor.
- [ ] Path sum.
- [ ] Zigzag level order.
- [ ] Serialize and deserialize.
- [ ] Maximum path sum.
- [ ] Construct tree from traversal arrays.

### Advanced Concepts

- [ ] Understand AVL balance factor.
- [ ] Understand LL, RR, LR, RL rotations.
- [ ] Understand Red-Black Tree properties.
- [ ] Compare AVL and Red-Black Trees.
- [ ] Understand Java TreeMap and TreeSet.
- [ ] Know why database indexes commonly use B-Tree/B+ Tree structures.

### Priority for Java SDE-2 Interviews

Master these ten problems first:

1. Maximum Depth of Binary Tree.
2. Inorder, Preorder, and Postorder Traversal.
3. Level Order Traversal.
4. Validate Binary Search Tree.
5. Lowest Common Ancestor.
6. Diameter of Binary Tree.
7. Kth Smallest Element in BST.
8. Balanced Binary Tree.
9. Serialize and Deserialize Binary Tree.
10. Binary Tree Maximum Path Sum.

**Final interview strategy:** For every tree problem, first identify whether it requires DFS, BFS, BST ordering, or subtree information. Then define the base case, explain the recursive relationship, implement the solution, and state time and auxiliary space complexity. This approach makes tree problems much easier to solve during live coding.




# 17.7 Heaps and Graphs — Complete DSA Interview Notes

Heaps and Graphs are important data structures for Java SDE-2 interviews.

Heaps are commonly used for priority-based processing, scheduling, Top K problems, and efficient minimum/maximum retrieval.

Graphs are used to represent relationships and connections between entities. They are widely used in social networks, telecom networks, routing, dependency management, and distributed systems.

Focus on:
- Min Heap and Max Heap.
- Java PriorityQueue.
- Top K elements.
- Graph representation.
- BFS and DFS.
- Cycle detection.
- Topological sorting.
- Dijkstra's shortest path.
- Union-Find.
- Minimum Spanning Tree.

---

# Part 1: Heaps

## 1. Heap Fundamentals

A **Heap** is a specialized tree-based data structure that satisfies the heap property.

A binary heap is a complete binary tree.

There are two major types:

1. Min Heap.
2. Max Heap.

A heap is generally implemented using an array rather than explicit tree nodes.

### 1.1 Min Heap

In a Min Heap, every parent node is smaller than or equal to its children.

The smallest element is always at the root.

Example:

```text
             10
           /    \
          20     15
         /  \
        30   40
```

Array representation:

```text
[10, 20, 15, 30, 40]
```

Properties:
- Root contains the minimum element.
- Every parent is smaller than or equal to its children.
- The tree remains complete.
- The smallest element can be accessed in O(1).

### 1.2 Max Heap

In a Max Heap, every parent node is greater than or equal to its children.

The largest element is always at the root.

Example:

```text
             50
           /    \
          40     30
         /  \
        10   20
```

Array representation:

```text
[50, 40, 30, 10, 20]
```

Properties:
- Root contains the maximum element.
- Every parent is greater than or equal to its children.
- The tree remains complete.
- The largest element can be accessed in O(1).

### 1.3 Min Heap vs Max Heap

| Feature | Min Heap | Max Heap |
|---|---|---|
| Root | Minimum | Maximum |
| Parent-child rule | Parent ≤ children | Parent ≥ children |
| Peek | O(1) | O(1) |
| Insert | O(log n) | O(log n) |
| Remove root | O(log n) | O(log n) |
| Common use | Minimum priority | Maximum priority |

---

## 2. Binary Heap Internals

A binary heap is usually stored in an array.

For a zero-based array, if a node is at index `i`:

| Relationship | Formula |
|---|---|
| Parent | `(i - 1) / 2` |
| Left child | `2 * i + 1` |
| Right child | `2 * i + 2` |

Example:

```text
              10
            /    \
          20      15
         /  \    /
        30  40  25
```

Array:

```text
Index:  0   1   2   3   4   5
Value: 10  20  15  30  40  25
```

For index 1:

```text
Parent = (1 - 1) / 2 = 0
Left   = 2 * 1 + 1 = 3
Right  = 2 * 1 + 2 = 4
```

### 2.1 Why Array Representation?

A binary heap is a complete binary tree, so its nodes occupy consecutive array positions.

This avoids storing explicit left and right pointers.

Benefits:
- Less memory overhead.
- Efficient parent-child navigation.
- Good cache locality.
- Simple implementation.

---

## 3. Heap Operations

### 3.1 Insert — Heapify Up

When inserting a new value:

1. Add it at the end of the array.
2. Compare it with its parent.
3. Swap if the heap property is violated.
4. Continue until the property is restored.

Example: Insert 5 into a Min Heap.

Before:

```text
          10
         /  \
        20   15
```

After adding 5:

```text
          10
         /  \
        20   15
       /
      5
```

Move 5 upward:

```text
          5
         / \
        10  15
       /
      20
```

Time complexity: O(log n).

### 3.2 Remove Root — Heapify Down

For a Min Heap:

1. Remove the root.
2. Move the last element to the root.
3. Compare it with its children.
4. Swap with the smaller child if necessary.
5. Continue until the heap property is restored.

Example:

Before:

```text
          5
         / \
        10  15
       /
      20
```

Remove 5 and move 20 to the root.

```text
          20
         /  \
        10   15
```

Heapify down:

```text
          10
         /  \
        20   15
```

Time complexity: O(log n).

### 3.3 Peek

Returns the root without removing it.

```java
int minimum = priorityQueue.peek();
```

Time complexity: O(1).

### 3.4 Build Heap

Building a heap from an existing array can be done in O(n) using bottom-up heap construction.

```java
int[] arr = {40, 10, 30, 50, 20};
```

Starting from the last non-leaf node, perform heapify down toward the root.

Important interview point:

- Repeatedly inserting n elements takes O(n log n).
- Bottom-up heap construction takes O(n).

---

## 4. Java PriorityQueue

Java provides the `PriorityQueue` class in `java.util`.

It implements a priority-based queue using a heap.

By default, Java PriorityQueue is a Min Heap.

### 4.1 Min Heap Example

```java
PriorityQueue<Integer> pq = new PriorityQueue<>();

pq.offer(40);
pq.offer(10);
pq.offer(30);
pq.offer(20);

System.out.println(pq.peek());
```

Output:

```text
10
```

Remove elements:

```java
while (!pq.isEmpty()) {
    System.out.println(pq.poll());
}
```

Output:

```text
10
20
30
40
```

### 4.2 Max Heap Example

Use a reverse comparator.

```java
PriorityQueue<Integer> maxHeap =
    new PriorityQueue<>(Comparator.reverseOrder());

maxHeap.offer(10);
maxHeap.offer(40);
maxHeap.offer(20);

System.out.println(maxHeap.peek());
```

Output:

```text
40
```

### 4.3 Important PriorityQueue Methods

| Method | Description | Complexity |
|---|---|---:|
| `offer(e)` | Insert element | O(log n) |
| `add(e)` | Insert element | O(log n) |
| `peek()` | Read root | O(1) |
| `poll()` | Remove root | O(log n) |
| `remove(Object)` | Remove matching element | O(n) |
| `contains(Object)` | Search element | O(n) |
| `size()` | Number of elements | O(1) |
| `isEmpty()` | Check empty | O(1) |

Important:
- PriorityQueue does not guarantee sorted iteration.
- Only the root is guaranteed to be the highest- or lowest-priority element.
- Duplicate values are allowed.
- Null elements are not allowed.
- It is not thread-safe by itself.

### 4.4 PriorityQueue with Custom Objects

Suppose we have tasks with priorities.

```java
class Task {

    String name;
    int priority;

    Task(String name, int priority) {
        this.name = name;
        this.priority = priority;
    }
}
```

Create a queue where lower priority numbers are processed first:

```java
PriorityQueue<Task> tasks =
    new PriorityQueue<>(
        Comparator.comparingInt(t -> t.priority)
    );

tasks.offer(new Task("Email", 3));
tasks.offer(new Task("Payment", 1));
tasks.offer(new Task("Report", 2));

while (!tasks.isEmpty()) {

    Task task = tasks.poll();

    System.out.println(task.name);
}
```

Output:

```text
Payment
Report
Email
```

For descending priority:

```java
PriorityQueue<Task> tasks =
    new PriorityQueue<>(
        Comparator.comparingInt(
            (Task t) -> t.priority
        ).reversed()
    );
```

Avoid subtraction-based comparators such as `a.priority - b.priority` because integer overflow can cause incorrect ordering.

### 4.5 PriorityQueue with Pairs

A common interview technique is to store multiple values together.

```java
record Pair(int node, int distance) {}
```

Example:

```java
PriorityQueue<Pair> pq =
    new PriorityQueue<>(
        Comparator.comparingInt(Pair::distance)
    );
```

This is useful in:
- Dijkstra's algorithm.
- Graph algorithms.
- Scheduling.
- K-way merge.
- Top K problems.

---

## 5. Top K Elements

Top K problems are among the most common heap interview questions.

Examples:
- Find K largest numbers.
- Find K smallest numbers.
- Find K most frequent elements.
- Find K closest points.
- Find K highest-priority tasks.

### 5.1 K Largest Elements

Given:

```text
[3, 2, 1, 5, 6, 4]
```

Find the 2 largest elements.

Expected:

```text
[5, 6]
```

Approach:

Use a Min Heap of size K.

Steps:
1. Insert each element.
2. If heap size exceeds K, remove the smallest.
3. At the end, the heap contains the K largest values.

```java
public int[] findKLargest(int[] nums, int k) {

    if (k < 0 || k > nums.length) {
        throw new IllegalArgumentException("Invalid k");
    }

    if (k == 0) {
        return new int[0];
    }

    PriorityQueue<Integer> minHeap =
        new PriorityQueue<>();

    for (int num : nums) {

        minHeap.offer(num);

        if (minHeap.size() > k) {
            minHeap.poll();
        }
    }

    int[] result = new int[k];

    for (int i = 0; i < k; i++) {
        result[i] = minHeap.poll();
    }

    return result;
}
```

Complexity:
- Time: O(n log k).
- Space: O(k).

Why Min Heap?

The smallest among the current K largest values is at the root. When a larger value arrives, it replaces that smallest value.

### 5.2 K Smallest Elements

Use a Max Heap of size K.

```java
public List<Integer> findKSmallest(
        int[] nums,
        int k) {

    if (k < 0 || k > nums.length) {
        throw new IllegalArgumentException("Invalid k");
    }

    PriorityQueue<Integer> maxHeap =
        new PriorityQueue<>(Comparator.reverseOrder());

    for (int num : nums) {

        maxHeap.offer(num);

        if (maxHeap.size() > k) {
            maxHeap.poll();
        }
    }

    return new ArrayList<>(maxHeap);
}
```

Complexity:
- Time: O(n log k).
- Space: O(k).

### 5.3 Kth Largest Element

Use a Min Heap of size K.

The root is the Kth largest element.

```java
public int findKthLargest(int[] nums, int k) {

    if (k < 1 || k > nums.length) {
        throw new IllegalArgumentException("Invalid k");
    }

    PriorityQueue<Integer> minHeap =
        new PriorityQueue<>();

    for (int num : nums) {

        minHeap.offer(num);

        if (minHeap.size() > k) {
            minHeap.poll();
        }
    }

    return minHeap.peek();
}
```

Time: O(n log k).

Space: O(k).

### 5.4 Top K Frequent Elements

Given:

```text
[1, 1, 1, 2, 2, 3]
```

Find the two most frequent elements.

Expected:

```text
[1, 2]
```

Approach:
1. Count frequencies using HashMap.
2. Maintain a Min Heap of size K.
3. Remove the least frequent element when heap size exceeds K.

```java
public int[] topKFrequent(int[] nums, int k) {

    if (k < 0) {
        throw new IllegalArgumentException("Invalid k");
    }

    if (k == 0) {
        return new int[0];
    }

    Map<Integer, Integer> frequency = new HashMap<>();

    for (int num : nums) {
        frequency.merge(num, 1, Integer::sum);
    }

    if (k > frequency.size()) {
        throw new IllegalArgumentException("Invalid k");
    }

    PriorityQueue<Integer> minHeap =
        new PriorityQueue<>(
            Comparator.comparingInt(frequency::get)
        );

    for (int num : frequency.keySet()) {

        minHeap.offer(num);

        if (minHeap.size() > k) {
            minHeap.poll();
        }
    }

    int[] result = new int[k];

    for (int i = 0; i < k; i++) {
        result[i] = minHeap.poll();
    }

    return result;
}
```

Complexity:
- Frequency counting: O(n).
- Heap operations: O(u log k), where u is the number of distinct values.
- Total: O(n + u log k).
- Space: O(u + k).

If deterministic tie-breaking is required, include a secondary comparator.

### 5.5 K Closest Points to Origin

For points `(x, y)`, squared distance from origin is:

\[
distance^2 = x^2 + y^2
\]

There is no need to calculate the square root because squared distances preserve ordering.

```java
public int[][] kClosest(int[][] points, int k) {

    PriorityQueue<int[]> maxHeap =
        new PriorityQueue<>(
            (a, b) -> Long.compare(
                distanceSquared(b),
                distanceSquared(a)
            )
        );

    for (int[] point : points) {

        maxHeap.offer(point);

        if (maxHeap.size() > k) {
            maxHeap.poll();
        }
    }

    int[][] result = new int[k][];

    for (int i = 0; i < k; i++) {
        result[i] = maxHeap.poll();
    }

    return result;
}

private long distanceSquared(int[] point) {

    long x = point[0];
    long y = point[1];

    return x * x + y * y;
}
```

Time: O(n log k).

Space: O(k).

---

## 6. Heap Applications

Heaps are used in:

1. CPU scheduling.
2. Job scheduling.
3. Event processing.
4. Top K analytics.
5. Dijkstra's shortest path.
6. K-way merge.
7. Median maintenance.
8. Real-time ranking.
9. Load balancing.
10. Priority-based message processing.

### Enterprise Example: Telecom Alert Prioritization

Suppose an NMS platform receives alerts from thousands of network devices.

Each alert has:
- Device ID.
- Severity.
- Timestamp.
- Region.

A PriorityQueue can process the highest-severity alert first.

```text
Alert Ingestion
       |
       v
Priority Queue
       |
       v
Highest Priority Alert
       |
       v
Incident Management
```

In a real distributed system, the priority queue may be implemented through a durable broker or database-backed scheduling system. An in-memory Java PriorityQueue is local to one process and does not provide persistence or distributed coordination.

---

# Part 2: Graphs

## 7. Graph Fundamentals

A **Graph** is a non-linear data structure consisting of:

- Vertices (nodes).
- Edges (connections).

Graphs represent relationships between entities.

Examples:
- Social networks.
- Computer networks.
- Telecom infrastructure.
- Flight routes.
- Maps and navigation.
- Microservice dependencies.
- Recommendation systems.

### 7.1 Basic Graph Example

```text
       A
      / \
     B   C
     |   |
     D---E
```

Vertices:

```text
A, B, C, D, E
```

Edges:

```text
(A,B)
(A,C)
(B,D)
(C,E)
(D,E)
```

### 7.2 Important Graph Terminology

| Term | Meaning |
|---|---|
| Vertex | A node in a graph |
| Edge | Connection between vertices |
| Degree | Number of edges connected to a vertex in an undirected graph |
| Indegree | Number of incoming directed edges |
| Outdegree | Number of outgoing directed edges |
| Path | Sequence of connected vertices |
| Cycle | Path that starts and ends at the same vertex |
| Connected Graph | Every pair of vertices has a path between them |
| Component | Maximal connected part of an undirected graph |
| Weighted Graph | Edges have weights or costs |
| Directed Graph | Edges have direction |
| Undirected Graph | Edges have no direction |

### 7.3 Types of Graphs

**Undirected Graph**

Edges have no direction.

```text
A ----- B
|       |
C ----- D
```

If A connects to B, B also connects to A.

**Directed Graph**

Edges have direction.

```text
A ----> B
^       |
|       v
D <---- C
```

**Weighted Graph**

Each edge has a cost.

```text
A --5-- B
|       |
2       3
|       |
C --4-- D
```

**Unweighted Graph**

All edges are treated equally.

**Cyclic Graph**

Contains at least one cycle.

**Acyclic Graph**

Contains no cycles.

A directed acyclic graph is called a DAG.

---

## 8. Graph Representation

Graphs can be represented in different ways.

The most common representations are:

1. Adjacency Matrix.
2. Adjacency List.
3. Edge List.

### 8.1 Adjacency Matrix

A two-dimensional matrix represents connections between vertices.

Graph:

```text
A ----- B
|       |
C ----- D
```

Matrix:

```text
    A B C D
A   0 1 1 0
B   1 0 0 1
C   1 0 0 1
D   0 1 1 0
```

Java:

```java
int[][] graph = new int[4][4];

graph[0][1] = 1;
graph[1][0] = 1;

graph[0][2] = 1;
graph[2][0] = 1;
```

For a weighted graph, store the edge weight instead of 1. Use a separate convention for no edge, such as an infinity sentinel.

Complexity:

- Space: O(V²).
- Check whether an edge exists: O(1).
- Iterate over neighbors: O(V).

Best for dense graphs.

### 8.2 Adjacency List

Each vertex maintains a list of its neighboring vertices.

Graph:

```text
A ----- B
|       |
C ----- D
```

Adjacency list:

```text
A -> B, C
B -> A, D
C -> A, D
D -> B, C
```

Java:

```java
int vertices = 4;

List<List<Integer>> graph =
    new ArrayList<>();

for (int i = 0; i < vertices; i++) {
    graph.add(new ArrayList<>());
}

// Add undirected edges.
graph.get(0).add(1);
graph.get(1).add(0);

graph.get(0).add(2);
graph.get(2).add(0);
```

Complexity:

- Space: O(V + E).
- Iterate over neighbors: O(degree of vertex).
- Check whether an edge exists: O(degree of vertex), with a standard list.

Best for sparse graphs.

### 8.3 Weighted Adjacency List

For weighted graphs, store both the destination and weight.

```java
record Edge(int destination, int weight) {}
```

Example:

```java
List<List<Edge>> graph =
    new ArrayList<>();

int vertices = 4;

for (int i = 0; i < vertices; i++) {
    graph.add(new ArrayList<>());
}

// Directed weighted edges.
graph.get(0).add(new Edge(1, 5));
graph.get(0).add(new Edge(2, 2));
graph.get(1).add(new Edge(3, 4));
```

For an undirected graph, add the reverse edge as well.

### 8.4 Edge List

Store all edges in a collection.

```java
int[][] edges = {
    {0, 1},
    {0, 2},
    {1, 3},
    {2, 3}
};
```

For weighted graphs:

```java
int[][] weightedEdges = {
    {0, 1, 5},
    {0, 2, 2},
    {1, 3, 4}
};
```

Useful in:
- Kruskal's algorithm.
- Sorting graph edges.
- Union-Find applications.

### 8.5 Representation Comparison

| Representation | Space | Edge Lookup | Neighbor Traversal |
|---|---:|---:|---:|
| Adjacency Matrix | O(V²) | O(1) | O(V) |
| Adjacency List | O(V + E) | O(degree) | O(degree) |
| Edge List | O(E) | O(E) | O(E) |

---

## 9. BFS — Breadth-First Search in Graphs

BFS explores a graph level by level.

It uses a Queue.

Example:

```text
        0
       / \
      1   2
      |   |
      3---4
```

Starting from node 0:

```text
0 -> 1 -> 2 -> 3 -> 4
```

The exact order depends on the order in which neighbors are stored.

### 9.1 Java BFS

```java
public void bfs(
        List<List<Integer>> graph,
        int start,
        boolean[] visited) {

    Queue<Integer> queue = new ArrayDeque<>();

    visited[start] = true;

    queue.offer(start);

    while (!queue.isEmpty()) {

        int node = queue.poll();

        System.out.println(node);

        for (int neighbor : graph.get(node)) {

            if (!visited[neighbor]) {

                visited[neighbor] = true;

                queue.offer(neighbor);
            }
        }
    }
}
```

Important:

Mark a node as visited when adding it to the queue, not when removing it. This prevents the same node from being enqueued repeatedly.

### 9.2 BFS Complexity

For adjacency-list representation:

- Time: O(V + E).
- Space: O(V).

### 9.3 BFS Applications

- Shortest path in unweighted graphs.
- Level-order exploration.
- Finding connected components.
- Social network distance.
- Network reachability.
- Multi-source shortest path.
- Grid traversal.

### 9.4 Shortest Path in an Unweighted Graph

BFS finds the minimum number of edges from the source to every reachable vertex in an unweighted graph.

```java
public int[] shortestPathUnweighted(
        List<List<Integer>> graph,
        int source) {

    int n = graph.size();

    int[] distance = new int[n];

    Arrays.fill(distance, -1);

    Queue<Integer> queue = new ArrayDeque<>();

    distance[source] = 0;

    queue.offer(source);

    while (!queue.isEmpty()) {

        int node = queue.poll();

        for (int neighbor : graph.get(node)) {

            if (distance[neighbor] == -1) {

                distance[neighbor] =
                    distance[node] + 1;

                queue.offer(neighbor);
            }
        }
    }

    return distance;
}
```

Time: O(V + E).

Space: O(V).

---

## 10. DFS — Depth-First Search in Graphs

DFS explores a graph as deeply as possible before backtracking.

It uses:
- Recursion.
- Stack.

### 10.1 Recursive DFS

```java
public void dfs(
        List<List<Integer>> graph,
        int node,
        boolean[] visited) {

    visited[node] = true;

    System.out.println(node);

    for (int neighbor : graph.get(node)) {

        if (!visited[neighbor]) {

            dfs(graph, neighbor, visited);
        }
    }
}
```

### 10.2 Iterative DFS

```java
public void dfsIterative(
        List<List<Integer>> graph,
        int start) {

    boolean[] visited =
        new boolean[graph.size()];

    Deque<Integer> stack = new ArrayDeque<>();

    stack.push(start);

    while (!stack.isEmpty()) {

        int node = stack.pop();

        if (visited[node]) {
            continue;
        }

        visited[node] = true;

        System.out.println(node);

        for (int neighbor : graph.get(node)) {

            if (!visited[neighbor]) {
                stack.push(neighbor);
            }
        }
    }
}
```

The exact traversal order depends on neighbor insertion order and stack push order.

### 10.3 DFS Complexity

For adjacency lists:

- Time: O(V + E).
- Space: O(V), including visited state and stack/recursion.

### 10.4 DFS Applications

- Cycle detection.
- Connected components.
- Path exploration.
- Topological sorting.
- Strongly connected components.
- Backtracking.
- Maze solving.

---

## 11. Cycle Detection

Cycle detection is a common graph interview topic.

The implementation depends on whether the graph is directed or undirected.

### 11.1 Cycle Detection in an Undirected Graph

Approach:
- Use DFS.
- Track the parent node.
- If a visited neighbor is not the parent, a cycle exists.

Example:

```text
A ----- B
|       |
C ----- D
```

A cycle exists:

```text
A -> B -> D -> C -> A
```

Java:

```java
public boolean hasCycleUndirected(
        List<List<Integer>> graph) {

    boolean[] visited =
        new boolean[graph.size()];

    for (int i = 0; i < graph.size(); i++) {

        if (!visited[i]) {

            if (dfsCycleUndirected(
                    graph, i, -1, visited)) {

                return true;
            }
        }
    }

    return false;
}

private boolean dfsCycleUndirected(
        List<List<Integer>> graph,
        int node,
        int parent,
        boolean[] visited) {

    visited[node] = true;

    for (int neighbor : graph.get(node)) {

        if (!visited[neighbor]) {

            if (dfsCycleUndirected(
                    graph,
                    neighbor,
                    node,
                    visited)) {

                return true;
            }

        } else if (neighbor != parent) {

            return true;
        }
    }

    return false;
}
```

Time: O(V + E).

Space: O(V).

This implementation assumes a standard undirected adjacency list with each edge represented in both directions and no parallel-edge complications.

### 11.2 Cycle Detection in a Directed Graph

For directed graphs, a visited array alone is not enough.

Use three states:

| State | Meaning |
|---|---|
| 0 | Not visited |
| 1 | Currently in DFS path |
| 2 | Fully processed |

If DFS encounters a node in state 1, a back edge exists and there is a cycle.

```java
public boolean hasCycleDirected(
        List<List<Integer>> graph) {

    int n = graph.size();

    int[] state = new int[n];

    for (int i = 0; i < n; i++) {

        if (state[i] == 0) {

            if (dfsDirected(
                    graph, i, state)) {

                return true;
            }
        }
    }

    return false;
}

private boolean dfsDirected(
        List<List<Integer>> graph,
        int node,
        int[] state) {

    state[node] = 1;

    for (int neighbor : graph.get(node)) {

        if (state[neighbor] == 1) {
            return true;
        }

        if (state[neighbor] == 0) {

            if (dfsDirected(
                    graph, neighbor, state)) {

                return true;
            }
        }
    }

    state[node] = 2;

    return false;
}
```

Time: O(V + E).

Space: O(V).

### 11.3 Cycle Detection Using BFS — Kahn's Algorithm

For a directed graph:

1. Calculate indegree of each vertex.
2. Add all zero-indegree vertices to a queue.
3. Process them and reduce neighbor indegrees.
4. Count processed vertices.
5. If processed count is less than V, a cycle exists.

This is also the foundation of one topological sorting approach.

---

## 12. Topological Sorting

Topological sorting produces a linear ordering of vertices in a Directed Acyclic Graph (DAG).

For every directed edge:

```text
u -> v
```

Vertex `u` must appear before vertex `v`.

### 12.1 Example

Suppose tasks have dependencies:

```text
A -> C
B -> C
C -> D
```

Possible topological orders:

```text
A, B, C, D
```

or

```text
B, A, C, D
```

Both are valid.

### 12.2 Applications

- Course prerequisite scheduling.
- Build systems.
- CI/CD dependency execution.
- Workflow engines.
- Task scheduling.
- Microservice deployment dependencies.

### 12.3 Kahn's Algorithm — BFS Approach

Steps:

1. Calculate indegree for each vertex.
2. Insert all vertices with indegree zero into a queue.
3. Remove a vertex from the queue.
4. Add it to the result.
5. Decrease indegree of its neighbors.
6. Add newly zero-indegree neighbors to the queue.

Java:

```java
public List<Integer> topologicalSort(
        List<List<Integer>> graph) {

    int n = graph.size();

    int[] indegree = new int[n];

    // Calculate indegree.
    for (int node = 0; node < n; node++) {

        for (int neighbor : graph.get(node)) {
            indegree[neighbor]++;
        }
    }

    Queue<Integer> queue = new ArrayDeque<>();

    for (int i = 0; i < n; i++) {

        if (indegree[i] == 0) {
            queue.offer(i);
        }
    }

    List<Integer> result = new ArrayList<>();

    while (!queue.isEmpty()) {

        int node = queue.poll();

        result.add(node);

        for (int neighbor : graph.get(node)) {

            indegree[neighbor]--;

            if (indegree[neighbor] == 0) {
                queue.offer(neighbor);
            }
        }
    }

    // Detect a cycle.
    if (result.size() != n) {
        return new ArrayList<>();
    }

    return result;
}
```

Time: O(V + E).

Space: O(V).

An empty result here indicates a cycle, but in production code it is clearer to return a dedicated result or throw a meaningful exception so that an empty DAG and a cyclic graph are distinguishable.

### 12.4 Topological Sorting Using DFS

Alternative approach:

1. Run DFS.
2. After processing all neighbors of a node, push it onto a stack.
3. Reverse finishing order to get a topological order.

A DFS-based implementation must also detect cycles, commonly with three-state visitation.

### 12.5 Kahn vs DFS

| Feature | Kahn's Algorithm | DFS Approach |
|---|---|---|
| Technique | BFS | DFS |
| Main data structure | Queue | Stack or result list |
| Uses indegree | Yes | No |
| Cycle detection | Processed count | Back-edge detection |
| Complexity | O(V + E) | O(V + E) |

---

## 13. Dijkstra's Shortest Path Algorithm

Dijkstra's algorithm finds shortest distances from a source vertex to all reachable vertices in a weighted graph with non-negative edge weights.

It is a greedy algorithm.

### 13.1 Example

Consider:

```text
       4
   A ------ B
   |        |
  1|        |2
   |        |
   C ------ D
       3
```

Suppose the edges are:

```text
A -> B = 4
A -> C = 1
C -> B = 2
B -> D = 1
C -> D = 5
```

Starting from A:

- Distance to A = 0.
- Distance to C = 1.
- Distance to B = 3 through C.
- Distance to D = 4 through C and B.

### 13.2 Algorithm Steps

1. Initialize all distances to infinity.
2. Set source distance to zero.
3. Insert the source into a Min PriorityQueue.
4. Extract the vertex with the smallest known distance.
5. Relax all outgoing edges.
6. Insert updated distances into the queue.
7. Continue until the queue is empty.

### 13.3 What Is Relaxation?

Suppose:

```text
Current distance to u = 5
Edge u -> v = 3
Current distance to v = 10
```

New candidate distance:

```text
5 + 3 = 8
```

Since 8 is smaller than 10, update the distance of v.

Formula:

\[
dist[v] = \min(dist[v], dist[u] + weight(u,v))
\]

### 13.4 Java Implementation

```java
record Edge(int to, int weight) {}

record State(int node, long distance) {}

public long[] dijkstra(
        List<List<Edge>> graph,
        int source) {

    int n = graph.size();

    long[] distance = new long[n];

    Arrays.fill(distance, Long.MAX_VALUE);

    PriorityQueue<State> pq =
        new PriorityQueue<>(
            Comparator.comparingLong(State::distance)
        );

    distance[source] = 0;

    pq.offer(new State(source, 0));

    while (!pq.isEmpty()) {

        State current = pq.poll();

        int node = current.node();

        long currentDistance =
            current.distance();

        // Ignore outdated queue entries.
        if (currentDistance != distance[node]) {
            continue;
        }

        for (Edge edge : graph.get(node)) {

            int neighbor = edge.to();

            long newDistance =
                currentDistance + edge.weight();

            if (newDistance < distance[neighbor]) {

                distance[neighbor] = newDistance;

                pq.offer(
                    new State(
                        neighbor,
                        newDistance
                    )
                );
            }
        }
    }

    return distance;
}
```

This implementation assumes non-negative edge weights and that distance addition does not overflow `long`.

### 13.5 Why Check Outdated Entries?

Java PriorityQueue does not provide an efficient decrease-key operation.

Instead, when a better distance is found, insert a new entry.

The older entry remains in the queue.

When it is extracted, compare its distance with the latest distance array. If they differ, skip it.

This technique is called lazy deletion.

### 13.6 Dijkstra Complexity

Using an adjacency list and binary heap:

- Time: O((V + E) log V), commonly expressed as O(E log V) for connected sparse graphs.
- Space: O(V + E).

### 13.7 Dijkstra Limitations

Dijkstra does not work correctly with negative edge weights.

Why?

Its greedy choice assumes that once the smallest tentative distance is selected, no later route can improve it through a negative edge.

For negative-weight edges without negative cycles, use Bellman-Ford.

For an unweighted graph, use BFS.

### 13.8 Shortest Path Algorithm Comparison

| Algorithm | Use Case | Negative Edges |
|---|---|---|
| BFS | Unweighted graph | Not applicable |
| Dijkstra | Non-negative weighted graph | No |
| Bellman-Ford | Weighted graph | Yes |
| Floyd-Warshall | All-pairs shortest paths | Yes, but no negative cycles for valid finite shortest paths |

---

## 14. Union-Find (Disjoint Set Union)

Union-Find is a data structure used to manage groups of connected elements.

It supports two main operations:

1. Find.
2. Union.

It is also called Disjoint Set Union (DSU).

### 14.1 Example

Initially, every element belongs to its own set.

```text
{1} {2} {3} {4} {5}
```

Union(1, 2):

```text
{1, 2} {3} {4} {5}
```

Union(3, 4):

```text
{1, 2} {3, 4} {5}
```

Union(2, 3):

```text
{1, 2, 3, 4} {5}
```

Now Find(1) and Find(4) return the same representative.

### 14.2 Find Operation

Find returns the representative of the set containing an element.

### 14.3 Union Operation

Union merges two sets.

### 14.4 Java Implementation

Use:
- Path compression.
- Union by size or rank.

```java
class UnionFind {

    private final int[] parent;
    private final int[] size;

    UnionFind(int n) {

        parent = new int[n];
        size = new int[n];

        for (int i = 0; i < n; i++) {

            parent[i] = i;

            size[i] = 1;
        }
    }

    public int find(int x) {

        if (parent[x] != x) {

            parent[x] = find(parent[x]);
        }

        return parent[x];
    }

    public boolean union(int a, int b) {

        int rootA = find(a);

        int rootB = find(b);

        if (rootA == rootB) {
            return false;
        }

        // Attach smaller tree to larger tree.
        if (size[rootA] < size[rootB]) {

            int temp = rootA;

            rootA = rootB;

            rootB = temp;
        }

        parent[rootB] = rootA;

        size[rootA] += size[rootB];

        return true;
    }

    public boolean connected(int a, int b) {

        return find(a) == find(b);
    }
}
```

### 14.5 Path Compression

Without path compression, Find may need to traverse a long chain.

Path compression makes every visited node point directly to the representative.

Before:

```text
1
|
2
|
3
|
4
```

After Find(4):

```text
1
| \
2  3
 \ |
  4
```

Conceptually, the path becomes flatter.

### 14.6 Union by Size

Attach the smaller set below the larger set.

This avoids unnecessarily increasing tree height.

### 14.7 Union-Find Complexity

With path compression and union by size/rank:

- Find: O(α(n)) amortized.
- Union: O(α(n)) amortized.
- Space: O(n).

Here, α(n) is the inverse Ackermann function, which grows so slowly that it is effectively constant for practical input sizes.

### 14.8 Union-Find Applications

- Detecting cycles in undirected graphs.
- Finding connected components.
- Kruskal's Minimum Spanning Tree.
- Network connectivity.
- Grouping related accounts.
- Image segmentation.
- Dynamic connectivity with edge additions.

Important limitation:

Basic DSU supports merging components efficiently but does not naturally support arbitrary edge deletion.

---

## 15. Minimum Spanning Tree (MST)

A **Minimum Spanning Tree** is a subset of edges in a connected, undirected, weighted graph that:

1. Connects every vertex.
2. Contains no cycles.
3. Has minimum possible total edge weight.

For a graph with V vertices, an MST contains exactly:

\[
V - 1
\]

edges.

### 15.1 Example

Graph:

```text
A ----- B
| \     |
|  \    |
C ----- D
```

Suppose edge weights are:

```text
A-B = 1
A-C = 4
A-D = 3
B-D = 2
C-D = 5
```

One possible MST:

```text
A --1-- B
        |
        2
        |
        D --5?-- C
```

A lower-cost valid choice is:

```text
A --1-- B
        |
        2
        |
        D --5? 
```

Instead, using the supplied edges, the minimum spanning tree is:

```text
A --1-- B
        |
        2
        |
        D --3-- A
```

That drawing repeats A and is not a tree. The correct MST is:

```text
A --1-- B
        |
        2
        |
        D --4-- C
```

Total weight:

```text
1 + 2 + 4 = 7
```

The selected edges connect all four vertices without a cycle.

### 15.2 MST Applications

- Network cabling.
- Telecom infrastructure design.
- Road and railway planning.
- Electrical grid design.
- Connecting data centers.
- Clustering algorithms.

Two major algorithms are:

1. Kruskal's Algorithm.
2. Prim's Algorithm.

---

## 16. Kruskal's Algorithm

Kruskal's algorithm builds an MST by selecting edges in increasing order of weight.

It uses Union-Find to avoid cycles.

### 16.1 Steps

1. Sort all edges by weight.
2. Initialize Union-Find with every vertex in a separate set.
3. Process edges in increasing weight.
4. If the edge connects two different components, select it.
5. Union the two components.
6. Stop after selecting V - 1 edges.

### 16.2 Java Implementation

```java
record WeightedEdge(
    int from,
    int to,
    int weight
) {}

public long kruskalMST(
        int vertices,
        List<WeightedEdge> edges) {

    List<WeightedEdge> sortedEdges =
        new ArrayList<>(edges);

    sortedEdges.sort(
        Comparator.comparingInt(
            WeightedEdge::weight
        )
    );

    UnionFind unionFind =
        new UnionFind(vertices);

    long totalWeight = 0;

    int selectedEdges = 0;

    for (WeightedEdge edge : sortedEdges) {

        if (unionFind.union(
                edge.from(),
                edge.to())) {

            totalWeight += edge.weight();

            selectedEdges++;

            if (selectedEdges == vertices - 1) {
                break;
            }
        }
    }

    if (vertices > 0 && selectedEdges != vertices - 1) {
        throw new IllegalArgumentException(
            "Graph is disconnected; no spanning tree exists"
        );
    }

    return totalWeight;
}
```

This implementation uses the `UnionFind` class defined earlier.

Time complexity:

\[
O(E \log E)
\]

The sorting step dominates.

Space complexity: O(V + E), including the sorted edge collection and DSU.

For disconnected graphs, Kruskal can produce a minimum spanning forest instead of a single MST.

---

## 17. Prim's Algorithm

Prim's algorithm builds an MST by starting from one vertex and repeatedly adding the cheapest edge that connects the current tree to an unvisited vertex.

It commonly uses a Min PriorityQueue.

### 17.1 Steps

1. Start from any vertex.
2. Mark it as visited.
3. Add its outgoing edges to a Min Heap.
4. Select the lowest-weight edge leading to an unvisited vertex.
5. Add that vertex to the MST.
6. Add its outgoing edges.
7. Continue until all vertices are included.

### 17.2 Java Implementation

```java
record Edge(int to, int weight) {}

record MSTState(int node, int weight) {}

public long primMST(
        List<List<Edge>> graph) {

    int n = graph.size();

    if (n == 0) {
        return 0;
    }

    boolean[] visited = new boolean[n];

    PriorityQueue<MSTState> pq =
        new PriorityQueue<>(
            Comparator.comparingInt(
                MSTState::weight
            )
        );

    pq.offer(new MSTState(0, 0));

    long totalWeight = 0;

    int visitedCount = 0;

    while (!pq.isEmpty()) {

        MSTState current = pq.poll();

        int node = current.node();

        if (visited[node]) {
            continue;
        }

        visited[node] = true;

        visitedCount++;

        totalWeight += current.weight();

        for (Edge edge : graph.get(node)) {

            if (!visited[edge.to()]) {

                pq.offer(
                    new MSTState(
                        edge.to(),
                        edge.weight()
                    )
                );
            }
        }
    }

    if (visitedCount != n) {
        throw new IllegalArgumentException(
            "Graph is disconnected; no spanning tree exists"
        );
    }

    return totalWeight;
}
```

This implementation assumes an undirected weighted adjacency list.

Time complexity: O((V + E) log V).

Space complexity: O(V + E).

### 17.3 Kruskal vs Prim

| Feature | Kruskal | Prim |
|---|---|---|
| Strategy | Select globally cheapest edge | Expand current tree |
| Main structure | Union-Find | PriorityQueue |
| Edge selection | Sort all edges | Choose cheapest outgoing edge |
| Typical representation | Edge List | Adjacency List |
| Complexity | O(E log E) | O((V + E) log V) |
| Best suited | Often useful for sparse edge-list problems | Often convenient with adjacency lists |
| Cycle prevention | Union-Find | Visited array |

Both produce a minimum spanning tree for a connected, undirected, weighted graph.

If multiple MSTs have the same minimum total weight, either algorithm may return a different valid MST.

---

## 18. Shortest Path vs Minimum Spanning Tree

This is a common interview comparison.

| Feature | Shortest Path | Minimum Spanning Tree |
|---|---|---|
| Objective | Minimize path cost from source | Minimize total cost connecting all vertices |
| Typical algorithms | BFS, Dijkstra, Bellman-Ford | Prim, Kruskal |
| Output | Shortest distances or paths | A spanning tree |
| Source required | Usually yes for single-source algorithms | No specific source required |
| Edge weights | Depends on algorithm | Weighted, undirected graph for standard MST |
| Guarantees shortest route between every pair? | Shortest-path tree from source does for that source | No |

Important:

An MST does not necessarily contain the shortest path between every pair of vertices.

A shortest-path tree and an MST solve different optimization problems.

---

## 19. Important Graph Coding Problems

### Problem 1: Number of Connected Components

Use DFS to count connected components in an undirected graph.

```java
public int countComponents(
        int n,
        List<List<Integer>> graph) {

    boolean[] visited = new boolean[n];

    int components = 0;

    for (int i = 0; i < n; i++) {

        if (!visited[i]) {

            components++;

            dfs(graph, i, visited);
        }
    }

    return components;
}

private void dfs(
        List<List<Integer>> graph,
        int node,
        boolean[] visited) {

    visited[node] = true;

    for (int neighbor : graph.get(node)) {

        if (!visited[neighbor]) {
            dfs(graph, neighbor, visited);
        }
    }
}
```

Time: O(V + E).

Space: O(V).

### Problem 2: Number of Islands

A grid can be treated as a graph where each land cell is connected to its neighboring land cells.

```java
public int numIslands(char[][] grid) {

    if (grid == null || grid.length == 0) {
        return 0;
    }

    int rows = grid.length;
    int cols = grid[0].length;

    boolean[][] visited =
        new boolean[rows][cols];

    int islands = 0;

    int[][] directions = {
        {-1, 0},
        {1, 0},
        {0, -1},
        {0, 1}
    };

    for (int r = 0; r < rows; r++) {

        for (int c = 0; c < cols; c++) {

            if (grid[r][c] == '1' &&
                !visited[r][c]) {

                islands++;

                Queue<int[]> queue =
                    new ArrayDeque<>();

                queue.offer(new int[]{r, c});

                visited[r][c] = true;

                while (!queue.isEmpty()) {

                    int[] cell = queue.poll();

                    for (int[] direction : directions) {

                        int nr =
                            cell[0] + direction[0];

                        int nc =
                            cell[1] + direction[1];

                        if (nr >= 0 &&
                            nr < rows &&
                            nc >= 0 &&
                            nc < cols &&
                            grid[nr][nc] == '1' &&
                            !visited[nr][nc]) {

                            visited[nr][nc] = true;

                            queue.offer(
                                new int[]{nr, nc}
                            );
                        }
                    }
                }
            }
        }
    }

    return islands;
}
```

Time: O(rows × columns).

Space: O(rows × columns).

### Problem 3: Course Schedule

Given course prerequisites, determine whether all courses can be completed.

This is a cycle-detection problem in a directed graph.

Approach:
- Build a directed graph.
- Use Kahn's algorithm.
- If all vertices are processed, no cycle exists.

```java
public boolean canFinish(
        int numCourses,
        int[][] prerequisites) {

    List<List<Integer>> graph =
        new ArrayList<>();

    for (int i = 0; i < numCourses; i++) {
        graph.add(new ArrayList<>());
    }

    int[] indegree = new int[numCourses];

    for (int[] prerequisite : prerequisites) {

        int course = prerequisite[0];

        int required = prerequisite[1];

        graph.get(required).add(course);

        indegree[course]++;
    }

    Queue<Integer> queue = new ArrayDeque<>();

    for (int i = 0; i < numCourses; i++) {

        if (indegree[i] == 0) {
            queue.offer(i);
        }
    }

    int completed = 0;

    while (!queue.isEmpty()) {

        int course = queue.poll();

        completed++;

        for (int next : graph.get(course)) {

            indegree[next]--;

            if (indegree[next] == 0) {
                queue.offer(next);
            }
        }
    }

    return completed == numCourses;
}
```

Time: O(V + E).

Space: O(V + E).

### Problem 4: Redundant Connection

Given an undirected graph that originally formed a tree, one extra edge is added.

Find the edge that creates a cycle.

Use Union-Find.

```java
public int[] findRedundantConnection(int[][] edges) {

    int n = edges.length;

    UnionFind uf = new UnionFind(n + 1);

    for (int[] edge : edges) {

        int u = edge[0];

        int v = edge[1];

        if (!uf.union(u, v)) {
            return edge;
        }
    }

    return new int[0];
}
```

Time: O(E × α(V)).

Space: O(V).

### Problem 5: Network Delay Time

Find the time required for a signal from a source node to reach all nodes.

This is a Dijkstra problem.

Approach:
1. Build a weighted directed graph.
2. Run Dijkstra from the source.
3. Find the maximum shortest distance.
4. Return -1 if any node is unreachable.

### Problem 6: Minimum Cost to Connect All Points

This is a Minimum Spanning Tree problem.

Approaches:
- Prim's algorithm.
- Kruskal's algorithm.

For a complete graph with points as vertices, Prim's algorithm can be implemented without explicitly storing every edge, reducing memory usage.

---

## 20. Complexity Cheat Sheet

Let:
- V = number of vertices.
- E = number of edges.
- n = number of elements.
- k = requested Top K count.

### Heap Complexity

| Operation | Complexity |
|---|---:|
| Peek | O(1) |
| Insert | O(log n) |
| Remove root | O(log n) |
| Search arbitrary element | O(n) |
| Build heap | O(n) |
| K largest using heap | O(n log k) |
| K smallest using heap | O(n log k) |
| Kth largest using heap | O(n log k) |
| K frequent using heap | O(n + u log k) |

### Graph Complexity

| Algorithm | Time | Space |
|---|---:|---:|
| BFS | O(V + E) | O(V) |
| DFS | O(V + E) | O(V) |
| Cycle detection | O(V + E) | O(V) |
| Topological sort | O(V + E) | O(V) |
| Dijkstra with binary heap | O((V + E) log V) | O(V + E) |
| Union-Find operations | O(α(V)) amortized | O(V) |
| Kruskal | O(E log E) | O(V + E) |
| Prim with binary heap | O((V + E) log V) | O(V + E) |

---

## 21. Common Interview Questions and Answers

**Q1. What is a Heap?**

A heap is a complete binary tree that maintains a heap ordering property. It is commonly used to efficiently retrieve the minimum or maximum element.

**Q2. What is the difference between Min Heap and Max Heap?**

A Min Heap keeps the smallest element at the root, whereas a Max Heap keeps the largest element at the root.

**Q3. What is Java PriorityQueue internally?**

Java PriorityQueue uses a binary heap and is a Min Heap by default.

**Q4. What is the complexity of PriorityQueue insertion and deletion?**

Both insertion and root removal take O(log n). Peek takes O(1).

**Q5. Why use a Min Heap for K largest elements?**

A Min Heap of size K keeps the smallest among the current K largest values at its root, allowing efficient replacement.

**Q6. What is the difference between a tree and a graph?**

A tree is a connected, acyclic structure with a unique path between any two nodes. A graph is more general and may contain cycles, multiple components, and directed edges.

**Q7. What is an adjacency list?**

An adjacency list stores the neighbors of each vertex. It is memory-efficient for sparse graphs.

**Q8. What is the difference between BFS and DFS?**

BFS explores level by level using a queue. DFS explores deeply using recursion or a stack.

**Q9. Which algorithm finds the shortest path in an unweighted graph?**

BFS.

**Q10. Which algorithm finds shortest paths with non-negative edge weights?**

Dijkstra's algorithm.

**Q11. Can Dijkstra handle negative weights?**

No. Its greedy property requires non-negative edge weights. Bellman-Ford supports negative edges, provided there is no reachable negative cycle for finite shortest paths.

**Q12. What is a DAG?**

A Directed Acyclic Graph is a directed graph that contains no directed cycles.

**Q13. What is topological sorting?**

It is a linear ordering of vertices in a DAG where every vertex appears before all vertices it points to.

**Q14. How do you detect a cycle in a directed graph?**

Use DFS with three visitation states or Kahn's algorithm.

**Q15. How do you detect a cycle in an undirected graph?**

Use DFS with parent tracking or Union-Find.

**Q16. What is Union-Find?**

A data structure that maintains disjoint sets and efficiently supports merging sets and finding their representatives.

**Q17. What is path compression?**

An optimization that makes visited nodes point directly to their set representative during Find.

**Q18. What is union by rank or size?**

An optimization that attaches the smaller or shallower set tree under the larger or deeper one.

**Q19. What is a Minimum Spanning Tree?**

A subset of edges that connects every vertex in a connected, undirected, weighted graph with minimum total edge weight and no cycles.

**Q20. How many edges are present in an MST?**

For a connected graph with V vertices, an MST has exactly V - 1 edges.

**Q21. What is the difference between Prim and Kruskal?**

Prim expands a single growing tree using a priority queue. Kruskal sorts all edges and uses Union-Find to avoid cycles.

**Q22. Does an MST always give the shortest path between two vertices?**

No. MST minimizes total network connection cost, not individual path distances.

**Q23. What is the difference between adjacency matrix and adjacency list?**

An adjacency matrix uses O(V²) memory and provides O(1) edge lookup. An adjacency list uses O(V + E) memory and is usually better for sparse graphs.

**Q24. What is a connected component?**

A maximal set of vertices in an undirected graph where every pair of vertices is connected by a path.

**Q25. What is the difference between a PriorityQueue and a normal Queue?**

A normal queue follows FIFO ordering. A PriorityQueue processes elements according to their priority.

---

## 22. Enterprise Applications

### Scenario 1: Telecom Network Routing

A telecom network contains routers, switches, and communication links.

Represent:
- Routers as vertices.
- Network links as edges.
- Link cost or latency as edge weight.

```text
       Router A
       /      \
    10ms      5ms
     /          \
Router B ---- Router C
          3ms
```

Dijkstra can calculate the lowest-cost route when weights are non-negative.

Possible use cases:
- Network path analysis.
- Link cost calculation.
- Reachability checks.
- Network topology analysis.

### Scenario 2: Microservice Dependency Management

Suppose services depend on one another:

```text
Database
    |
    v
User Service
    |
    v
Order Service
    |
    v
Payment Service
```

Represent dependencies as a directed graph.

Topological sorting helps determine a valid startup, deployment, or build order.

A cycle in dependencies can indicate an architectural problem.

### Scenario 3: Network Connectivity

Suppose multiple devices are connected through network links.

Union-Find can efficiently determine whether two devices belong to the same connected component when links are added.

### Scenario 4: Alert Prioritization

An NMS platform receives alerts from thousands of devices.

PriorityQueue can select the highest-severity alerts for processing.

### Scenario 5: Data Center Network Design

A company wants to connect multiple data centers using the lowest total cable cost.

Represent data centers as vertices and possible links as weighted edges.

Use Prim or Kruskal to calculate a Minimum Spanning Tree.

---

## 23. Final SDE-2 Preparation Checklist

### Heaps

- [ ] Understand Min Heap and Max Heap.
- [ ] Understand complete binary tree properties.
- [ ] Know array-based heap indexing.
- [ ] Understand heapify up and heapify down.
- [ ] Know why build heap is O(n).
- [ ] Use Java PriorityQueue.
- [ ] Implement custom comparators.
- [ ] Solve K largest and K smallest.
- [ ] Solve Kth largest.
- [ ] Solve Top K frequent elements.
- [ ] Solve K closest points.
- [ ] Understand K-way merge.

### Graph Fundamentals

- [ ] Understand vertices and edges.
- [ ] Understand directed and undirected graphs.
- [ ] Understand weighted and unweighted graphs.
- [ ] Implement adjacency matrix.
- [ ] Implement adjacency list.
- [ ] Understand connected components.
- [ ] Understand sparse and dense graphs.

### Graph Algorithms

- [ ] Implement BFS.
- [ ] Implement DFS.
- [ ] Find shortest path in unweighted graphs.
- [ ] Detect cycle in undirected graphs.
- [ ] Detect cycle in directed graphs.
- [ ] Implement topological sorting.
- [ ] Solve Course Schedule.
- [ ] Implement Dijkstra.
- [ ] Understand Bellman-Ford at a conceptual level.
- [ ] Implement Union-Find.
- [ ] Understand path compression.
- [ ] Understand union by size/rank.
- [ ] Implement Kruskal.
- [ ] Implement Prim.

### Highest Priority Problems for SDE-2

1. Kth Largest Element in an Array.
2. Top K Frequent Elements.
3. K Closest Points to Origin.
4. Number of Islands.
5. Number of Connected Components.
6. Course Schedule.
7. Detect Cycle in Directed Graph.
8. Detect Cycle in Undirected Graph.
9. Network Delay Time.
10. Redundant Connection.
11. Minimum Spanning Tree.
12. Connecting Cities with Minimum Cost.

### Final Interview Strategy

When solving a heap problem:
1. Identify whether you need minimum or maximum priority.
2. Decide whether to keep all elements or only K elements.
3. Choose the correct comparator.
4. Explain why the heap size is bounded.
5. Calculate O(n log k) or the relevant complexity.

When solving a graph problem:
1. Identify whether the graph is directed or undirected.
2. Identify whether it is weighted or unweighted.
3. Choose adjacency list or matrix.
4. Determine whether the problem requires BFS, DFS, shortest path, topological sort, or Union-Find.
5. Handle disconnected components.
6. Track visited nodes correctly.
7. Explain time and space complexity.

**Most important distinction to remember:**

- Heap: efficiently retrieves the next minimum- or maximum-priority element.
- BFS: explores unweighted graphs level by level.
- DFS: explores paths deeply.
- Topological Sort: orders dependencies in a DAG.
- Dijkstra: finds shortest paths with non-negative edge weights.
- Union-Find: manages connected components efficiently.
- Prim/Kruskal: find a Minimum Spanning Tree.




# 17.8 Dynamic Programming and Advanced Algorithms

Dynamic Programming (DP) and advanced algorithmic techniques are important for solving optimization, combinatorial, and search problems efficiently.

For Java SDE-2 interviews, focus on identifying the correct problem-solving pattern rather than memorizing individual solutions.

This chapter covers:

1. Recursion.
2. Memoization.
3. Tabulation.
4. Fibonacci.
5. Knapsack.
6. Longest Common Subsequence.
7. Longest Increasing Subsequence.
8. Grid Problems.
9. Greedy Algorithms.
10. Backtracking.
11. Sliding Window Optimization.
12. Bit Manipulation.

---

# Part 1: Recursion and Dynamic Programming

## 1. Recursion Fundamentals

Recursion is a programming technique in which a method calls itself to solve a smaller version of the same problem.

A recursive solution generally contains two important parts:

1. Base Case.
2. Recursive Case.

### 1.1 Base Case

The base case defines when recursion should stop.

Without a base case, recursion may continue indefinitely and eventually cause a `StackOverflowError`.

### 1.2 Recursive Case

The recursive case reduces the problem into smaller subproblems.

### 1.3 Example: Factorial

Factorial of n:

\[
n! = n \times (n-1)!
\]

Base case:

\[
0! = 1
\]

Java:

```java
public int factorial(int n) {

    if (n < 0) {
        throw new IllegalArgumentException(
            "Negative input is not supported"
        );
    }

    if (n == 0 || n == 1) {
        return 1;
    }

    return n * factorial(n - 1);
}
```

Example:

```text
factorial(5)

= 5 * factorial(4)
= 5 * 4 * factorial(3)
= 5 * 4 * 3 * factorial(2)
= 5 * 4 * 3 * 2 * factorial(1)
= 5 * 4 * 3 * 2 * 1

= 120
```

Time complexity: O(n).

Space complexity: O(n), because of the recursive call stack.

### 1.4 Recursion Tree

Consider:

```java
public int sum(int n) {

    if (n == 0) {
        return 0;
    }

    return n + sum(n - 1);
}
```

Call structure:

```text
sum(4)
  |
  +-- sum(3)
        |
        +-- sum(2)
              |
              +-- sum(1)
                    |
                    +-- sum(0)
```

The recursion stack stores the pending method calls until the base case is reached.

### 1.5 Recursion vs Iteration

| Feature | Recursion | Iteration |
|---|---|---|
| Execution | Method calls itself | Loops |
| Memory | Call stack | Usually constant extra space |
| Readability | Natural for recursive structures | Often simpler for repetitive tasks |
| Performance | Method-call overhead | Usually lower overhead |
| Risk | StackOverflowError | Infinite loop |
| Examples | Tree traversal, backtracking | Array traversal, simple counting |

### 1.6 When to Use Recursion

Recursion is useful when:
- A problem can be divided into smaller versions of itself.
- Working with trees and graphs.
- Generating combinations and permutations.
- Exploring multiple choices.
- Solving divide-and-conquer problems.

---

## 2. What Is Dynamic Programming?

Dynamic Programming (DP) is an algorithmic technique used to solve problems by breaking them into smaller subproblems and storing previously computed results.

The main goal is to avoid solving the same subproblem repeatedly.

DP is especially useful when a problem has:

1. Overlapping Subproblems.
2. Optimal Substructure.

### 2.1 Overlapping Subproblems

The same smaller problem appears multiple times.

Example: Fibonacci.

\[
F(n) = F(n-1) + F(n-2)
\]

Recursive calls:

```text
                 fib(5)
                /      \
            fib(4)     fib(3)
            /   \       /  \
        fib(3) fib(2) fib(2) fib(1)
```

Notice that `fib(3)` and `fib(2)` are calculated repeatedly.

This repeated work makes plain recursion inefficient.

### 2.2 Optimal Substructure

A problem has optimal substructure when its optimal solution can be constructed from optimal solutions to smaller subproblems.

Example:

For a shortest-path problem, an optimal path from A to C through B contains an optimal path from A to B, assuming the chosen route is optimal.

This property appears in:
- Knapsack.
- Shortest paths.
- Longest Common Subsequence.
- Matrix chain multiplication.
- Coin change.

### 2.3 DP vs Recursion

| Feature | Plain Recursion | Dynamic Programming |
|---|---|---|
| Repeated calculations | Often yes | Avoided |
| Stored results | No | Yes |
| Time complexity | Can be exponential | Often polynomial |
| Memory | Call stack | Cache/table and possibly stack |
| Best use | Naturally recursive problems | Overlapping subproblems |

Important:

Not every recursive problem needs DP. If there are no overlapping subproblems, memoization may not improve its time complexity.

---

## 3. Memoization — Top-Down DP

Memoization is a top-down Dynamic Programming approach.

It uses recursion and stores the results of previously solved subproblems.

When the same input appears again, return the stored result instead of recalculating it.

### 3.1 Example: Fibonacci Using Memoization

```java
public int fibonacci(int n) {

    if (n < 0) {
        throw new IllegalArgumentException(
            "Negative input is not supported"
        );
    }

    int[] memo = new int[n + 1];

    Arrays.fill(memo, -1);

    return fib(n, memo);
}

private int fib(int n, int[] memo) {

    if (n <= 1) {
        return n;
    }

    if (memo[n] != -1) {
        return memo[n];
    }

    memo[n] =
        fib(n - 1, memo) +
        fib(n - 2, memo);

    return memo[n];
}
```

### 3.2 Execution Flow

For `fibonacci(5)`:

```text
fib(5)
 |
 +-- fib(4)
 |    |
 |    +-- fib(3)
 |    |    |
 |    |    +-- fib(2)
 |    |    +-- fib(1)
 |    |
 |    +-- fib(2)  -> cached result
 |
 +-- fib(3)       -> cached result
```

Repeated subproblems are calculated only once.

### 3.3 Complexity

| Metric | Complexity |
|---|---|
| Time | O(n) |
| Space | O(n) |

The O(n) space includes the memo array and recursive call stack.

### 3.4 General Memoization Template

```java
Map<String, Integer> memo = new HashMap<>();

public int solve(int state) {

    if (isBaseCase(state)) {
        return baseValue;
    }

    if (memo.containsKey(key(state))) {
        return memo.get(key(state));
    }

    int result = calculateFromSmallerStates(state);

    memo.put(key(state), result);

    return result;
}
```

For multidimensional states, use a suitable array or an immutable key object rather than creating ambiguous string keys unnecessarily.

### 3.5 When to Use Memoization

Use memoization when:
- The problem naturally suggests recursion.
- The same states are visited multiple times.
- You want a straightforward transition from a recursive solution to DP.
- The number of reachable states is smaller than the full state space.

---

## 4. Tabulation — Bottom-Up DP

Tabulation is a bottom-up Dynamic Programming approach.

Instead of starting with the original problem and recursively solving smaller problems, calculate smaller subproblems first and build toward the final answer.

### 4.1 Fibonacci Using Tabulation

```java
public int fibonacci(int n) {

    if (n < 0) {
        throw new IllegalArgumentException(
            "Negative input is not supported"
        );
    }

    if (n <= 1) {
        return n;
    }

    int[] dp = new int[n + 1];

    dp[0] = 0;
    dp[1] = 1;

    for (int i = 2; i <= n; i++) {

        dp[i] = dp[i - 1] + dp[i - 2];
    }

    return dp[n];
}
```

### 4.2 DP Table

For n = 6:

| i | dp[i] |
|---:|---:|
| 0 | 0 |
| 1 | 1 |
| 2 | 1 |
| 3 | 2 |
| 4 | 3 |
| 5 | 5 |
| 6 | 8 |

### 4.3 Complexity

- Time: O(n).
- Space: O(n).

### 4.4 Space Optimization

Fibonacci only needs the previous two values.

```java
public int fibonacci(int n) {

    if (n < 0) {
        throw new IllegalArgumentException(
            "Negative input is not supported"
        );
    }

    if (n <= 1) {
        return n;
    }

    int previous = 0;
    int current = 1;

    for (int i = 2; i <= n; i++) {

        int next = previous + current;

        previous = current;

        current = next;
    }

    return current;
}
```

Complexity:

- Time: O(n).
- Space: O(1).

For large n, Fibonacci values can exceed the range of Java `int` and `long`. Use `BigInteger` when arbitrary precision is required.

### 4.5 Memoization vs Tabulation

| Feature | Memoization | Tabulation |
|---|---|---|
| Approach | Top-down | Bottom-up |
| Uses recursion | Usually | No |
| Storage | Cache | DP table |
| Calculates | Reachable states | Usually all required states |
| Stack usage | Yes | No recursive stack |
| Implementation | Natural recursive structure | Requires correct evaluation order |

### 4.6 General Tabulation Template

```java
public int solve(int n) {

    int[] dp = new int[n + 1];

    // Initialize base cases.
    dp[0] = 0;

    for (int i = 1; i <= n; i++) {

        // Calculate using previous states.
        dp[i] = transition(dp, i);
    }

    return dp[n];
}
```

---

## 5. How to Identify a DP Problem

Look for these common problem statements:

- Find the minimum cost.
- Find the maximum profit.
- Count the number of ways.
- Find the longest subsequence.
- Find the shortest path.
- Choose items under a capacity constraint.
- Find the maximum sum without adjacent elements.
- Determine whether a target can be formed.

### 5.1 DP Problem-Solving Framework

Follow these steps in interviews.

**Step 1: Define the state**

What does `dp[i]` or `dp[i][j]` represent?

Example:

```text
dp[i] = maximum profit using the first i items
```

**Step 2: Define the transition**

How can the current state be calculated from previous states?

Example:

```text
dp[i] = max(
    exclude current item,
    include current item
)
```

**Step 3: Define base cases**

What are the smallest valid subproblems?

**Step 4: Determine evaluation order**

Which states must be calculated first?

**Step 5: Determine the answer**

Which DP state contains the final result?

**Step 6: Analyze complexity**

Calculate the number of states multiplied by the work per state.

### 5.2 Common DP Dimensions

| DP Structure | Typical Meaning |
|---|---|
| `dp[i]` | State at index i |
| `dp[i][j]` | State involving two indices |
| `dp[i][capacity]` | First i items with given capacity |
| `dp[row][col]` | Grid position |
| `dp[i][j][k]` | More complex state involving three variables |

---

# Part 2: Classic Dynamic Programming Problems

## 6. Fibonacci Sequence

Fibonacci is the simplest example used to understand DP.

Definition:

\[
F(0)=0,\quad F(1)=1
\]

\[
F(n)=F(n-1)+F(n-2)
\]

### 6.1 Plain Recursive Solution

```java
public int fib(int n) {

    if (n <= 1) {
        return n;
    }

    return fib(n - 1) + fib(n - 2);
}
```

Complexity:
- Time: O(2ⁿ) as a simple upper-bound description.
- Space: O(n) recursion depth.

### 6.2 Memoization

```java
public int fib(int n, int[] memo) {

    if (n <= 1) {
        return n;
    }

    if (memo[n] != -1) {
        return memo[n];
    }

    memo[n] =
        fib(n - 1, memo) +
        fib(n - 2, memo);

    return memo[n];
}
```

Complexity:
- Time: O(n).
- Space: O(n).

### 6.3 Tabulation

```java
public int fib(int n) {

    if (n <= 1) {
        return n;
    }

    int[] dp = new int[n + 1];

    dp[0] = 0;
    dp[1] = 1;

    for (int i = 2; i <= n; i++) {

        dp[i] = dp[i - 1] + dp[i - 2];
    }

    return dp[n];
}
```

Complexity:
- Time: O(n).
- Space: O(n).

### 6.4 Space Optimized

```java
public int fib(int n) {

    if (n <= 1) {
        return n;
    }

    int a = 0;
    int b = 1;

    for (int i = 2; i <= n; i++) {

        int c = a + b;

        a = b;
        b = c;
    }

    return b;
}
```

Complexity:
- Time: O(n).
- Space: O(1).

---

## 7. 0/1 Knapsack Problem

The Knapsack problem is a classic Dynamic Programming optimization problem.

You are given:
- A collection of items.
- Each item has a weight.
- Each item has a value.
- A bag has a maximum capacity.

The objective is to maximize the total value without exceeding the capacity.

### 7.1 Example

Items:

| Item | Weight | Value |
|---|---:|---:|
| A | 1 | 10 |
| B | 3 | 40 |
| C | 4 | 50 |
| D | 5 | 70 |

Bag capacity:

```text
W = 7
```

We must select items that maximize total value without exceeding weight 7.

One optimal selection:

```text
B + C

Weight = 3 + 4 = 7
Value = 40 + 50 = 90
```

### 7.2 Why Is It Called 0/1 Knapsack?

Each item can be selected only once.

For every item:

- 0 means exclude it.
- 1 means include it.

### 7.3 DP State

Define:

\[
dp[i][w]
\]

Meaning:

Maximum value achievable using the first i items with capacity w.

### 7.4 Transition

If the current item is too heavy:

\[
dp[i][w] = dp[i-1][w]
\]

Otherwise:

\[
dp[i][w] =
\max(
dp[i-1][w],
value_i + dp[i-1][w-weight_i]
)
\]

Two choices:
1. Exclude the item.
2. Include the item.

### 7.5 Java Implementation

```java
public int knapsack(
        int[] weights,
        int[] values,
        int capacity) {

    int n = weights.length;

    if (values.length != n || capacity < 0) {
        throw new IllegalArgumentException(
            "Invalid input"
        );
    }

    int[][] dp =
        new int[n + 1][capacity + 1];

    for (int i = 1; i <= n; i++) {

        int weight = weights[i - 1];

        int value = values[i - 1];

        for (int w = 0; w <= capacity; w++) {

            // Exclude current item.
            dp[i][w] = dp[i - 1][w];

            // Include current item if it fits.
            if (weight <= w) {

                dp[i][w] = Math.max(
                    dp[i][w],
                    value + dp[i - 1][w - weight]
                );
            }
        }
    }

    return dp[n][capacity];
}
```

### 7.6 Complexity

- Time: O(n × W).
- Space: O(n × W).

This is pseudo-polynomial complexity because it depends on the numeric capacity W, not just the number of input elements.

### 7.7 Space-Optimized Knapsack

Use a one-dimensional DP array.

```java
public int knapsack(
        int[] weights,
        int[] values,
        int capacity) {

    int[] dp = new int[capacity + 1];

    for (int i = 0; i < weights.length; i++) {

        for (int w = capacity;
             w >= weights[i];
             w--) {

            dp[w] = Math.max(
                dp[w],
                values[i] + dp[w - weights[i]]
            );
        }
    }

    return dp[capacity];
}
```

Complexity:
- Time: O(n × W).
- Space: O(W).

Important interview point:

For 0/1 Knapsack, iterate capacity backward.

This prevents using the same item multiple times in the same iteration.

### 7.8 0/1 Knapsack vs Unbounded Knapsack

| Feature | 0/1 Knapsack | Unbounded Knapsack |
|---|---|---|
| Item usage | Once | Unlimited |
| Capacity iteration | Backward | Forward |
| DP transition | Previous item row | Current item row or forward 1D state |
| Example | Selecting products | Unlimited coin or item selection |

For an unbounded one-dimensional knapsack, forward iteration allows the current item to be reused.

### 7.9 Real-World Applications

- Selecting projects under a budget.
- Resource allocation.
- Choosing workloads under memory constraints.
- Packing and logistics.
- Selecting features under a cost limit.

---

## 8. Longest Common Subsequence (LCS)

The Longest Common Subsequence problem finds the longest sequence that appears in two strings in the same relative order.

Characters do not need to be adjacent.

### 8.1 Example

```text
String A = "abcde"
String B = "ace"
```

Common subsequence:

```text
ace
```

Length:

```text
3
```

Another example:

```text
A = "AGGTAB"
B = "GXTXAYB"
```

One LCS:

```text
GTAB
```

Length = 4.

### 8.2 Subsequence vs Substring

| Feature | Subsequence | Substring |
|---|---|---|
| Characters consecutive? | No | Yes |
| Relative order maintained? | Yes | Yes |
| Example from ABCDE | ACE | BCD |

### 8.3 DP State

Define:

\[
dp[i][j]
\]

Meaning:

Length of the LCS between the first i characters of string A and the first j characters of string B.

### 8.4 Transition

If characters match:

\[
dp[i][j] = 1 + dp[i-1][j-1]
\]

If characters do not match:

\[
dp[i][j] =
\max(dp[i-1][j], dp[i][j-1])
\]

### 8.5 Java Implementation

```java
public int longestCommonSubsequence(
        String a,
        String b) {

    int m = a.length();
    int n = b.length();

    int[][] dp = new int[m + 1][n + 1];

    for (int i = 1; i <= m; i++) {

        for (int j = 1; j <= n; j++) {

            if (a.charAt(i - 1) ==
                b.charAt(j - 1)) {

                dp[i][j] =
                    1 + dp[i - 1][j - 1];

            } else {

                dp[i][j] = Math.max(
                    dp[i - 1][j],
                    dp[i][j - 1]
                );
            }
        }
    }

    return dp[m][n];
}
```

Complexity:
- Time: O(m × n).
- Space: O(m × n).

### 8.6 Reconstruct the Actual LCS

Sometimes an interviewer asks for the subsequence, not only its length.

```java
public String buildLCS(
        String a,
        String b) {

    int m = a.length();
    int n = b.length();

    int[][] dp = new int[m + 1][n + 1];

    for (int i = 1; i <= m; i++) {

        for (int j = 1; j <= n; j++) {

            if (a.charAt(i - 1) ==
                b.charAt(j - 1)) {

                dp[i][j] =
                    1 + dp[i - 1][j - 1];

            } else {

                dp[i][j] = Math.max(
                    dp[i - 1][j],
                    dp[i][j - 1]
                );
            }
        }
    }

    StringBuilder result = new StringBuilder();

    int i = m;
    int j = n;

    while (i > 0 && j > 0) {

        if (a.charAt(i - 1) ==
            b.charAt(j - 1)) {

            result.append(a.charAt(i - 1));

            i--;
            j--;

        } else if (dp[i - 1][j] >= dp[i][j - 1]) {

            i--;

        } else {

            j--;
        }
    }

    return result.reverse().toString();
}
```

The method returns one valid LCS. Multiple different LCS strings may exist.

### 8.7 Applications

- Comparing source code versions.
- Detecting common text.
- Version-control diff algorithms.
- DNA sequence analysis.
- Document comparison.

---

## 9. Longest Increasing Subsequence (LIS)

The Longest Increasing Subsequence problem finds the length of the longest strictly increasing subsequence in an array.

Elements do not need to be adjacent.

### 9.1 Example

Input:

```text
[10, 9, 2, 5, 3, 7, 101, 18]
```

One longest increasing subsequence:

```text
[2, 3, 7, 18]
```

Length:

```text
4
```

### 9.2 DP State

Define:

\[
dp[i]
\]

Meaning:

Length of the longest increasing subsequence ending at index i.

Initialize:

```text
dp[i] = 1
```

Every element forms a subsequence of length 1.

### 9.3 Transition

For every earlier index j:

If:

\[
nums[j] < nums[i]
\]

Then:

\[
dp[i] = \max(dp[i], dp[j] + 1)
\]

### 9.4 Java DP Solution

```java
public int lengthOfLIS(int[] nums) {

    int n = nums.length;

    if (n == 0) {
        return 0;
    }

    int[] dp = new int[n];

    Arrays.fill(dp, 1);

    int answer = 1;

    for (int i = 1; i < n; i++) {

        for (int j = 0; j < i; j++) {

            if (nums[j] < nums[i]) {

                dp[i] = Math.max(
                    dp[i],
                    dp[j] + 1
                );
            }
        }

        answer = Math.max(answer, dp[i]);
    }

    return answer;
}
```

Complexity:
- Time: O(n²).
- Space: O(n).

### 9.5 Optimized LIS Using Binary Search

The O(n²) solution can be optimized to O(n log n).

Maintain a list called `tails`.

`tails[i]` represents the smallest possible ending value of an increasing subsequence of length `i + 1` among the elements processed so far.

```java
public int lengthOfLIS(int[] nums) {

    int[] tails = new int[nums.length];

    int size = 0;

    for (int num : nums) {

        int left = 0;
        int right = size;

        while (left < right) {

            int mid = left + (right - left) / 2;

            if (tails[mid] < num) {
                left = mid + 1;
            } else {
                right = mid;
            }
        }

        tails[left] = num;

        if (left == size) {
            size++;
        }
    }

    return size;
}
```

Complexity:
- Time: O(n log n).
- Space: O(n).

Important:

The `tails` array is not necessarily an actual subsequence. It is a structure used to determine the optimal length.

For strictly increasing subsequences, use the first position whose value is greater than or equal to the current number.

For non-decreasing subsequences, the binary-search condition changes.

---

## 10. Grid-Based Dynamic Programming

Grid problems are common DP interview questions.

A grid can represent:
- A map.
- A maze.
- A matrix.
- A robot's movement.
- A cost-based path.
- A game board.

Typical movements:
- Right.
- Down.
- Sometimes diagonal.

### 10.1 Unique Paths

A robot starts at the top-left cell and must reach the bottom-right cell.

It can move only:
- Right.
- Down.

Find the number of unique paths.

Example:

```text
S  .  .
.  .  .
.  .  E
```

### 10.2 DP State

\[
dp[i][j]
\]

Meaning:

Number of ways to reach cell `(i, j)`.

### 10.3 Transition

To reach `(i, j)`, the robot must come from:
- Top cell `(i-1, j)`.
- Left cell `(i, j-1)`.

Therefore:

\[
dp[i][j] = dp[i-1][j] + dp[i][j-1]
\]

### 10.4 Java Implementation

```java
public int uniquePaths(int m, int n) {

    if (m <= 0 || n <= 0) {
        return 0;
    }

    int[][] dp = new int[m][n];

    for (int i = 0; i < m; i++) {
        dp[i][0] = 1;
    }

    for (int j = 0; j < n; j++) {
        dp[0][j] = 1;
    }

    for (int i = 1; i < m; i++) {

        for (int j = 1; j < n; j++) {

            dp[i][j] =
                dp[i - 1][j] +
                dp[i][j - 1];
        }
    }

    return dp[m - 1][n - 1];
}
```

Complexity:
- Time: O(m × n).
- Space: O(m × n).

### 10.5 Space-Optimized Unique Paths

Only the previous row and current row are needed. A single array is enough.

```java
public long uniquePaths(int m, int n) {

    if (m <= 0 || n <= 0) {
        return 0;
    }

    long[] dp = new long[n];

    Arrays.fill(dp, 1);

    for (int i = 1; i < m; i++) {

        for (int j = 1; j < n; j++) {

            dp[j] += dp[j - 1];
        }
    }

    return dp[n - 1];
}
```

Complexity:
- Time: O(m × n).
- Space: O(n).

Use `BigInteger` if the path count can exceed the range of `long`.

### 10.6 Minimum Path Sum

Given a grid containing non-negative numbers, find the minimum sum from the top-left to the bottom-right.

Only right and down movements are allowed.

Example:

```text
1  3  1
1  5  1
4  2  1
```

One minimum-cost path:

```text
1 -> 3 -> 1 -> 1 -> 1
```

Total:

```text
7
```

DP transition:

\[
dp[i][j] =
grid[i][j] +
\min(dp[i-1][j], dp[i][j-1])
\]

Java:

```java
public int minPathSum(int[][] grid) {

    int m = grid.length;
    int n = grid[0].length;

    int[][] dp = new int[m][n];

    dp[0][0] = grid[0][0];

    for (int i = 1; i < m; i++) {

        dp[i][0] =
            dp[i - 1][0] + grid[i][0];
    }

    for (int j = 1; j < n; j++) {

        dp[0][j] =
            dp[0][j - 1] + grid[0][j];
    }

    for (int i = 1; i < m; i++) {

        for (int j = 1; j < n; j++) {

            dp[i][j] =
                grid[i][j] +
                Math.min(
                    dp[i - 1][j],
                    dp[i][j - 1]
                );
        }
    }

    return dp[m - 1][n - 1];
}
```

Time: O(m × n).

Space: O(m × n).

### 10.7 Grid DP vs Grid BFS

| Problem | Preferred Technique |
|---|---|
| Count paths with right/down movement | DP |
| Minimum sum with weighted cells | DP |
| Minimum number of moves in an unweighted grid | BFS |
| Find all possible paths | DFS/backtracking |
| Shortest path with non-negative cell costs | Dijkstra or an appropriate shortest-path algorithm |

---

# Part 3: Greedy Algorithms

## 11. Greedy Algorithm Fundamentals

A Greedy Algorithm makes the best-looking choice at each step with the expectation that these local choices lead to a globally optimal solution.

It does not usually reconsider previous decisions.

### 11.1 Example: Activity Selection

Suppose we have activities with start and end times.

| Activity | Start | End |
|---|---:|---:|
| A | 1 | 3 |
| B | 2 | 5 |
| C | 4 | 6 |
| D | 6 | 8 |
| E | 5 | 9 |

Goal: Select the maximum number of non-overlapping activities.

Greedy strategy:
- Sort by finishing time.
- Select the activity that finishes earliest.
- Continue selecting compatible activities.

One valid selection:

```text
A -> C -> D
```

### 11.2 Java Implementation

```java
record Activity(int start, int end) {}

public int maxActivities(
        List<Activity> activities) {

    activities.sort(
        Comparator.comparingInt(Activity::end)
    );

    int count = 0;

    int lastEnd = Integer.MIN_VALUE;

    for (Activity activity : activities) {

        if (activity.start() >= lastEnd) {

            count++;

            lastEnd = activity.end();
        }
    }

    return count;
}
```

Time:
- Sorting: O(n log n).
- Traversal: O(n).
- Total: O(n log n).

Space depends on the sorting implementation and whether the input is copied.

### 11.3 Why Does Greedy Work Here?

Choosing the activity that finishes earliest leaves the maximum possible remaining time for future activities.

An exchange argument can show that an optimal solution can be transformed to include this earliest-finishing activity without reducing the number of selected activities.

### 11.4 Common Greedy Problems

| Problem | Greedy Strategy |
|---|---|
| Activity Selection | Earliest finishing time |
| Fractional Knapsack | Highest value-to-weight ratio |
| Huffman Coding | Merge two smallest frequencies |
| Minimum Platforms | Process sorted arrival/departure times |
| Job Sequencing | Schedule high-profit jobs within deadlines |
| Jump Game | Track farthest reachable index |
| Gas Station | Track total and current fuel balance |
| Interval Scheduling | Sort by ending time |

### 11.5 Fractional Knapsack

Unlike 0/1 Knapsack, items can be divided.

Select items according to:

\[
ratio = \frac{value}{weight}
\]

Choose items with the highest value-to-weight ratio first.

Example:

| Item | Weight | Value | Ratio |
|---|---:|---:|---:|
| A | 10 | 60 | 6 |
| B | 20 | 100 | 5 |
| C | 30 | 120 | 4 |

If capacity is 50:
- Take A completely.
- Take B completely.
- Take 20 units of C.

This is optimal for the fractional version.

### 11.6 Greedy vs Dynamic Programming

| Feature | Greedy | Dynamic Programming |
|---|---|---|
| Decision | Local choice | Considers state transitions |
| Revisits decisions | Usually no | Combines optimal subproblem results |
| Complexity | Often lower | Often higher |
| Correctness | Requires a proof of greedy choice | Requires valid state and recurrence |
| Example | Activity Selection | 0/1 Knapsack |

Important interview point:

Greedy does not always produce an optimal result.

For example, 0/1 Knapsack cannot generally be solved optimally by simply choosing the highest value-to-weight ratio.

---

# Part 4: Backtracking

## 12. Backtracking Fundamentals

Backtracking is an algorithmic technique that explores possible solutions by making choices and undoing them when they do not lead to a valid solution.

It follows:

1. Choose.
2. Explore.
3. Undo.

Backtracking is commonly implemented using recursion.

### 12.1 General Backtracking Structure

```java
void backtrack(State state) {

    if (isSolution(state)) {
        saveSolution(state);
        return;
    }

    for (Choice choice : getChoices(state)) {

        if (!isValid(choice, state)) {
            continue;
        }

        makeChoice(choice, state);

        backtrack(state);

        undoChoice(choice, state);
    }
}
```

### 12.2 Example: Generate All Subsets

Input:

```text
[1, 2, 3]
```

Possible subsets:

```text
[]
[1]
[2]
[3]
[1, 2]
[1, 3]
[2, 3]
[1, 2, 3]
```

Each element has two choices:
- Include.
- Exclude.

### 12.3 Java Implementation

```java
public List<List<Integer>> subsets(int[] nums) {

    List<List<Integer>> result =
        new ArrayList<>();

    backtrack(
        nums,
        0,
        new ArrayList<>(),
        result
    );

    return result;
}

private void backtrack(
        int[] nums,
        int index,
        List<Integer> current,
        List<List<Integer>> result) {

    if (index == nums.length) {

        result.add(new ArrayList<>(current));

        return;
    }

    // Choice 1: Exclude current element.
    backtrack(
        nums,
        index + 1,
        current,
        result
    );

    // Choice 2: Include current element.
    current.add(nums[index]);

    backtrack(
        nums,
        index + 1,
        current,
        result
    );

    // Undo the choice.
    current.remove(current.size() - 1);
}
```

Complexity:
- Time: O(n × 2ⁿ), including copying each subset.
- Auxiliary recursion space: O(n), excluding output storage.
- Output storage: O(n × 2ⁿ).

### 12.4 Example: Generate Permutations

Input:

```text
[1, 2, 3]
```

Output:

```text
[1, 2, 3]
[1, 3, 2]
[2, 1, 3]
[2, 3, 1]
[3, 1, 2]
[3, 2, 1]
```

Java:

```java
public List<List<Integer>> permute(int[] nums) {

    List<List<Integer>> result =
        new ArrayList<>();

    boolean[] used =
        new boolean[nums.length];

    backtrack(
        nums,
        used,
        new ArrayList<>(),
        result
    );

    return result;
}

private void backtrack(
        int[] nums,
        boolean[] used,
        List<Integer> current,
        List<List<Integer>> result) {

    if (current.size() == nums.length) {

        result.add(new ArrayList<>(current));

        return;
    }

    for (int i = 0; i < nums.length; i++) {

        if (used[i]) {
            continue;
        }

        used[i] = true;

        current.add(nums[i]);

        backtrack(
            nums,
            used,
            current,
            result
        );

        current.remove(current.size() - 1);

        used[i] = false;
    }
}
```

Complexity:
- Time: O(n × n!).
- Auxiliary space: O(n), excluding output.
- Output storage: O(n × n!).

### 12.5 Backtracking with Pruning

Pruning means stopping exploration when a partial solution cannot possibly lead to a valid answer.

Example:

In a combination-sum problem, if all candidate values are positive and the current sum exceeds the target, stop exploring that branch.

```java
if (currentSum > target) {
    return;
}
```

Pruning can significantly reduce unnecessary work, although worst-case complexity may remain exponential.

### 12.6 Common Backtracking Problems

| Problem | Technique |
|---|---|
| Subsets | Include/exclude |
| Permutations | Used array or swapping |
| Combination Sum | Recursive choice with pruning |
| N-Queens | Column and diagonal validation |
| Sudoku Solver | Try candidate values |
| Word Search | DFS with backtracking |
| Generate Parentheses | Track open/close counts |

### 12.7 Backtracking vs DP

| Feature | Backtracking | Dynamic Programming |
|---|---|---|
| Goal | Explore valid possibilities | Reuse subproblem results |
| Search | Often explores a search tree | Calculates states |
| Repeated states | May repeat | Stores results |
| Optimization | Pruning | Memoization/tabulation |
| Example | N-Queens | LCS |

Backtracking can be combined with memoization when multiple search paths reach the same state.

---

# Part 5: Sliding Window Optimization

## 13. Sliding Window Fundamentals

Sliding Window is an algorithmic technique used to process contiguous subarrays or substrings efficiently.

Instead of recalculating information for every possible window, maintain a moving window and update its state as elements enter or leave.

Two main types:

1. Fixed-size sliding window.
2. Variable-size sliding window.

### 13.1 Fixed-Size Sliding Window

Example:

Find the maximum sum of any subarray of size K.

Input:

```text
[2, 1, 5, 1, 3, 2]
```

K:

```text
3
```

Windows:

```text
[2, 1, 5] = 8
[1, 5, 1] = 7
[5, 1, 3] = 9
[1, 3, 2] = 6
```

Answer:

```text
9
```

### 13.2 Brute Force

Recalculate every window independently.

Time complexity: O(n × k).

### 13.3 Optimized Sliding Window

1. Calculate the first window sum.
2. Add the next element.
3. Remove the element that leaves the window.
4. Update the maximum.

```java
public int maxSumSubarray(
        int[] nums,
        int k) {

    if (k <= 0 || k > nums.length) {
        throw new IllegalArgumentException(
            "Invalid window size"
        );
    }

    int windowSum = 0;

    for (int i = 0; i < k; i++) {
        windowSum += nums[i];
    }

    int maxSum = windowSum;

    for (int i = k; i < nums.length; i++) {

        windowSum += nums[i];

        windowSum -= nums[i - k];

        maxSum = Math.max(maxSum, windowSum);
    }

    return maxSum;
}
```

Time: O(n).

Space: O(1).

Use `long` instead of `int` when the sum may overflow.

### 13.4 Variable-Size Sliding Window

Example:

Find the minimum length of a contiguous subarray whose sum is at least a target.

For strictly positive array elements:

```text
nums = [2, 3, 1, 2, 4, 3]
target = 7
```

Answer:

```text
2
```

Because:

```text
[4, 3] = 7
```

Java:

```java
public int minSubArrayLen(
        int target,
        int[] nums) {

    int left = 0;

    long sum = 0;

    int answer = Integer.MAX_VALUE;

    for (int right = 0;
         right < nums.length;
         right++) {

        sum += nums[right];

        while (sum >= target) {

            answer = Math.min(
                answer,
                right - left + 1
            );

            sum -= nums[left];

            left++;
        }
    }

    return answer == Integer.MAX_VALUE
        ? 0
        : answer;
}
```

Time: O(n).

Space: O(1).

Important:

This standard shrinking-window technique relies on positive array elements. With negative values, increasing the window can reduce the sum, so the same monotonic behavior does not hold.

### 13.5 Longest Substring Without Repeating Characters

Given:

```text
abcabcbb
```

Longest substring without duplicate characters:

```text
abc
```

Length:

```text
3
```

Java:

```java
public int lengthOfLongestSubstring(
        String s) {

    Map<Character, Integer> lastSeen =
        new HashMap<>();

    int left = 0;

    int maxLength = 0;

    for (int right = 0;
         right < s.length();
         right++) {

        char current = s.charAt(right);

        if (lastSeen.containsKey(current)) {

            left = Math.max(
                left,
                lastSeen.get(current) + 1
            );
        }

        lastSeen.put(current, right);

        maxLength = Math.max(
            maxLength,
            right - left + 1
        );
    }

    return maxLength;
}
```

Time: O(n) expected.

Space: O(min(n, character-set size)).

### 13.6 Sliding Window Patterns

| Problem | Technique |
|---|---|
| Maximum sum of K elements | Fixed window |
| Minimum subarray sum at least target | Variable window for positive values |
| Longest substring without duplicates | HashMap + variable window |
| Longest substring with at most K distinct characters | Frequency map |
| Find all anagrams | Fixed window + frequency counts |
| Minimum window substring | Frequency map + shrinking window |
| Maximum of each window | Monotonic deque |

### 13.7 Sliding Window vs Two Pointers

| Feature | Sliding Window | Two Pointers |
|---|---|---|
| Main purpose | Contiguous range | Pair or range traversal |
| Window | Maintains a range | May or may not |
| Typical use | Subarrays and substrings | Sorted arrays, partitioning |
| Example | Longest unique substring | Two Sum in sorted array |

Sliding Window is often a specialized use of two pointers.

---

# Part 6: Bit Manipulation

## 14. Bit Manipulation Fundamentals

Bit Manipulation operates directly on the binary representation of numbers.

It uses bitwise operators to inspect, set, clear, toggle, and shift individual bits.

Useful in:
- Performance-sensitive code.
- Bitmask DP.
- Permissions.
- Flags.
- Compression.
- Subset generation.
- Competitive programming.

### 14.1 Binary Representation

Decimal 10:

```text
1010
```

Decimal 5:

```text
0101
```

Java:

```java
System.out.println(
    Integer.toBinaryString(10)
);
```

Output:

```text
1010
```

### 14.2 Bitwise Operators

| Operator | Name | Description |
|---|---|---|
| `&` | AND | 1 only when both bits are 1 |
| `\|` | OR | 1 when either bit is 1 |
| `^` | XOR | 1 when bits differ |
| `~` | NOT | Inverts all bits |
| `<<` | Left Shift | Shifts bits left |
| `>>` | Signed Right Shift | Shifts bits right, preserving sign |
| `>>>` | Unsigned Right Shift | Shifts bits right, filling with zeros |

### 14.3 AND Operator

```text
  1010
& 1100
------
  1000
```

Java:

```java
int result = 10 & 12;
```

Result:

```text
8
```

### 14.4 OR Operator

```text
  1010
| 1100
------
  1110
```

Java:

```java
int result = 10 | 12;
```

Result:

```text
14
```

### 14.5 XOR Operator

```text
  1010
^ 1100
------
  0110
```

Java:

```java
int result = 10 ^ 12;
```

Result:

```text
6
```

Important XOR properties:

```text
a ^ 0 = a
a ^ a = 0
a ^ b = b ^ a
(a ^ b) ^ c = a ^ (b ^ c)
```

XOR is useful for finding an element that appears once when all other elements appear exactly twice.

### 14.6 NOT Operator

NOT flips every bit.

```java
int result = ~5;
```

In Java, `int` is a signed 32-bit integer, so:

```text
~5 = -6
```

This follows from two's-complement representation:

\[
\sim x = -x - 1
\]

### 14.7 Left Shift

```java
int result = 5 << 1;
```

Binary:

```text
00000101
```

After shifting left:

```text
00001010
```

Result:

```text
10
```

For values where overflow does not occur, shifting left by one is equivalent to multiplying by 2.

### 14.8 Right Shift

```java
int result = 8 >> 1;
```

Binary:

```text
00001000
```

After shifting:

```text
00000100
```

Result:

```text
4
```

### 14.9 Signed vs Unsigned Right Shift

`>>` preserves the sign bit.

`>>>` fills the leftmost positions with zeros.

Example:

```java
int x = -8;

System.out.println(x >> 1);

System.out.println(x >>> 1);
```

The results differ because one preserves sign extension while the other performs zero-fill shifting.

### 14.10 Check Whether a Number Is Even or Odd

Use the least significant bit.

```java
public boolean isEven(int n) {

    return (n & 1) == 0;
}
```

If the last bit is:
- 0: even.
- 1: odd.

### 14.11 Check Whether a Number Is a Power of Two

A positive power of two contains exactly one set bit.

Examples:

```text
1  = 0001
2  = 0010
4  = 0100
8  = 1000
```

Trick:

\[
n \& (n-1) = 0
\]

Java:

```java
public boolean isPowerOfTwo(int n) {

    return n > 0 &&
           (n & (n - 1)) == 0;
}
```

### 14.12 Count Set Bits

Set bits are bits containing 1.

Example:

```text
Number = 13

Binary = 1101

Set bits = 3
```

Java built-in:

```java
int count = Integer.bitCount(13);
```

Manual Brian Kernighan algorithm:

```java
public int countSetBits(int n) {

    int count = 0;

    while (n != 0) {

        n = n & (n - 1);

        count++;
    }

    return count;
}
```

Each iteration removes the rightmost set bit.

For a negative `int`, this loop still terminates and counts set bits in its 32-bit representation.

### 14.13 Find the Unique Element

Every element appears twice except one element.

Input:

```text
[4, 1, 2, 1, 2]
```

Output:

```text
4
```

Use XOR:

```java
public int singleNumber(int[] nums) {

    int result = 0;

    for (int num : nums) {

        result ^= num;
    }

    return result;
}
```

Why?

Duplicate values cancel each other:

```text
a ^ a = 0
```

And:

```text
a ^ 0 = a
```

Complexity:
- Time: O(n).
- Space: O(1).

### 14.14 Find the Rightmost Set Bit

Expression:

\[
n \& (-n)
\]

Java:

```java
int rightmostSetBit = n & -n;
```

Example:

```text
n = 12

Binary = 1100

Rightmost set bit = 0100
```

This technique is also used in Fenwick Trees (Binary Indexed Trees).

### 14.15 Set, Clear, Toggle, and Check a Bit

Suppose we want to operate on bit position `i`.

**Set a bit**

```java
n = n | (1 << i);
```

**Clear a bit**

```java
n = n & ~(1 << i);
```

**Toggle a bit**

```java
n = n ^ (1 << i);
```

**Check a bit**

```java
boolean isSet = (n & (1 << i)) != 0;
```

For safe handling of all positions in an `int`, Java masks shift distances to the low five bits. Be careful with positions outside 0–31 and use `1L << i` for `long` bitmasks.

### 14.16 Bitmasking

A bitmask represents multiple Boolean states using bits in a single integer.

Example: Three permissions.

```text
Read    = 001
Write   = 010
Delete  = 100
```

Combine permissions:

```java
int READ = 1;
int WRITE = 2;
int DELETE = 4;

int permissions = READ | WRITE;
```

Check permission:

```java
boolean canRead =
    (permissions & READ) != 0;
```

Add permission:

```java
permissions |= DELETE;
```

Remove permission:

```java
permissions &= ~WRITE;
```

### 14.17 Generate All Subsets Using Bitmasking

For an array of n elements, there are:

\[
2^n
\]

possible subsets.

Each integer from 0 to `2ⁿ - 1` represents one subset.

```java
public List<List<Integer>> subsets(int[] nums) {

    List<List<Integer>> result =
        new ArrayList<>();

    int total = 1 << nums.length;

    for (int mask = 0; mask < total; mask++) {

        List<Integer> current =
            new ArrayList<>();

        for (int i = 0; i < nums.length; i++) {

            if ((mask & (1 << i)) != 0) {

                current.add(nums[i]);
            }
        }

        result.add(current);
    }

    return result;
}
```

Complexity:
- Time: O(n × 2ⁿ).
- Space: O(n × 2ⁿ) including output.

For large n, `1 << n` can overflow or produce an invalid count. This approach is intended for relatively small arrays.

### 14.18 Java Bit Utility Methods

| Method | Description |
|---|---|
| `Integer.bitCount(n)` | Counts set bits |
| `Integer.toBinaryString(n)` | Binary representation |
| `Integer.highestOneBit(n)` | Highest set bit |
| `Integer.lowestOneBit(n)` | Lowest set bit |
| `Integer.numberOfLeadingZeros(n)` | Leading zero count |
| `Integer.numberOfTrailingZeros(n)` | Trailing zero count |
| `Integer.rotateLeft(n, d)` | Rotate bits left |
| `Integer.rotateRight(n, d)` | Rotate bits right |

---

# Part 7: Advanced DP and Optimization Patterns

## 15. Common Dynamic Programming Patterns

Understanding DP patterns is more important than memorizing isolated solutions.

| Pattern | State Example | Common Problems |
|---|---|---|
| Linear DP | `dp[i]` | Fibonacci, Climbing Stairs |
| Grid DP | `dp[i][j]` | Unique Paths, Minimum Path Sum |
| Knapsack DP | `dp[i][capacity]` | 0/1 Knapsack, Subset Sum |
| String DP | `dp[i][j]` | LCS, Edit Distance |
| Subsequence DP | `dp[i]` | LIS |
| Interval DP | `dp[l][r]` | Matrix Chain Multiplication |
| Bitmask DP | `dp[mask]` | Traveling Salesperson for small n |
| Tree DP | `dp[node][state]` | House Robber III |
| State Machine DP | `dp[day][state]` | Stock Buy/Sell |
| Digit DP | State over digit position | Counting numbers under constraints |

### 15.1 Climbing Stairs

You can climb either one or two steps at a time.

How many distinct ways can you reach step n?

Recurrence:

\[
dp[n] = dp[n-1] + dp[n-2]
\]

Java:

```java
public int climbStairs(int n) {

    if (n <= 2) {
        return n;
    }

    int one = 1;
    int two = 2;

    for (int i = 3; i <= n; i++) {

        int current = one + two;

        one = two;
        two = current;
    }

    return two;
}
```

Time: O(n).

Space: O(1).

### 15.2 House Robber

You cannot rob two adjacent houses.

Find the maximum amount of money.

DP transition:

\[
dp[i] =
\max(dp[i-1], dp[i-2] + nums[i])
\]

Java:

```java
public int rob(int[] nums) {

    int previousTwo = 0;
    int previousOne = 0;

    for (int num : nums) {

        int current = Math.max(
            previousOne,
            previousTwo + num
        );

        previousTwo = previousOne;

        previousOne = current;
    }

    return previousOne;
}
```

Time: O(n).

Space: O(1).

### 15.3 Coin Change

Given coin denominations and a target amount, find the minimum number of coins required.

Example:

```text
coins = [1, 2, 5]
amount = 11
```

Answer:

```text
3

5 + 5 + 1
```

Java:

```java
public int coinChange(
        int[] coins,
        int amount) {

    int[] dp = new int[amount + 1];

    Arrays.fill(dp, amount + 1);

    dp[0] = 0;

    for (int current = 1;
         current <= amount;
         current++) {

        for (int coin : coins) {

            if (coin <= current) {

                dp[current] = Math.min(
                    dp[current],
                    dp[current - coin] + 1
                );
            }
        }
    }

    return dp[amount] > amount
        ? -1
        : dp[amount];
}
```

Time: O(amount × number of coin types).

Space: O(amount).

This is an unbounded DP pattern because each denomination can be reused.

### 15.4 Edit Distance

Edit Distance calculates the minimum number of operations required to convert one string into another.

Allowed operations:
- Insert.
- Delete.
- Replace.

DP state:

```text
dp[i][j] = minimum edits to convert
           first i characters of A
           into first j characters of B
```

If characters match:

\[
dp[i][j] = dp[i-1][j-1]
\]

Otherwise:

\[
dp[i][j] =
1 + \min(
dp[i-1][j],
dp[i][j-1],
dp[i-1][j-1]
)
\]

Complexity:
- Time: O(m × n).
- Space: O(m × n).

---

## 16. Sliding Window Optimization with Monotonic Deque

A monotonic deque is useful when we need the maximum or minimum value in every fixed-size sliding window.

Example:

```text
nums = [1, 3, -1, -3, 5, 3, 6, 7]
k = 3
```

Maximum of each window:

```text
[3, 3, 5, 5, 6, 7]
```

### 16.1 Core Idea

Maintain a deque of indices.

For a maximum window:
- Remove indices outside the current window from the front.
- Remove smaller or equal values from the back.
- The front always represents the maximum element.

### 16.2 Java Implementation

```java
public int[] maxSlidingWindow(
        int[] nums,
        int k) {

    if (k <= 0 || k > nums.length) {
        throw new IllegalArgumentException(
            "Invalid window size"
        );
    }

    int[] result =
        new int[nums.length - k + 1];

    Deque<Integer> deque =
        new ArrayDeque<>();

    for (int i = 0; i < nums.length; i++) {

        // Remove indices outside the window.
        while (!deque.isEmpty() &&
               deque.peekFirst() <= i - k) {

            deque.pollFirst();
        }

        // Maintain decreasing values.
        while (!deque.isEmpty() &&
               nums[deque.peekLast()] <= nums[i]) {

            deque.pollLast();
        }

        deque.offerLast(i);

        if (i >= k - 1) {

            result[i - k + 1] =
                nums[deque.peekFirst()];
        }
    }

    return result;
}
```

Complexity:
- Time: O(n).
- Space: O(k).

Each index is added and removed at most once.

---

## 17. DP vs Greedy vs Backtracking

These three techniques can solve similar-looking problems but use different approaches.

| Feature | Dynamic Programming | Greedy | Backtracking |
|---|---|---|---|
| Main idea | Reuse optimal subproblems | Make locally best choice | Explore possible choices |
| Stores state | Usually | Usually not | Current path/state |
| Revisits choices | Via state transitions | No | Yes, by undoing |
| Optimization | Avoid repeated work | Reduce decision space | Prune invalid branches |
| Common complexity | Polynomial or pseudo-polynomial | Often polynomial | Often exponential |
| Example | 0/1 Knapsack | Activity Selection | N-Queens |

### How to Choose?

Ask these questions:

**Question 1: Are there overlapping subproblems?**

If yes, consider DP.

**Question 2: Can a locally optimal decision be proven to lead to a global optimum?**

If yes, consider Greedy.

**Question 3: Do I need to explore combinations, permutations, or all possible valid solutions?**

Consider Backtracking.

**Question 4: Is the problem about a contiguous subarray or substring?**

Consider Sliding Window or Two Pointers.

**Question 5: Does the problem involve binary flags, subsets, or individual bits?**

Consider Bit Manipulation or Bitmask DP.

---

# Part 8: Interview Problem-Solving Framework

## 18. How to Solve DP Problems in Interviews

Use this structure when explaining your solution.

### Step 1: Start with the Brute Force

Explain the recursive choices.

For example, in 0/1 Knapsack:

```text
For each item:
    Include it
    OR
    Exclude it
```

### Step 2: Identify Repeated Subproblems

Check whether the same state is calculated repeatedly.

### Step 3: Define the DP State

Example:

```text
dp[i][w] = maximum value using
           first i items
           with capacity w
```

### Step 4: Derive the Transition

Explain why the current state depends on previous states.

### Step 5: Define Base Cases

Example:

```text
dp[0][w] = 0
dp[i][0] = 0
```

### Step 6: Implement Memoization or Tabulation

Start with the version that is easiest to explain and verify.

### Step 7: Optimize Space

If only previous states are needed, consider reducing the DP table.

### Step 8: Analyze Complexity

Explain:
- Number of states.
- Work per state.
- Memory required.

---

## 19. Common Interview Mistakes

### Recursion and DP

- Missing base cases.
- Incorrect state definition.
- Incorrect transition.
- Forgetting memoization.
- Confusing index and element value.
- Using an incorrect iteration order.
- Overlooking integer overflow.
- Optimizing space before validating the recurrence.

### Knapsack

- Using forward iteration for 0/1 Knapsack.
- Accidentally selecting an item multiple times.
- Confusing 0/1 and unbounded versions.

### LCS and LIS

- Confusing subsequence with substring.
- Forgetting that LCS uses two indices.
- Assuming the LIS `tails` array is the actual subsequence.
- Using the wrong binary-search condition for strictly increasing versus non-decreasing sequences.

### Grid DP

- Missing first-row or first-column initialization.
- Accessing invalid cells.
- Forgetting obstacles.
- Using `int` where path counts can overflow.

### Greedy

- Assuming every locally optimal decision is globally optimal.
- Not proving the greedy choice.
- Sorting by the wrong attribute.

### Backtracking

- Forgetting to undo a choice.
- Adding the same mutable list to the result without copying.
- Not pruning invalid branches.
- Forgetting duplicate handling.

### Sliding Window

- Using variable-window logic when negative values invalidate its assumptions.
- Incorrectly moving the left pointer.
- Forgetting to remove expired elements.
- Confusing window length with endpoint difference.

### Bit Manipulation

- Ignoring Java's signed integer representation.
- Using an invalid shift position.
- Forgetting operator precedence.
- Using `1 << n` when n may be too large.
- Forgetting that `~` flips all bits, not just the visible binary digits.

---

# Part 9: Complexity Cheat Sheet

| Algorithm / Problem | Time Complexity | Auxiliary Space |
|---|---:|---:|
| Factorial recursion | O(n) | O(n) |
| Fibonacci plain recursion | O(2ⁿ) upper bound | O(n) |
| Fibonacci memoization | O(n) | O(n) |
| Fibonacci tabulation | O(n) | O(n) |
| Fibonacci optimized | O(n) | O(1) |
| 0/1 Knapsack | O(n × W) | O(n × W) |
| Optimized Knapsack | O(n × W) | O(W) |
| LCS | O(m × n) | O(m × n) |
| LIS basic DP | O(n²) | O(n) |
| LIS optimized | O(n log n) | O(n) |
| Unique Paths | O(m × n) | O(m × n) |
| Minimum Path Sum | O(m × n) | O(m × n) |
| Activity Selection | O(n log n) | Depends on sorting |
| Generate Subsets | O(n × 2ⁿ) | O(n) auxiliary, excluding output |
| Generate Permutations | O(n × n!) | O(n) auxiliary, excluding output |
| Fixed Sliding Window | O(n) | O(1) |
| Longest Unique Substring | O(n) expected | O(character set) |
| Maximum Sliding Window | O(n) | O(k) |
| Count Set Bits | O(number of set bits) | O(1) |

---

# Part 10: Important SDE-2 Interview Questions

## Dynamic Programming

**Q1. What is Dynamic Programming?**

Dynamic Programming is an optimization technique that stores results of previously solved subproblems to avoid repeated calculations.

**Q2. What are the two main properties of DP?**

Overlapping subproblems and optimal substructure.

**Q3. What is memoization?**

Memoization is a top-down DP approach that uses recursion and caches computed results.

**Q4. What is tabulation?**

Tabulation is a bottom-up DP approach that builds a solution iteratively using previously calculated states.

**Q5. What is the difference between memoization and tabulation?**

Memoization uses recursion and computes states when needed. Tabulation computes states in an iterative order.

**Q6. How do you identify a DP problem?**

Look for repeated subproblems and optimization or counting questions such as maximum value, minimum cost, number of ways, and longest subsequence.

**Q7. Can every recursive problem be converted into DP?**

No. DP is most beneficial when subproblems overlap or when a useful state-based recurrence exists.

**Q8. What is state transition?**

It is the formula used to calculate the current DP state from smaller or previously computed states.

**Q9. What is space optimization in DP?**

It means storing only the previous states required to calculate future states instead of keeping the complete DP table.

**Q10. Why is 0/1 Knapsack pseudo-polynomial?**

Its time complexity O(n × W) depends on the numeric capacity W, which can be exponentially large relative to the number of bits needed to represent W.

## Greedy and Backtracking

**Q11. What is a Greedy Algorithm?**

It makes a locally optimal choice at each step. A proof is required to establish that these choices produce a globally optimal solution.

**Q12. Does Greedy always produce an optimal solution?**

No. It works only for problems with a valid greedy-choice property.

**Q13. What is Backtracking?**

Backtracking explores possible solutions and undoes choices when a branch cannot produce a valid solution.

**Q14. What is pruning?**

Pruning eliminates branches that cannot lead to a valid or better solution.

**Q15. What is the difference between Backtracking and DP?**

Backtracking explores candidate solutions. DP stores and reuses results of repeated subproblems.

## Sliding Window

**Q16. When should you use Sliding Window?**

When the problem involves contiguous subarrays or substrings and the window can be updated efficiently as its boundaries move.

**Q17. What is the difference between fixed and variable Sliding Window?**

Fixed windows maintain a constant size. Variable windows expand or shrink according to a condition.

**Q18. Can Sliding Window handle negative numbers?**

Some sliding-window problems can, but the standard variable-size sum technique that shrinks while the sum exceeds a target relies on positive values. For arrays containing negative numbers, prefix sums, HashMaps, or monotonic queues may be required.

## Bit Manipulation

**Q19. What is XOR?**

XOR returns 1 when two corresponding bits are different.

**Q20. How do you check whether a number is a power of two?**

Check:

```java
n > 0 && (n & (n - 1)) == 0
```

**Q21. How do you count set bits?**

Use `Integer.bitCount(n)` or Brian Kernighan's algorithm.

**Q22. How do you find the unique element when all other elements appear twice?**

XOR all elements because equal values cancel each other.

**Q23. What is bitmasking?**

Bitmasking represents multiple Boolean states using individual bits of an integer.

---

# Part 11: Practical Preparation Roadmap

## Priority 1 — Must Know

- [ ] Recursion and base cases.
- [ ] Recursion tree and stack behavior.
- [ ] Memoization.
- [ ] Tabulation.
- [ ] Fibonacci and Climbing Stairs.
- [ ] House Robber.
- [ ] 0/1 Knapsack.
- [ ] Coin Change.
- [ ] Longest Common Subsequence.
- [ ] Longest Increasing Subsequence.
- [ ] Unique Paths.
- [ ] Minimum Path Sum.
- [ ] Activity Selection.
- [ ] Subsets and Permutations.
- [ ] Fixed and variable Sliding Window.
- [ ] Longest Substring Without Repeating Characters.
- [ ] Basic Bit Manipulation.

## Priority 2 — Important for SDE-2

- [ ] Space-optimized DP.
- [ ] Edit Distance.
- [ ] Subset Sum.
- [ ] Partition Equal Subset Sum.
- [ ] Longest Palindromic Subsequence.
- [ ] Maximum Sliding Window.
- [ ] Combination Sum.
- [ ] N-Queens.
- [ ] Word Search.
- [ ] Greedy interval scheduling.
- [ ] Bitmask-based subset generation.

## Priority 3 — Advanced

- [ ] Matrix Chain Multiplication.
- [ ] Interval DP.
- [ ] Tree DP.
- [ ] Bitmask DP.
- [ ] Digit DP.
- [ ] State Machine DP.
- [ ] Traveling Salesperson Problem.
- [ ] Advanced monotonic queue problems.

## Final Interview Strategy

For a DP problem, explain the state, transition, base cases, and complexity before writing code.

For a Greedy problem, explain why the local choice is safe.

For a Backtracking problem, explain the choices, constraints, and undo operation.

For a Sliding Window problem, explain what the window represents and why moving its boundaries preserves correctness.

For a Bit Manipulation problem, write the binary representation and explain how the operators change the bits.

**The most important SDE-2 skill is pattern recognition:** identify the structure of the problem, select the appropriate algorithmic technique, justify its correctness, and implement it cleanly in Java.


# 17.9 Java Coding Interview Practice

## 1. Introduction

Java coding interviews for SDE-2 roles evaluate more than whether code produces the correct output. Interviewers typically assess:

- Problem-solving and algorithm selection.
- Knowledge of Java Collections and APIs.
- Clean, readable, maintainable code.
- Time and space complexity.
- Edge-case handling.
- Object-oriented design.
- Concurrency and thread safety.
- Ability to explain trade-offs.

For an engineer with approximately five years of experience, prepare to solve problems using both core Java and practical engineering patterns.

### Recommended problem-solving approach

Use this sequence during interviews:

1. Clarify input, output, constraints, and edge cases.
2. Explain a straightforward solution.
3. Identify opportunities to optimize.
4. Select appropriate data structures.
5. Write clean Java code.
6. Analyze time and space complexity.
7. Walk through a sample input.
8. Discuss production considerations if relevant.

---

# 2. Collections-Based Problems

Java Collections are among the most frequently tested areas in coding interviews.

## 2.1 Remove duplicates from a List

**Problem:** Given a list of integers, remove duplicates while preserving insertion order.

```java
List<Integer> numbers =
    Arrays.asList(10, 20, 10, 30, 20, 40);

Set<Integer> unique = new LinkedHashSet<>(numbers);

List<Integer> result = new ArrayList<>(unique);

System.out.println(result);
// [10, 20, 30, 40]
```

**Why LinkedHashSet?**

- `HashSet` removes duplicates but does not guarantee insertion order.
- `LinkedHashSet` removes duplicates and preserves insertion order.
- `TreeSet` removes duplicates and sorts elements.

Complexity: O(n) expected time and O(n) space.

## 2.2 Find the second-largest distinct number

```java
public static Integer secondLargest(List<Integer> numbers) {

    Integer largest = null;
    Integer second = null;

    for (Integer number : numbers) {

        if (largest == null || number > largest) {
            second = largest;
            largest = number;
        } else if (
            number != largest &&
            (second == null || number > second)
        ) {
            second = number;
        }
    }

    return second;
}
```

Example:

```java
[10, 30, 20, 30, 15]
```

Output:

```text
20
```

Complexity: O(n) time, O(1) extra space.

Important: Clarify whether the interviewer wants the second-largest distinct value or the second element after sorting.

## 2.3 Find common elements between two lists

```java
public static Set<Integer> intersection(
        List<Integer> first,
        List<Integer> second) {

    Set<Integer> lookup = new HashSet<>(first);
    Set<Integer> result = new HashSet<>();

    for (Integer value : second) {
        if (lookup.contains(value)) {
            result.add(value);
        }
    }

    return result;
}
```

Complexity: O(n + m) expected time, O(n + m) space.

## 2.4 Find missing numbers in a range

```java
public static List<Integer> findMissing(
        int[] numbers,
        int start,
        int end) {

    Set<Integer> present = new HashSet<>();

    for (int number : numbers) {
        present.add(number);
    }

    List<Integer> missing = new ArrayList<>();

    for (int i = start; i <= end; i++) {
        if (!present.contains(i)) {
            missing.add(i);
        }
    }

    return missing;
}
```

Example:

```text
Input: [1, 2, 4, 6]
Range: 1 to 6
Output: [3, 5]
```

Complexity: O(n + range) time and O(n + range) space, including the result.

## 2.5 Merge two sorted lists

```java
public static List<Integer> mergeSorted(
        List<Integer> first,
        List<Integer> second) {

    List<Integer> result = new ArrayList<>();

    int i = 0;
    int j = 0;

    while (i < first.size() && j < second.size()) {

        if (first.get(i) <= second.get(j)) {
            result.add(first.get(i++));
        } else {
            result.add(second.get(j++));
        }
    }

    while (i < first.size()) {
        result.add(first.get(i++));
    }

    while (j < second.size()) {
        result.add(second.get(j++));
    }

    return result;
}
```

Complexity: O(n + m) time and O(n + m) output space.

## 2.6 Find the most frequent element

```java
public static Integer mostFrequent(int[] numbers) {

    Map<Integer, Integer> frequency = new HashMap<>();

    for (int number : numbers) {
        frequency.merge(number, 1, Integer::sum);
    }

    Integer answer = null;
    int maxFrequency = 0;

    for (Map.Entry<Integer, Integer> entry
            : frequency.entrySet()) {

        if (entry.getValue() > maxFrequency) {
            maxFrequency = entry.getValue();
            answer = entry.getKey();
        }
    }

    return answer;
}
```

Complexity: O(n) expected time and O(k) space, where k is the number of distinct elements.

Tie-breaking: If multiple elements have the same maximum frequency, define whether any result, the smallest result, or the first encountered result is expected.

---

# 3. Java Streams

Java Streams are frequently used to evaluate functional programming knowledge and familiarity with modern Java.

## 3.1 Find even numbers

```java
List<Integer> numbers =
    Arrays.asList(1, 2, 3, 4, 5, 6);

List<Integer> evenNumbers = numbers.stream()
    .filter(n -> n % 2 == 0)
    .collect(Collectors.toList());
```

Java 16+:

```java
List<Integer> evenNumbers = numbers.stream()
    .filter(n -> n % 2 == 0)
    .toList();
```

## 3.2 Find duplicates using Streams

```java
List<Integer> numbers =
    Arrays.asList(1, 2, 3, 2, 4, 1, 5);

Set<Integer> seen = new HashSet<>();

Set<Integer> duplicates = numbers.stream()
    .filter(n -> !seen.add(n))
    .collect(Collectors.toSet());
```

Output:

```text
[1, 2]
```

Note: This uses state inside the stream predicate. It is suitable for a sequential stream, but should not be copied into a parallel stream because the mutable set is not thread-safe.

A frequency-map approach is often easier to explain and control.

## 3.3 Convert List to Map

```java
List<Employee> employees = getEmployees();

Map<Long, Employee> employeeMap = employees.stream()
    .collect(Collectors.toMap(
        Employee::getId,
        Function.identity()
    ));
```

If duplicate keys are possible:

```java
Map<Long, Employee> employeeMap = employees.stream()
    .collect(Collectors.toMap(
        Employee::getId,
        Function.identity(),
        (existing, replacement) -> replacement
    ));
```

The merge function decides which value to retain.

## 3.4 Group employees by department

```java
Map<String, List<Employee>> grouped =
    employees.stream()
        .collect(Collectors.groupingBy(
            Employee::getDepartment
        ));
```

Example:

```text
Engineering -> [Employee1, Employee2]
Finance     -> [Employee3]
Operations  -> [Employee4, Employee5]
```

## 3.5 Count employees by department

```java
Map<String, Long> countByDepartment =
    employees.stream()
        .collect(Collectors.groupingBy(
            Employee::getDepartment,
            Collectors.counting()
        ));
```

## 3.6 Find the highest-paid employee

```java
Optional<Employee> highestPaid = employees.stream()
    .max(Comparator.comparingDouble(
        Employee::getSalary
    ));
```

## 3.7 Sort employees by salary

```java
List<Employee> sorted = employees.stream()
    .sorted(
        Comparator.comparingDouble(Employee::getSalary)
            .reversed()
    )
    .toList();
```

## 3.8 Find the second-highest salary

```java
Optional<Double> secondHighestSalary =
    employees.stream()
        .map(Employee::getSalary)
        .distinct()
        .sorted(Comparator.reverseOrder())
        .skip(1)
        .findFirst();
```

Complexity: O(n log n) time due to sorting.

An optimized O(n) solution can maintain the two highest distinct salaries in one pass.

## 3.9 Flatten nested lists

```java
List<List<Integer>> nested = List.of(
    List.of(1, 2),
    List.of(3, 4),
    List.of(5, 6)
);

List<Integer> flattened = nested.stream()
    .flatMap(List::stream)
    .toList();
```

Output:

```text
[1, 2, 3, 4, 5, 6]
```

## 3.10 Map vs flatMap

| map | flatMap |
|---|---|
| Transforms one element into one result | Transforms one element into a stream of results |
| Does not flatten nested streams | Flattens nested streams |
| Stream of Stream may remain | Produces a flattened stream |

```java
List<String> names = List.of("Java", "Spring");

List<Integer> lengths = names.stream()
    .map(String::length)
    .toList();
```

```java
List<String> words = List.of("Java Spring", "Kafka AWS");

List<String> result = words.stream()
    .flatMap(s -> Arrays.stream(s.split(" ")))
    .toList();
```

## 3.11 Important Stream interview concepts

- Intermediate operations: `filter`, `map`, `flatMap`, `distinct`, `sorted`, `peek`.
- Terminal operations: `collect`, `toList`, `forEach`, `reduce`, `count`, `min`, `max`.
- Streams are lazy until a terminal operation executes.
- A stream should not be reused after a terminal operation.
- Streams do not modify the original collection unless the operation explicitly performs mutation.
- Avoid side effects in stream pipelines.
- Parallel streams are not automatically faster.

---

# 4. HashMap-Based Problems

HashMap is a core data structure for solving problems involving lookup, counting, grouping, and duplicate detection.

## 4.1 Two Sum

**Problem:** Find two array indices whose values add up to a target.

```java
public static int[] twoSum(int[] nums, int target) {

    Map<Integer, Integer> map = new HashMap<>();

    for (int i = 0; i < nums.length; i++) {

        int required = target - nums[i];

        if (map.containsKey(required)) {
            return new int[] {
                map.get(required), i
            };
        }

        map.put(nums[i], i);
    }

    return new int[] {-1, -1};
}
```

Example:

```text
Input: nums = [2, 7, 11, 15], target = 9
Output: [0, 1]
```

Complexity: O(n) expected time, O(n) space.

## 4.2 First non-repeating character

```java
public static Character firstNonRepeating(String input) {

    Map<Character, Integer> frequency =
        new LinkedHashMap<>();

    for (char c : input.toCharArray()) {
        frequency.merge(c, 1, Integer::sum);
    }

    for (Map.Entry<Character, Integer> entry
            : frequency.entrySet()) {

        if (entry.getValue() == 1) {
            return entry.getKey();
        }
    }

    return null;
}
```

Example:

```text
Input: swiss
Output: w
```

`LinkedHashMap` preserves insertion order, which is important for finding the first character.

## 4.3 Group anagrams

```java
public static List<List<String>> groupAnagrams(
        String[] words) {

    Map<String, List<String>> groups =
        new HashMap<>();

    for (String word : words) {

        char[] chars = word.toCharArray();
        Arrays.sort(chars);

        String key = new String(chars);

        groups.computeIfAbsent(
            key,
            k -> new ArrayList<>()
        ).add(word);
    }

    return new ArrayList<>(groups.values());
}
```

Example:

```text
Input: ["eat", "tea", "tan", "ate", "nat", "bat"]
Output: [["eat","tea","ate"],["tan","nat"],["bat"]]
```

For strings of length k and n strings, complexity is approximately O(n × k log k).

## 4.4 Subarray Sum Equals K

**Problem:** Count the number of continuous subarrays whose sum equals k.

```java
public static int subarraySum(int[] nums, int k) {

    Map<Integer, Integer> prefixCount =
        new HashMap<>();

    prefixCount.put(0, 1);

    int prefixSum = 0;
    int count = 0;

    for (int num : nums) {

        prefixSum += num;

        count += prefixCount.getOrDefault(
            prefixSum - k, 0
        );

        prefixCount.merge(
            prefixSum, 1, Integer::sum
        );
    }

    return count;
}
```

Why does this work?

If:

```text
currentPrefixSum - previousPrefixSum = k
```

Then:

```text
previousPrefixSum = currentPrefixSum - k
```

The HashMap stores how many times each prefix sum has occurred.

Complexity: O(n) expected time and O(n) space.

Important: This approach works with positive, zero, and negative numbers. A sliding window is not generally correct when negative numbers are allowed.

## 4.5 Longest Consecutive Sequence

```java
public static int longestConsecutive(int[] nums) {

    Set<Integer> set = new HashSet<>();

    for (int num : nums) {
        set.add(num);
    }

    int longest = 0;

    for (int num : set) {

        if (!set.contains(num - 1)) {

            int current = num;
            int length = 1;

            while (set.contains(current + 1)) {
                current++;
                length++;
            }

            longest = Math.max(longest, length);
        }
    }

    return longest;
}
```

Complexity: O(n) expected time and O(n) space.

The key optimization is to start counting only when the current number has no predecessor.

---

# 5. Multithreading Coding

Concurrency coding questions test whether you understand thread creation, synchronization, shared state, and coordination.

## 5.1 Create a thread using Runnable

```java
Runnable task = () -> {
    System.out.println(
        "Running on " +
        Thread.currentThread().getName()
    );
};

Thread thread = new Thread(task);
thread.start();
```

Important:

- `start()` creates a new execution thread.
- `run()` called directly executes like an ordinary method on the current thread.
- Prefer `Runnable` or `Callable` for separating task logic from thread management.

## 5.2 Create threads using ExecutorService

```java
ExecutorService executor =
    Executors.newFixedThreadPool(5);

try {
    executor.submit(() -> {
        System.out.println("Task executed");
    });
} finally {
    executor.shutdown();
}
```

Why use ExecutorService?

- Reuses threads.
- Controls concurrency.
- Separates task submission from execution.
- Supports graceful shutdown.
- Provides Future-based result handling.

## 5.3 Callable and Future

```java
ExecutorService executor =
    Executors.newSingleThreadExecutor();

try {
    Future<Integer> future = executor.submit(() -> {
        return 10 + 20;
    });

    Integer result = future.get();

    System.out.println(result);
} finally {
    executor.shutdown();
}
```

`Callable` can return a value and throw checked exceptions. `Runnable` does not return a value.

## 5.4 Race condition

A race condition occurs when multiple threads access shared mutable data and the final result depends on execution timing.

Unsafe example:

```java
class Counter {

    private int count = 0;

    public void increment() {
        count++;
    }

    public int getCount() {
        return count;
    }
}
```

`count++` is a read-modify-write operation, not an atomic operation.

Thread-safe version:

```java
class Counter {

    private final AtomicInteger count =
        new AtomicInteger();

    public void increment() {
        count.incrementAndGet();
    }

    public int getCount() {
        return count.get();
    }
}
```

## 5.5 Synchronization

```java
class Counter {

    private int count;

    public synchronized void increment() {
        count++;
    }

    public synchronized int getCount() {
        return count;
    }
}
```

The synchronized methods use the object's intrinsic monitor.

Use synchronization when multiple operations must be protected by the same lock.

## 5.6 Volatile

```java
class Worker {

    private volatile boolean running = true;

    public void stop() {
        running = false;
    }

    public void execute() {

        while (running) {
            // Perform work
        }
    }
}
```

`volatile` guarantees visibility and ordering properties for reads and writes to that variable.

It does not make compound operations such as `count++` atomic.

## 5.7 CountDownLatch

```java
CountDownLatch latch = new CountDownLatch(3);

ExecutorService executor =
    Executors.newFixedThreadPool(3);

try {
    for (int i = 0; i < 3; i++) {

        executor.submit(() -> {
            try {
                System.out.println("Task completed");
            } finally {
                latch.countDown();
            }
        });
    }

    latch.await();

    System.out.println("All tasks completed");

} finally {
    executor.shutdown();
}
```

Use cases:

- Wait for multiple services to initialize.
- Wait for parallel tasks to complete.
- Coordinate startup or testing.

## 5.8 CompletableFuture

```java
CompletableFuture<String> userFuture =
    CompletableFuture.supplyAsync(
        () -> "User details"
    );

CompletableFuture<String> orderFuture =
    CompletableFuture.supplyAsync(
        () -> "Order details"
    );

CompletableFuture<String> combined =
    userFuture.thenCombine(
        orderFuture,
        (user, order) -> user + " | " + order
    );

System.out.println(combined.join());
```

Production note: Configure an appropriate executor instead of relying blindly on the common ForkJoinPool, particularly for blocking I/O operations.

---

# 6. Thread-Safe Singleton

A Singleton ensures that only one instance of a class is created within the relevant class-loader scope.

## 6.1 Eager initialization

```java
public class Singleton {

    private static final Singleton INSTANCE =
        new Singleton();

    private Singleton() {
    }

    public static Singleton getInstance() {
        return INSTANCE;
    }
}
```

Advantages:

- Thread-safe through class initialization.
- Simple implementation.

Disadvantage: Instance is created even if never used.

## 6.2 Lazy initialization with synchronized

```java
public class Singleton {

    private static Singleton instance;

    private Singleton() {
    }

    public static synchronized Singleton getInstance() {

        if (instance == null) {
            instance = new Singleton();
        }

        return instance;
    }
}
```

Thread-safe, but synchronization occurs on every access.

## 6.3 Double-checked locking

```java
public class Singleton {

    private static volatile Singleton instance;

    private Singleton() {
    }

    public static Singleton getInstance() {

        if (instance == null) {

            synchronized (Singleton.class) {

                if (instance == null) {
                    instance = new Singleton();
                }
            }
        }

        return instance;
    }
}
```

Why is `volatile` required?

It prevents unsafe publication caused by instruction reordering and establishes the necessary visibility guarantees.

## 6.4 Bill Pugh Singleton

```java
public class Singleton {

    private Singleton() {
    }

    private static class Holder {
        private static final Singleton INSTANCE =
            new Singleton();
    }

    public static Singleton getInstance() {
        return Holder.INSTANCE;
    }
}
```

Advantages:

- Lazy initialization.
- Thread-safe class initialization.
- No explicit synchronization on each call.

## 6.5 Enum Singleton

```java
public enum Singleton {

    INSTANCE;

    public void execute() {
        System.out.println("Executing");
    }
}
```

Enum-based Singleton is generally the simplest robust option when enum semantics are acceptable. It also provides built-in serialization and resistance to ordinary reflective construction.

### Singleton comparison

| Implementation | Lazy | Thread-safe | Main consideration |
|---|---|---|---|
| Eager | No | Yes | Simple but eagerly created |
| Synchronized method | Yes | Yes | Lock on every access |
| Double-checked locking | Yes | Yes, with volatile | More complex |
| Holder idiom | Yes | Yes | Good general-purpose option |
| Enum | No on first class use | Yes | Strong serialization behavior |

Interview point: A Singleton is normally one instance per class loader, not necessarily one instance across an entire distributed application.

In Spring Boot, a bean has singleton scope by default within its application context. That does not mean a single instance exists across all pods or JVMs.

---

# 7. Producer-Consumer Problem

The Producer-Consumer problem involves:

- Producer: Generates data.
- Consumer: Processes data.
- Shared queue: Transfers data safely.
- Coordination: Prevents race conditions and unnecessary waiting.

## 7.1 Using BlockingQueue

```java
import java.util.concurrent.*;

public class ProducerConsumerExample {

    private static final BlockingQueue<Integer> queue =
        new ArrayBlockingQueue<>(5);

    public static void main(String[] args) {

        ExecutorService executor =
            Executors.newFixedThreadPool(2);

        Runnable producer = () -> {

            try {
                for (int i = 1; i <= 10; i++) {

                    queue.put(i);

                    System.out.println(
                        "Produced: " + i
                    );
                }
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }
        };

        Runnable consumer = () -> {

            try {
                for (int i = 1; i <= 10; i++) {

                    Integer value = queue.take();

                    System.out.println(
                        "Consumed: " + value
                    );
                }
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }
        };

        executor.submit(producer);
        executor.submit(consumer);

        executor.shutdown();
    }
}
```

`BlockingQueue` handles thread coordination internally.

- `put()` waits when the queue is full.
- `take()` waits when the queue is empty.
- The queue is thread-safe.

For a real production implementation, also design shutdown signaling, cancellation, exception handling, and consumer failure recovery. The example uses fixed iteration counts to keep the demonstration simple.

## 7.2 Why bounded queues?

An unbounded queue can grow indefinitely when producers generate work faster than consumers process it.

This can cause:

- High memory consumption.
- Long processing delays.
- Out-of-memory errors.
- Increased request latency.

A bounded queue introduces backpressure.

## 7.3 Producer-Consumer architecture

```text
Producer Threads
       |
       v
+-------------------+
| Bounded Queue     |
| BlockingQueue     |
+-------------------+
       |
       v
Consumer Thread Pool
       |
       v
Business Processing
       |
       v
Database / External API
```

## 7.4 Real enterprise example

Consider a telecom monitoring system:

1. Network devices generate operational events.
2. Producers receive and validate events.
3. Events are placed in a bounded queue.
4. Consumer threads process events.
5. Processed events are persisted or published to Kafka.
6. Failed events are retried or sent to a dead-letter mechanism.

Important distinction: An in-memory `BlockingQueue` is not durable. If the JVM crashes, queued items can be lost. Kafka or another persistent broker is more appropriate when durable messaging and distributed consumption are required.

---

# 8. LRU Cache Implementation

LRU means Least Recently Used.

When the cache reaches capacity, the entry that has not been accessed for the longest time is removed.

## 8.1 Required operations

- `get(key)`: Return the value and mark the entry as recently used.
- `put(key, value)`: Insert or update an entry.
- Evict least recently used entry when capacity is exceeded.

Target complexity:

| Operation | Complexity |
|---|---|
| get | O(1) |
| put | O(1) |
| Eviction | O(1) |

## 8.2 LRU using LinkedHashMap

```java
import java.util.*;

public class LRUCache<K, V>
        extends LinkedHashMap<K, V> {

    private final int capacity;

    public LRUCache(int capacity) {

        super(
            capacity,
            0.75f,
            true
        );

        if (capacity <= 0) {
            throw new IllegalArgumentException(
                "Capacity must be positive"
            );
        }

        this.capacity = capacity;
    }

    @Override
    protected boolean removeEldestEntry(
            Map.Entry<K, V> eldest) {

        return size() > capacity;
    }
}
```

Usage:

```java
LRUCache<Integer, String> cache =
    new LRUCache<>(3);

cache.put(1, "A");
cache.put(2, "B");
cache.put(3, "C");

cache.get(1);

cache.put(4, "D");

System.out.println(cache);
```

Entry 2 is evicted because it is the least recently accessed.

Why does this work?

`LinkedHashMap` with `accessOrder=true` maintains entries in access order rather than insertion order.

## 8.3 LRU using HashMap and Doubly Linked List

This implementation helps demonstrate the internal design.

```java
import java.util.HashMap;
import java.util.Map;

public class LRUCacheManual {

    static class Node {
        int key;
        int value;

        Node prev;
        Node next;

        Node(int key, int value) {
            this.key = key;
            this.value = value;
        }
    }

    private final int capacity;

    private final Map<Integer, Node> map =
        new HashMap<>();

    private final Node head = new Node(-1, -1);
    private final Node tail = new Node(-1, -1);

    public LRUCacheManual(int capacity) {

        if (capacity <= 0) {
            throw new IllegalArgumentException();
        }

        this.capacity = capacity;

        head.next = tail;
        tail.prev = head;
    }

    public int get(int key) {

        Node node = map.get(key);

        if (node == null) {
            return -1;
        }

        moveToFront(node);

        return node.value;
    }

    public void put(int key, int value) {

        Node existing = map.get(key);

        if (existing != null) {

            existing.value = value;
            moveToFront(existing);

            return;
        }

        Node node = new Node(key, value);

        map.put(key, node);
        addToFront(node);

        if (map.size() > capacity) {

            Node leastRecentlyUsed = removeLast();

            map.remove(leastRecentlyUsed.key);
        }
    }

    private void moveToFront(Node node) {
        remove(node);
        addToFront(node);
    }

    private void addToFront(Node node) {

        node.next = head.next;
        node.prev = head;

        head.next.prev = node;
        head.next = node;
    }

    private void remove(Node node) {

        node.prev.next = node.next;
        node.next.prev = node.prev;
    }

    private Node removeLast() {

        Node node = tail.prev;

        remove(node);

        return node;
    }
}
```

### Internal architecture

```text
HashMap
  |
  +---- key -> Node reference
                 |
                 v
       Doubly Linked List

HEAD <-> Most Recent <-> ... <-> Least Recent <-> TAIL
```

HashMap provides fast lookup. The doubly linked list provides fast reordering and eviction.

Complexity: O(1) expected time for get and put, O(capacity) space.

**Thread-safety warning:** Neither implementation is automatically safe for concurrent access. For a concurrent cache, synchronization, locking, or a purpose-built cache library is required. A production cache also needs eviction policy, expiration, size limits, metrics, and possibly refresh behavior.

---

# 9. Custom Comparator

Comparators define custom sorting logic.

## 9.1 Sort integers in descending order

```java
List<Integer> numbers =
    Arrays.asList(5, 2, 8, 1, 3);

numbers.sort(Comparator.reverseOrder());
```

## 9.2 Sort employees by salary

```java
employees.sort(
    Comparator.comparingDouble(Employee::getSalary)
);
```

## 9.3 Sort by multiple fields

First by department, then salary descending, then employee name:

```java
employees.sort(
    Comparator.comparing(Employee::getDepartment)
        .thenComparing(
            Employee::getSalary,
            Comparator.reverseOrder()
        )
        .thenComparing(Employee::getName)
);
```

## 9.4 Sort null values safely

```java
employees.sort(
    Comparator.comparing(
        Employee::getName,
        Comparator.nullsLast(
            Comparator.naturalOrder()
        )
    )
);
```

## 9.5 Custom comparator using compare()

```java
Comparator<Employee> comparator =
    (e1, e2) -> {

        int salaryComparison =
            Double.compare(
                e2.getSalary(),
                e1.getSalary()
            );

        if (salaryComparison != 0) {
            return salaryComparison;
        }

        return e1.getName().compareTo(
            e2.getName()
        );
    };
```

## 9.6 Comparator vs Comparable

| Comparable | Comparator |
|---|---|
| Defines natural ordering | Defines external/custom ordering |
| Implemented by the class | Can be defined separately |
| Method: `compareTo()` | Method: `compare()` |
| Usually one natural order | Multiple sorting strategies |

Important: A comparator must satisfy its contract, including sign consistency, transitivity, and consistent handling of equality. Avoid subtraction-based comparisons such as `a - b` for integers because overflow can produce incorrect results.

---

# 10. Immutable Class Implementation

An immutable object cannot have its observable state changed after construction.

Examples include `String`, `Integer`, and `LocalDate`.

## 10.1 Rules for creating an immutable class

1. Make the class `final`, or otherwise prevent unsafe subclassing.
2. Make fields `private final`.
3. Initialize fields through the constructor.
4. Do not provide setters.
5. Perform defensive copies of mutable inputs.
6. Do not expose internal mutable objects.
7. Return defensive copies or immutable views where necessary.

## 10.2 Basic immutable class

```java
public final class Employee {

    private final int id;
    private final String name;

    public Employee(int id, String name) {
        this.id = id;
        this.name = name;
    }

    public int getId() {
        return id;
    }

    public String getName() {
        return name;
    }
}
```

This class is immutable because its fields are final and its state cannot be modified through its public API. `String` is itself immutable.

## 10.3 Immutable class containing mutable objects

Consider a class containing a mutable `Date`.

Unsafe implementation:

```java
public final class Employee {

    private final Date joiningDate;

    public Employee(Date joiningDate) {
        this.joiningDate = joiningDate;
    }

    public Date getJoiningDate() {
        return joiningDate;
    }
}
```

Problem:

The caller can modify the internal state through the original Date reference or the returned Date reference.

Correct implementation:

```java
public final class Employee {

    private final int id;
    private final String name;
    private final Date joiningDate;

    public Employee(
            int id,
            String name,
            Date joiningDate) {

        this.id = id;
        this.name = name;

        this.joiningDate =
            new Date(joiningDate.getTime());
    }

    public int getId() {
        return id;
    }

    public String getName() {
        return name;
    }

    public Date getJoiningDate() {
        return new Date(joiningDate.getTime());
    }
}
```

Modern Java alternative:

Prefer immutable types such as `LocalDate`, `Instant`, and `LocalDateTime` instead of mutable `Date` when appropriate.

## 10.4 Immutable class with a collection

```java
public final class Department {

    private final String name;
    private final List<String> employees;

    public Department(
            String name,
            List<String> employees) {

        this.name = name;

        this.employees = List.copyOf(employees);
    }

    public String getName() {
        return name;
    }

    public List<String> getEmployees() {
        return employees;
    }
}
```

`List.copyOf()` creates an unmodifiable snapshot of the input collection. Since `String` is immutable, this example is safe.

Important: An unmodifiable collection does not automatically make its elements immutable. If elements are mutable, defensive copying of the elements may also be necessary.

## 10.5 Benefits of immutability

- Thread safety without synchronization for object state.
- Safe sharing across threads.
- Easier reasoning and testing.
- Stable hash codes for map keys.
- Reduced risk of accidental modification.
- Better suitability for caching.

---

# 11. Concurrent Request Processing

This topic is especially important for backend and distributed-system interviews.

Consider a Spring Boot application receiving thousands of HTTP requests.

The application must process requests without exhausting threads, database connections, or downstream services.

## 11.1 Basic architecture

```text
                 Incoming Requests
                         |
                         v
                  Load Balancer
                         |
                         v
                  Spring Boot API
                         |
                         v
                  Request Validation
                         |
                         v
                  Service Layer
                         |
              +----------+----------+
              |                     |
              v                     v
       Executor Pool          Database Pool
              |                     |
              v                     v
       Async Processing       Database Queries
              |
              v
       External Services
```

## 11.2 Using a bounded ExecutorService

```java
ThreadPoolExecutor executor =
    new ThreadPoolExecutor(
        10,
        20,
        60,
        TimeUnit.SECONDS,
        new ArrayBlockingQueue<>(100),
        new ThreadPoolExecutor.CallerRunsPolicy()
    );
```

Configuration:

- Core pool size: 10.
- Maximum pool size: 20.
- Keep-alive: 60 seconds.
- Queue capacity: 100.
- Rejection policy: CallerRunsPolicy.

Why bounded queue?

It prevents unlimited task accumulation and provides a form of backpressure.

`CallerRunsPolicy` makes the submitting thread execute the task when the executor is saturated. This can slow request submission, so it must be chosen carefully: it may be undesirable on latency-sensitive HTTP request threads.

## 11.3 Submit concurrent tasks

```java
public CompletableFuture<String> processRequest(
        String requestId) {

    return CompletableFuture.supplyAsync(
        () -> {

            // Simulate business processing
            return "Processed: " + requestId;

        },
        executor
    );
}
```

## 11.4 Execute multiple independent tasks

```java
CompletableFuture<String> userFuture =
    CompletableFuture.supplyAsync(
        this::fetchUser,
        executor
    );

CompletableFuture<String> orderFuture =
    CompletableFuture.supplyAsync(
        this::fetchOrders,
        executor
    );

CompletableFuture<String> paymentFuture =
    CompletableFuture.supplyAsync(
        this::fetchPayments,
        executor
    );

CompletableFuture<Void> all =
    CompletableFuture.allOf(
        userFuture,
        orderFuture,
        paymentFuture
    );

all.join();

String user = userFuture.join();
String orders = orderFuture.join();
String payments = paymentFuture.join();
```

The independent calls can execute concurrently.

For production code, handle exceptions, cancellation, and timeouts explicitly rather than allowing `join()` to propagate unchecked completion failures without a recovery strategy.

## 11.5 Spring Boot asynchronous processing

Enable async processing:

```java
@Configuration
@EnableAsync
public class AsyncConfig {

    @Bean("taskExecutor")
    public ThreadPoolTaskExecutor taskExecutor() {

        ThreadPoolTaskExecutor executor =
            new ThreadPoolTaskExecutor();

        executor.setCorePoolSize(10);
        executor.setMaxPoolSize(20);
        executor.setQueueCapacity(100);
        executor.setThreadNamePrefix("async-");

        executor.setWaitForTasksToCompleteOnShutdown(true);

        executor.initialize();

        return executor;
    }
}
```

Service:

```java
@Service
public class NotificationService {

    @Async("taskExecutor")
    public CompletableFuture<String> sendNotification(
            String message) {

        // Perform notification work

        return CompletableFuture.completedFuture(
            "Notification sent"
        );
    }
}
```

Controller or caller:

```java
notificationService.sendNotification(
    "Order completed"
);
```

Important Spring `@Async` behavior:

- Spring normally uses a proxy to intercept asynchronous method calls.
- Self-invocation within the same object bypasses the proxy.
- A method call from one Spring bean to another can be intercepted.
- Exceptions from `void` async methods need an `AsyncUncaughtExceptionHandler`.
- Return `CompletableFuture` when the caller needs to observe completion or failure.
- Avoid blocking request threads while waiting for work unless the API contract requires synchronous completion.

## 11.6 Thread pool sizing

There is no universal thread-pool size.

**CPU-bound tasks**

These primarily use CPU resources.

A reasonable starting point is approximately the number of available processors, then benchmark.

```java
int processors =
    Runtime.getRuntime().availableProcessors();
```

**I/O-bound tasks**

These spend significant time waiting for databases or external services. A larger pool may improve utilization, but it must be constrained by downstream capacity.

Consider:

- Database connection pool size.
- HTTP connection pool size.
- Downstream rate limits.
- Request deadlines.
- Memory consumption per task.
- Queue capacity.

Do not increase the number of threads blindly to fix slow APIs.

## 11.7 Virtual threads

Java 21 introduced virtual threads as a final feature.

```java
try (ExecutorService executor =
        Executors.newVirtualThreadPerTaskExecutor()) {

    Future<String> future = executor.submit(
        () -> callExternalService()
    );

    System.out.println(future.get());
}
```

Virtual threads are useful for high-concurrency, blocking I/O workloads.

They do not:

- Make CPU-heavy operations faster.
- Increase database capacity.
- Remove the need for timeouts.
- Make shared mutable state automatically thread-safe.
- Remove the need for admission control and rate limiting.

For Java 21+, virtual threads can simplify thread-per-request designs, but downstream resource limits still matter.

## 11.8 Concurrent request processing in telecom GRC

Imagine a Control Tower API processing operational metrics and compliance controls.

```text
              API Gateway
                   |
                   v
             Spring Boot API
                   |
                   v
             Request Validation
                   |
                   v
          Bounded Processing Layer
                   |
         +---------+---------+
         |                   |
         v                   v
   Metrics Service     Compliance Service
         |                   |
         v                   v
      Kafka               PostgreSQL
         |
         v
   Event Consumers
         |
         v
   Dashboard / Analytics
```

Engineering considerations:

- Apply request validation before expensive processing.
- Use bounded executors.
- Configure database connection pools.
- Use timeouts for downstream calls.
- Apply rate limits.
- Use idempotency for retried requests.
- Propagate correlation and trace IDs.
- Use Kafka for durable asynchronous workflows.
- Monitor queue depth, thread utilization, latency, and error rates.
- Avoid holding database transactions open during remote calls.

---

# 12. Important Java Concurrency Concepts

| Concept | Purpose |
|---|---|
| synchronized | Mutual exclusion and visibility |
| volatile | Visibility and ordering guarantees |
| AtomicInteger | Atomic integer operations |
| ReentrantLock | Explicit lock control |
| Semaphore | Limit concurrent access |
| CountDownLatch | Wait for a set of operations |
| CyclicBarrier | Coordinate threads at a common barrier |
| BlockingQueue | Thread-safe producer-consumer communication |
| ExecutorService | Manage task execution |
| CompletableFuture | Compose asynchronous operations |
| ConcurrentHashMap | Concurrent map access |
| ThreadLocal | Thread-confined data |
| ForkJoinPool | Work-stealing task execution |
| Virtual threads | Lightweight threads for high concurrency |

## 12.1 ConcurrentHashMap example

```java
ConcurrentHashMap<String, Integer> counts =
    new ConcurrentHashMap<>();

counts.merge("SUCCESS", 1, Integer::sum);
counts.merge("FAILED", 1, Integer::sum);
```

Useful for shared counters and concurrent lookup/update scenarios.

Avoid assuming that a sequence of multiple map operations is automatically atomic. Use atomic methods such as `compute`, `merge`, or appropriate external synchronization.

## 12.2 ReentrantLock example

```java
class SharedResource {

    private final ReentrantLock lock =
        new ReentrantLock();

    private int value;

    public void update() {

        lock.lock();

        try {
            value++;
        } finally {
            lock.unlock();
        }
    }
}
```

Always release locks in `finally`.

---

# 13. Common Interview Coding Patterns

| Pattern | Typical problem | Data structure |
|---|---|---|
| Frequency counting | Count characters or numbers | HashMap |
| Lookup optimization | Two Sum | HashMap |
| Duplicate detection | Find duplicates | HashSet |
| Ordering | Sort employees | Comparator |
| Grouping | Group by department | HashMap / Streams |
| Sliding window | Longest substring | HashSet / HashMap |
| Two pointers | Pair sum in sorted array | Array |
| Prefix sum | Subarray Sum Equals K | HashMap |
| Top K | Most frequent elements | PriorityQueue |
| BFS | Shortest unweighted path | Queue |
| DFS | Tree or graph traversal | Stack / Recursion |
| Dynamic programming | Fibonacci / Knapsack | Array / Map |
| LRU | Cache eviction | HashMap + Doubly Linked List |
| Producer-consumer | Concurrent work queue | BlockingQueue |

---

# 14. Common Mistakes in Java Coding Interviews

## 14.1 Collection mistakes

- Using `HashSet` when insertion order matters.
- Modifying a collection while iterating without a safe approach.
- Forgetting duplicate keys in `Collectors.toMap()`.
- Using mutable objects as HashMap keys.
- Assuming HashMap is thread-safe.
- Ignoring null behavior in collection implementations.

## 14.2 Stream mistakes

- Reusing a consumed stream.
- Performing unnecessary sorting.
- Using parallel streams without understanding their execution model.
- Writing side-effect-heavy pipelines.
- Forgetting duplicate-key merge behavior.
- Using `map()` where `flatMap()` is needed.

## 14.3 Concurrency mistakes

- Calling `run()` instead of `start()`.
- Assuming `volatile` makes increment operations atomic.
- Forgetting to shut down executors.
- Using unbounded queues without considering memory.
- Ignoring task exceptions.
- Holding locks while making network calls.
- Assuming thread safety means the application is automatically scalable.
- Sharing non-thread-safe objects between threads.

## 14.4 Complexity mistakes

- Sorting when a HashMap solution can achieve O(n).
- Using nested loops unnecessarily.
- Ignoring auxiliary space.
- Claiming HashMap operations are always O(1); they are expected O(1) under normal hashing assumptions.
- Ignoring output-space complexity.
- Failing to consider worst-case input size.

---

# 15. Interview Questions and Answers

### Q1. What is the difference between ArrayList and LinkedList?

ArrayList uses a resizable array and provides O(1) indexed access. LinkedList uses a doubly linked list and provides O(1) insertion/removal at a known node, but locating an arbitrary position takes O(n). ArrayList is generally the better default for most application workloads.

### Q2. How does HashMap work internally?

HashMap calculates a hash from the key, determines a bucket index, and stores the key-value entry in that bucket. Collisions are handled using bucket structures. In modern Java, heavily populated buckets can become balanced trees under the relevant thresholds and capacity conditions.

### Q3. Why must equals() and hashCode() be overridden together?

Equal objects must have equal hash codes. Hash-based collections use hash codes to locate buckets and equals() to identify matching keys. Violating the contract can cause incorrect lookup behavior.

### Q4. HashMap vs ConcurrentHashMap?

HashMap is not thread-safe. ConcurrentHashMap supports concurrent access and updates. Use ConcurrentHashMap when multiple threads need to access a shared map without externally synchronizing every operation.

### Q5. What is fail-fast behavior?

Some iterators detect structural modification of a collection outside the iterator and may throw `ConcurrentModificationException`. This is a best-effort bug-detection mechanism, not a thread-safety guarantee.

### Q6. What is the difference between fail-fast and fail-safe iterators?

"Fail-safe" is an informal term often used for iterators that work over snapshots or weakly consistent views. For example, CopyOnWriteArrayList iterators use a snapshot, while ConcurrentHashMap iterators are weakly consistent. These behaviors differ from fail-fast iterators.

### Q7. Why is String immutable?

Immutability supports safe sharing, stable hash codes, security-sensitive usage, and predictable behavior. It also makes String suitable as a HashMap key.

### Q8. Why is StringBuilder not thread-safe?

StringBuilder has mutable internal state and does not synchronize its operations. StringBuffer provides synchronized methods, although external coordination may still be required for multi-operation atomicity.

### Q9. What is the difference between synchronized and volatile?

Synchronized provides mutual exclusion and visibility guarantees. Volatile provides visibility and ordering guarantees for a variable but does not provide mutual exclusion for compound operations.

### Q10. What is deadlock?

Deadlock occurs when threads wait indefinitely for locks held by one another. Common prevention techniques include consistent lock ordering, reducing lock scope, timed lock acquisition, and avoiding nested locks where possible.

### Q11. What is the difference between submit() and execute()?

`execute()` accepts Runnable and does not return a result. `submit()` accepts Runnable or Callable and returns a Future.

### Q12. What is the difference between shutdown() and shutdownNow()?

- `shutdown()` stops accepting new tasks and allows submitted tasks to finish.
- `shutdownNow()` attempts to interrupt running tasks and returns tasks that have not started.
- Neither guarantees that uncooperative tasks stop immediately.

### Q13. What is the difference between Future and CompletableFuture?

Future provides a handle to a computation and allows waiting for its result. CompletableFuture supports asynchronous composition, chaining, combination, and exception handling.

### Q14. What is an LRU cache?

An LRU cache evicts the least recently used entry when capacity is exceeded. A common implementation combines HashMap and a doubly linked list to provide expected O(1) get and put operations.

### Q15. Why use BlockingQueue instead of ArrayList for producer-consumer?

BlockingQueue provides thread-safe insertion/removal and blocking coordination. ArrayList does not provide these guarantees.

### Q16. How do you avoid thread-pool exhaustion?

- Use bounded thread pools and queues.
- Set task timeouts.
- Monitor active threads and queue depth.
- Apply backpressure or rejection policies.
- Avoid blocking operations on inappropriate executors.
- Isolate workloads with separate executors.
- Size concurrency according to downstream capacity.

### Q17. Is Spring singleton scope thread-safe?

No. Spring singleton scope means one bean instance per application context. It does not automatically make mutable fields thread-safe. Singleton service beans should generally be stateless or protect shared mutable state.

### Q18. How would you process 10,000 requests concurrently?

I would first clarify the latency target and request workload. Then I would design bounded concurrency, apply admission control and rate limiting, use suitable I/O and database connection pools, configure timeouts, and use asynchronous messaging for durable background processing. I would validate the design with load testing and monitor latency, throughput, queue depth, CPU, memory, and downstream saturation.

---

# 16. Coding Practice Set

Use these problems to practice implementation without looking at solutions.

## Level 1: Collections and Streams

1. Remove duplicates while preserving insertion order.
2. Find the second-largest distinct number.
3. Find common elements between two lists.
4. Merge two sorted lists.
5. Find the most frequent element.
6. Group employees by department.
7. Find the highest-paid employee.
8. Find the second-highest distinct salary.
9. Convert a list into a map.
10. Flatten a nested list.
11. Find duplicate elements using Streams.
12. Sort employees by multiple fields.

## Level 2: HashMap and Algorithms

1. Two Sum.
2. First non-repeating character.
3. Group anagrams.
4. Subarray Sum Equals K.
5. Longest Consecutive Sequence.
6. Longest substring without repeating characters.
7. Top K frequent elements.
8. Find all pairs with a given sum.
9. Find the intersection of multiple arrays.
10. Find the longest subarray with equal numbers of two categories.

## Level 3: Multithreading

1. Create two threads to print odd and even numbers.
2. Print numbers sequentially using three threads.
3. Implement Producer-Consumer using BlockingQueue.
4. Implement a thread-safe counter.
5. Implement a thread-safe Singleton.
6. Demonstrate CountDownLatch.
7. Demonstrate CyclicBarrier.
8. Execute multiple tasks using ExecutorService.
9. Combine multiple CompletableFuture operations.
10. Implement a bounded task executor.

## Level 4: Design-Oriented Coding

1. Implement an LRU cache.
2. Implement an LFU cache.
3. Implement an immutable Employee class.
4. Implement a custom Comparator.
5. Design a thread-safe in-memory rate limiter.
6. Design a concurrent request processor.
7. Implement a bounded producer-consumer system.
8. Implement a retry mechanism with exponential backoff.
9. Implement an idempotency-key store.
10. Design a concurrent job scheduler.

---

# 17. How to Explain Your Solution in an Interview

Use this structure when solving coding problems:

**1. Clarify**

"Can I confirm whether duplicates are allowed and whether the input is sorted?"

**2. Explain the approach**

"I will use a HashMap to store previously seen values so I can avoid repeatedly scanning the array."

**3. Discuss complexity**

"The expected time complexity is O(n), and the extra space complexity is O(n)."

**4. Implement**

Write readable code with meaningful variable names and appropriate method boundaries.

**5. Test**

Cover:

- Normal input.
- Empty input.
- Single-element input.
- Duplicate values.
- Negative values.
- Null input, if permitted by the method contract.
- Large input.

**6. Discuss trade-offs**

"The HashMap approach uses extra memory but improves the time complexity from O(n²) to expected O(n)."

---

# 18. Quick Revision Cheat Sheet

| Topic | Key concept |
|---|---|
| ArrayList | Dynamic array |
| LinkedList | Doubly linked list |
| HashMap | Key-value lookup |
| HashSet | Unique elements |
| LinkedHashMap | Predictable iteration order |
| TreeMap | Sorted keys |
| PriorityQueue | Heap-based priority ordering |
| Streams | Functional collection processing |
| map() | Transform elements |
| flatMap() | Flatten nested results |
| groupingBy() | Group elements |
| toMap() | Build a map |
| Comparator | Custom sorting |
| Comparable | Natural ordering |
| synchronized | Mutual exclusion |
| volatile | Visibility and ordering |
| AtomicInteger | Atomic counter |
| ExecutorService | Thread management |
| Future | Asynchronous result handle |
| CompletableFuture | Async composition |
| BlockingQueue | Producer-consumer coordination |
| CountDownLatch | Wait for task completion |
| ConcurrentHashMap | Concurrent map |
| LRU | Least recently used eviction |
| Immutable class | State cannot be changed after construction |
| Virtual threads | Lightweight concurrency |

---

# 19. SDE-2 Interview Preparation Checklist

## Java Collections

- [ ] Explain HashMap internals.
- [ ] Understand equals() and hashCode().
- [ ] Compare ArrayList, LinkedList, HashSet, TreeSet, HashMap, and TreeMap.
- [ ] Solve frequency-counting problems.
- [ ] Solve grouping and duplicate problems.
- [ ] Understand ConcurrentHashMap.

## Java Streams

- [ ] Implement map, filter, flatMap, and reduce.
- [ ] Group objects using groupingBy().
- [ ] Convert collections to maps.
- [ ] Handle duplicate keys.
- [ ] Sort by multiple fields.
- [ ] Explain lazy evaluation and parallel streams.

## Concurrency

- [ ] Explain race conditions.
- [ ] Implement a thread-safe counter.
- [ ] Compare synchronized, volatile, and atomic classes.
- [ ] Implement Producer-Consumer.
- [ ] Implement a Singleton.
- [ ] Use ExecutorService and CompletableFuture.
- [ ] Explain deadlock and thread-pool exhaustion.
- [ ] Understand virtual threads.

## Coding and Design

- [ ] Implement LRU cache.
- [ ] Implement an immutable class.
- [ ] Write custom comparators.
- [ ] Explain complexity for every solution.
- [ ] Test edge cases.
- [ ] Explain design trade-offs.
- [ ] Relate concurrency concepts to REST APIs and Kafka consumers.

## Recommended practice priority

For a Java backend engineer targeting SDE-2 interviews, prioritize:

1. HashMap and Collections problems.
2. Arrays, Strings, sliding window, and prefix sums.
3. Java Streams and comparator questions.
4. Multithreading and concurrency coding.
5. LRU cache and object-oriented design.
6. Concurrent request processing and production trade-offs.

The most important interview skill is not memorizing solutions. It is recognizing the right pattern, implementing it correctly, explaining complexity, and identifying what changes when the same code runs under real production traffic.
