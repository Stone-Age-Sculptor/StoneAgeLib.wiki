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
| divisions | The number of iterations, 0 is no subdivision, 2 is okay for small parts, 5 is more than enough. |
| method | The selected method for subdivision, either for a closed polygon or a open path. |

The methods for subdivision are:
* "1", a basic 1,1 subdivision.
* "chaikin", a faster version of the 1,1 subdivision.
* "cubic", my own subdivision. I tinkered with the values until the four points of a square results into a circle and I called it "cubic".
* "fit", my own method where the curve goes through the original points. It can have a overshoot.
* "cat", a simplified Catmull-Rom subdivision where the curve goes through the original point with less overshoot. It is so much simplified that it is a semi-Catmull-Rom subdivision.

For an open path, the text "path" is added to the method, for example "1path" and "cubicpath".

Usage:

```
include <StoneAgeLib/StoneAgeLib.scad>  

test_shape = [[-10,-10],[0,0],[7,0],[7,5],[7.5,5],[7.5,0],[8,0],[8,5],[11,5],[11,0],[14,0],[14,5],[16,5],[16,0],[18,0],[18,5],[5,12],[5,8],[6,6],[4,1],[0,5]];

shape_cubic = Subdivision(test_shape, divisions=4, method="cubic");

polygon(shape_cubic);
```

In the picture below is the test shape at the top, in the middle is subdivision with the method "1" and at the bottom the method "cubic". There is not a big difference between the methods, but difference shows clearly with large letters of the [Subdivision Font](Subdivision-Font).

![wikiSubdivision](https://github.com/user-attachments/assets/99521292-e78a-4437-8b21-a781658595b8)

The subdivision method called "fit" makes a curve through the original points and tries to add new points for a smooth curve. It is my own method and below is shown that the pointy spike causes a large overshoot.

<img width="652" height="816" alt="subdivision_fit" src="https://github.com/user-attachments/assets/7e3097d2-02d5-4911-981d-8f21974f3093" />

The subdivision method "cat" is a semi-Catmull-Rom subdivision where the curve goes through the original points and does have almost no overshoot.

<img width="928" height="714" alt="wikiSubdivision_SemiCatmullRom" src="https://github.com/user-attachments/assets/0189e911-b86a-43e1-b17f-d9eb4383e90d" />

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

### Fillet by intersection of complementary growing shapes

It is possible to create a fillet in 2D and 3D by a number of hull() over the intersection() of complementary growing shapes. The usage is limited and if it works, then the result is not always a good fillet. However, there are still enough situations where it is a useful way to create a fillet in OpenSCAD.  
I used the method here in an attachment for a vacuum cleaner (the red part is the fillet):

<img width="613" height="262" alt="Fillet by complementary growing" src="https://github.com/user-attachments/assets/a5de191e-d519-4e20-8c7d-ff0d6cbf9278" />

**Origin of the method:**

I think that the method is created by a number of people and that the method is a common method. The same method is also used with other CAD software. OpenSCAD has a fast "offset()" function to grow a 2D shape and a slow "minkowski()" function to grow 3D shapes.  
The slow minkowski() function can be avoided when the growing of the 3D shapes is part of the design.

* User TakeItAndRun at Thingiverse showed how to use it in 2D with OpenSCAD in 2014: https://www.thingiverse.com/thing:422252 It is based on a method from 2013 by "Cake Baby" which is in the Internet Archive: https://web.archive.org/web/20130416020150/http://sozvyezdami.wordpress.com/
* The "unionRound" by Torleif Ceder was shown in 2021: https://www.reddit.com/r/openscad/comments/p43xqc/unionround_module/ and https://www.thingiverse.com/thing:4932117
* User Parkinbot uses the scale() function instead of minkowski() to grow a shape: https://www.thingiverse.com/thing:7240682
* Charthulius Wheezer made a video about it in 2026: https://youtu.be/RQBW7Mk02NM
* User sprabhakar2006 on Github allowed me to call it the "SPrabhakar method" and use it in my Public Domain library: https://github.com/sprabhakar2006/openSCAD/issues/2
* ...and there are many others.

> [!NOTE]
> When using the BOSL2 library, then the "prism connector" can be used for a 3D fillet: https://github.com/BelfrySCAD/BOSL2/wiki/rounding.scad#module-prism_connector

**A simple example in 2D:**

```
step = 0.1;
amplitude = 15;

color("LawnGreen")
  square([80,12],center=true);

color("SkyBlue")
  translate([0,27])
    circle(20);

color("Red",0.3)
  for(i=[0:step:1-step])
    hull()
      for(j=[i,i+step])
        intersection()
        {
          offset(amplitude*j*j)
            square([80,12],center=true);
          offset(amplitude*(1-j)*(1-j))
            translate([0,27])
              circle(20);
        }
```

<img width="920" height="596" alt="Fillet 2D" src="https://github.com/user-attachments/assets/a446dbde-c7fe-40b0-a0a7-7e0392881021" />

This example does not only make a fillet, it also connects two parts that do not touch. I choose a quadratic function for the curve. That could also be written as `pow(j,2)` and `pow(1-j,2)` or with a higher power factor for a steeper curve. Reasonable values are 1.6 to 3.0.

**A simple example in 3D:**

An example in 3D with minkowski() to grow the shapes can be very slow.
That can be avoided if the shapes are in a module and a 'grow' parameter is used to grow that shape, which is much faster. The consequence is that this method can not be put in a library.

```
$fn = 100;
step = 0.1;
amplitude = 15;

Shape1();
Shape2();

color("Red",0.7)
  for(i=[0:step:1-step])
    hull()
      for(j=[i,i+step])
        intersection()
        {
          Shape1(amplitude*j*j);
          Shape2(amplitude*(1-j)*(1-j));
        }

module Shape1(grow=0)
{
  sphere(30+grow);
}

module Shape2(grow=0)
{
  cube([150,20+grow,20+grow],center=true);
}
```

<img width="880" height="600" alt="Fillet 3D" src="https://github.com/user-attachments/assets/00abacd0-2334-4ca8-bdd0-12677c84a364" />

Notice how the sharp corner of the bar stays sharp until it reaches the sphere. That is because the bar stays sharp when grown.  
If the bar would grow with minkowski() using a sphere, then the sharp edges would disappear sooner and the result would look better.  
In this specific example, it is possible to make the perfect blending shape, even without the minkowski() filter. When the bar is made from an extruded square, then the square can be grown by offset() giving it rounded corners:

```
$fn = 150;
step = 0.02;
amplitude = 15;

render()
{
  Shape1();
  Shape2();

  for(i=[0:step:1-step])
    hull()
      for(j=[i,i+step])
        intersection()
        {
          Shape1(amplitude*j*j);
          Shape2(amplitude*(1-j)*(1-j));
        }
}

module Shape1(grow=0)
{
  sphere(30+grow);
}

module Shape2(grow=0)
{
  rotate([0,90,0])
    linear_extrude(150,center=true)
      offset(grow)
        square(20,center=true);
}
```

<img width="768" height="522" alt="Fillet 3D perfect" src="https://github.com/user-attachments/assets/97dc0103-0c33-4936-ace1-e263a48059d7" />

That is what this method is about: Finding the right combination of how both the parts will interact, and sometimes it will work and create a nice 3D fillet.

**Other methods for a 3D fillet in OpenSCAD**

* The BOSL2 library is (as always) probably the best option.  
* It is possible to create 3D fillets with "marching cubes". That has also all the disadvantages of marching cubes, such as a rough result and many calculation.  
* A practical solution can be post-processing in other CAD software. For example Blender is good for a overall smoothing.