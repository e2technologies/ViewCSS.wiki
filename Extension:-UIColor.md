## Constructor: UIColor?(name: String)

```swift
init?(name: String)
```

This constructor will create a UIColor object using any of the supported CSS 
color names, like "lightblue" or "yellowgreen"

## Constructor: UIColor?(css: String)

```swift
init?(css: String)
```

This constructor will create a UIColor object using any of the supported CSS
color methods, such as ```rgb(red, green, blue, [alpha])```.  This adds some 
interesting capabilities.  For example, you can make your applications primary
color be defined in the CSS dictionary.  For example

```swift
// ... In your CSS dictionary
let css: [String, Any] = [
    ":root" : [
        "--primary-color", "#456789FF"
    ]
]

// Somewhere else...
extension UIColor {
    class var primary: UIColor {
        return UIColor(css: "var(--primary-color") ?? UIColor.black
    }
}
```