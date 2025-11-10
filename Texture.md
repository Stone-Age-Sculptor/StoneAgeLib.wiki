OpenSCAD can create textures, sometimes with math, sometimes with many iterations to make a surface rough. Some functions can take a long time.

## Functions

### FlexHex(l,w,h,grid,gap,irregularity,s)

The flexible hexagon pattern is created by Steve Degroof. It is used in his design on Printables ([Irregular Grid Flexible Sheet](https://www.printables.com/model/222827-irregular-grid-flexible-sheet)) and on Thingiverse ([Irregular Grid Flexible Sheet](https://www.thingiverse.com/thing:5406876)) with license CC0. I like it a lot, therefor I added it to my library and hopefully even more people can enjoy the irregular grid pattern.

| Parameter | Description |
| --- | --- |
| l | length. |
| w | Width. |
| grid | Spacing of hexagons. |
| gap | Spacing between hexagons. |
| irregularity | Amount of irregularity in hexagons (0-100). |
| s | A seed for random. Default a random seed is choosen that changes every time the function is used. |

### FlexHex2D(l,w,h,grid,gap,irregularity,s)

The same function with the same parameters, but a 2D shape is returned. The parameter 'h' is not used.

Example script: [DemonstrationTexture.scad](https://github.com/Stone-Age-Sculptor/StoneAgeLib/blob/main/examples/DemonstrationTexture.scad)

The picture below shows the FlexHex() on the upper-left, the Dimples() in the middle and the Crease2D() on the right. Below that the Granules() and the SteelPlate().

<img width="968" height="658" alt="DemonstrationTexture" src="https://github.com/user-attachments/assets/6031b09f-28f6-47be-acf9-2dd2ccd06de5" />

### Dimples(xsize,ysize,density)

Many dimples are removed from a flat surface, until the flat surface gets a more natural look.

| Parameter | Description |
| --- | --- |
| xsize | The size of the area in x direction. |
| ysize | The size of the area in y direction. |
| density | The density of the dimples, default 100. |

Example script: [DemonstrationTexture.scad](https://github.com/Stone-Age-Sculptor/StoneAgeLib/blob/main/examples/DemonstrationTexture.scad)

### Crease2D(pieces,variation,thickness)

A single irregular zig-zag line is drawn in 2D. It can be used to create creases in stone, for example in combination with the roof() function.

| Parameter | Description |
| --- | --- |
| pieces | The number of pieces for the zig-zag line. |
| variation | The variation for the angles, default 50. |
| thickness | The line width, default 1.5. |

Example script: [DemonstrationTexture.scad](https://github.com/Stone-Age-Sculptor/StoneAgeLib/blob/main/examples/DemonstrationTexture.scad)

## Blobs

By using the subdivision of this library with irregular rectangles, it is possible to create random blobs in 2D.  
My goal is to be able to create a 3D model with separate parts to set a fuzzy skin in the slicer for only the blobs. 

Example script: [DemonstrationBlobs.scad](https://github.com/Stone-Age-Sculptor/StoneAgeLib/blob/main/examples/DemonstrationBlobs.scad)

Result of the script:

![wikiBlobs](https://github.com/user-attachments/assets/ee63e7be-b27b-4430-897f-cede2dc7fb85)

