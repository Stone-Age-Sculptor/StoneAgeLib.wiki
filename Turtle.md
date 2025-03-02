![wikiTurtleLogo](https://github.com/user-attachments/assets/8933434b-b245-435c-8b86-cf403f9f4653)

The turtle can create a 2D shape in a different way. It is possible to create a complex design with a simple syntax.

Imagine a turtle that accepts commands like: forward 5 steps, turn left, forward 3 steps, turn right, and so on.  
Those commands can be put in a list in OpenSCAD. The library function TurtleToPath() converts those commands into a path (a list of coordinates). That list can be drawn as a curve with the function DrawPath() or that list can be used with a polygon.

> [!NOTE]
> The picture of the turtle was created with [DemonstrationTurtleLogo.scad](https://github.com/Stone-Age-Sculptor/StoneAgeLib/blob/main/examples/DemonstrationTurtleLogo.scad) and makes use of the Subdivision Font and the Shadow functions.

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
| TELEPORT | x,y | The TELEPORT command goes to the new location without drawing a line. At this moment, the TELEPORT command is only possible as the first command in the list. |

Example script: [DemonstrationTurtle.scad](https://github.com/Stone-Age-Sculptor/StoneAgeLib/blob/main/examples/DemonstrationTurtle.scad)  
Similar Python script: [Turtle.py](https://github.com/Stone-Age-Sculptor/StoneAgeLib/blob/main/examples/Turtle.py)

Result of the OpenSCAD script:

![wikiTurtle](https://github.com/user-attachments/assets/71544c83-32c4-4eb6-9593-8481b763d04a)

Result of the Python script:

![wikiTurtlePython](https://github.com/user-attachments/assets/cef0a3ac-7684-4a79-a5ac-024acdf2092a)

When the list of turtle commands is generated with a function, then the function can be recursive.  
Example: [DemonstrationTurtleRecursive.scad](https://github.com/Stone-Age-Sculptor/StoneAgeLib/blob/main/examples/DemonstrationTurtleRecursive.scad)

Result:

![wikiTurtleRecursive](https://github.com/user-attachments/assets/680f70ae-1aa5-4246-86b7-9a10ffb684a1)

The OpenSCAD function rands() can be used for a random shape.  
Example: [DemonstrationTurtleRandom.scad](https://github.com/Stone-Age-Sculptor/StoneAgeLib/blob/main/examples/DemonstrationTurtleRandom.scad)

Result:

![wikiTurtleRandom](https://github.com/user-attachments/assets/8b1dfc5b-9b0b-4355-bf5d-1116d5e36f17)

After using Turtle graphics for some time, I found that it can be used make a good profile in a short time.  
For example for a pipe fitting.  
Example: [DemonstrationTurtlePipeFitting.scad](https://github.com/Stone-Age-Sculptor/StoneAgeLib/blob/main/examples/DemonstrationTurtlePipeFitting.scad)

Result:

![wikiTurtlePipeFitting](https://github.com/user-attachments/assets/4515771a-2a24-402a-89cd-77df295f76c5)

The next example is a rim of a car wheel. Only the profile is made with a Turtle. The holes are made in a normal way.  
This profile might be too complex for a Turtle. Changing a single edge will change the whole profile and it is not clear which edge belongs to which command for the Turtle.    
Example: [DemonstrationTurtleRim.scad](https://github.com/Stone-Age-Sculptor/StoneAgeLib/blob/main/examples/DemonstrationTurtleRim.scad)

Result:

![wikiTurtleRim](https://github.com/user-attachments/assets/a74306bb-68af-42d9-a90b-4db2f01f0aa2)

## Other Turtle graphics in OpenSCAD

I build my own Turtle graphics in OpenSCAD from scratch. My goal was to make its usage similar to the Python Turtle graphics. Then I found out that there are at least six other Turtle graphics libraries in OpenSCAD. The advantage of my library is the CC0 (Public Domain) license.

The [BOSL2 library](https://github.com/BelfrySCAD/BOSL2) (BSD-2-Clause license) has a more sophisticated turtle for both 2D and 3D.  
The 2D Turtle documentation is part of the functions for a path: https://github.com/BelfrySCAD/BOSL2/wiki/Tutorial-Paths#turtle-graphics  
The 3D Turtle has its own page in the wiki with many examples: https://github.com/BelfrySCAD/BOSL2/wiki/turtle3d.scad

A nice example of Turtle graphics is the "stackable square bowl" by Github user [phildubach](https://github.com/phildubach) with the [openscad-turtle](https://github.com/phildubach/openscad-turtle) (GPL-3.0 license) script.

## The L-system is somewhat similar to Turtle graphics

The L-system is somewhat similar to recursive Turtle graphics. The position of the Turtle can be push onto the stack to continue from there on later on. Examples of 3D L-system: https://openhome.cc/eGossip/OpenSCAD/lib3x-lsystem3.html

## AI

As of February 2025, the Microsoft Copilot is able to make working Python Turtle graphics scripts. It is not always possible to translate those to the Turtle graphics of this library.