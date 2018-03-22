The "cssText" property that is extended on the UILabel, UITextView and UIButton elements
provides a wrapper around NSAttributedText to allow CSS to be applied to the
text.  The [Property Support](https://github.com/ericchapman/ViewCSS/wiki/Property-Support)
page defines the different properties that can be used to manipulate the text.

To simplify use, the library takes advantage of the use of standard HTML tags
to modify portions of the text.  A simple example is shown below

```swift
self.label?.cssText = "This is some <span class=\"bold\">really</span> cool text"
```

This string will create an NSAttributedString.  The "This is some " and " cool text"
string will use the default formatting of the label (set earlier using the ".css" call).
However, the "really" portion of the string will override the default with the
settings captured in the "bold" class.

If our CSS dictionary looked like this

```
let css = [
    ".label": [ "font-size" : "12px", "color" : "black" ],
    ".bold": [ "font-weight" : "bold" ]
]
```

then we would get something that looks like this

This is some **really** cool text

Some notes about using .cssText

 - the characters in the actual text (outside of the tags) must not contain
   "<" or ">".  The library extends the String class to provide a ".toSafeCSS"
   property that will do the "\&lt;" and "\&gt;" replacement for you
 - the library does NOT support nested HTML elements
 - if the parsers come across an error, they will exit parsing and use
   whatever they have formed so far (I am still trying to decide how I want
   to handle errors)

## Links
The .cssText property takes advantage of the HTML structure to provide the
ability to define links.  This is done using the standard "a" tag.  An example
of using links is shown below

```swift
self.label?.cssText = "This is some <span class=\"bold\">really</span> cool text.  Click <a href=\"https://www.google.com\" class="link">here</a> to see more"
```
If our CSS dictionary looked like this

```
let css = [
    ".label": [ "font-size" : "12px", "color" : "black" ],
    ".bold": [ "font-weight" : "bold" ],
    ".link": [ "color" : "blue", "text-decoration-line" : "underline", "text-decoration-color" : "blue" ],
]
```

then we would get something that looks like this

This is some **really** cool text.  Click [<u>here</u>](https://www.google.com) to see more

Some notes about using links in .cssText

 - Clicking on the links only works in a UITextView (iOS limitation)
 - To intercept the clicking of the link, you must implement the UITextViewDelegate
   method "textView( shouldinteractWithURL: in: interaction:)".  See the 
   [UITextViewDelegate](https://developer.apple.com/documentation/uikit/uitextviewdelegate)
   documentation for more details