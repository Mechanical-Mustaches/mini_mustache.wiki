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
# This is a comment. It starts with a '#' character and will be ignored by python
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

***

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
* please note '\' is an escape charactor and will treat the following charactor differently depending on its value
* example '\n' is the newline operator, when python sees it, it will act like pressing the Enter key 
   ```python 
    # repl example 
    >>> 'mechanical'
    'mechanical'
    >>> "mustache"
    'mustache'
    >>> # you can see that \n is evaluated differently than the other charactors
    >>> print("mechanical\nmustache")   
    mechanical
    mustache 
    >>> type("mustache") # ask python to return the data type
    <class 'str'>
    ```
    ```python 
    # note you cannot make a multiline string in repl but you can in regular code
    multi_line = '''this is a multi
    line string
    a newline charector is automatically placed at every new line'''
    ```
    ```python 
    # if code from above was executed
    >>> print(multi_line)
    this is a multi
    line string
    a newline charector is automatically placed at every new line
    ```
***

# Variables
* Python allows you to use names to reference any data type.
* variables are created with the assignment operator '='
* names can can have numbers but must have start with a letter

   ```python 
    # repl example 
    >>> team = 8122  # create variable with name mustache and value 8122
    >>> team
    8122
    >>> mechanical_mustache = team # create variable with name m and value of mustache
    >>> mechanical_mustache
    8122
    # create a variable with name mm and value of string mechanical mustache
    >>> mm = 'mechanical mustache' 
    >>> mm
    'mechanical mustache'
    ```
***
# Python Operators
* Python has a number of different operator types.
  * arithmetic
  * comparison
  * logical
  * identity
  * membership

## Arithmetic
* mathematical operators used mostly with numeric data types
  * [addition](https://github.com/Mechanical-Mustaches/mini_mustache/wiki/Introduction-to-Python#addition): +
  * subtraction: -
  * multiplication: *
  * division: /
  * floor division: //
  * modulus: %
  * exponentiation: **


### addition
* syntax: +
* addition may also be used to join strings

   ```python 
    # repl example 
    >>> 1 + 1  # add two ints 
    2
    >>> 81 + .22  # add an int and a float
    81.22
    >>> 'mu' + 'stache'  # add two strings
    'mustache' 
    ```
### subtraction
* syntax: -
   ```python 
    # repl example 
    >>> 8144 - 22  # subtract two ints 
    8122
    >>> 85 - 3.78  # subtract an int from a float
    81.22
    ```
### multiplication
* syntax: *
   ```python 
    # repl example 
    >>> 4061 * 2  # multiply two ints 
    8122
    >>> 25 * 2.0  # multiply an int and a float
    50.0
    >>> type(25 * 2.0)  # note that an expression can be evaluated in place
    <class 'float'>  # note that the return value is of type float
    ```

### division
* syntax: /
   ```python 
    # repl example 
    >>> 50 / 2  # divide two ints 
    25.0
    >>> type(25 * 2.0) # note that the return value is of type float
    <class 'float'>  
    >>> 25 / 2.0  # divide an int by a float
    12.5
    ```
### floor division
* syntax: //
* floor division will divide and leave no remainder
* floor division will **always round down** 
   ```python 
    # repl example 
    >>> 50 // 2  # floor divide two ints 
    25
    >>> type(25 * 2.0) # note that the return value is of type int
    <class 'int'>  
    >>> 25 // 2.0  # floor divide an int by a float
    12.0
    >>> type(25 * 2.0) # note that the return value is of type float
    <class 'float'>  
    ```
### modulus
* syntax: %
* modulo operator will divide and leave only the remainder
* modulo is often shortened to mod

   ```python 
    # repl example 
    >>> 81 % 2  # mod two ints 
    1
    >>> 22 % 2  # note that mod 2 is a good way to check if an int is even 
    0
    >>> 81 % 22
    15
    ```
### exponentiation
* syntax: **
* raises one number to the power of another
* 2 ** 2 is the same as 2²

   ```python 
    # repl example 
    >>> 2 ** 2  # mod two ints 
    4
    >>> 4 ** 0.5  # use 1/2 to make square root
    2
    >>> 81 ** 22
    969773729787523602876821942164080815560161
    ```
***  

## Comparison
* comparison operators will compare two items
* comparison operators will always return a bool
  * equal: ==
  * not equal: !=
  * greater than: >
  * less than: <
  * greater than or equal to: >=
  * less than or equal to: <=


### equal
* syntax: ==
* are two items equal
* may be used with many data types

   ```python 
    # repl example 
    >>> 8122 == 8122  
    True
    >>> 81 == 22
    False
    >>> 'mustache' == "mustache"  # note that quote type does not matter
    True
    >>> 10 == 5 + 5  # note expressions can be evaluated in place
    True
    >>> best_team_num = 8122  # create a variable
    >>> 8122 == best_team_num
    True  # it is True isn't it :)
    ```

### greater than
* syntax: >
* is the first item greater than the second
* may be used with most number types

   ```python 
    # repl example 
    >>> 8122 > 8122  
    False
    >>> 81 > 22
    True
    >>> 10 > 5 + 5  # note expressions can be evaluated in place
    False
    ```

### less than
* syntax: <
* is the first item less than the second
* may be used with most number types

   ```python 
    # repl example 
    >>> 8122 < 8122  
    False
    >>> 81 < 22
    False
    >>> 10 < 5 + 5  # note expressions can be evaluated in place
    False
    ```
### greater than or equal to
* syntax: >=
* is the first item greater or equal to than the second
* may be used with most number types

   ```python 
    # repl example 
    >>> 8122 >= 8122  
    True
    >>> 81 >= 22
    True
    >>> 10 >= 5 + 5  # note expressions can be evaluated in place
    True
    ```
### less than or equal to
* syntax: <=
* is the first item less than or equal to than the second
* may be used with most number types

   ```python 
    # repl example 
    >>> 8122 <= 8122  
    True
    >>> 81 <= 22
    False
    >>> 10 <= 5 + 5  # note expressions can be evaluated in place
    True
    ```
***
## Logical
* logical operators will combine or modify multiple comparison operators
  * and: and
  * or: or
  * not: not

### and
* syntax: and
* do all comparisons evaluate as True? 

    ```python 
    # repl example 
    >>> 81 == 22 and 8122 == 8122  # False and True -> False
    False
    >>> 81 > 22 and 'mustache' == "mustache"  # True and True -> True
    True
    >>> 81 > 22 and 'mustache' == "mustache" and 8122 == 8122 # True and True and True -> True
    True
    ```
### or
* syntax: or
* do any comparisons evaluate as True? 

    ```python 
    # repl example 
    >>> 81 == 22 or 8122 == 8122  # False and True -> True
    True
    >>> 81 > 22 or 'mustache' == "mustache"  # True and True -> True
    True
    >>> 81 > 22 or 'mustache' == "mustache" or 8122 == 8122 # True and True and True -> True
    True
    ```

### not
* syntax: and
* do all comparisons evaluate as True? 

    ```python 
    # repl example 
    >>> not 81 == 22 and 8122 == 8122  # True and True -> True
    True
    >>> 81 > 22 and not 'mustache' == "mustache"  # True and False -> False
    False
    >>> not 81 > 22 or ('mustache' == "mustache" and 8122 == 8122) # False or (True and True) -> True
    True
    ```