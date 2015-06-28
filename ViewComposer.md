#ViewComposer
ViewComposer module was created to simplify configuring and adding programatically created views to their parent views.

Currently only adding view to a parent view is supported. It can be done using operator `=>` or using the `ViewComposer` class.

```swift
let parentView = UIView()

// Instantiates UIButton and adds it into the parent view
let button: UIButton => parentView
```

```swift
let parentView = UIView()

// Instantiates UIButton and adds it into the parent view
let button: UIButton = ViewComposer.compose(UIButton).addInto(parentView)
```

**More features will be added to ViewComposer soon**