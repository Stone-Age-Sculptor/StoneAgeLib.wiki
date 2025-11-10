## Introduction

The Matrix Subdivision functions makes it possible to create free form shapes (there are limitations).  
The matrix is a two-dimensional array with 3D points in rows and columns. The 3D points are the control points for the subdivision.

Advantages:

* The result is a smooth 3D shape.
* The result can be converted into points and faces for a polyhedron.

Disadvantages:

* With only a few control points, the details of the resulting shape are limited.
* With many control points, it is not easy to align all the points for a smooth result.
* It is not a 3D subdivision. By using a matrix, the possible shapes are limited.

## Future

At this moment, it is only a first test and the functions might change in the future.
While using these functions, I had to create extra functions to help with the design. 
The BOSL2 library has already all those functions. Therefore I strongly suggest to use the BOSL2 library: https://github.com/BelfrySCAD/BOSL2 and have a look at the NURBS surface which works in the same way.

## Functions

### MatrixSubdivision(matrix,divisions,method,tube,size)

Use subdivision over a matrix with 3D control points.

| Parameter | Description |
| --- | --- |
| matrix | A matrix with 3D coordinates as rows and columns. They represent a surface or tube in 3D. |
| divisions | The number of subdivisions for the Subdivision() function. |
| method | The method for the Subdivision() function. Default "1" for a standard 1.1 subdivision. |
| tube | Set to false for a surface, set to true for a tube shape. When a tube is selected, the rows are wrapped around. |
| size | Not used. This parameter makes this function compatible with the MatrixSubdivisionDesigner. |

A new matrix with more points is returned.

Example script: [DemonstrationMatrixSubdivision.scad](https://github.com/Stone-Age-Sculptor/StoneAgeLib/blob/main/examples/DemonstrationMatrixSubdivision.scad)  
This script creates a boat hull by using a matrix of 3 * 5 points:

<img width="936" height="633" alt="wikiMatrixSubdivision" src="https://github.com/user-attachments/assets/5a063692-1484-49b7-91d2-81528da51ab3" />

The blue shape on the left is from the MatrixSubdivisionDesigner().

### MatrixSubdivisionDesigner(matrix,divisions,method,tube,size)

This function is the same as MatrixSubdivision(). The shape with the control points is shown. No data is returned.  
The parameters are the same as for MatrixSubdivision().

| Parameter | Description |
| --- | --- |
| matrix | The matrix with 3D control points as rows and columns. |
| divisions | The number of subdivisions for the Subdivision() function. |
| method | The method for the Subdivision() function. Default "1" for a standard 1.1 subdivision. |
| tube | Set to false for a surface, set to true for a tube shape. When a tube is selected, the rows are wrapped around. |
| size | The size of the edges and control points. |

### MatrixExtrudeDown(matrix)

This function converts the matrix into a solid shape for a polyhedron by extruding it down to the xy-plane.  
The result is an array of points and faces for a polyhedron.

| Parameter | Description |
| --- | --- |
| matrix | A matrix with 3D coordinates as rows and columns. They represent a surface or tube in 3D. It can be a subdivided matrix. |

### MatrixVolume(matrix,height,center)

This function converts the matrix into a solid shape by giving it a thickness. The normal vectors are used to create the new faces.  
The result is an array of points and faces for a polyhedron.

| Parameter | Description |
| --- | --- |
| matrix | A matrix with 3D coordinates as rows and columns. They represent a surface or tube in 3D. It can be a subdivided matrix. |
| height | The thickness. |
| center | Either extrude in one direction (center = false), or in both directions (center = true). |

Example script: [DemonstrationMatrixVolume.scad](https://github.com/Stone-Age-Sculptor/StoneAgeLib/blob/main/examples/DemonstrationMatrixVolume.scad)  
This example creates a surface of a horse saddle and then it is given a thickness and turned into points and faces for a polyhedron:

<img width="952" height="817" alt="DemonstrationMatrixVolume" src="https://github.com/user-attachments/assets/e1eb909a-5e91-4830-89d9-d2d9cb37872b" />

### MatrixAddMirror(list)

| Parameter | Description |
| --- | --- |
| list | A matrix with 3D coordinates as rows and columns. |

This is a small function that mirrors the matrix to the negative x-axis and combines it with the original.