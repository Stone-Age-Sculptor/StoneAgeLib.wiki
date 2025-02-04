
## Why

The first question to ask is: Why would you want to use tangent lines?  
There are other and easier ways for round shapes. The easiest way is probably the [Turtle](https://github.com/Stone-Age-Sculptor/StoneAgeLib/wiki/Turtle).  
Only when a mechanical part needs a mathematical shape, then tangent lines can be useful.

## Tutorial

The picture below shows the tangent lines.  
There are two circles. Point T1 is the external tangent point and point T2 is the internal tangent point. The lines that touch the circles are the tangent lines.  

![Tutorial9](https://github.com/user-attachments/assets/d773fb23-62d7-4d5d-a031-03f2697130d5)

For a full tutorial, see the tutorial on Printables: https://www.printables.com/model/1030379-tutorial-tangent-lines-of-circles-in-openscad

## Functions

### TangentPoints(Centre, Radius, Point)

This function calculates the tangents points on a circle with a line.

| Parameter | Description |
| --- | --- |
| Centre | The center of the circle. |
| Radius | The radius of the circle. |
| Point | The point at which the tangent line starts. |

A list with two tangent points is returned. The two points are on the circle and the lines from those point to the start point are the tangent lines.

When the tangent line is not with a single point, but between two circles, then the internal or external tangent point has to be calculated first. That is where the two next functions are for.

### PointForInternal(Centre1, Radius1, Centre2, Radius2)

Calculate the internal tangent point between two circles.

| Parameter | Description |
| --- | --- |
| Center1 | The center of the first circle. |
| Radius1 | The radius of the first circle. |
| Center2 | The center of the second circle. |
| Radius2 | The radius of the second circle. |

### PointForExternal(Centre1, Radius1, Centre2, Radius2)

Calculate the external tangent point of two circles.

| Parameter | Description |
| --- | --- |
| Center1 | The center of the first circle. |
| Radius1 | The radius of the first circle. |
| Center2 | The center of the second circle. |
| Radius2 | The radius of the second circle. |

### IntersectionPoints(Center1,Radius1,Center2,Radius2)

When two circles overlap, then this function returns the two intersection points.

| Parameter | Description |
| --- | --- |
| Center1 | The center of the first circle. |
| Radius1 | The radius of the first circle. |
| Center2 | The center of the second circle. |
| Radius2 | The radius of the second circle. |

### TouchPoint(Center1,Radius1,Center2,Radius2)

When two circles touch each other, then this function returns the coordinates of the point where they touch. It is almost impossible that the circles perfectly touch, so this function returns the touch point even if the circles are too far away from each other or if they overlap.

| Parameter | Description |
| --- | --- |
| Center1 | The center of the first circle. |
| Radius1 | The radius of the first circle. |
| Center2 | The center of the second circle. |
| Radius2 | The radius of the second circle. |
