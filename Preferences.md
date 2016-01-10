#Preferences
Preferences were implemented to achieve much easier access to `NSUserDefaults` with the possibility to add a listener that will fire on Preference's value changed.

Create a String Preference using the initializer (the `defaultValue` parameter is not required):
```swift
let preference = StringPreference(key: "stringKey", defaultValue: "Shiny new String")
let defaultPreference = StringPreference(key: "defaultPref") // defaultValue == ""
```

The Preference is not written into `NSUserDefaults` database until you assign something to its `value` property:

```swift
let preference = StringPreference(key: "stringKey", defaultValue: "Shiny new String")
preference.value = "New shinier String" // the Preference is now stored in the NSUserDefaults database

// To check if the Preference of the type exists
print(preference.exists)
```

To add a listener to the Property, use the [Event](https://github.com/SwiftKit/SwiftKit/wiki/Events) API:

```swift
preference.onValueChange += { [unowned self] _ in
    print("Preference value changed")
}
```

The Property can be also deleted:

```swift
preference.delete()
```

##Types of Preferences:

| Class | defaultValue |
| ----- | ------------ |
| IntPreference | 0 |
| BoolPreference | false |
| FloatPreference | 0 |
| DoublePreference | 0 |
| ArrayPreference | [] |
| OptionalPreference | nil |
| StringPreference | "" |
| DictionaryPreference | WIP |
| RawRepresentablePreference | WIP |