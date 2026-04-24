# Arrays and Loops

## Reading for this Section
- [Introducing Lists](https://learning.oreilly.com/library/view/python-crash-course/9781098156664/c03.xhtml#h1-502703c03-0005)

# Lesson Plan 1 - Lesson - Introduction to Lists (Arrays)

*Lesson Objective* - Demonstrate how to create and access items in a list.

- [Lesson 1 slides](./slide_builds/arrays-and-loops-1-export.pdf)
- Go over [introduction to lists start](introduction_to_lists_start/README.md)
- Let the students try to do the first and second exercises in [exercises 1 and 2](exercises_arrays_and_loops_start/README.md)

# Lesson Plan 2 - Lesson - Operating on Lists

*Lesson Objective* - Demonstrate how to add, modify, and remove items from a list.

- [Lesson 2 slides](./slide_builds/arrays-and-loops-2-export.pdf)
- Go over [list methods start](list_methods_start/README.md)
- Take a look at the [python list documentation](https://docs.python.org/3/tutorial/datastructures.html#more-on-lists) with them so that they can see all the methods available to them.
  - Take a look at a couple of different resources like real python.
- Get the students to go over [exercises 3 and 4](exercises_arrays_and_loops_start/README.md)

# Lesson Plan 3 - Lesson - Simple Loops and Lists

*Lesson Objective* - Demonstrate how to loop over lists and use a variety of list methods.

- [Lesson 3 slides](./slide_builds/arrays-and-loops-3-export.pdf)
- Go over [lists and for loops](lists_and_for_loops_start/README.md)
  - Just talk about each part in detail when it comes to list and play around with it.
  - Set this up so that you can move to the next topic in the next week more loops and exceptions.
- Get the students to go over [exercises 5 and 6](exercises_arrays_and_loops_start/README.md)

## Topics to cover

- Lists are arrays in Python
  - in other languages, they're mostly called arrays.
- Mention that strings are lists of characters.
- collections of things that are similar.
  - python doesn't force you to have a list of the same type, but they should be the same type.
    - list of strings, numbers, etc.
      - mention that in other languages you need to define the type of the array.
- Accessing items
  - talk about the index, and how it starts at zero.
  - talk about slicing items and how to get a sub list.
- length of lists
  - Talk about ten `len` function
- Adding elements to a list
  - talk about the `append` method
  - talk about the `insert` method
- modifying elements in a list
  - talk about how you just use the assignment operator with the list at a given index.
- removing elements from a list
  - talk about the `del` keyword (by index)
  - talk about the `pop` method (by index)
  - talk about the `remove` method (by value)
- talk about sorting lists
  - talk about the `sort` method
  - talk about the `sorted` function
  - talk about the `reverse` method
- talk about the the `in` operator
- talk about getting index something using the `.index(item_name)` method on a list.
- talk about handling `IndexError` exceptions
  - talk about how to handle exceptions
  - talk about how to handle specific exceptions
- looping over lists with `for ... in` syntax
  - talk about the `enumerate` syntax to get the index and the value at the same time.
- slightly go over list comprehensions.
- Talk about how strings are character arrays.
- talk about the differences between arrays and tuples.
  - talk about how tuples are immutable.
  - talk about how tuples are used for things that you don't want to change.
  - talk about how tuples are used for returning multiple values from a function.
- removing instances in a list with a while loop
