# wally = Wheels(mm.Agent)


wally is our wheels agent [...]

## Constructor


* ### **_class agents.Wheels_**(name: _str_, lefty: _dict[str, any]_, righty: _dict[str, any]_)
    * _**name:**_ string used as identifier
    * _**lefty:**_  dictionary used to set up mm.Motor object see ([insert link to motor when created!!!!])
    * _**righty:**_  dictionary used to set up mm.Motor object see ([insert link to motor when created!!!!])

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
        wally = wheels.Wheels(name='wally', lefty=lefty_dict, righty=righty_dict)
        
## Methods
* ### **_drive_**(speed: _float_, turn: _float_)

   * Arcade drive takes two arguments. speed and turn, both are floats and should be decimal numbers between -1 and 1.
    
    ```python
    wally.drive(1, -.1) # wally will drive forward at full speed and turn 10% to the left
    ```


* ### **_tankdrive_**(left: _float_, right: _float_)

   * Tank drive takes two arguments. left and right, both are floats and should be decimal numbers between -1 and 1.
    
    ```python
    wally.tankdrive(.5, -.75) # wally will drive left wheel forward at 50% speed and right wheel 75% in reverse
    ```
  
* ### **_stop_**()

   * Stop takes no arguments
    
    ```python
    wally.stop() # wally will stop both his motors
    ```
  
* ### **_All inherited Agent Methods_**()

   * Please see: [insert link to Agency when it's created]
