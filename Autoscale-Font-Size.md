iOS offers the user the ability to globally change their font size settings.
It is up to the application developer to implement this which can be extremely
cumbersome.  If you are using "ViewCSS", this is straight forward (this is the 
reason I thought to create this library).

ViewCSS defines the "font-size-scale" property which allows the developer to
automatically specify that a certain text element should scale.  Note that it
is still up to the developer to make sure the UI looks OK when the text is
scaled.

The library implements the scaling by applying the scale factor to the original
font size and rounding the font size to the nearest pixel to ensure there is
no strange aliasing.  The final font size will be in the "config.font.scaledSize"
property of the config object.  This is the property that the 
"config.font.getFont()" method uses.

There are 2 ways (possibly more) to do this

## number
The *number* value for "font-size-scale" allows a number to be specified.
Using the CSS variables, the developer can do the following

```swift
let css: [String:Any] = [
    ":root": [
        "--global-font-size-scale": "1.0"
    ],
    "my_controller.label": [
        "font-size-scale": "var(--global-font-size-scale)"
    ]
]
```

This approach defines a global scaling factor in the CSS dictionary that can
then be changed by the developer based on the user's OS settings.  Remember,
these values are cached so you will want to do it BEFORE loading.  You can
force a cache flush by setting the CSS dictionary again.  Note that this
could affect user experience because the views will not automatically reload
so the user may see items of different sizes.

## auto
By setting the "font-size-scale" property to "auto", you are telling the
ViewCSS logic to decide automatically how much the font size should scale 
based on the user's OS settings.  The library will use the 
UIApplication.shared.preferredContentSizeCategory to get the user's setting
and a "0.15" increment of the scaling factor for each "tick" that the user
adjusts the size.

Note that with auto, you are not in control of bounding the size.  You can 
use the *number* approach described above if you need this.
