# Arbitrary Precision Calculator (APC)

## Description
An Arbitrary Precision Calculator developed using C programming to perform arithmetic operations on large integers beyond the limits of standard C data types. It uses Doubly Linked Lists to store individual digits and perform arithmetic operations efficiently. The calculator supports addition, subtraction, multiplication, and division, including positive and negative integer operations.

## Features
- Perform addition of large integers
- Perform subtraction of large integers
- Perform multiplication of large integers
- Perform division of large integers
- Support positive and negative numbers
- Handle carry and borrow operations
- Display quotient and remainder during division
- Validate input operands and arithmetic operators
- Detect division by zero
- Store individual digits using Doubly Linked Lists
- Dynamically allocate memory for linked list nodes

## Technologies Used
- C Programming
- Doubly Linked Lists
- Dynamic Memory Allocation
- Pointers
- Structures
- File Handling
- Arithmetic Algorithms
- Data Structures

## Project Structure
- main.c - Main program, command-line argument handling, and operation selection
- APC.c - Implementation of arithmetic operations and linked list operations
- APC.h - Header file containing structure definitions, macros, and function declarations

## Compilation

```bash
gcc main.c APC.c -o apc
```

## How to Run

The calculator accepts two operands and an arithmetic operator through command-line arguments.

### Addition

```bash
./apc 123456789012345 + 987654321098765
```

### Subtraction

```bash
./apc 987654321098765 - 123456789012345
```

### Multiplication

```bash
./apc 123456789 * 987654321
```

### Division

```bash
./apc 1000 / 25
```

- First operand - First integer
- Operator - Arithmetic operation (+, -, *, /)
- Second operand - Second integer

## Output
The program displays the calculated result based on the selected arithmetic operation.

For division, it displays:
- Quotient
- Remainder

## Author

Developed as part of Embedded Systems training at Emertxe.
