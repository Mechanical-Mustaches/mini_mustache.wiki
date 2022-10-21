# Auto and Autonomous mode



## auto = mm.Auto()

* Mechanical Mustache's Auto module allows the creation of *playlists* that can run asynchronously 
* Auto modules are used in 'autonomous' mode
* Auto modules can be used inside agents as well for many purposes
  * eg. ```turn on motor for 5 seconds```
  * or ```turn on motor until an encoder reaches a threshold```

## Constructor


### _class mm.Auto_(*, name: _str_='archie')
* This constructor will take keywords ONLY
* _OPTIONAL_ _name:_ string used as identifier
  * name is optional, if no name is given, name will be 'archie'
  * if multiple Auto are run simultaneously in Autonomous mode, names **must** be unique

## Methods

### run(book: _list[lambda]_ , *, loop: _bool_=_False_, mode: _str_='auto', start: bool=True)
* Book: is the list of lambda functions that makes up the routine
* _OPTIONAL start:_ if no keyword is given,  will be True
  * if True: first command will be executed immediately
  * if not, execution will wait until first check() is called
* _OPTIONAL loop:_ if no keyword is given, loop will be False
  * if loop is True, when routine completes the last item it will start again from the top 
* _OPTIONAL mode:_ if no keyword is given, mode will be 'auto'
  * auto mode will run all commands until a function returns False
    * that function will be called continuously until it returns _not_ False
  * single shot mode will run one command every iteration and index += 1 each time

### check()
* takes no arguments
* is called by owner Agent or CEO


## Repl Example 

```python
>>> # repl example

>>> # create colors for nemo
>>> red = (10,0,0)
>>> green = (0,10,0)
>>> blue = (0,10,0)
>>> pink = (10,0,4)

>>> # create Timer object
>>> timmy = mm.Timer()

>>> # create a list to execute
>>> blinky = [
lambda: nemo.fill(*red),     # fill with red color, 8 means tuple passed as individual arguments
lambda: timmy.wait(2),       # use Timer object to wait for 2 seconds
lambda: nemo.fill(*green),
lambda: timmy.wait(2),
lambda: nemo.fill(*pink),
lambda: timmy.wait(2),
lambda: nemo.fill(*blue),
lambda: timmy.wait(2)
]

>>> # have m run script and put robot into 'auto' mode
>>> m.run_auto(blinky)
>>> # upon completion m will return robot to 'disabled'
```

## timmy = mm.Timer()

* timmy the timer helps auto routines wait for periods of time

## Constructor

### _class mm.Timer_(name: _str_='timmy')
* the default name is timmy
* you can give timmy a different name
* name is never used anywhere, you might was well leave name as timmy

## Methods

### read()
* takes no arguments
* reads time in seconds since last reset()

    ```python
    # repl example
    >>> timmy.read()  # ask timmy for current time
    81.22
    >>> timmy.read()  # ask again
    91.22             # 10 seconds has elapsed since the last time we called
    ```

### reset()
* takes no arguments
* resets timer to 0
  * how it works
  * timmy the timer and little sammy setpoint are the best of friends
  * when reset() is called, lil_sam comes and stands on the timeline right where timmy currently is
  * so when read() is called timmy can tell how far from lil_sam he is and returns the distance (time, in seconds)

  ```python
  # repl example
    >>> timmy.reset()  # reset the timer
    >>> timmy.read()   # ask for current time
  10.0               # 10 seconds has elapsed since we reset()
  ```

### wait(seconds: float)
* handles read() and reset() under the hood
* when called the first time (no current running timer), it will return False
* the same call will continue returning False until the original argued time has elapsed

    ```python
    # repl example
    # we will assume all calls last over a period of 10 seconds
    >>> timmy.wait(10) 
    False
    >>> timmy.wait(10) 
    False
    >>> timmy.wait(10) 
    False
    >>> timmy.wait(10) 
    False
    >>> timmy.wait(10) 
    False
    >>> timmy.wait(10) 
    True                 # 10 seconds has elapsed since the first call
    ```