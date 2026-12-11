<h1 align="center">AUT_BP_2026_Fall Homework 1</h1>

<p align="center"><strong>Deadline: 27 of Aban — Friday — 23:59</strong></p>

---

## Instructions

- **Submission Method:** Submit your `.c` source files via your account at [courses.aut.ac.ir](https://courses.aut.ac.ir/).
- **File Naming Convention:** Compress all source files into a ZIP archive named `StudentNumber_HW1.zip`.
- **Plagiarism Notice:** All submissions must be your own work. Plagiarism will result in disciplinary action.

---

## Table of Contents

1. [Cinema Ticket Generator](#1-cinema-ticket-generator)
2. [Digit Reversal and Palindrome Checker](#2-digit-reversal-and-palindrome-checker)
3. [Distance Between Two Points in 3D](#3-distance-between-two-points-in-3d)
4. [The Precision Experiment](#4-the-precision-experiment)
5. [Secret Message Encoder](#5-secret-message-encoder)

---

## 1. Cinema Ticket Generator

### Description

A cinema uses a computerized system to generate tickets for its customers.

Write a C program that receives the following information:

- **Movie ID:** A positive integer identifying the movie.
- **Hall:** A single uppercase English letter.
- **Row:** A positive integer representing the seat row.
- **Seat:** A positive integer representing the seat number.
- **Ticket Price:** A floating-point number representing the ticket price.

Your program must print a formatted cinema ticket containing all the provided information.

The ticket price must be displayed with exactly **two digits after the decimal point**. The row and seat numbers must always be displayed using **two digits**, adding a leading zero when necessary.

### Example Input/Output

**Input**

```text
205 B 7 12 150.5
```

**Output**

```text
=========================
      CINEMA TICKET
=========================
Movie ID : 205
Hall     : B
Seat     : B-07-12
Price    : 150.50
=========================
```

#### Another Example

**Input**

```text
108 A 12 3 85
```

**Output**

```text
=========================
      CINEMA TICKET
=========================
Movie ID : 108
Hall     : A
Seat     : A-12-03
Price    : 85.00
=========================
```

### Constraints

- `1 ≤ Movie ID ≤ 9999`
- Hall is a single uppercase English letter (`A`–`Z`).
- `1 ≤ Row, Seat ≤ 99`
- `0 ≤ Ticket Price ≤ 10000`

All input values are guaranteed to satisfy the given constraints.

---

## 2. Digit Reversal and Palindrome Checker

### Description

Write a program that receives a positive four-digit integer and reverses its digits.

Additionally, determine whether the number is a palindrome (a number that reads the same forward and backward). For the palindrome result, print **1** if the number is a palindrome and **0** otherwise.

### Example Input/Output

**Input**

```text
1221
```

**Output**

```text
Reversed number: 1221
Palindrome: 1
```

#### Another Example

**Input**

```text
5837
```

**Output**

```text
Reversed number: 7385
Palindrome: 0
```

---

## 3. Distance Between Two Points in 3D

### Description

Write a program that receives the coordinates of two points in three-dimensional space and calculates their Euclidean distance.

The distance is defined as:

$$
d = \sqrt{(x_2-x_1)^2+(y_2-y_1)^2+(z_2-z_1)^2}
$$

### Example Input/Output

**Input**

```text
1 2 3
4 6 15
```

**Output**

```text
Distance: 13.000
```

---

## 4. The Precision Experiment

### Description

A scientific instrument records a decimal measurement. Write a program that receives a decimal number and stores it in two variables:

- A variable of type `float`.
- A variable of type `double`.

Print both representations with 15 digits after the decimal point and calculate the absolute difference between them.

### Example Input/Output

**Input**

```text
0.1
```

**Output**

```text
Float value:  0.100000001490116
Double value: 0.100000000000000
Difference:   0.000000001490116
```

---

## 5. Secret Message Encoder

### Description

A secret messaging system uses a simple encryption method in which each letter is shifted forward by a fixed number of positions in the English alphabet.

Write a C program that receives **three uppercase English letters** and an integer **shift value** between 0 and 25. Your program must encode each letter by moving it forward in the alphabet by the specified number of positions.

If shifting a letter goes beyond `Z`, the counting should continue from `A`. For example, with a shift value of 3:

- `A` becomes `D`.
- `X` becomes `A`.
- `Y` becomes `B`.
- `Z` becomes `C`.

The same shift value must be applied to all three letters.

### Hint

In C, characters can participate in arithmetic expressions. For example, in the ASCII-compatible character encoding:

```c
char letter = 'D';
int position = letter - 'A';  // position = 3
```

The English alphabet contains 26 letters, with positions numbered from `0` (`A`) to `25` (`Z`). To handle shifts that go beyond `Z`, consider using the **modulo operator (`%`)**.

### Example Input/Output

**Input**

```text
XYZ
3
```

**Output**

```text
Encoded message: ABC
```

---

## Final Note

Good luck with Homework 1 and with your journey into programming.  
Every great programmer started from the very first line of code — so keep practicing, stay curious, and do not be afraid of mistakes. They are part of the learning process.

**Wishing you success and enjoyable coding! 🚀**

---