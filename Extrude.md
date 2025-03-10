Functions to extrude a 2D shape into a special 3D shape.

## Functions

### chamfer_extrude(height,chamfer,chamfer_top,chamfer_bottom,angle,angle_top,angle_bottom)

The roof() function is used to create a chamfer for the top and bottom. The part in the middle is a normal linear extrusion.

| Parameter | Description |
| --- | --- |
| height | The total height. Default 1. |
| chamfer | The common amount for top and bottom chamfer. Default no chamfer. |
| chamfer_top | The chamfer for the top. Overrides the common chamfer. |
| chamfer_bottom | The chamfer for the bottom. Overrides the common chamfer. |
| angle | The common angle for the chamfer. Default 45 degrees. |
| angle_top | The angle for the top chamfer. Overrides the common angle. |
| angle_bottom | The angle for the bottom chamfer. Overrides the common angle. |

The function below "outward_bevel_extrude()" might be included in the chamfer_extrude() function in the future. A negative chamfer will turn into a inward bevel and a positive value will make an outward bevel, similar to the cylinder_fillet() of this library.  
That means that if you use this function, you have to negate the chamfer values with a future version of the library.

### outward_bevel_extrude(height,bevel,bevel_top,bevel_bottom)
| Parameter | Description |
| --- | --- |
| height | The total height. Default 1. |
| bevel | The common amount for the outward bevel. Default no bevel. |
| bevel_top | The outward bevel for the top. Overrides the common bevel. |
| bevel_bottom | the outward bevel for the bottom. Overrides the common bevel. |

Example script for both functions: [DemonstrationChamfer.scad](https://github.com/Stone-Age-Sculptor/StoneAgeLib/blob/main/examples/DemonstrationChamfer.scad)

Result of the script:

![wikiChamfer](https://github.com/user-attachments/assets/d8c74cf9-d116-46b5-839c-55ccebef8a0a)

Warning: When the roof() function is not available, then the function chamfer_extrude() falls back to a fake roof function. That function is slow and not good. Please use at least a 2025 version of OpenSCAD with the roof() function enabled.
