
# wally = Wheels(mm.Agent)


wally is our wheels agent [...]

## Constructor


* ### **_class agents.Wheels_**(name: _str_, lefty: _dict[str, any]_, righty: _dict[str, any]_)
    * _name:_ string used as identifier
    * _lefty:_  dictionary used to set up mm.Motor object see ([insert link to motor when created!!!!])
    * _righty:_  dictionary used to set up mm.Motor object see ([insert link to motor when created!!!!])

  ```python

    # example setup

    from agents import wheels

    # create dictionary to set up left motor
    lefty_dict = {
            'f_pin': 12,
            'r_pin': 26,
            'freq': 20000,
            'name': 'lefty',
            'inverted': True
            }
        
    # create dictionary to set up right motor
    righty_dict = {
            'f_pin': 25,
            'r_pin': 33,
            'freq': 20000,
            'name': 'righty',
            'inverted': True
            }

    # make the Wheels object
    import agend
    wally = wheels.Wheels(name='wally', lefty=lefty_dict, righty=righty_dict)
        
## Methods
* ### _drive_(speed: _float_, turn: _float_)

   * Arcade drive takes two arguments. speed and turn, both are floats and should be decimal numbers between -1 and 1.
    
   ```python 
    # repl example 
    >>> wally.drive(1, -.1) # wally will drive forward at full speed and turn 10% to the left
    ```


* ### _tankdrive_(left: _float_, right: _float_)

   * Tank drive takes two arguments. left and right, both are floats and should be decimal numbers between -1 and 1.
   ```python 
    # repl example 
    >>> wally.tankdrive(.5, -.75) # wally will drive left wheel forward at 50% speed and right wheel 75% in reverse
    ```
  
* ### _stop_()

   * Stop takes no arguments
   ```python 
    # repl example 
    >>> wally.stop() # wally will stop both his motors
    ```
  
* ### **_All inherited Agent Methods_**()

   * Please see: [Agency](https://github.com/Mechanical-Mustaches/mini_mustache/wiki/Agency)


# nemo = Neo(mm.Agent)


nemo is our builtin neopixel agent and comes built in with some helper functions and animations

## Constructor


* ### _class agents.Neo_(name: _str_, pin: _int_, num_pix: _int")
    * _name:_ string used as identifier
    * _pin:_  the pin number neopixels are connected to
    * _num_pix:_  number of pixels in the group

  ```python
    # example setup

    from agents import neo

    # make the Neo object
    nemo = neo.Neo(name='nemo', pin=15, num_pix=5)
  ```
## Methods
* ### _fill_(r: _int_, g: _int_, b:_int_)

   * fill will set all pixels to an rgb value
   * all values should be between 0 and 255
    
   ```python 
  # repl example 
  >>> nemo.fill(0, 10, 0) # set all pixels to green
  >>> nemo.fill(0, 0, 10) # set all pixels to blue
  >>> nemo.fill(0, 10, 4) # set all pixels to pink
    ```

* ### _sleep_()

   * sleep takes no arguments
   * sets nemo state to ```'sleeping'```
    ```python 
  # repl example 
  >>> nemo.sleep() # will turn off all pixels and discontinue any animations
    ```

* ### _rainbow_()

   * rainbow takes no arguments
   * sets nemo state to ```'rainbowing'```
   * is an animation so will only be played in a robot state that calls _check_ function (teleop or disabled)
    ```python 
  # repl example 
  >>> nemo.rainbow() # begins rainbow animation
    ```
  
* ### _knightride_()
  
   * knightride can be called with no arguments
   * can also be called with optional keyword arguments
   * sets nemo state to ```'knightriding'```
   * is an animation so will only be played in a robot state that calls _check_ function

   ```python 
  # repl example 
  >>>  # begin knightrider animation with default speed and color
  >>> nemo.knightride() 
  >>> # begin knightrider animation with green color and default speed
  >>> # take note that color is passed as a tuple
  >>> nemo.knightride(color=(0, 10, 0))
  >>> # begin knightrider animation with speed of .5 seconds and default color
  >>> nemo.knightride(speed=.5)
  >>> # begin knightrider animation with speed of .5 seconds and green color
  >>> nemo.knightride(color=(0, 10, 0), speed=.5)
    ```


* ### _scroll_()
  
   * scroll can be called with no arguments
   * can also be called with optional keyword arguments
   * sets nemo state to ```'scrolling'```
   * is an animation so will only be played in a robot state that calls _check_ function

   ```python 
  # repl example 
  >>>  # begin scroll animation with default speed and color
  >>> nemo.scroll() 
  >>> # begin scroll animation with green color and default speed
  >>> # take note that color is passed as a tuple
  >>> nemo.scroll(color=(0, 10, 0))
  >>> # begin scroll animation with speed of .5 seconds and default color
  >>> nemo.scroll(speed=.5)
  >>> # begin scroll animation with speed of .5 seconds and green color
  >>> nemo.scroll(color=(0, 10, 0), speed=.5)
    ```


  
* ### **_All inherited Agent Methods_**()

   * Please see: [Agency](https://github.com/Mechanical-Mustaches/mini_mustache/wiki/Agency)




