## Processing

**The main sketch contains;**

* Library imports, global variables, array lists
* Initial setup() - which only runs once
* draw() - which loops perpetually during gameplay
* User controls and corresponding logic (keyPressed, keyReleased, mousePressed)


**_All object classes_**, including the game boundaries, contain their box2D physics properties (body, fixture, joints) as well as the function for their graphical display. 

**Parameter wheels and propellers are each made of three separate classes;**
* Rectangle class
* Anchor (circle) class
* Revolute Joint class - to stick them together!

**_CollisionEventListening_** handles all collision responses between the player ball and sound pads so that the pads toggle ON (orange) and OFF (transparent) when hit by the ball. 

**_ParameterMapping_** contains all OSC messages to Supercollider. 

***

### Game Physics
ModBounce is thoroughly reliant on game physics due to the use of collisions, which proved incredibally challenging to implement by manual calculations. Therefore it was necessary to use the Box2D physics library to handle all physics calculations. In summary, Box2D allows you to create a a game world and place objects inside it, allowing your objects to be subject to world physics such as force, mass, torque and impulses. All Java documentation for Box2d can be found here; [Jbox2D Java Doc ](http://trentcoder.github.io/JBox2D_JavaDoc/)

***

## Supercollider

Generally, Supercollider has been used as a means of demonstration for ModBounce since the concept is revolves around the GUI functionality rather than the sounds it produces. For this reason much of the focus on this project was given to Processing. Each sound pad corresponds to a SynthDef in Supercollider which either plays a synth or pattern to demonstrate the capabilities of the game. However it is possible to change these. A few options;

* All pads could be assigned to different oscillators and the wheels could be envelope/filter/LFO parameters.
* Different audio loops or samples could be loaded into buffers and assigned to pads, parameters could assigned to patterns/filters/swing/length etc. 

All SynthDefs were modifications of YouTube tutorial examples made by [Eli Fieldsteel](http://www.elifieldsteel.com)! Github repository for his Youtube can be found here; https://github.com/zeffii/Supercollider3_tutorials_code

 