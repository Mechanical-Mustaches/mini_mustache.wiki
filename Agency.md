# Agents/ The Agents Framework

## Overview
The Mechanical Mustache framework uses what we call an agent based framework

* The idea was to create a larger narrative by which we can speak of the interactions of complex objects in fun and easy to understand ways.
* Throughout our codebase you will find references to Agencies and spys
* Our Agency is modeled after MI6 and the James Bond universe
* M is the CEO and all Agents are under her control (I like to think of her like the character portrayed by [Judy Dench](https://en.wikipedia.org/wiki/M_(James_Bond))

Programming should be fun! And we like to have fun! 

### The very short and very complex explanation. 

The agent pattern is a [design pattern](https://en.wikipedia.org/wiki/Software_design_pattern) 
that is very similar to commands based programming many FIRST Robotics teams will be familiar with.

#### Agents
The agent design pattern combines elements from the:
* [Command Pattern](https://en.wikipedia.org/wiki/Command_pattern): 
  > A command object knows about receiver and invokes a method of the receiver. Values for parameters of the receiver method are stored in the command.
  * Agents are in charge of their own spaces. If another agent wishes to interact with another 
* [Template method pattern](https://en.wikipedia.org/wiki/Template_method_pattern):
  > The template method is a method in a superclass, usually an abstract superclass, and defines the skeleton of an operation.
  * The Agent class is essentially a template. This template is a promise to uphold all API contracts required to be an agent.
* [State pattern](https://en.wikipedia.org/wiki/State_pattern):
  > The state pattern allows an object to alter its behavior when its internal state changes.
  * Every Agent has an internal state. The Agent's state dictates different strategies it may take in response to inputs or other Agent's states.
    * Timer
    * Auto


#### Mechanical Mustache Framework
To a large extent the Mustache Framework is designed first and foremost to be easy to use. Additionally, it is used to facilitate the transition from Mo the robot to FIRST Robotic's Robotpy and RoboRio hardware. 
Design Patterns used:
* [Facade Pattern](https://en.wikipedia.org/wiki/Facade_pattern): 
    > Analogous to a facade in architecture, a facade is an object that serves as a front-facing interface masking more complex underlying or structural code.
    * Facades are created around all inputs and outputs
    * They unify the interface between Micropython and RobotPy
    * They give additional functionalities like autopopulating dashboards and more
* [Adapter Pattern](https://en.wikipedia.org/wiki/Adapter_pattern): 
  > Allows the interface of an existing class to be used as another interface. It is often used to make existing classes work with others without modifying their source code.
  * This pattern is mostly exposed in our CEO class's object m and is how we unify the experience between Micropython and RobotPy
* [Servant Design Pattern](https://en.wikipedia.org/wiki/Design_pattern_Servant):
    > Defines an object used to offer some functionality to a group of classes without defining that functionality in each of them. A Servant is a class whose instance provides methods that take care of a desired service.
    * Mechanical Mustache Framework offers the use of helper objects, most notably

## The Agent's Manifesto
### 1) An agent is in charge of their own destiny
### 2) An Agent does not touch another Agent's variables (it is considered rude!)
### 3) All agents must report to m!

***

The word Agent reflects the concept of [Agency (philosophy)](https://en.wikipedia.org/wiki/Agency_(philosophy))
> Agency is the capacity of an actor to act in a given environment.

1. An agent is in charge of their own destiny
   * An Agent is in charge of whatever outputs (and sometimes inputs) that are in their purview. 
   * An agent will look at their own states and decide for themselves how they wish to take action
   * An Agent should be self-sufficient and be able to make decisions on their own
2. An Agent does not touch another Agent's stuff (it is considered rude!)
    * Another Agent's state should be considered off limits. State may be queried but never altered
    * Another Agent's motors or other inputs and outputs should be considered private.
    * Sometimes these interactions are desired
      * in that case make a method on the receiving agent, so they may ask nicely
3. All agents must report to m!
    * Inheriting from mm.Agent is the signing of a contract to m
    * Agents must have check and report methods
      * these methods come standard
    * Agents must have name and state variable
      * name is required as it's the name that shows on the dashboard and the name by which m will store
      * state variable comes standard
    * Agents must offer ```self``` upon creation to m

# Agent's Internals

## Creating an Agent

### Importing mm.Agent and the constructor
```python
# import the mechanical mustache framework and give it a shorter name 
import mechanical_mustache as mm

class GenericAgent(mm.Agent):  # create a class and inherit from Agent
    
    def __init__(self, name: str):  # all agents are required to have a name and should be a string
        super().__init__(name):  # set up the mm.Agent class, name argument is required
        
        # there is no need if you want to make a state, but we will just to show
        # state doesn't necessarily need to be sleeping, this will be the agent's state at boot time
        self.state = 'sleeping'
```

### check()
* check method is called every 20ms while robot is in teleopPeriodic
* m will be calling this function
* variable and function names are important, think about the nouns and verbs used
```python
    def check(self):  # check method may NOT take arguments
        # usually start with checking internal state  
        if self.state == verb:
            # to keep things clear we have adopted a 
            # verb -> verbing convention to keep things consistent 
            self.verbing() 
            # if an agent has inputs or outputs, create them here
            self.input = mm.input()
            self.output = mm.output()

    # it is more code, but it is cleaner to have an entry point to begin verbing
    def verb(self):
        self.state = verbing  # set the state to verb
        # we may also wish to call the new state's method
        # if we do not, it will be called in 20ms
        self.verbing()
    
    def verbing(self):  # typically verbing methods will take no arguments  
        # while verbing we may wish to check some inputs
        # a common input will be driver (the controller)
        if driver.verb_noun():
            self.output.set(self.noun)
```

### report()
* report method will be used to fill data for the dashboards
* method is called by m
```python
    def report(): # this method may not take arguments
        # by default this method will just return the state
        # it may be overridden if desired
        return self.state
```

### init methods
* when m changes the state of the robot, init methods will be called on all agents
```python
    # if you wish to override these functions please do so
    def disabledInit(self):  # method called when m changes robot state to disabled
        pass # pass means do nothing
    
    def teleopInit(self):  # method called when m changes robot state to teleop
        pass
    
    def autonomousInit(self):  # method called when m changes robot state to autonomous
        pass
    
    def testInit(self):  # method called when m changes robot state to test
        pass
```
