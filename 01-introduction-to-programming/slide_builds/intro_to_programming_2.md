---
theme: ./nait-theme-test
title: Slidev Theme Starter
layout: nait-main-cover
---
# SDEV 1001

## Programming Fundamentals
<br/>
<br/>

## Introduction to Programming - 2
---

# Expectations - What I expect from you
<br/>

## - No Late Assignments
<br/>

## - No Cheating
<br/>

## - Be a good classmate
<br/>

## - Don't waste your time
<br/>

## - Show up to class
<br/>

---
layout: two-cols
---

# Agenda

On the right is what we will cover today.

::right::

## Introduction to Data Types in Python
## The String Data Type
## The Integer and Float Data Types
## Math Operations with Data Types
## Changing and Using Data Types
## Exercises

---

# Introduction to Data Types in Python

Python uses data types to classify the kind of value a variable holds.
The most common data types you'll encounter are:
- String (`str`)
- Integer (`int`)
- Float (`float`)

Understanding data types is essential for performing math operations and working with user input.

---

# The String Data Type

A string is a sequence of characters, used to represent text.

```python
name = "Alice"
print("Hello, " + name)
```

- Strings are always enclosed in quotes (`" "` or `' '`).
- Useful for displaying information to the user.

---

# The Integer and Float Data Types

- **Integer (`int`)**: Represents whole numbers (e.g., `14`, `0`, `-5`)
- **Float (`float`)**: Represents numbers with decimals (e.g., `3.14`, `0.0`, `-2.5`)

```python
days_until_assignment_due = 14      # int
average_score = 87.5                # float
```

Python is dynamically typed, so you don't need to declare the type—just assign a value.

---

# Math Operations with Data Types

Python supports basic math operations:
- Addition: `+`
- Subtraction: `-`
- Multiplication: `*`
- Division: `/` (returns a float)
- Exponent: `**`
- Modulus: `%` (remainder)
- Floor Division: `//` (integer division)

```python
a = 10
b = 3
print(a + b)   # 13
print(a / b)   # 3.333...
print(a // b)  # 3
print(a % b)   # 1
```

---

# Changing and Using Data Types

- You can reassign variables to new values.
- Use `int()` or `float()` to convert input or other types.

```python
user_input = input("Enter a number: ")
number = int(user_input)  # Convert string to int
print(number * 2)
```

Always be aware of the data type you are working with, especially when performing math or combining values.

---
layout: nait-main-cover
---

# Example

## Let's go run a few examples together
