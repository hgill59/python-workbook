# Looping and Exceptions

## Reading for this Section
- [Working with Lists](https://learning.oreilly.com/library/view/python-crash-course/9781098156664/c04.xhtml)
- [User input and while loops](https://learning.oreilly.com/library/view/python-crash-course/9781098156664/c07.xhtml#h1-502703c07-0001)
- [Exceptions](https://learning.oreilly.com/library/view/python-crash-course/9781098156664/c10.xhtml)
  - After the "Exceptions" section.
  - Up to and not including the "Handling the FileNotFoundError Exception" section

## Lesson Plan 1 - Lesson - Introduction to Traditional Loops

*Lesson Objective* - Demonstrate how to use for loops to iterate over a range of numbers.

- [Lesson 1 slides](./slide_builds/looping-and-exceptions-1-export.pdf)
- Go over [for loops example with range](for_loops_with_range_start/README.md)
  - talking about range.
- Get the students to do [exercise 1 and 2](exercises_with_loops_and_exceptions_start/README.md)


## Lesson Plan 2 - Lesson - Using While Loops

*Lesson Objective* - Demonstrate how and when to use while loops.

- [Lesson 2 slides](./slide_builds/looping-and-exceptions-2-export.pdf)
- Go over [while loops and input example](while_loops_and_input_start/README.md)
  - talk about the `break` keyword
  - talk about infinite loops and how to avoid them.
  - user input and quitting it.
  - talk about booleans and flags with a condition.
  - use `breakpoint()` and step through the code with them.
- Get the students to do [exercise 3 and 4](exercises_with_loops_and_exceptions_start/README.md)

## Lesson Plan 3 - Lesson - Introduction to Exceptions

*Lesson Objective* - Demonstrate how to handle exceptions in Python.

- [Lesson 3 slides](./slide_builds/looping-and-exceptions-3-export.pdf)
- Go over [exceptions intro](exceptions_intro_start/README.md)
  - talk about how to handle exceptions
  - talk about how to handle specific exceptions
  - hint at writing your own exceptions in the future.
- Get the students to do [exercise 5 and 6](exercises_with_loops_and_exceptions_start/README.md)

## Lesson Plan 4 (Optional)
- Go through Exercises with students

## Topics to Cover
- "try except" syntax Python
  - specific types of exceptions make some with them.
  - talk about how you don't want to catch all exceptions
- for loops
  - talk about range
  - introduce the idea an iterable (really lightly), just say that it's something that you can loop over.
  - talk about the `in` keyword
  - leave the `enumerate` function for when we talk about arrays.
  - leave the `continue` keyword for when we talk about arrays.
- while loops
  - talk about the `break` keyword
  - talk about infinite loops and how to avoid them.
  - user input and quitting it.
  - talk about booleans and flags with a condition.
- Go over more complicated examples.
- talk about how to `throw` exceptions?
