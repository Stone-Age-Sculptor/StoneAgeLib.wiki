The library has functions for smoothing a shape or creating a smooth shape.

## Functions

### Round2D(radius)

The function Round2D uses offset() to give the inside and outside corners an arc according the radius.  
It actually uses three consecutive offset() functions with alternating positive and negative values.

| Parameter | Description |
| --- | --- |
| radius | The radius for the inside and outside arcs for the corners. |

Example (the original is at the top, the result is at the bottom):

```
include <StoneAgeLib/StoneAgeLib.scad>  

test_shape = [[-10,-10],[0,0],[7,0],[7,5],[7.5,5],[7.5,0],[8,0],[8,5],[11,5],[11,0],[14,0],[14,5],[16,5],[16,0],[18,0],[18,5],[5,12],[5,8],[6,6],[4,1],[0,5]];

polygon(test_shape);
translate([0,-14])
  Round2D(1)
    polygon(test_shape);
```

Gives this result:

![wikiRound2D](https://github.com/user-attachments/assets/f87337c8-7442-4486-8039-7baf9e462502)

Small parts of the shape disappear because an offset() with a negative value shrinks the shape.

### Subdivision(list,divisions,method)

The Subdivision() function takes a list of points (often called "control points") and returns a list with smooth curves.

| Parameter | Description |
| --- | --- |
| list | The input list with 2D or 3D control points. |
| divisions | The number of iterations, 2 is okay for small parts, 5 is more than enough. |
| method | The selected method for subdivision, either for a closed polygon or a open path. |

There are two methods for subdivision: "1" or "weighted". The "1" is a basic 1,1 subdivision and the "weighted" is my own subdivision. I tinkered with the values until the four points of a square results into a circle and called it "weighted".
For an open path, the method is "1path" or "weightedpath".

Usage:

```
include <StoneAgeLib/StoneAgeLib.scad>  

test_shape = [[-10,-10],[0,0],[7,0],[7,5],[7.5,5],[7.5,0],[8,0],[8,5],[11,5],[11,0],[14,0],[14,5],[16,5],[16,0],[18,0],[18,5],[5,12],[5,8],[6,6],[4,1],[0,5]];

shape_weighted = Subdivision(test_shape, divisions=4, method="weighted");

polygon(shape_weighted);
```

In the picture below is the test shape at the top, in the middle is subdivision with the method "1" and at the bottom the method "weighted". There is not a big difference between the methods, but difference shows clearly with large letters of the [Subdivision Font](Subdivision-Font).

![wikiSubdivision](https://github.com/user-attachments/assets/99521292-e78a-4437-8b21-a781658595b8)

> [!NOTE]
> The [library UB.scad](https://github.com/UBaer21/UB.scad) has a Rund() function that can set the edges of a polygon to chamfer or fillet.

The subdivision is not limited to 2D. A 3D shape with 3D control points can be used as well.

Example: [DemonstrationTubes.scad](https://github.com/Stone-Age-Sculptor/StoneAgeLib/blob/main/examples/DemonstrationTubes.scad)

Result:

![wikiTubes](https://github.com/user-attachments/assets/ed6e371b-e66a-413c-8f1b-c0b9854bad7b)

The turquoise tube in the middle is made with subdivision.

My [Bottle Designer](https://www.printables.com/model/1071872-bottle-designer-openscad) at Printables.com is a full example of the subdivision function. The Bottle Designer has also the license CC0 (Public Domain).

### cylinder_fillet(h,r,d,fillet,fillet_top,fillet_bottom,printable)

A cylinder with rounded edges or a outward fillet to attach it to a flat surface. Since a cylinder is round, a torus is used for the fillet. As an extra, the bottom can have a edge of 45 degrees to make it printable without support.

| Parameter | Description |
| --- | --- |
| h | The total height. |
| r | The radius of the cylinder. Default 1. |
| d | The diameter of the cylinder. |
| fillet | The common fillet for top and bottom. A negative value gives an inward fillet (rounded edges) and a positive value gives an outward fillet (to attach it to a flat surface). Default is no fillet. |
| fillet_top | The fillet for the top, it overrides the common fillet. |
| fillet_bottom | The fillet for the bottom, it overrides the common fillet. |
| printable | Set to true to create a 45 degrees edge at the bottom to make it printable without support. Default false. |

Example: [DemonstrationCylinder.scad](https://github.com/Stone-Age-Sculptor/StoneAgeLib/blob/main/examples/DemonstrationCylinder.scad)

Result of the example:

![DemonstrationCylinder](https://github.com/user-attachments/assets/9d38afba-2132-493f-988e-33951cc4e167)

### InverseMinkowski(radius,extra)

The InverseMinkowski() function turns a 3D shape into a smooth shape. The object should be in the area between -50 to 50 for x and y and between 0 and 50 for z. This function is very slow and it might not work. There are other libraries that use polyhedrons to make smooth 3D shapes. Use this function as a last option, but it is better to not use this function at all.

The inverse minkowski uses a minkowski() filter with a sphere over the negative shape.

| Parameter | Description |
| --- | --- |
| radius | The radius for the edges. |
| extra | Extra accuracy in render mode. Default false. |

Example script: [DemonstrationInverseMinkowski.scad](https://github.com/Stone-Age-Sculptor/StoneAgeLib/blob/main/examples/DemonstrationInverseMinkowski.scad)

Result of the example:

![wikiInverseMinkowski](https://github.com/user-attachments/assets/7c24a7a5-61a5-4388-8ee3-c9b449f4195b)


