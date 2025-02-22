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

![wikiPerspective](https://github.com/user-attachments/assets/3e5357b5-e95b-498b-8407-ae0eb96a70a9)
