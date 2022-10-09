# Python Syntax

## Reserved words
These words are used by python itself and should not be used as variable names
```python
False   class   return  is      finally
True    if      for     lambda  continue
None    def     from    while   nonlocal
and     del     global  not     yield
as      elif    try     or
assert  else    import  pass
break   except  in      raise
````

## Comments
Comments are not functional and do not do anything. They are intended to be human readable things that help others understand what the code is doing. Comments should be indented at the same level as surrounding code

```python
# This is a comment. It starts with a '#' character
```


## Indentation

While other languages use indentation for readability. All code should be indented in multiples of 4 spaces. 
Anytime you see a : character at the end of a line, the next line(s) should have another level of indentation. This is a visual indicator to show that the following lines are part of a block of code associated with the previous line. 

For example:

```python
# this is good
if val == True:
    mustache()

# this is not good and will not work
if val == True:
mustache()  # python mustache that you properly indent
```
In the above code we only want to mustache() _if_ x _is_ True.

You can see that in the first example mustache is _inside_ the _if_ statement.

# Data Types
Python has a number of different data types that all have different meanings and are used in different ways.

## Numeric Types
Python has 3 numeric data types: _int_, _float_, _complex_

### Integers
* syntax: int
* integers are whole numbers and are the counting type

   ```python 
    # repl example 
    >>> 8122
    8122
    >>> type(8122) # ask python to return the data type
    <class 'int'>
    ```

### Floats
* syntax: float
* floats are decimal like numbers

   ```python 
    # repl example 
    >>> 81.22
    81.22
    >>> type(81.22) # ask python to return the data type
    <class 'float'>
    ```

### Complex
* syntax: complex
* complex are complex numbers. In maths sqrt(-1) is usually denoted with i but in python uses j. see [https://wikipedia.org/wiki/Complex_number](https://wikipedia.org/wiki/Complex_number)

   ```python 
    # repl example 
    >>> 8122j
    8122j
    >>> type(8122j) # ask python to return the data type
    <class 'complex'>
    ```
## Boolean Types
* Boolean types are a data type that has two possible answers, True and False

* see: [https://wikipedia.org/wiki/Boolean_data_type](https://wikipedia.org/wiki/Boolean_data_type)

* syntax: bool
* booleans are True or False

   ```python 
    # repl example 
    >>> True
    True
    >>> False
    False
    >>> type(True) # ask python to return the data type
    <class 'bool'>
    ```
## Text Types
* strings are letters and other characters, like words and sentences
* syntax: str
* strings are denoted by double quotes " or single quotes '
* please note '\' is an escape charector and will treat the following charactor differently depending on its value
* example '\n' is the newline operator, when python sees it, it will act like pressing the Enter key 
   ```python 
    # repl example 
    >>> 'mechanical'
    'mechanical'
    >>> "mustache"
    False
    >>> # you can see that \n is evaluated differently than the other charactors
    >>> print("mechanical\nmustache")   
    mechanical
    mustache
    >>> type(True) # ask python to return the data type
    <class 'bool'>
    ```


## Pass

pass is a null operation — when it is executed, nothing happens. It is useful as a placeholder when a statement is required syntactically, but no code needs to be executed. Most finished code will not use pass for anything.

```python
if True:
    pass
else:
    mustache()
```

## Numbers

You can use numbers in Python, and perform computations on them.


````python
# input a number
>>> 1
1  


# Multiplying two numbers
`2*2`

Strings

Strings are groups of words that you can use as variables, and the program can manipulate them and pass them around.

"This is a string"
'This is also a string'
'''This is a string that can
   be extended to multiple lines'''
"""This is also
   a multiline string"""

Booleans

Boolean values are those that are True or False. In python, True and False always have the first letter capitalized.
Variables

Variables are used to store some information (strings, numbers, objects, etc). They can be assigned values, and referred to later on.

`x = 1`
`x = 'some value'`

Control Flow
If

If statements allow you to control the flow of the program and make decisions about what the program should do next, based on information retrieved previously. Note that the body of the if statement is indented:

if statement is True:
    # do_something here
elif other_statement is True:
    # do something lese here
else:
    # otherwise do this

Also see the [python documentation](http://docs.python.org/dev/tutorial/controlflow.html#if-statements).
Operations

Python supports various types of operations on variables and constants:

# Addition
1 + 2
x + 1

# Multiplication
1 * 2
x * 2

# Equality operator (evaluated to True or False)
1 == 1
x == 1

# Less than
x < 2

# Lots more!

Functions

Functions are blocks of code that can be reused and are useful for grouping code. They can return a value to the caller. The code that is contained inside of a function is not executed until you call the function.
Defintion

To define a function, you start with the word def, followed by the name of the function, and a set of parentheses:

def function_name():
    '''String that describes what the function does'''
    pass

Functions can accept input from their callers, allowing them to be reused for many purposes. You place the names of the parameters inside the parentheses:

def function_name(parameter1, parameter2):
    pass

After computing a result, you can return it to the caller. You can also return constants or variables:

def function_returns_computation(parameter1, parameter2):
    return parameter1 + parameter2

def function_returns_a_variable():
    x = 1
    return x

def function_returns_a_value():
    return True

Calling a function

The code that is contained inside of a function is not executed until you call the function. You call it by specifying the name of the function, followed by parentheses:

# Calling a function that takes no parameters
function_name()

If you wish to pass data to the function, you place the variable names (or constants) inside of the parentheses:

# Calling a function with two constant parameters
return_value = function_name(1, 2)

# Calling a function with two variables
return_value = function_name(x, y)

Classes

A collection of functions (also called methods) and variables can be put into a logical group called a ‘class’.
Definition

A class named Foo:

class Foo(object):
    '''String that describes the class'''

    def __init__(self):
        '''Constructor -- this function gets called when an instance is created'''

        # store a variable in the class for use later
        self.variable = 1

    def method(self, parameter1, optional_parameter=None):
        '''A function that belongs to the Foo class. It takes
           two arguments, but you can specify only one if you desire'''
        pass

A class named Bar

class Bar(Foo):
    '''This class inherits from the Foo class, so anything in
       Foo is transfered (and accessible) here'''

    def __init__(self, parameter1):
        pass

Creating an instance

To actually use a class, you must create an instance of the class. Each instance of a class is unique, and usually operations on the class instances do not affect other instances of the same class.

foo = Foo()

# These are two separate instances of the Bar class, and operations on one
# do not affect the other
bar1 = Bar(1)
bar2 = Bar(1)

Accessing variables stored in a class instance

x = Foo()          # creates an instance of Foo
y = x.variable     # get the value from the instance
x.variable = 1     # set the value in the instance

Calling functions (methods) on a class instance

x = Foo()     # this creates an instance of Foo
x.method()    # this calls the function

Loops
for

for i in a_list_of_things:
    print(i)

while

while statement is True:
    do_this_until_statement_is_not_true()