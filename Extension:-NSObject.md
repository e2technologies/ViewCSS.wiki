## Method: .css

```swift
func css(object: Any?, class klass: String?, custom: ((ViewCSSConfig) -> Void)?=nil)
```

The library extends "NSObject" to provide "css" helper methods that can
be called.  The methods provide the developer a means to apply CSS to an 
object.

The properties for this method are as follows

  - object: Any? - The object that the CSS is being applied to.  If ommited,
    it will default to the object that called "css"
  - class: String? - A list of classes for the object.  This is similar to the
    "class" tag used in standard HTML/CSS
  - style: String? - A string of additional elements.  This is similar to the
    "style" tag used in standard HTML/CSS

The library searches for properties in the following order.  It will
keep the first value that it sees for a property

  - "style" values
  - "class" values - for each class (separated by a " ")
      - <class_name>.class
      - .class
  - class_name

Where the class_name is the name of the class that called the ".css" method.
For example

```swift
class MyController: UIViewController {
	@IBOutlet weak var label1: UILabel?
	
	func viewDidLoad() [
	    super.viewDidLoad()
	    self.css(object: self.label1, class: "bold label")
	}
}
```

will search for the following dictionaries

  - my_controller.bold
  - .bold
  - my_controller.label1
  - .label1
  - my_controller

Note there is an important distinction on how the ".css" method is called.
Using the above example, class_name = "my_controller".  We can also call
".css" directly from the "label1" object, but this will change the names of
the dictionaries that the library searches for.  For example

```swift
class MyController: UIViewController {
	@IBOutlet weak var label1: UILabel?
	
	func viewDidLoad() [
	    super.viewDidLoad()
	    self.label1.css(class: "bold label")
	}
}
```

will search for the following dictionaries

  - ui_label.bold
  - .bold
  - ui_label.label1
  - .label1
  - ui_label

This behavior may be desireable.  It depends on the application.

In cases where an element is subclassed, for example like "UIButton", you
may want to do the following

```swift
class MyButton: UIButton {
	
	override func awakeFromNib() {
	    super.awakeFromNib()
	    
	    self.css()
	}
	
}
```
This will search for the following dictionaries

  - my_button

## Method: cssConfig

```swift
[class] func cssConfig(class klass: String?, style: String?) -> ViewCSSConfig
```

The "cssConfig" method provides a way for the developer to access the config 
object directly from either the class or the instance that is calling "css". 
This is useful, for example, to get the font size in order to estimate how big 
a table view cell will be when subclassing UITableViewCell. This is shown below

class MyCustomCell: UITableViewCell {
    @IBOutlet weak var label: UILabel?
    
    override func awakFromNib() {
        super.awakeFromNib()
        
        self.css(object: self.label, class: "label")
    }
    
    class var cellHeight: CGFloat {
        let config = self.cssConfig(class: "label") // Note that "self" is "MyCustomCell"
        if let font = config.font?.getFont() {
            // Estimate the height of the cell based on the font size
        }
    }
}

Note that "class" and "style" must have the same value that was used in the ".css" 
call for the library to make the match

## Property: cssScale

```swift
get var cssScale: CGFloat 
```

This property return the scale factor that is currently being used.  This is derived
based on the user's custom size settings.