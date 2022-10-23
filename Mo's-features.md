# Mo is programmed with Python
* Python is an easy
* Python is used in professional environments
* Mo is good for first time programmers
* Mo is fun even for experienced programmers

## Mo comes standard with:
  
  * motor controller and two wheels
  * Neopixel strip with 5 neopixels
  * Serial to USB 
  * LCD header
  * Stache Station
    * heartbeat led
    * function button
    * status neopixel
  * Wifi
  * Bluetooth
  * esp32 microcontroller
  * 3 expansion slots for accessory boards
    * accessory boards can include: 
    * buttons board
    * line sensor board
    * servo and high power output board
    * ports board for knobs and buttons and more
    * stemma/ qwiic expansion board


## Mo serves his own webpages
![image](https://user-images.githubusercontent.com/1464801/197372064-5979bb52-86f7-4035-9d83-43391cd5f132.png)

  * you can program Mo from his own webpages
  * Live code Mo from his repl page
  * ![image](https://user-images.githubusercontent.com/1464801/197372087-350669a7-0d66-4210-a97c-9053e34d2df5.png)

  * Mo's stacheboard
    * autopopulated live view into states of Agents and their inputs and outputs
    * Easy to create custom buttons
  * ![image](https://user-images.githubusercontent.com/1464801/197372198-fa58ac96-ad7c-449e-88a9-1a4781f1d7f0.png)
  * Create your own webpages with Mo
   
## Mo has the Mechanical Mustache framework
  * easy to use    
  * comes pre configured with a few Agents
    * Wally
      * wally is Mo's wheels agent
      * wally.drive(1,0)
      * wally.stop()
    * Nemo
      * nemo is Mo's neopixel agent
      * nemo.fill(10, 0, 4)  # fill with pink
      * nemo.sleep()  * turn off pixels and go to sleep mode
      * nemo.rainbow()  * begin rainbow animation
    * LineFollower
      * line_follower.read() -> returns vector based on line position
    * MrMustacheFace
      * mmf.twist(.5) # move mustaches to 50% twist
      * mmf.wiggle(.7) # move mustaches to 70% wiggle position
      * mmf.twirl() # play twirl animation

## Create Playlists for custom routines with mo's Autonomous Mode
* easy to use and understand autonomous mode
* uses the same code used in normal operation
  * simple and easy to understand flow of operations
  ```python
  dance = [
  lambda: wally.drive(1,0),  # drive forward
  lambda: nemo.fill(10,0,4), # fill pixels with pink
  lambda: timmy.wait(2),     # do this for 2 seconds
  lambda: wally.stop()       # stop the wheels
  ] 
  ```
  
## The Mechanical Mustache Framework
* easy to use 
* use the same code and Agents from Mo to FIRST Robotics' RoboRio
  * learn to program with Mo 
  * and move the same code directly to the big robots
