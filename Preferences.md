#Preferences
Preferences were implemented to achieve much better and easier access to `NSUserDefaults`.

To use a simple Preference containing a String simply do this:
```swift
// Create the Preference
let preference = StringPreference(key: "myStringKey", defaultValue: "Shiny new String")

// To access the value of the Preference
let value = preference.value
preference.value = "New shinier String"

// To check if the Preference of the type exists
print(preference.exists)

// There is even a possibility to add a listener that will be fired when the
// Preference changes
preference.onValueChange += { [unowned self] _ in
    print("Preference value changed")
}

// To delete the Preference
preference.delete()
```

There are many types of Preferences pre-prepared and ready to use while the usage is still the same:

1. IntPreference
2. BoolPreference
3. FloatPreference
4. DoublePreference
5. ArrayPreference
6. OptionalPreference
7. StringPreference