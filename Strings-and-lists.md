The library has a number of functions for string manipulation and for lists.

## Functions

### RandomNonOverlap(n,area,dist)

This function creates a list of random points and all the points have a minimal distance to each other.

| Parameter | Description |
| --- | --- |
| n | The number of points. The resulting number will be less, because all the points that are too close will be discarded. |
| area | The area to create the points in. |
| dist | The minimal distance between points. |

This function can be used for a birthday card to create shapes that do not overlap. The shapes could be hearts or stars or balloons.

Example: [DemonstrationBirthdayCard.scad](https://github.com/Stone-Age-Sculptor/StoneAgeLib/blob/main/examples/DemonstrationBirthdayCard.scad)

Result:

![wikiBirthdayCard](https://github.com/user-attachments/assets/a4463e29-3bef-4abb-bb37-d3421d0fd9cc)

It is a card with hearts, and the hearts do not overlap.  
The circles are there to show that they do not overlap, the circles are not in the final result.

### string_to_numbers(string)

When the OpenSCAD Customizer is used and the user can enter a list of numbers, then the separator between the numbers can be spaces or comma's or something else or a combination of those.  
This function retrieves the numbers from that string. At this moment only positive whole integer numbers can be used.  
A list with numbers is returned.

### ShuffleList(list)

The ShuffleList function returns the list and with all the elements shuffled in a random way.

### vector_add(v)

This function adds vectors together. Each element is the addition of all the previous elements.  
Suppose that there are many separate vectors and a list of points of all the vectors together has to be drawn.  
The function works on lists in both 2D and 3D.

### ReverseList(list)

The input list is returned in reverse order.

### RotateList(list,angle)

The OpenSCAD function rotate() rotates a shape, but sometimes that shape is created with coordinates in a list. The function RotateList() rotates a 2D shape around (0,0).

### TranslateList(list,point)

The OpenSCAD function translate() moves a shape, but sometimes that shape is created with coordinates in a list. The function TranslateList() moves a 2D shape with the 2D point. The point is a 2D coordinate as in `[5,3]`.