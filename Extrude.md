Functions to extrude a 2D shape into a special 3D shape.

## Functions

### linear_extrude_chamfer(height=1,chamfer,chamfer_top,chamfer_bottom,angle,angle_top,angle_bottom)

The roof() function is used to create a chamfer for the top and bottom. The part in the middle is a normal linear extrusion.

| Parameter | Description |
| --- | --- |
| height | The total height. Default 1. |
| chamfer | The common amount for top and bottom chamfer. |
| chamfer_top | The chamfer for the top. Overrides the common chamfer. |
| chamfer_bottom | The chamfer for the bottom. Overrides the common chamfer. |
| angle | The common angle for the chamfer. Default 45 degrees. |
| angle_top | The angle for the top chamfer. Overrides the common angle. |
| angle_bottom | The angle for the bottom chamfer. Overrides the common angle. |

Example script: [DemonstrationChamfer.scad](https://github.com/Stone-Age-Sculptor/StoneAgeLib/blob/main/examples/DemonstrationChamfer.scad)

Result of the script:

![DemonstrationChamfer](https://github.com/user-attachments/assets/aa5cb7ce-5096-4d74-8224-011e2cb0026e)

Warning: When the roof() function is not available, then the function falls back to a fake roof function. That function is slow and not good. Please use at least a 2025 version of OpenSCAD with the roof() function enabled.
