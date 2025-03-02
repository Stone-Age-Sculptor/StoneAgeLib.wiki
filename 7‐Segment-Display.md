The Draw7Segment() function shows text as a 7-segment display.

## Function

### Draw7Segment(string,spacing,angle,shrink,style)

| Parameter | Description |
| --- | --- |
| string | The string to show. The string can contain the numbers 0..9. A dot "." or colon ":" or a space are also possible. The alphabet a..z and A..Z are defined, but not well readable. A semi-colon ";" can be used for an invisible colon. |
| spacing | The spacing between the digits. Default 1.2. | 
| angle | The angle in degrees. A negative value is allowed. Default 8. |
| shrink | To shrink the segments. The gap between the segments will become larger and the segments will get thinner. Default 0.12. |
| style | There are two styles at the moment: 0 and 1. Default is style 0. |

#### Blinking the colon

A space has the width of a digit and a colon has less width. Therefor a semi-colon is used as an invisible colon.  
To blink the colon, the text can change between "11:38" and "11;38".

#### Example

Example script: [Demonstration7segments.scad](https://github.com/Stone-Age-Sculptor/StoneAgeLib/blob/main/examples/Demonstration7segments.scad)

Result:

![wiki7segments](https://github.com/user-attachments/assets/374adfa4-c97f-4c95-8349-6c5aedc72a36)

