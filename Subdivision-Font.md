# Subdivision Font

The Subdivision Font is created with control points for each character. The curves of the character are created with a subdivision function.  
The "font" is therefor a list of control points. It is not a ttf file. That is intentional, because now the resulting shape can be altered in the script.  
The font has curves and lines that have the same width everywhere.

There are three fonts at this moment.

* Subdivision Font, the standard font.
* Subdivision Stencil Font, for creating a stencil for painting for example.
* Subdivision Classic Font, only uppercase letters at the moment.

## Functions

### text_subdivision(text,t,size,font,weight,slanting,halign,valign,spacing,line_spacing,method,smooth)

The function text_subdivision() is somewhat similar to the text() function of OpenSCAD. It writes a text in 2D.

| Parameter | Description |
| --- | --- |
| text | The text to write. |
| size | This is not implemented at the moment. The scale() function can be used to make it larger or smaller. The default size is 10. |
| font | The name of the font. For example "Subdivision Font". |
| weight | The weight or thickness of the font. It is the width of the lines to draw the character. |
| slanting | A positive value for italics and a negative value for left leaning italics. |
| halign | Not fully implement. |
| valign | Not implement. |
| spacing | The spacing between characters. A value of 1 is the default. |
| line_spacing | The spacing between lines. |
| method | The method for subdivision. At this moment there are two methods: "1path" and "weightedpath". |
| smooth | The number of iterations for the subdivision. A value of 2 is coarse, a value of 5 is more than enough. |

### FontDesigner(font,weight,slanting,method,smooth)

The function FontDesigner() is used to design the characters. It shows all the characters of that font and also shows the control points and how the character is created.  
The parameters are the same as in the function above.

| Parameter | Description |
| --- | --- |
| font | The name of the font. |
| weight | The weight or thickness of the font. |
| slanting | Tilt the characters to the right or left. |
| method | The method for subdivision. |
| smooth | The number of subdivision iterations. |

Below is the "Subdivision Font" as shown by the FontDesigner() function. The font definition is a mix of normal and UTF-8 characters and the order in which they are defined does not matter.  
The red dots are the control points.
The superscript and subscript numbers are included to be able to show a chemical formula or a mathematical notation.

![wikiFontDesigner](https://github.com/user-attachments/assets/18a3ea8b-018e-496c-99f7-5a799457d189)

## Other fonts that are created in OpenSCAD

It can be useful for certain designs to have a font that is created within OpenSCAD instead of using a ttf or otf file (or a collection of svg or dxf files).

These fonts are also created with a OpenSCAD script:

* "[Pointilised OpenSCAD Font](https://www.printables.com/model/79350-pointilised-openscad-font)" by Printables user [gringer](https://www.printables.com/@gringer). License: CC BY.
* "[Alpha](https://github.com/thestumbler/alpha)" font by Github user [thestumbler](https://github.com/thestumbler). It makes use of other files, and one of them has the license CC BY-NC-SA 3.0.
* [Pixelly font library](https://www.thingiverse.com/thing:2170962) by Thingiverse user [arpruss](https://www.thingiverse.com/arpruss). License: CC BY.
* [Hershey fonts](https://www.thingiverse.com/thing:2404566) by Thingiverse user [arpruss](https://www.thingiverse.com/arpruss). License: CC BY.
* [OpenSCAD Bitmap Fonts Module](https://www.thingiverse.com/thing:2054) by Thingiverse user [tbuser](https://www.thingiverse.com/tbuser). License: CC BY-SA.
* The fonts called "Tiny 3x5" and "Tiny 3x5 Bias", by Github user [mckoss](https://github.com/mckoss). The font definition is in the file [fonts-3x5.scad](https://github.com/mckoss/labs/blob/master/models/fonts-3x5.scad) in the folder https://github.com/mckoss/labs/tree/master/models and the file [subway-tiles.scad](https://github.com/mckoss/labs/blob/master/models/subway-tiles.scad) makes use of it. License: It is free to use, as long as the copyright notice is kept, similar to the MIT license.
* "[Low-Poly Font](https://www.printables.com/model/1143514-low-poly-font-for-openscad)" by [Carlos Luna](https://www.printables.com/@CarlosLuna). License: CC BY.
