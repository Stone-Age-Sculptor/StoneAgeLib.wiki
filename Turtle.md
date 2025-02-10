![wikiTurtleLogo](https://github.com/user-attachments/assets/8933434b-b245-435c-8b86-cf403f9f4653)

The turtle can create a 2D shape in a different way. It is possible to create a complex design with a simple syntax.

Imagine a turtle that accepts commands like: forward 5 steps, turn left, forward 3 steps, turn right, and so on.  
Those commands can be put in a list in OpenSCAD. The library function TurtleToPath() converts those commands into a path (a list of coordinates). That list can be drawn as a curve with the function DrawPath() or that list can be used with a polygon.

## Functions

### TurtleToPath(turtlelist,accuracy)

| Parameter | Description |
| --- | --- |
| turtlelist | A list with commands for the turtle. |
| accuracy | The accuracy of the arcs and circles. Default the same value as $fn |

The turtle starts at (0,0) and the angle is 0. An angle of zero is in the direction of the positive x-axis.

The commands for the turtle are:

| Command | Parameters | Description |
| --- | --- | --- |
| LEFT | degrees | Turn left with degrees. The turtle stays in its position. |
| RIGHT | degrees | Turn right with degrees. The turtle stays in its position. |
| HOME | | Go to the home position (0,0) and also reset the angle to 0 degrees. |
| FORWARD | distance | Go forward the distance. |
| BACKWARD | distance | Go backward the distance. |
| CIRCLE | radius, extend | The radius is the radius of the circle. A positive radius for a left-turn arc and a negative radius for a right-turn arc. The extend is how much of a circle is drawn. An extend of 360 is a full circle. A negative extend also changes the direction of the turtle. |
| GOTO | x,y | Go to the absolute position. A line is drawn from the current position to the new position. The heading of the turtle stays the same. |
| SETX | x | Change x for the absolution position. Everything else stays the same. |
| SETY | y | Change y for the absolution position. Everything else stays the same. |
| SETHEADING | angle | Set the heading to the absolute angle. The turtle stays in its position. |
| STAMP | | Draw a stamp in this location. The default stamp is an arrow. |

Example script: [DemonstrationTurtle.scad](https://github.com/Stone-Age-Sculptor/StoneAgeLib/blob/main/examples/DemonstrationTurtle.scad)  
Similar Python script: [Turtle.py](https://github.com/Stone-Age-Sculptor/StoneAgeLib/blob/main/examples/Turtle.py)

Result of the OpenSCAD script:

![wikiTurtle](https://github.com/user-attachments/assets/71544c83-32c4-4eb6-9593-8481b763d04a)

Result of the Python script:

![wikiTurtlePython](https://github.com/user-attachments/assets/cef0a3ac-7684-4a79-a5ac-024acdf2092a)

## The BOSL2 library has a turtle for 2D and 3D

Note that the [BOSL2 library](https://github.com/BelfrySCAD/BOSL2) (BSD-2-Clause license) has a more sophisticated turtle for both 2D and 3D.
My goal was to make its usage similar to the Python Turtle graphics. I build the code from scratch.
