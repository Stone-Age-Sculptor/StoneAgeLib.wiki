The Subdivision Font is created with control points for each character. The curves of the character are created with a subdivision function.  
The "font" is therefor a list of control points. It is not a ttf file. That is intentional, because now the resulting shape can be altered in the script.  
The font has curves and lines that have the same width everywhere.

There are three fonts at this moment.

* "Subdivision Font". The standard font.
* "Subdivision Stencil Font". For creating a stencil for painting for example.
* "Subdivision Classic Font". Only uppercase letters at the moment.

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

Example script: [DemonstrationFont.scad](https://github.com/Stone-Age-Sculptor/StoneAgeLib/blob/main/examples/DemonstrationFont.scad)

If a character is not available in the font, then the default "Subdivision Font" is used. The example below shows that the "Subdivision Classic Font" has only uppercase characters, the other characters are from the default font:

![wikiFontFonts](https://github.com/user-attachments/assets/02543dc9-0bfc-4458-92e0-3e47fda314b1)

New lines and tabs are supported.
```
text_subdivision("Multiline and tab are supported.\nNext line.\n\tFirst tab position\n\t\tSecond tab position.");
```
![wikiFontNewLineTab](https://github.com/user-attachments/assets/6239ae72-ed56-4130-980b-946eaab8bfdb)

Slanting can be left leaning with a negative value or right leaning with a positive value. A value of 1 results in an angle of 45 degrees. A normal value might be 0.3 for italics.

![wikiFontSlanting](https://github.com/user-attachments/assets/477f49bd-5fb6-4df8-8544-5896b7bf02f8)

The weight is the width of the lines. A normal value is 1.3.

![wikiFontWeight](https://github.com/user-attachments/assets/3d8dbbcb-548a-4873-b91d-641406850551)

A weight with a small value can be used to make tubes.
```
minkowski()
{
  linear_extrude(0.001)
    text_subdivision("ABC",weight=0.001,smooth=4);
  sphere(1,$fn=20);
}
```

![wikiFontTubes](https://github.com/user-attachments/assets/4ac1cd8e-80c8-4dbc-8e07-d7c7d784dcea)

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

Example script: [DemonstrationFontDesigner.scad](https://github.com/Stone-Age-Sculptor/StoneAgeLib/blob/main/examples/DemonstrationFontDesigner.scad)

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
