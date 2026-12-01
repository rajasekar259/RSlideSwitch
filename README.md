**How to use?**

import RSlideSwitch

Toggle(isOn: $isOn) {
    Text("Slide to run")
}.toggleStyle(SlideSwitchToggleStyle())
.frame(width: 200, height: 40)

The track and arrow are orange by default. Pass `tint` to change them:

```swift
Toggle(isOn: $isOn) {
    Text("Slide to run")
}.toggleStyle(SlideSwitchToggleStyle(tint: .teal))
```

https://github.com/user-attachments/assets/82045a71-4c73-4803-867a-8e79f87e7583

