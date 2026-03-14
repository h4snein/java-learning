# 📋 Arrays

> Arrays store a fixed-size list of items of the same type. Once created, the size cannot change. For dynamic lists, use Collection classes (covered later).

---

## Creating Arrays

```java
// Style 1: declare size, assign later
int[] numbers = new int[5];
numbers[0] = 2;
numbers[1] = 3;
// numbers[2], [3], [4] default to 0

// Style 2: declare with values (preferred when values are known)
int[] numbers = {2, 3, 5, 1, 4};
```

- Square brackets `[]` declare an array type
- Index starts at **0** (universal in programming)
- Arrays are **reference types** — `new` allocates memory

---

## Accessing Elements

```java
int[] numbers = {2, 3, 5, 1, 4};

System.out.println(numbers[0]);   // 2 — first element
System.out.println(numbers[4]);   // 4 — last element
System.out.println(numbers[5]);   // ❌ ArrayIndexOutOfBoundsException!
```

---

## Array Length

```java
int[] numbers = {2, 3, 5, 1, 4};
System.out.println(numbers.length);   // 5
```

Note: `length` is a **field** (no parentheses), unlike `String.length()` which is a method.

---

## Printing Arrays

```java
import java.util.Arrays;

int[] numbers = {2, 3, 5, 1, 4};

System.out.println(numbers);               // ❌ prints something like [I@1b6d3586
System.out.println(Arrays.toString(numbers));  // ✅ [2, 3, 5, 1, 4]
```

Use `Arrays.toString()` to get a readable representation.

---

## Sorting

```java
import java.util.Arrays;

int[] numbers = {5, 2, 8, 1, 9};
Arrays.sort(numbers);
System.out.println(Arrays.toString(numbers));  // [1, 2, 5, 8, 9]
```

---

## Default Values

When you create an array with `new`, all elements are initialised to default values:

| Array type | Default value |
|------------|--------------|
| `int[]` | `0` |
| `double[]` | `0.0` |
| `boolean[]` | `false` |
| `String[]` | `null` |

---

## Multi-Dimensional Arrays

### 2D Array (matrix)

```java
// Style 1: new operator
int[][] matrix = new int[2][3];   // 2 rows, 3 columns
matrix[0][0] = 1;

// Style 2: with values
int[][] matrix = {
    {1, 2, 3},   // row 0
    {4, 5, 6}    // row 1
};
```

Printing a 2D array:

```java
import java.util.Arrays;

System.out.println(Arrays.deepToString(matrix));
// Output: [[1, 2, 3], [4, 5, 6]]
```

Use `Arrays.deepToString()` for multi-dimensional arrays.

---

## Fixed Size Limitation

Once created, an array's size **cannot change**:

```java
int[] numbers = {1, 2, 3};
// numbers.add(4);   ❌ no such method on arrays
```

If you need a growable list, use `ArrayList` or other collection classes (covered later in OOP/Collections).

---

## ✍️ Practice

1. Create an array `{5, 3, 8, 1, 7}` — sort it and print it
2. Print `numbers.length`
3. Try accessing an index that doesn't exist — observe the exception
4. Create a 2D array representing a 3×3 grid — fill it and print with `Arrays.deepToString()`

---

*Previous → [[04 - Strings]] | Next → [[01 - Arithmetic Expressions]]*
