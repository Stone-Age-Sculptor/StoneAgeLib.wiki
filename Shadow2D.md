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

Tip: The combination of some curly fonts with a shadow give the most beautiful results.

Below is a zoomed-in picture that shows the multiple use of the function Shadow2D on a text.  
The original text is dark yellow. The black at the bottom is the normal shadow. The light yellow and white on top are two highlights.

![WikiShadowZoomIn](https://github.com/user-attachments/assets/b57210d1-64fd-48bc-a250-7b1bd31fce1a)



