The Subdivision Font is created with control points for each character. The curves of the character are created with a subdivision function.  
The "font" is therefor a list of control points. It is not a ttf file. That is intentional, because now the resulting shape can be altered in the script.  
The font has curves and lines that have the same width everywhere.

There are three fonts at this moment.

* "Subdivision Font". The standard font.
* "Subdivision Stencil Font". For creating a stencil for painting for example.
* "Subdivision Classic Font". Only a...z and A...Z are defined.

## Functions

### text_subdivision(text,t,size,font,weight,slanting,halign,valign,spacing,line_spacing,method,smooth)

The function text_subdivision() is somewhat similar to the text() function of OpenSCAD. It writes a text in 2D.

| Parameter | Description |
| --- | --- |
| text | The text to write. A parameter `t` can be used instead of `text`, but `text` is preferred. |
| size | The size of the text. The default size is 10. |
| font | The name of the font. The default is "Subdivision Font". |
| halign | Not fully implement. |
| valign | Not implement. |
| spacing | The spacing between characters. A value of 1 is the default. A negative value is allowed. |
| line_spacing | The spacing between lines when the `\n` is used. A negative value is allowed. |
| weight | The weight or thickness of the font. It is the width of the lines to draw the character with the default size of 10. Default 1, but a value of 1.3 might give a better result. |
| slant | A positive value for italics and a negative value for left leaning italics. |
| method | The method for subdivision. At this moment there are two methods: "1path" and "weightedpath". |
| smooth | The number of iterations for the subdivision. A value of 2 is coarse, a value of 5 is more than enough. |
| fontdefinition | A list of user font definitions. |
| custom | Set to true to render the shapes of the characters with a custom function. Default false. An example is in the library file "font.scad". It is for advanced usage, for example to make rough irregular shapes. |

Example script: [DemonstrationFont.scad](https://github.com/Stone-Age-Sculptor/StoneAgeLib/blob/main/examples/DemonstrationFont.scad)  
The script shows this result:

![wikiDemonstrationFont](https://github.com/user-attachments/assets/109e733a-a8b1-4972-852d-79f8b13a107b)

There are two lines with "Test". The upper one has a weight of 2. That is the thickness of the curves for the default size of 10. The lower one has a tiny weight but a offset() with 1 is used over the text. The result is the same.

If a character is not available in the font, then the default "Subdivision Font" is used. The example below shows that the "Subdivision Stencil Font" uses characters from the default font that didn't need their own definition:

![wikiFontFonts](https://github.com/user-attachments/assets/5f3456b7-5c4f-4091-a44a-cf7ed44cdf2b)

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
| slant | Tilt the characters to the right or left. |
| method | The method for subdivision. |
| smooth | The number of subdivision iterations. |
| fontdefinition | A list of user font defintions. |

Example script: [DemonstrationFontDesigner.scad](https://github.com/Stone-Age-Sculptor/StoneAgeLib/blob/main/examples/DemonstrationFontDesigner.scad)

Below are the three fonts as shown by the FontDesigner() function. Those are the available characters from the library version 3, February 22, 2025.  
The font definition is a mix of normal and UTF-8 characters and the order in which they are defined does not matter.  
The red dots are the control points.  
The characters are designed for a height of 10, but there are no rules for the size or the shape.  
The UTF-8 superscript and UTF-8 subscript numbers are included to be able to show a chemical notation or a mathematical formula.

![wikiFontDesigner1](https://github.com/user-attachments/assets/74f53892-b317-444d-a1b7-011bb20cb8df)

![wikiFontDesigner2](https://github.com/user-attachments/assets/ca99ccb2-a945-474b-9c58-d1c1b058b4a8)

![wikiFontDesigner3](https://github.com/user-attachments/assets/d719f7c0-d21a-454c-b523-43b70725bc17)

## Advanced usage

The function "text_subdivision()" has a parameter to add a list of custom font definitions. It can be used for a custom font, but also to replace one or a few characters.  

Example script: [DemonstrationFontDefinition.scad](https://github.com/Stone-Age-Sculptor/StoneAgeLib/blob/main/examples/DemonstrationFontDefinition.scad)

Result:

![wikiDemonstrationFontDefinition](https://github.com/user-attachments/assets/d07b78dc-5a46-402f-b7bf-50bff43bbdef)

The blue text "Hello" shows the text in a normal way.  
The green "Hello" has the "H" and the "o" replaced by custom definitions.  
The red wave shape makes use of a private UTF-8 character in a custom font definition.

The default shape to make the letters of the font is a circle in 2D. The "custom" parameter can be used for a custom shape, in 2D or in 3D.  
Example script: [DemonstrationFontCustomRender.scad](https://github.com/Stone-Age-Sculptor/StoneAgeLib/blob/main/examples/DemonstrationFontCustomRender.scad)

Result:

<img width="1565" height="849" alt="DemonstrationFontCustomRender" src="https://github.com/user-attachments/assets/c4722f67-f25f-47f9-bb0a-8059d6d11ebe" />

## Other fonts that are created in OpenSCAD

It can be useful for certain designs to have a font that is created within OpenSCAD instead of using a ttf or otf file (or a collection of svg or dxf files).

These fonts are also created with a OpenSCAD script:

* "[Pointilised OpenSCAD Font](https://www.printables.com/model/79350-pointilised-openscad-font)" by Printables user [gringer](https://www.printables.com/@gringer). License: CC BY.
* "[Alpha](https://github.com/thestumbler/alpha)" font by Github user [thestumbler](https://github.com/thestumbler). It makes use of other files, and one of them has the license CC BY-NC-SA 3.0.
* [Pixelly font library](https://www.thingiverse.com/thing:2170962) by Thingiverse user [arpruss](https://www.thingiverse.com/arpruss). License: CC BY.
* [Hershey fonts](https://www.thingiverse.com/thing:2404566) by Thingiverse user [arpruss](https://www.thingiverse.com/arpruss). License: CC BY.
* On Github the [openscad-bitmap](https://github.com/tbuser/openscad-bitmap) by Github user [tbuser](https://github.com/tbuser). The font is also on Thingiverse as the [OpenSCAD Bitmap Fonts Module](https://www.thingiverse.com/thing:2054) by Thingiverse user [tbuser](https://www.thingiverse.com/tbuser) with license: CC BY-SA.
* The fonts called "Tiny 3x5" and "Tiny 3x5 Bias", by Github user [mckoss](https://github.com/mckoss). The font definition is in the file [fonts-3x5.scad](https://github.com/mckoss/labs/blob/master/models/fonts-3x5.scad) in the folder https://github.com/mckoss/labs/tree/master/models and the file [subway-tiles.scad](https://github.com/mckoss/labs/blob/master/models/subway-tiles.scad) makes use of it. License: It is free to use, as long as the copyright notice is kept, similar to the MIT license.
* "[Low-Poly Font](https://www.printables.com/model/1143514-low-poly-font-for-openscad)" by [Carlos Luna](https://www.printables.com/@CarlosLuna). License: CC BY.
