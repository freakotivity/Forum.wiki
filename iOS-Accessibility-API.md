Go to: [Accessibility-on-Drag-Done-iOS-App](https://github.com/freakotivity/Drag-Done/wiki/Accessibility-on-Drag-Done-iOS-App)

###### Important words:
semantic |sɪˈmantɪk|,
adjective,
relating to meaning in language or logic.

### Recources

[Accessibility Programming Guide for iOS](https://developer.apple.com/library/ios/documentation/UserExperience/Conceptual/iPhoneAccessibility/Introduction/Introduction.html)

[WWDC Accessibility PFD by Apple](https://trello-attachments.s3.amazonaws.com/54d601f821ed12e3bc3a9902/54da64058d806bfcb64a34fc/458c63779d5afd89147e693cb4a706b3/210_accessibility_on_ios.pdf)

[Verifying App Accessibility on iOS](https://developer.apple.com/library/ios/technotes/TestingAccessibilityOfiOSApps/TestingtheAccessibilityofiOSApps/TestingtheAccessibilityofiOSApps.html#//apple_ref/doc/uid/TP40012619-CH2-SW2)

[dev apple iOS Accessibility search results](https://developer.apple.com/search/?q=accessibility&platform=iOS)

### Visual Accommodations API

`BOOL UIAccessibilityIsBoldTextEnabled();`

`BOOL UIAccessibilityIsReduceTransparencyEnabled();`

`BOOL UIAccessibilityDarkerSystemColorsEnabled();`

`BOOL UIAccessibilityIsReduceMotionEnabled();`

### Semantic Accessibility Audit

Most is built into iOS

Audit with VoiceOver:
- Can VoiceOver speak everything?
- Can VoiceOver do everything?

### VoiceOver cheat sheet

- Tap: select and speak
- Double tap: activate
- Swipe right: select and speak the next element
- Three finger swipe: scroll

### Basic Accessibility API

###### Tells a view if this element is visible to VoiceOver

`@property(nonatomic) BOOL isAccessibilityElement;`

Return YES to make a view visible to an assistive technology

Default is YES for controls and labels

###### gives the Accessibility Element a Label to be read by VoiceOver

`@property(nonatomic, copy) NSString *accessibilityLabel;`

Return a description of the view

Spoken by VoiceOver

##### Code

`view.isAccessibilityElement = YES;`

`view.accessibilityLabel = @"Profile photo";`

### Accessibility Actions

`- (BOOL)accessibilityActivate;`

Provide a default action for views requiring a specific gesture

### Accessibility Notifications

Notify assistive technology of a change

`UIAccessibilityLayoutChangedNotification`

`UIAccessibilityPostNotification(UIAccessibilityLayoutChangedNotification, nil);`


***

###### Accessibility in iOS
https://developer.apple.com/videos/wwdc/2014/ 

[back to top](https://github.com/freakotivity/Forum/wiki/iOS-Accessibility-API)