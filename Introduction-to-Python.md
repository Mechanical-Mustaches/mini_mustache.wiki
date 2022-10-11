# Python Syntax

## Reserved words
These words are used by python itself and should not be used as variable names
```python
False   class   return  is      finally
True    if      for     lambda  continue
None    def     from    while   nonlocal
and     del     global  not     yield
as      elif    try     or      await
assert  else    import  pass
break   except  in      raise
```

## Comments
Comments are not functional and do not do anything. They are intended to be human-readable things that help others understand what the code is doing.

```python
# This is a comment. anything after '#' character and will be ignored by python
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
In the above code we only want to mustache() `if x is True`.

You can see that in the first example mustache is _inside_ the _if_ statement

In the second it is not

***

# Data Types
Python has a number of different data types that all have different meanings and are used in different ways.

## Numeric Types
Python has 3 numeric data types: `int`, `float`, `complex`

### Integers
* syntax: `int`
* integers are whole numbers and are the counting type

   ```python 
    # repl example 
    >>> 8122
    8122
    >>> type(8122) # ask python to return the data type
    <class 'int'>
    ```

### Floats
* syntax: `float`
* floats are decimal like numbers

   ```python 
    # repl example 
    >>> 81.22
    81.22
    >>> type(81.22) # ask python to return the data type
    <class 'float'>
    ```

### Complex
* syntax: `complex`
* complex are complex numbers. In maths, sqrt(-1) is usually denoted with i but in python uses j. see [https://wikipedia.org/wiki/Complex_number](https://wikipedia.org/wiki/Complex_number)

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

* syntax: `bool`
* booleans are `True` or `False`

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
* syntax: `str`
* strings are denoted by double quotes " or single quotes '
* please note '\' is an escape character and will treat the following character differently depending on its value
* example `'\n'` is the newline operator, when python sees it, it will act like pressing the Enter key 
   ```python 
    # repl example 
    >>> 'mechanical'
    'mechanical'
    >>> "mustache"
    'mustache'
    >>> # you can see that \n is evaluated differently than the other characters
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
    a newline character is automatically placed at every new line'''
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
* variables are created with the assignment operator `=`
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
  * [addition](https://github.com/Mechanical-Mustaches/mini_mustache/wiki/Introduction-to-Python#addition): `+`
  * subtraction: `-`
  * multiplication: `*`
  * division: `/`
  * floor division: `//`
  * modulus: `%`
  * exponentiation: `**`


### addition
* syntax: `+`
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
* syntax: `-`
   ```python 
    # repl example 
    >>> 8144 - 22  # subtract two ints 
    8122
    >>> 85 - 3.78  # subtract an int from a float
    81.22
    ```
### multiplication
* syntax: `*`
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
* syntax: `/`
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
* syntax: `//`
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
* syntax: `%`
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
* syntax: `**`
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
  * equal: `==`
  * not equal: `!=`
  * greater than: `>`
  * less than: `<`
  * greater than or equal to: `>=`
  * less than or equal to: `<=`


### equal
* syntax: `==`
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
* syntax: `>`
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
* syntax: `<`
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
* syntax: `>=`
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
* syntax: `<=`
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
  * and: `and`
  * or: `or`
  * not: `not`

### and
* syntax: `and`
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
* syntax: `or`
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
* syntax: `not`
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
***  

## Data Structures
* there are four main data structures in python
* data structures are useful for keeping many pieces of data organized
  * lists: `list`
  * dictionaries: `dict`
  * tuples: `tuple`
  * sets: `set`

### Lists
* syntax: `list`
* lists are ordered, and items are retrieved by index
* lists can contain any data type or data structure
* lists can contain multiple items with the same value

#### list creation

```python 
    # repl example 
    >>> team = [8, 1, 2, 2]  # create a new list with 4 values
    >>> team
    [8, 1, 2, 2]
    >>> team[0]  # access items by index number, starting with 0
    8
    >>> team[1]  # return the second value
    1
    >>> team_name = list("mustache")  # create list from string
    ['m', 'u', 's', 't', 'a', 'c', 'h', 'e']
    >>> team_name[0]  # return first value
    'm'
    >>> team_name[-1]  # return the last value
    'e'
    >>> team_name[2:]  # return all values from third to last item
    ['s', 't', 'a', 'c', 'h', 'e']
```

#### Methods
* There are many methods available to lists, we will just go over the main ones here
    * append
    * extend
    * pop
    * remove
    * sort
    * copy
    * see also:
      * clear: empties a list
      * count: returns a 
      * index: finds the item in a list and returns the index
      * insert: adds an item at a specific index
      * reverse: reverses items in a list
      * please try all these on your own!

##### list.append
* append will add new items to the end of a list
```python 
    # repl example 
    >>> team = [8, 1, 2, 2]  # create a new list with 4 values
    >>> team
    [8, 1, 2, 2]
    >>> team.append(8122)  # append new item to end
    >>> team
    [8, 1, 2, 2, 8122]
    >>> team.append("mustache")  # any data type can be put into a list
    >>> team
    [8, 1, 2, 2, 8122, 'mustache']
    >>> team.append([8, 1, 2, 2]) # even another list can be in a list
    >>> team
    [8, 1, 2, 2, 8122, 'mustache', [8, 1, 2, 2]]
```

##### list.extend
* extend is like append, but takes lists (_or any iterable_) as an argument and adds the whole thing
```python 
    # repl example 
    >>> team = [8, 1, 2, 2]  # create a new list with 4 values
    >>> team
    [8, 1, 2, 2]
    >>> team.extend(team)  # extend list with a copy of itself
    >>> team
    [8, 1, 2, 2, 8, 1, 2, 2]
    >>> stache = list("mustache")  # any data type can be put into a list
    >>> stache
    ['m', 'u', 's', 't', 'a', 'c', 'h', 'e']
    >>> mech = ['mechanical'] # a list can have a single item
    >>> mech.extend(stache)
    >>> mech
    ['mechanical', 'm', 'u', 's', 't', 'a', 'c', 'h', 'e']
```

##### list.pop
* pop will remove an item from a list and return its value
* by default, it will return the last value
```python 
    # repl example 
    >>> team = list('mustache')
    >>> team
    ['m', 'u', 's', 't', 'a', 'c', 'h', 'e']
    >>> team.pop()  # pop last item from list
    'e'   # note how the 'e' is returned
    >>> team
    ['m', 'u', 's', 't', 'a', 'c', 'h']  # note the 'e' is now gone
    >>> popped = team.pop(1)  # pop the second value and store it in the variable popped
    >>> popped
    'u'
    >>> team
    ['m', 's', 't', 'a', 'c', 'h']
    >>> team.pop(-2)  # pop the second to last item
    'c'
    >>> team
    ['m', 's', 't', 'a', 'h']
```

##### list.remove
* remove will remove an item from a list
* this method does **not** use index, it uses its value instead
* only the first instance will be removed
```python 
    # repl example 
    >>> banana = list('banana')
    >>> banana
    ['b', 'a', 'n', 'a', 'n', 'a']
    >>> banana.remove('n')  # remove the first 'n'
    >>> banana
    ['b', 'a', 'a', 'n', 'a']
    >>> banana.remove('n')  # remove the first 'n'
    >>> banana
    ['b', 'a', 'a', 'a']
```

##### list.sort
* sort will sort items in a list
* sort is an in place operation and does not return a new list
* keyword arguments may be given
```python 
    # repl example 
    >>> team = list('mustache')
    >>> team
    ['m', 'u', 's', 't', 'a', 'c', 'h', 'e']
    >>> team.sort()  # sort the list
    >>> team
    ['a', 'c', 'e', 'h', 'm', 's', 't', 'u']
    >>> team.sort(reverse=True)  # sort the list in reverse
    >>> team
    ['u', 't', 's', 'm', 'h', 'e', 'c', 'a']
    >>> cool_stuff = ['mechanical', 'mustache', 'monkey', 'mo']  
    >>> cool_stuff.sort(key=lambda k: k[-1]) # sort list by last item in each item
    >>> cool_stuff
    ['mustache', 'mechanical', 'mo', 'monkey']  # note how the last letters are sorted 'e', 'l', 'o', 'y'
```

##### list.copy
* will return a copy of the list
* if you program long enough forgetting to copy a list will cause a very hard to find bug
* copying large lists is _expensive_ computationally, so there is a reason why it works like this

```python 
    # repl example 
    >>> team = [8, 1, 2, 2]  # create a new list with 4 values
    >>> team
    [8, 1, 2, 2]
    >>> team_copy = team  # make a bug
    >>> team_copy
    [8, 1, 2, 2]
    >>> team_copy.append('mustache')  # append new item
    >>> team_copy  # this seems as it should
    [8, 1, 2, 2, 'mustache']
    >>> team
    [8, 1, 2, 2, 'mustache']  # that's not right!!!!
    >>> team_copy = team  # this line only passed the reference NOT the list
    >>> # lets try again with copy
    >>> team = [8, 1, 2, 2]
    >>> team
    [8, 1, 2, 2]
    >>> team_copy = team.copy()  # make a real copy
    >>> team_copy
    [8, 1, 2, 2]
    >>> team_copy.append('mustache')  # append new item
    >>> team_copy  
    [8, 1, 2, 2, 'mustache']  # this seems as it should
    >>> team
    [8, 1, 2, 2]  # all is right with the world!
```
***
### Tuples
* syntax: `tuple`
* tuples are very much like lists
* tuples are immutable, which means once they are created they cannot be changed
* tuples are ordered, and items are retrieved by index
* tuples can contain any data type or data structure
* tuples can contain multiple items with the same value

#### tuple creation

```python 
    # repl example 
    >>> team = (8, 1, 2, 2)  # create a new list with 4 values
    >>> team
    (8, 1, 2, 2)
    >>> team[0]  # access items by index number, starting with 0
    8
    >>> team[1]  # return the second value
    1
    >>> team_name = tuple("mustache")  # tuple list from string
    ('m', 'u', 's', 't', 'a', 'c', 'h', 'e')
    >>> team_name[0]  # return first value
    'm'
    >>> team_name[-1]  # return the last value
    'e'
    >>> team_name[2:]  # return all values from third to last item
    ('s', 't', 'a', 'c', 'h', 'e')  # note this is also a tuple
```

#### Methods
* There are many methods available to lists, we will just go over the main ones here
    * index
    * count

##### tuple.index
* index will return the index of the first item in a tuple
* returns `-1` if item not in tuple
```python 
    # repl example 
    >>> banana = tuple('banana')
    >>> banana
    ('b', 'a', 'n', 'a', 'n', 'a')
    >>> banana.index('n')  # find the first 'n'
    2
    >>> banana.index('z')  # there is no 'z' in banana
    -1
```

##### tuple.count
* count will return the number of times an items appears in a tuple
```python 
    # repl example 
    >>> banana = tuple('banana')
    >>> banana
    ('b', 'a', 'n', 'a', 'n', 'a')
    >>> banana.count('n')  # there are 2 'n' in banana
    2
    >>> banana.index('z')  # there is no 'z' in banana
    0
```

***
### Dictionaries
* syntax: `dict`
* dictionaries store values as `key: value` pairs
* keys may be `int` or `str`
* dictionaries may **not** can contain multiple keys with the same value
* dictionaries may store any data type or structure
* dictionaries may not always preserve order

#### dictionary creation

```python 
    # repl example 
    >>> team = {
    ... 'name': 'mechanical mustaches',
    ... 'number': 8122,
    ... 'school': 'Taft'
    ... }
    >>> team
    {'name': 'mechanical mustaches', 'number': 8122, 'school': 'Taft'}
    >>> team['name']  # access items by key
    'mechanical mustaches'
    >>> team['number']  # note how we are looking with a string (the same data type as the key)
    8122
    >>> team['mascot'] = 'monkey'  # add a new item to existing dictionary
    >>> team
    {'name': 'mechanical mustaches', 'number': 8122, 'school': 'Taft', 'mascot': 'monkey'}
```

#### Methods
* There are many methods available to lists, we will just go over the main ones here
    * get
    * update
    * keys
    * values
    * items
    * pop
    * see also:
      * clear: empties a dict
      * copy: returns a copy of dict (just like list)
      * please try all these on your own!

##### dict.get
* get method will return item based on key argument
```python 
    # repl example 
    >>> team = {'name': 'mechanical mustaches', 'number': 8122, 'school': 'Taft'}
    >>> team
    {'name': 'mechanical mustaches', 'number': 8122, 'school': 'Taft'}
    >>> team.get('name')  # access items by key, same as team['name']
    'mechanical mustaches'
```

##### dict.update
* update method will add one dict to another
```python 
    # repl example 
    >>> team = {'name': 'mechanical mustaches', 'number': 8122, 'school': 'Taft'}
    >>> team
    {'name': 'mechanical mustaches', 'number': 8122, 'school': 'Taft'}
    >>> to_add = {'type': 'FIRST Robotics', 'best team': True}  # make second dict
    >>> to_add
    {'type': 'FIRST Robotics', 'best team': True}
    >>> team.update(to_add)
    {'name': 'mechanical mustaches', 'number': 8122, 'school': 'Taft', 'type': 'FIRST Robotics', 'best team': True}
```

##### dict.keys
* keys method will return a list like object with all the keys
* keys method is mostly used for iterating through a dict
```python 
    # repl example 
    >>> team = {'name': 'mechanical mustaches', 'number': 8122, 'school': 'Taft'}
    >>> team
    {'name': 'mechanical mustaches', 'number': 8122, 'school': 'Taft'}
    >>> team.keys()
    dict_keys(['name', 'number', 'school'])
    >>> list(team.keys())  # make an actual list out of keys
    ['name', 'number', 'school']
```

##### dict.values
* values method will return a list like object with all the values
* values method is mostly used for iterating through a dict
```python 
    # repl example 
    >>> team = {'name': 'mechanical mustaches', 'number': 8122, 'school': 'Taft'}
    >>> team
    {'name': 'mechanical mustaches', 'number': 8122, 'school': 'Taft'}
    >>> team.values()
    dict_values(['mechanical mustaches', 8122, 'Taft'])
    >>> list(team.values())  # make an actual list out of values
    ['mechanical mustaches', 8122, 'Taft']
```

##### dict.items
* items method will return a list like object containing tuples of key value pairs
* items method is mostly used for iterating through a dict
```python 
    # repl example 
    >>> team = {'name': 'mechanical mustaches', 'number': 8122, 'school': 'Taft'}
    >>> team
    {'name': 'mechanical mustaches', 'number': 8122, 'school': 'Taft'}
    >>> team.items()
    dict_items([('name', 'mechanical mustaches'), ('number', 8122), ('school', 'Taft')])
    >>> list(team.items())  # make an actual list out of items
    [('name', 'mechanical mustaches'), ('number', 8122), ('school', 'Taft')]
```

##### dict.pop
* pop method will return a value based on it's key and remove the key value pair at the same time
```python 
    # repl example 
    >>> team = {'name': 'mechanical mustaches', 'number': 8122, 'school': 'Taft'}
    >>> team
    {'name': 'mechanical mustaches', 'number': 8122, 'school': 'Taft'}
    >>> team.pop('name')  # pop item with key 'name'
    'mechanical mustaches'
    >>> team  
    {'number': 8122, 'school': 'Taft'}  # note that 'name' has been removed from the dict
```
***
### sets
* syntax: `set`
* sets are very much like lists
* items in sets are immutable, which means once they are created they cannot be changed
* sets are **not** ordered
* you cannot get items by index of sets
* you can add and remove items from a list
* sets can only include `int`, `float`, `str` or other hashable types

#### set creation

```python 
    # repl example 
    >>> banana = list('banana')  # lets first create a list
    >>> banana
    ['b', 'a', 'n', 'a', 'n', 'a']
    >>> banana_set = set(banana)  # create set from banana
    {'b', 'n', 'a'}  # note all duplicates have been removed
```

#### Methods
* There are many methods available to lists, we will just go over the main ones here
    * add
    * pop
      * clear: empties a set
      * copy: return copy of set
      * difference: return a set of items that are **not** contained in both sets
      * intersection: return a set of only items that are in **both** sets
      * discard: will remove item from set, does not care if item is in set
      * remove: will remove item from set, will raise error if item is not in set
      * update: add one set to another (just like dict.update)
      * there are many more but will not be listed here
      * please try all these on your own!

##### set.add
* add method will add a new item to set (much like list.append)
* if item is already in set, set will remain unchanged
```python 
    # repl example 
    >>> banana = set(list('banana'))  # note how you can nest functions
    >>> banana
    {'b', 'n', 'a'}
    >>> banana.add('8122')  # add 8122 to set
    >>> banana
    {'b', 'n', 8122, 'a'}   # note how there is no order
    >>> banana.add('n')
    >>> banana  
    {'b', 'n', 8122, 'a'}   # set remains unchanged
```

##### set.pop
* pop will remove the first item
* remember sets have no order you do not get to choose what item is popped
* pop takes no arguments
```python 
    # repl example 
    >>> banana = set(list('banana'))  # note how you can nest functions
    >>> banana
    {'b', 'n', 'a'}
    >>> banana.pop()  # pop first item
    'b'               # first item is returned
    >>> banana
    {'n', 'a'}
    >>> banana.pop()
    'n'
    >>> banana  
    {'a'}
```

***

# If, Elif, Else
* In programming, you may want to branch the flow of your program 
* if statements are used heavily in all types of programming
* simplified examples
  * if `a button is pressed` _then_ `turn on a motor`
  * if `a shirt is on the floor` _then_ `put it in the hamper`

## if

```python 
    # repl example 
    >>> if 81 > 22:
    ...     True
    ...
    True                    
```
* note that this is the same as just typing `>>> 81 > 22`
* but we can return other things too
```python 
    # repl example 
    >>> if 81 > 22:
    ...     'mustache'
    'mustache'
    >>> if 81 > 22:    # we can also evaluate expressions in the return
    ...     81 + 22
    ...
    103         
```
## else

* we can also do something else if the expression evaluates False
```python 
    # repl example 
    >>> if 81 < 22:
    ...     8122
    ... else:
    ...     'mustache'
    ...
    'mustache'                    
```
## pass
* what if there are times we want to do nothing? we can pass
```python 
    # repl example 
    >>> if 81 > 22:
    ...     pass
    ... else:
    ...     'mustache'
    ...
    >>>   # the empty repl prompt is just to show what nothing happened                    
```
* a cleaner way to write the expression above would be to reverse the logic
```python 
    # repl example 
    >>> if not 81 > 22:
    ...     'mustache'
    ...
    >>>   # the empty repl prompt is just to show what nothing happened
    >>>   # else is not required                    
```

## elif
* there are times we want to check for multiple things
```python 
    # repl example 
    >>> x = 81
    >>> y = 22
    >>> if x < y:       # this is False
    ...     'mustache'
    ... elif x == y:    # this is False, we continue on until we find a True
    ...     'mechanical'
    ... elif x > y:     # this is True
    ...     8122
    ... else:
    ...     'mechanical mustache'
    8122
```

## shorthand if
* sometimes you can put multiple things on a single line
```python 
    # repl example 
    >>> if 81 > 22: 'mustache' 
    'mustache'
```
* you will find programmers like different things
* I personally do not like to see lines like this, I find it hard to read when surrounded by other code

## shorthand if ... else
* sometimes it's cleaner to have an if else statement on one line
* simplified example
  * `do this` if `expression is True` else `do that`
```python 
    # repl example 
    >>> 'mustache' if 81 > 22 else 8122
    'mustache'
```
* I do like structuring code this way

# Functions
* functions are blocks of code that are only executed when called
* functions are incredibly useful for:
  * keeping code readable and clean
  * making code dynamic, so you don't have to rewrite the same code many ways

## components of a function
* the syntax goes as follows:
  * `def` tell python a function is coming
  * `name` just like variables functions have names
  * `()` tell python what arguments may be sent (if any)
  * `:` then a colon just like we do for _if_ statements
  * `def` `name` `(args)` `:`
  
## let's make some functions

### function with no arguments
```python 
    # program example 
    def mustache():  # define a function named mustache 
        return 'mustache'  # when executed return (give back to the caller) 'mustache'
```
```python 
    # repl example 
    >>> mustache  # reference the function but do not call it
    <function mustache at 0x00000283C6FE2CB0>  # we see there is a function at some memory address
    >>> # let's call the function now by adding parenthesis
    >>> mustache()  
    'mustache'
```

#### A word on Typing
* while python does not care if we declare datatypes when creating functions, we as programmers should care, not only to make code more readable for other programmers, but also for ourselves
* Let's rewrite the function from above _with_ typing
```python 
    # program example 
    def mustache() -> str:  # declare that this function will return a string 
        return 'mustache' 
```

### function with a single argument
```python 
    # program example
    # function named add2  
    # takes one integer argument named x 
    # also returns an integer 
    def adds2(x: int) -> int:   
        y = x + 2  # create variable y with value x + 2
        return y   # return y to the caller
```
```python 
    # repl example 
    >>> adds2(2)        # call adds2 and pass in 2 as argument
    4                   # 4 is returned
    >>> adds2(4 + 2)    # we can also put expressions into function calls
    8
    >>> adds2(adds2(2)) # we can also put functions into function calls
    6 
```
#### A word on choosing good variable names
* choosing good names is an art, and it takes time get good at it
* sometimes some things don't or should not have a name
* x is fine for such a short function, but variables like y can make things crowded in larger functions
* don't feel the need to write short code. In the end readability is most important!
* the previous function could also be written as:
```python 
    # program example
    def adds2(x: int) -> int:
        return x + 2   # return result
```

### function with two arguments
```python 
    # program example
    # function named adds
    # takes two arguments that can be of any datatype 
    # also returns anything
    def adds2(x: any, y: any) -> any:   
        return x + y   # return result
```
```python 
    # repl example 
    >>> adds(2, 2)             # call adds and pass in two 2s
    4                   
    >>> adds(81, .22)          # call adds and pass in an int and a float
    81.22
    >>> adds('mu', 'stache')   # call adds and pass in 2 strings
    'mustache' 
    >>> adds([8, 1], [2, 2])   # create 2 lists and pass them in directly
    [8, 1, 2, 2]
    >>> adds(str(81), str(22)) # turn 2 ints into strings and pass them in directly
    '8122'
```











