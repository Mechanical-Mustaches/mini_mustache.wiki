

### Note each code block assumes all previous functions and variables have been created

## Variables and Basic Math

#### send a 1 and python returns a 1
```python 
# repl example 
>>> 1
1
```

#### add 1 and 1
```python 
# repl example 
>>> 1 + 1
2
```

#### create a some named variables
```python 
# repl example 
>>> one = 1
>>> one
1
>>> two = 2
>>> two
2
```

#### use variables with math
```python 
# repl example 
>>> one + two
3
>>> one #### two
2
>>> two #### two
4
```

#### use variables and math together
```python 
# repl example 
>>> one + 4
5
>>> 22 / 2
11.0
```

## Comparisons

#### when sent an expression the result will be returned
```python 
# repl example 
>>> one == 1 
True
>>> one == two
False
>>> one < two
True
>>> two <= 2
True
>>> two == '2'
False
>>> two == int('2')
True
```

#### combine math and comparisons
```python 
# repl example 
>>> two == 1 + 1 
True
>>> two >= one + 1
True
>>> two != 4 / two
False
```


## Functions 
#### make a function that adds two elements
#### return means to give back to caller, in this case it is repl
```python 
# repl example 
>>> def adds(x, y):
    return x + y
>>> adds(1, 2)
3
>>> adds(1, one)
2
>>> adds(two, (one + 2))
5
>>> adds(two, -two)
0
>>> adds(2, 2) + adds(1, 1)
6
>>> adds(two, adds(one + 1))
4
```

#### mix function calls and comparisons
```python 
# repl example 
>>> adds(1,1) < 4
True
>>> adds(1, 1) == 2
True
>>> adds(2, 1) > adds(two, 2)
False 
```

#### compare in a function
```python 
# repl example 
>>> def greater_than(x, y)
    return x > y
>>> greater_than(one, two)
False
>>> greater_than(two, one)
True
>>> greater_than(2, adds(one, two))
False
```

#### create a function that checks if a number is even
#### it will return a string
```python 
# repl example 
>>> def is_even(number)
    if number%2:
        return 'odd'
    else:
        return 'even'
>>> is_even(2)
'even'
>>> is_even(1 + 2)
'odd'
>>> is_even(adds(one + two))
'odd'
```
## Meet the agents

#### meet our agents
```python 
# repl example 
>>> wally
ring ring hello this is wally, who's there
>>> nemo
ring ring hello this is nemo, who's there
```

#### get variables from agents
```python 
# repl example
>>> wally.name
'wally' 
>>> wally.state
'sleeping'
>>> nemo.state
'rainbowing'
```

