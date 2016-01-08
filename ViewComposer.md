#ViewComposer
ViewComposer module was created to simplify configuring and adding programatically created views to their parent views.

Currently a view can be added to a parent view using two operators `=>` and `>>`.

The `=>` operator in addition to adding the view to parent also instantiates it:

```swift
let parentView: UIView = .init()
var imageView: UIImageView! // nil

imageView.image = UIImage() // this causes an error, as the imageView is nil here

// correctly instantiates the imageView and adds it to a parent
imageView => parentView

print(imageView.superview == parentView) // true
print(parentView.subviews.count) // 1

doSomeStuffWithImageView()
```

The `>>` operator does **not** instantiate the view:

```swift
class LazyExample {
    let parentView: UIView = .init()
    lazy var imageView: UIImageView = .init()
    
    func doSomeStuff() {
        imageView.image = UIImage()
    }
    
    func addSubviews() {
        imageView >> parentView
    }
}

let lazyExample: LazyExample = .init()

lazyExample.doSomeStuff() // this does not cause the error, because the imageView gets instantiated
lazyExample.addSubviews()

print(lazyExample.imageView.superview == lazyExample.parentView) // true
print(lazyExample.parentView.subviews.count) // 1
```

Addition to a superview can be also done using the `ViewComposer` class:

```swift
let parentView = UIView()

// Instantiates UIButton and adds it into the parent view
let button: UIButton = ViewComposer.compose(UIButton).addInto(parentView)
```

**More features will be added to ViewComposer soon**