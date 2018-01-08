The ViewCSS library supports the below CSS properties

| Property                                         | css() | .cssText= |
|:-------------------------------------------------|:-----:|:---------:|
| [background-color](#background-color)            |   X   |     X     |
| [border-color](#border-color)                    |   X   |           |
| [border-radius](#border-radius)                  |   X   |           |
| [border-width](#border-width)                    |   X   |           |
| [color](#color)                                  |   X   |     X     |
| [font-size](#font-size)                          |   X   |     X     |
| [font-size-scale](#font-size-scale)              |   X   |     X     |
| [font-size-scale-max](#font-size-scale-max)      |   X   |     X     |
| [font-size-scale-min](#font-size-scale-min)      |   X   |     X     |
| [font-weight](#font-weight)                      |   X   |     X     |
| [opacity](#opacity)                              |   X   |           |
| [text-align](#text-align)                        |   X   |           |
| [text-decoration-color](#text-decoration-color)  |       |     X     |
| [text-decoration-line](#text-decoration-line)    |       |     X     |
| [text-decoration-style](#text-decoration-style)  |       |     X     |
| [text-overflow](#text-overflow)                  |   X   |           |
| [text-shadow](#text-shadow)                      |   X   |     X     |
| [text-shadow-opacity](#text-shadow-opacity)      |   X   |           |
| [text-transform](#text-transform)                |       |     X     |
| [tint-color](#tint-color)                        |   X   |           |

## Config Object
The resulting CSS dictionary is parsed into the "config" instance.  It has the
following format

 - var font: ViewCSSFontConfig?
    - var size: CGFloat?
    - var sizeScale: CGFloat?
    - var sizeScaleMin: CGFloat?
    - var sizeScaleMax: CGFloat?
    - var weight: UIFont.Weight?
    - var scaledSize: CGFloat?
    - func getFont() -> UIFont?
 - var border: ViewCSSBorderConfig?
    - var radius: CGFloat?
    - var width: CGFloat?
    - var color: UIColor?
 - var text: ViewCSSTextConfig?
    - var align: NSTextAlignment?
    - var overflow: NSLineBreakMode?
    - var shadow: ViewCSSShadowConfig?
    - var transform: Transform?
    - var decorationLine: DecorationLine?
    - var decorationColor: UIColor?
    - var decorationStyle: NSUnderlineStyle?
 - var background: ViewCSSBackgroundConfig?
    - var color: UIColor?
 - var tintColor: UIColor?
 - var color: UIColor?
 - var opacity: CGFloat?

## Standard Types

### type: color
The "color" property provides a few different ways to specify a color.

It supports the following values

  - ```rgb(red, green, blue, [alpha])``` - Value from 0-255 specifying the color value.
    Note that "alpha" is optional and will default to 255.  An example of this for
    the color "red" is ```rgb(255,0,0)```
  - ```<name>``` - The name of the color.  The complete list of supported colors can
    be found [here](https://www.w3schools.com/colors/colors_names.asp).  An example
    of this for the color red is ```red```
  - ```#<hex>``` - The hex value of the color.  If "alpha" is omitted, it will assume
    255 (FF).  An example of this for the color red is ```#FF0000```
  - ```transparent``` - A transparent color

### type: percentage
The "percentage" property provides a way to specify a percentage.  It expects the
value to end with a "%".  For example, a value of 150 percent for "font-size" would
be ```"font-size" : "150%"```

### type: length
The "length" property provides a way to specify a value in pixels.  It expects the
value to end with a "px".  For example, a value of 20 pixels for "border-radius"
would be ```"border-radius" : "20px"```

### type: number
The "number" property provides a way to specify a raw number.  It expects just the
number.  For example, a value of 0.75 for "opacity" would be ```"opacity" : "0.75"```

## Properties

### background-color
---
The "background-color" property will set the "backgroundColor" attribute
of the UIView.

#### format:
"background-color" : *color*

#### classes:
UIView

#### values:
  - *color* - Sets the background color to the specified color

### color
---
The "color" property will set the color of text

#### format:
"color" : *color*

#### classes:
UILabel, UITextView, UITextField, UIButton

#### values:
  - *color* - Sets the text color to the specified color

### border-radius
---
The "border-radius" property will set the border of the view

#### format:
"border-radius" : *length*

#### classes:
UIView

#### values:
  - *length* - Defines the shape of the corners

### border-width
---
The "border-width" property will set the width of the border.

#### format:
"border-width" : medium|thin|thick|*length*

#### classes:
UIView

#### values:
  - medium - Specifies a medium border of "2px"
  - thin - Specifies a thin border of "1px"
  - thick - Specifies a thick border of "3px"
  - *length* - Allows you to define the thickness of the border

### border-color
---
The "border-color" property will set the color of the border

#### format:
"border-color" : *color*

#### classes:
UIView

#### values:
  - *color* - Sets the border color to the specified color

### font-size
---
The "font-size" property will set the size of the font.  This assumes "system"
font.  The library uses a font size of "15" as the default and then scales that 
value based on the property value

#### format:
"font-size" : xx-small|x-small|small|medium|large|x-large|xx-large|*length*|*percentage*

#### classes:
UILabel, UITextView, UITextField, UIButton

#### values:
  - xx-small - Sets the font-size to an xx-small size (default-6)
  - x-small - Sets the font-size to an extra small size (default-4)
  - small - Sets the font-size to a small size (default-2)
  - medium - Sets the font-size to a medium size. This is default (default)
  - large - Sets the font-size to a large size (default+2)
  - x-large - Sets the font-size to an extra large size (default+4)
  - xx-large - Sets the font-size to an xx-large size (default+6)
  - *length* - Sets the font-size to a fixed size in px
  - *percentage* - Sets the font-size to a percent of the *default*

### font-size-scale
---
The "font-size-scale" property will scale the size of the font based on
the setting

#### format:
"font-size-scale" : auto|*number*

#### classes:
UILabel, UITextView, UITextField, UIButton

#### values:
  - auto - Font size scales based on the user's OS settings
  - *number* - Font size scales based on the number that is passed in from 0.0 to 1.0

### font-size-scale-max
---
The "font-size-scale-max" property will limit the scaling of the text to the max value

#### format:
"font-size-scale-max" : *percentage*|*length*|*number*

#### classes:
UILabel, UITextView, UITextField, UIButton

#### values:
  - *percentage* - Specify max as a percentage of the default (15px)
  - *number* - Specify max as a scale of the default (15px)
  - *length* - Specify max as a number of pixels

### font-size-scale-min
---
The "font-size-scale-min" property will limit the scaling of the text to the min value

#### format:
"font-size-scale-min" : *percentage*|*length*|*number*

#### classes:
UILabel, UITextView, UITextField, UIButton

#### values:
  - *percentage* - Specify min as a percentage of the default (15px)
  - *number* - Specify min as a scale of the default (15px)
  - *length* - Specify min as a number of pixels

### font-weight
---
The "font-weight" property will set the weight of the font.  Note that this
is only available in iOS 8.2 and above (it will just ignore the value if
used on an earlier OS version)

#### format:
"font-weight" : normal|bold|bolder|lighter|100|200|300|400|500|600|700|800|900

#### classes:
UILabel, UITextView, UITextField, UIButton

#### values:
  - normal - Defines normal characters. This is "regular" in iOS terms
  - bold - Defines thick characters. This is "bold" in iOS terms
  - bolder - Defines thicker characters. This is "black" in iOS terms
  - lighter - Defines lighter characters. This is "thin" in iOS terms
  - 100 - This is "ultraLight" in iOS terms
  - 200 - This is "thin" in iOS terms
  - 300 - This is "light" in iOS terms
  - 400 - This is "regular" in iOS terms
  - 500 - This is "medium" in iOS terms
  - 600 - This is "semibold" in iOS terms
  - 700 - This is "bold" in iOS terms
  - 800 - This is "heavy" in iOS terms
  - 900 - This is "black" in iOS terms

### opacity
---
The "opacity" property will set the "alpha" attribute of the view

#### format:
"opacity" : *number*

#### classes:
UIView

#### values:
  - *number* - Specifies the opacity. From 0.0 (fully transparent) to 1.0 (fully opaque)

### text-align
---
The "text-align" property will set the alignment of the text

#### format:
"text-align" : left|right|center|justify

#### classes:
UILabel, UITextView, UITextField, UIButton

#### values:
  - left - Aligns the text to the left
  - right - Aligns the text to the right
  - center - Centers the text
  - justify - Stretches the lines so that each line has equal width (like in
    newspapers and magazines)

### text-overflow
---
The "text-overflow" property will set overflow behavior of the text

#### format:
"text-overflow" : clip|ellipsis

#### classes:
UILabel, UIButton

#### values:
  - clip - Clips the text
  - ellipsis - Render an ellipsis ("...") to represent clipped text

### text-shadow
---
The "text-shadow" property will set the shadow for the text

#### format:
"text-shadow" : h-shadow v-shadow [blur-radius] [color]

#### classes:
UILabel, UITextView, UITextField, UIButton

#### values:

h-shadow - Required.  The position of the horizontal shadow.  Negative values are allowed
  - *length*

v-shadow - Required.  The position of the veritcal shadow.  Negative values are allowed
  - *length*

blur-radius - Optional.  The blur radius
  - *length*

color - Optional.  the color of the shadow
  - *color*

### text-shadow-opacity (custom)
---
The "text-shadow-opacity" property will set the "opacity" of the shadow.  This is
used to override the default of "1.0"

#### format:
"text-shadow-opacity" : *number*

#### classes:
UILabel, UITextView, UITextField, UIButton

#### values:
  - *number* - Specifies the opacity. From 0.0 (fully transparent) to 1.0 (fully opaque)

### text-transform
---
The "text-transform" property allows the developer to define transform

#### format:
"text-transform" : uppercase|lowercase|capitalize

#### classes:
UILabel, UITextView

#### values:
  - uppercase - Transforms all characters to uppercase
  - lowercase - Transforms all characters to lowercase
  - capitalize - Transforms the first character of each word to uppercase

### text-decoration-color
---
The "text-transform-color" property allows the developer to define the color
of the decoration

#### format:
"text-transform-color" : *color*

#### classes:
UILabel, UITextView

#### values:
  - *color* - Specifies the color of the text-decoration

### text-decoration-line
---
The "text-decoration-line" property allows the developer to define the type 
of line to decorate the text with

#### format:
"text-decoration-line" : overline|underline|line-through

#### classes:
UILabel, UITextView

#### values:
  - overline - (UNSUPPORTED) Defines a line above the text
  - underline - Defines a line below the text
  - line-through - Defines a line through the text

### text-decoration-style
---
The "text-decoration-style" property allows the developer to define the type 
of style to apply to the line

#### format:
"text-decoration-style" : solid|double|dotted|dashed|wavy

#### classes:
UILabel, UITextView

#### values:
  - solid - The line will display as a single line
  - double - The line will display as a double line
  - dotted - The line will display as a dotted line
  - dashed - The line will display as a dashed line
  - wavy - (UNSUPPORTED) The line will display as a wavy line

### tint-color
---
The "tint-color" property will set the tint of the view

#### format:
"tint-color" : *color*

#### classes:
UILabel, UITextView

#### values:
  - *color* - Sets the tint color to the specified color