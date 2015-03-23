There are six different writing styles available.

```objective-c
typedef NS_ENUM(NSUInteger, JotWritingStyle) {
    JotWritingStyleRightHorizontal = 2,
    JotWritingStyleRightAverage = 1,
    JotWritingStyleRightVertical = 0,
    JotWritingStyleLeftHorizontal = 5,
    JotWritingStyleLeftAverage = 4,
    JotWritingStyleLeftVertical = 3,
};
```

These writing styles map to different ways that different users may physically hold the stylus as they draw or write. You can always get or set the current writing style by using the writingStyle property on the JotStylusManager.

```objective-c
[[JotStylusManager sharedInstance] writingStyle];
```

This property defaults to _JotWritingStyleRightAverage_.

Also consider using the [[Writing Style View Controller]] which allows the user to select their preferred writing style.