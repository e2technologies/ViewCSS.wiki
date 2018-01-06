```swift
[class] func cssConfig(class klass: String?, style: String?) -> ViewCSSConfig
```

The "cssConfig" method provides a way for the developer to access the config object directly from either the class or the instance that is calling "css". This is useful, for example, to get the font size in order to estimate how big a table view cell will be when subclassing UITableViewCell. This is shown below

```swift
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
```

Note that "class" and "style" must have the same value that was used in the ".css"
call for the library to make the match