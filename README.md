# Python Interview Questions and Answers

A curated list of the most important Python interview questions, ranging from basic concepts to advanced topics.

## Table of Contents

- [Core Concepts](#core-concepts)
  - [What is Python?](#what-is-python)
  - [Key Features of Python](#key-features-of-python)
  - [Python 2 vs. Python 3](#python-2-vs-python-3)
  - [PEP 8](#pep-8)
- [Data Structures](#data-structures)
  - [Lists vs. Tuples](#lists-vs-tuples)
  - [Mutable vs. Immutable Types](#mutable-vs-immutable-types)
  - [Sets and Dictionaries](#sets-and-dictionaries)
- [Memory Management](#memory-management)
  - [How is memory managed in Python?](#how-is-memory-managed-in-python)
  - [What is the Python GIL?](#what-is-the-python-gil)
- [Advanced Topics](#advanced-topics)
  - [Decorators](#decorators)
  - [Generators and Iterators](#generators-and-iterators)
  - [Context Managers (`with` statement)](#context-managers-with-statement)
  - [Lambda Functions](#lambda-functions)
  - [`*args` and `**kwargs`](#args-and-kwargs)
- [Object-Oriented Programming](#object-oriented-programming)
  - [Class and Object](#class-and-object)
  - [Encapsulation](#encapsulation)
  - [Inheritance](#inheritance)
  - [Polymorphism](#polymorphism)
  - [Abstraction](#abstraction)
  - [Common OOP Questions](#common-oop-questions)

---

## Core Concepts

### What is Python?
Python is a high-level, interpreted, general-purpose programming language. Its design philosophy emphasizes code readability with the use of significant indentation. Python is dynamically-typed and garbage-collected.

### Key Features of Python
- **Interpreted**: Code is executed line by line.
- **Dynamically Typed**: Type checking happens at runtime.
- **Object-Oriented**: Everything in Python is an object.
- **Extensive Standard Library**: "Batteries included" philosophy.
- **Portable**: Runs on Windows, Mac, Linux, etc.

### Python 2 vs. Python 3
- **Print**: `print` is a statement in Python 2 (`print "hello"`) but a function in Python 3 (`print("hello")`).
- **Integer Division**: In Python 2, `5/2` is `2`. In Python 3, `5/2` is `2.5`. Use `//` for floor division in both.
- **Unicode**: Strings are ASCII by default in Python 2, Unicode by default in Python 3.
- **Xrange**: `xrange()` in Python 2 is essentially `range()` in Python 3. `range()` in Python 2 returned a list.

### PEP 8
PEP 8 is the style guide for Python code. Key guidelines include:
- Use 4 spaces for indentation (no tabs).
- Limit lines to 79 characters.
- Use `snake_case` for functions and variables, `CamelCase` for classes.
- Put imports at the top of the file.

## Data Structures

### Lists vs. Tuples
| Feature | List | Tuple |
| :--- | :--- | :--- |
| **Mutability** | Mutable (can be changed) | Immutable (cannot be changed) |
| **Syntax** | `[]` | `()` |
| **Performance** | Slower | Faster |
| **Usage** | Collections of items that may change | Data that shouldn't change (e.g., coordinates) |

### Mutable vs. Immutable Types
- **Mutable**: `list`, `dict`, `set`, `bytearray`. You can modify them in place.
- **Immutable**: `int`, `float`, `complex`, `string`, `tuple`, `bytes`, `frozenset`. Attempting to modify them creates a new object.

### Sets and Dictionaries
- **Set**: An unordered collection of unique elements. Useful for removing duplicates and set operations (union, intersection).
- **Dictionary**: A collection of key-value pairs. Keys must be immutable (hashable). As of Python 3.7+, dictionaries maintain insertion order.

## Memory Management

### How is memory managed in Python?
Python uses a private heap containing all Python objects and data structures. The management of this private heap is ensured internally by the **Python Memory Manager**.
1.  **Reference Counting**: Python primarily uses reference counting. If an object's reference count drops to zero, it is deallocated.
2.  **Garbage Collection**: To handle reference cycles (where two objects refer to each other), Python has a cyclic garbage collector that runs periodically to find and clean up purely cyclic references.

### What is the Python GIL?
The **Global Interpreter Lock (GIL)** is a mutex that protects access to Python objects, preventing multiple threads from executing Python bytecodes at once.
- **Impact**: CPU-bound multi-threaded programs running in CPython (standard Python) won't benefit from multi-core processors.
- **Workaround**: Use the `multiprocessing` module or C-extensions for CPU-heavy tasks. Threading is still useful for I/O-bound tasks.

## Advanced Topics

### Decorators
A decorator is a function that takes another function and extends the behavior of the latter function without explicitly modifying it. Note: They are often used for logging, access control, and timing.

```python
def my_decorator(func):
    def wrapper():
        print("Something is happening before the function is called.")
        func()
        print("Something is happening after the function is called.")
    return wrapper

@my_decorator
def say_hello():
    print("Hello!")
```

### Generators and Iterators
- **Iterator**: An object that remembers its state and returns the next element when `__next__()` is called.
- **Generator**: A simple way to create iterators using functions and the `yield` keyword. They are memory efficient because they yield items one by one rather than creating a whole list in memory.

```python
def my_generator():
    yield 1
    yield 2
    yield 3
```

### Context Managers (`with` statement)
Context managers allow you to allocate and release resources strictly. The most common use is opening files. They ensure resources are cleaned up (e.g., files closed) even if exceptions occur.

```python
with open('file.txt', 'w') as f:
    f.write('hello world')
# File is automatically closed here
```

### Lambda Functions
Anonymous, small functions defined with the `lambda` keyword. They can have any number of arguments but only one expression.

```python
add = lambda x, y: x + y
print(add(5, 3)) # Output: 8
```

### `*args` and `**kwargs`
- `*args`: Allows you to pass a variable number of non-keyword arguments to a function (passed as a tuple).
- `**kwargs`: Allows you to pass a variable number of keyword arguments to a function (passed as a dictionary).

```python
def func(*args, **kwargs):
    print(args)   # (1, 2, 3)
    print(kwargs) # {'a': 4, 'b': 5}

func(1, 2, 3, a=4, b=5)
```

## Object-Oriented Programming

### Class and Object
**Definition**:
- **Class**: A blueprint or template for creating objects. It defines the properties (attributes) and behaviors (methods).
- **Object**: An instance of a class. It creates concrete data based on the class template.

```python
class Dog:
    def __init__(self, name, breed):
        self.name = name   # Attribute
        self.breed = breed

    def bark(self):        # Method
        return f"{self.name} says Woof!"

# Creating an Object
my_dog = Dog("Buddy", "Golden Retriever")
print(my_dog.bark()) # Output: Buddy says Woof!
```

### Encapsulation
**Definition**: The bundling of data (attributes) and methods that operate on that data into a single unit (class), and restricting direct access to some of an object's components.
- **Public**: Accessible from anywhere.
- **Protected (`_`)**: Indicated by a single underscore. Use internally (convention).
- **Private (`__`)**: Indicated by double underscores. Not accessible from outside the class (enforced by name mangling).

```python
class BankAccount:
    def __init__(self, owner, balance):
        self.owner = owner       # Public
        self._type = "Savings"   # Protected (Convention)
        self.__balance = balance # Private

    def deposit(self, amount):
        if amount > 0:
            self.__balance += amount

    def get_balance(self):
        return self.__balance

acc = BankAccount("Alice", 1000)
acc.deposit(500)
# print(acc.__balance)      # Raises AttributeError
print(acc.get_balance())    # Output: 1500
```

### Inheritance
**Definition**: The capability of a class to derive or inherit properties from another class (Parent/Base class). It promotes code reusability.

```python
class Animal:
    def speak(self):
        print("Animal speaks")

class Dog(Animal): # Dog inherits from Animal
    def speak(self):
        print("Woof!")

class Cat(Animal): # Cat inherits from Animal
    def speak(self):
        print("Meow!")

d = Dog()
d.speak() # Output: Woof!
```

### Polymorphism
**Definition**: The ability of different classes to be treated as instances of the same general class through a common interface. It allows methods to do different things based on the object it is acting upon.
- **Method Overriding**: Child class provides a specific implementation of a method that is already provided by its parent class.

```python
animals = [Dog(), Cat()]

for animal in animals:
    animal.speak() 
# Output:
# Woof!
# Meow!
# Note: The same method 'speak' behaves differently for different objects.
```

### Abstraction
**Definition**: Hiding the complex implementation details and showing only the necessary features of the object. In Python, this is achieved using **Abstract Base Classes (ABCs)**. An abstract class cannot be instantiated.

```python
from abc import ABC, abstractmethod

class Shape(ABC):
    @abstractmethod
    def area(self):
        pass

class Rectangle(Shape):
    def __init__(self, width, height):
        self.width = width
        self.height = height

    def area(self):
        return self.width * self.height

# s = Shape() # TypeError: Can't instantiate abstract class
rect = Rectangle(5, 10)
print(rect.area()) # Output: 50
```

### Common OOP Questions

#### `__init__` vs `__new__`
- `__new__`: The first step of instance creation. It is a static method responsible for creating and returning a new instance of the class. Use strictily for subclassing immutable types.
- `__init__`: The initialization step. It receives the instance created by `__new__` and initializes its state.

#### Method Resolution Order (MRO)
In multiple inheritance, MRO determines the search order for methods. Python uses **C3 Linearization**.
- **Usage**: `print(ClassName.__mro__)` shows the resolution order.
- **Key Concept**: Child classes are checked before parent classes; multiple parents are checked in the order listed.
