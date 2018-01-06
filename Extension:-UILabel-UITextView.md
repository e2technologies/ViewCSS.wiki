## Property: .cssText

```swift
var cssText: String?
```

In order to support different text manipulations, ViewCSS wraps the
"NSAttributedText" features to allow CSS to be applied to displayed text.
An example is shown below

```swift
class MyCustomCell: UITableViewCell {
    @IBOutlet weak var label: UILabel?
    
    override func awakFromNib() {
        super.awakeFromNib()
        
        self.css(object: self.label, class: "label")
    }
    
    var setText(_ text: String) {
        self.label?.cssText = text
    }
}
```

The ".cssText" method will use the CSS currently defined for the label object
(in this case class="label") in order to generate the text.  The following
properties are supported by the ".cssText" method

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

### span

The ".cssText" method supports the HTML "span" element to allow portions
of the text to be modified independently.  An example of this is shown below

```swift
class MyCustomCell: UITableViewCell {
    @IBOutlet weak var label: UILabel?
    
    override func awakFromNib() {
        super.awakeFromNib()
        
        self.css(object: self.label, class: "label")
    }
    
    var setText(firstName: String, lastName: String) {
        self.label?.cssText = "\(firstName.toSafeCSS)<span class="bold">\(lastName.toSafeCSS)</span>"
    }
}
```

It is VERY important to note that you must replace "<" and ">" with "\&lt;" and 
"\&gt;".  The library includes a "toSafeCSS" string property to assist with this.

The above example will use the current properties defined for the
"self.label" object for displaying the "firstName" and then use the 
properties listed in the "bold" class to display the "lastName".  Note
that this is one of the few places where inheritance is used in the 
library.  The "bold" span text will default to the "label" class and then
override any properties that are defined in the "bold" class.  Note that
from the attribute dictionary perspective, it will search the following
classes in the following order

  - my_custom_cell.bold
  - .bold
  - (inherited) my_custom_cell.label
  - (inherited) .label
  - (inherited) my_custom_cell

It basically operates the same as if you had passed the "bold" class in
first when calling ".css" during the initialization

```swift
self.css(object: self.label, class: "bold label")
```

Note that multiple classes and the style attribute are also supported.
Here is a more complex example

```swift
class MyCustomCell: UITableViewCell {
    @IBOutlet weak var label: UILabel?
    
    override func awakFromNib() {
        super.awakeFromNib()
        
        self.css(object: self.label, class: "right label", style="text-align:right;")
    }
    
    var setText(firstName: String, lastName: String) {
        self.label?.cssText = "\(firstName)<span class=\"link bar\" style=\"text-transform:uppercase;\">\(lastName)</span>"
    }
}
```

The attribute dictionary would be formed by looking for elements in the 
following order (keeping the first match)

  - "text-transform:uppercase;"
  - (inherited) "text-align:right;"
  - my_custom_cell.link
  - .link
  - my_custom_cell.bar
  - .bar
  - (inherited) my_custom_cell.bold
  - (inherited) .bold
  - (inherited) my_custom_cell.label
  - (inherited) .label
  - (inherited) my_custom_cell

Note that the above example is intended to illustrate the order in which the 
library parses the attribute dictionary.  It is not recommended to make examples 
that are this complicated.

### links

Links are done by using the standard HTML "\<a href=url\>" tag.  An example of
this is shown below

```swift
class MyCustomCell: UITableViewCell {
    @IBOutlet weak var label: UILabel?
    
    override func awakFromNib() {
        super.awakeFromNib()
        
        self.css(object: self.label, class: "right label", style="text-align:right;")
    }
    
    var setText(url: String) {
        self.label?.cssText = "Click <a class=\"link\" href=\"\(url)\">here</a>"
    }
}
```

Note that hyperlinks only work in UITextView (OS limitation).
