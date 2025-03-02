## Functions

### Perspective(strength,y)

The linear_extrude() function of OpenSCAD has a parameter 'v' for the vector of the direction. A version newer than 2021 is required. That vector can be used to make a text with perspective. 

This function turns a 2D shape into a 2D shape with perspective.  
It might not be mathematical correct, but the result is usable.

| Parameter | Description |
| --- | --- |
| strength | from 0 to 1. |
| y | The y-coordinate of the vanishing point. |

Example script: [DemonstrationPerspective.scad](https://github.com/Stone-Age-Sculptor/StoneAgeLib/blob/main/examples/DemonstrationPerspective.scad)

Result:

![wikiPerspective](https://github.com/user-attachments/assets/0e8b51e2-33e0-4eb8-9e39-44eceb4529ee)

