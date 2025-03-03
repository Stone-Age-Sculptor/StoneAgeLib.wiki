The Shadow2D() function creates a 2D shadow for any 2D shape.  
Only the shadow is created, the original shape is not part of the shadow.  
It is mostly useful for text.

## Function

### Shadow2D(length,angle,width,highlight)

| Parameter | Description |
| --- | --- |
| length | The length of the shadow. |
| angle | The angle of the shadow. Default -45 degrees (towards the lower-right). | 
| width | The width of a outline around the text. |
| highlight | To create a highlight, default false. |

Example script: [DemonstrationTextShadow.scad](https://github.com/Stone-Age-Sculptor/StoneAgeLib/blob/main/examples/DemonstrationTextShadow.scad)

Result from the example script:

![DemonstrationTextShadow](https://github.com/user-attachments/assets/51446d51-a0d7-41ab-8a50-a930fb8fef1e)

Below is a zoomed-in picture that shows the multiple use of the function Shadow2D on a text.  
The original text is dark yellow. The black at the bottom is the normal shadow. The light yellow and white on top are two highlights.

![WikiShadowZoomIn](https://github.com/user-attachments/assets/b57210d1-64fd-48bc-a250-7b1bd31fce1a)

The most beautiful result is in my opinion the combination of a shadow with some curly fonts.  
The example below uses the "Magiera Script" font by "The Trending Fonts". It is a Public Domain font, available for example from https://www.dafont.com/magiera-script.font. I have added a copy of that font in the examples folder.  
The example also uses the heart shape from the library and the lattice pattern from the library.

Example script: [DemonstrationShadowHeart.scad](https://github.com/Stone-Age-Sculptor/StoneAgeLib/blob/main/examples/DemonstrationShadowHeart.scad)

Result:

![wikiShadowHeart](https://github.com/user-attachments/assets/2181b430-4432-479b-a1ce-22a16b249310)

When only the shadow of a text is used, then an artistic style can be made with text.  
The example below uses the "Overload" font by Typodermic Fonts. That font is released into the Public Domain with a CC0 license. The font is included with the example.

> [!NOTE]
> The Typodermic Fonts can be found at https://typodermicfonts.com Beside the normal fonts that need a license, there are also free fonts. Some of the free fonts can be used for free and some fonts are released into the Public Domain with a CC0 license. There are hundreds of fonts in the Public Domain group.

Example script: [DemonstrationShadowOnly.scad](https://github.com/Stone-Age-Sculptor/StoneAgeLib/blob/main/examples/DemonstrationShadowOnly.scad)

Result:

![wikiShadowOnly](https://github.com/user-attachments/assets/a852b658-01da-45ea-8321-dc67b2a66fd3)
