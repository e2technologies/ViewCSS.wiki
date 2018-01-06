## .css

The ViewCSS library supports the below CSS properties for general configuration

| Property            | UIView | UILabel | UITextField | UITextView | UIButton | Snoopable |
|:--------------------|:------:|:-------:|:-----------:|:----------:|:--------:|:---------:|
| background-color    |    X   |    -    |      -      |     -      |     -    |     X     |
| border-color        |    X   |    -    |      -      |     -      |     -    |     X     |
| border-radius       |    X   |    -    |      -      |     -      |     -    |     X     |
| border-width        |    X   |    -    |      -      |     -      |     -    |     X     |
| color               |        |    X    |      X      |     X      |     X    |     X     |
| font-family         |        |   SOON  |     SOON    |    SOON    |   SOON   |   SOON    |
| font-size           |        |    X    |      X      |     X      |     X    |     X     |
| font-size-scale     |        |    X    |      X      |     X      |     X    |           |
| font-weight         |        |    X    |      X      |     X      |     X    |           |
| opacity             |    X   |    -    |      -      |     -      |     -    |     X     |
| text-align          |        |    X    |      X      |     X      |     X    |     X     |
| text-overflow       |        |    X    |             |            |     X    |     X     |
| text-shadow         |        |    X    |      X      |     X      |     X    |     X     |
| text-shadow-opacity |        |    X    |      X      |     X      |     X    |     X     |
| tint-color          |    X   |    -    |      -      |     -      |     -    |     X     |

## .cssText

The ViewCSS library supports the below CSS properties for .cssText (attributed string) options

  - background-color
  - color
  - font-family
  - font-size
  - font-size-scale
  - font-weight
  - text-shadow
  - text-transform
  - text-decoration-color
  - text-decoration-line
  - text-decoration-style

This is only available for UILabel and UITextView.

## Standard Types

### color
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

### percentage
The "percentage" property provides a way to specify a percentage.  It expects the
value to end with a "%".  For example, a value of 150 percent for "font-size" would
be ```"font-size" : "150%"```

### length
The "length" property provides a way to specify a value in pixels.  It expects the
value to end with a "px".  For example, a value of 20 pixels for "border-radius"
would be ```"border-radius" : "20px"```

### number
The "number" property provides a way to specify a raw number.  It expects just the
number.  For example, a value of 0.75 for "opacity" would be ```"opacity" : "0.75"```

## Properties
### background-color
The "background-color" property will set the "backgroundColor" attribute
of the UIView.

It supports the following values

  - *color* - Sets the background color to the specified color

### color
The "color" property will set the "textColor" attribute of the text views.
A UIButton is a special case where it will use "setTitleColor(color, for: .normal)".

It supports the following values

  - *color* - Sets the text color to the specified color

### border-radius
The "border-radius" property will set the "layer.cornerRadius" attribute of
a view.  It also sets the "layer.masksToBounds" which will not allow
drawing outside of the view.

It supports the following values

  - *length* - Defines the shape of the corners

### border-width
The "border-width" property will set the "layer.borderWidth" attribute of a
view.  Note that it must be used in conjunction with "border-color".

It supports the following values

  - medium - Specifies a medium border of "2px"
  - thin - Specifies a thin border of "1px"
  - thick	Specifies a thick border of "3px"
  - *length* - Allows you to define the thickness of the border

### border-color
The "border-color" property will set the "layer.borderColor" attribute of a
view.  Note that it must be used in conjunction with "border-width".

It supports the following values

  - *color* - Sets the border color to the specified color

### font-family
NOT IMPLEMENTED YET

### font-size
The "font-size" property will set the size of the font.  This assumes "system"
font if "font-family" is not defined.  The library uses a font size of "15" as
the "default" and then scales that value based on the values.

It supports the following values

  - xx-small - Sets the font-size to an xx-small size (default-6)
  - x-small - Sets the font-size to an extra small size (default-4)
  - small - Sets the font-size to a small size (default-2)
  - medium - Sets the font-size to a medium size. This is default (default)
  - large - Sets the font-size to a large size (default+2)
  - x-large - Sets the font-size to an extra large size (default+4)
  - xx-large - Sets the font-size to an xx-large size (default+6)
  - *length* - Sets the font-size to a fixed size in px
  - *percentage* - Sets the font-size to a percent of the *default*

### font-size-scale (custom)
The "font-size-scale" property will scale the size of the font based on
the setting.

It supports the following values

  - auto - Font size scales based on the user's OS settings
  - *number* - Font size scales based on the number that is passed in from 0.0 to 1.0

### font-weight
The "font-weight" property will set the weight of the font.  Note that this
is only available in iOS 8.2 and above (it will just ignore the value if
used on an earlier OS version).

It supports the following values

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
The "opacity" property will set the "alpha" attribute of the view.

It supports the following values

  - *number* - Specifies the opacity. From 0.0 (fully transparent) to 1.0 (fully opaque)

### text-align
The "text-align" property will set the "textAlignment" attribute of the text
view.  A UIButton is a special case where it will use "contentHorizontalAlignment".

It supports the following values

  - left - Aligns the text to the left
  - right - Aligns the text to the right
  - center - Centers the text
  - justify - Stretches the lines so that each line has equal width (like in
    newspapers and magazines)

### text-overflow
The "text-overflow" property will set the "lineBreakMode" attribute of the text
view (only UILabel and UIButton)

It supports the following values

  - clip - Clips the text
  - ellipsis - Render an ellipsis ("...") to represent clipped text

### text-shadow
The "text-shadow" property will set the "layer.shadow*" attributes of the text
views.  It has the format

```
"text-shadow" : "<h-shadow> <v-shadow> <blur-radius> <color>"
```

The values are defined as follow

  - h-shadow - Required.  The position of the horizontal shadow.  Negative values
    are allowed
  - v-shadow - Required.  The position of the vertical shadow.  Negative values are
    allowed
  - blur-radius(*length*) - Optional.  The blur radius.  Default 0.
  - color(*color*) - Optional.  the color of the shadow

### text-shadow-opacity (custom)
The "text-shadow-opacity" property will set the "opacity" of the shadow.  This is
used to override the default of "1.0"

It supports the following values

  - *number* - Specifies the opacity. From 0.0 (fully transparent) to 1.0 (fully opaque)

### text-transform
The "text-transform" property allows the developer to define transform of the
text

It supports the following values

  - uppercase - Transforms all characters to uppercase
  - lowercase - Transforms all characters to lowercase
  - capitalize - Transforms the first character of each word to uppercase

### text-decoration-color
The "text-transform-color" property allows the developer to define the color
of the decoration

It supports the following values

  - *color* - Specifies the color of the text-decoration

### text-decoration-line
The "text-decoration-line" property allows the developer to define the type 
of line to decorate the text with

It supports the following values

  - overline - (UNSUPPORTED) Defines a line above the text
  - underline - Defines a line below the text
  - line-through - Defines a line through the text

### text-decoration-style
The "text-decoration-style" property allows the developer to define the type 
of style to apply to the line

It supports the following values

  - solid - The line will display as a single line
  - double - The line will display as a double line
  - dotted - The line will display as a dotted line
  - dashed - The line will display as a dashed line
  - wavy - (UNSUPPORTED) The line will display as a wavy line

### tint-color (custom)
The "tint-color" property will set the "tinColor" attribute of the view.

It supports the following values

  - *color* - Sets the tint color to the specified color