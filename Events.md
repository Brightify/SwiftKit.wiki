# Events
Events module is designed to provide easy to use closure based listeners for custom classes and for some very common UI elements.

**When using closures you need to use `[unowned self]` to avoid memory leaks because of strong references**

## Custom classes
Whedn defining Events in custom classes, first there is created a constant field action of type Event, where the first generic parameter is the class and the second is type of the data passed through the Event. Then in another class a closure is registered to the `action` using operator `+=` or using `registerClosure`. The code in the closure is called when `fire` is called.
```swift
import SwitKit
public class A {
    
    // Define an Event
    public let action = Event<A, Void>()

    // Called from logic of the class
    func onActionShouldBeFired() {
        action.fire(self, Void())
    }
}

public class B {
    
    init() {
        super.init()
        let aClass = A()
        aClass.action += { [unowned self] _ in
            print("Action was fired.")
        }
    }
}
```

###Passing data through Events
When passing data through Events, the second generic parameter is used to specify type of the data. In the fire method the data are passed and in the closure registered in class B the data are retained using data.input (data is of type EventData).
```swift
import SwitKit

public class A {
    
    private var numberOfFires = 0
    
    // Define an Event
    public let action = Event<A, Int>()

    // Called from logic of the class
    func onActionShouldBeFired() {
        numberOfFires++
        action.fire(self, numberOfFires)
    }
}

public class B {
    
    init() {
        super.init()
        let aClass = A()
        aClass.action += { [unowned self] data in
            print("Action was fired \(data.input) times.")
        }
    }
}
```
##Clearing listeners from the Event
To clean listeners from the Event simply use `action.clearListeners()`

##Using Events with UIControl
You can use Events in every class that extends UIControl using fields named according to actions available in standard selectors, for example `valueChanged` or `touchUpInside`. These fields are of type `Event<UIControl, UIEvent>`.

For example to add listener to `UIButton` you can use:
```swift
let button = UIButton()
button.touchUpInside += {[unowned self] _ in
    print("Button touched up inside")
}
```

##Using Events with UIBarButtonItems
You can use Events with UIBarButtonItems using one of the pre-prepared constructors.

For example to create UIBarButtonItem with text you can use:
```swift
navigationItem.leftBarButtonItem = UIBarButtonItem(title: "Cancel", style: .Plain) {[unowned self] _ in
            print("UIBarButtonItem clicked")
        }
```