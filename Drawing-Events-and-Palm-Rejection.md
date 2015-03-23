Palm rejection involves filtering out any touch on the screen that isn’t coming from the stylus. In order for the SDK to accomplish that task, it needs to inspect each touch. You allow the SDK to inspect these touches by registering a view. This is typically the ‘drawing’ or ‘canvas’ view in your application. Views can be registered with the JotStylusManager as follows.

```objective-c
[[JotStylusManager sharedInstance] registerView:yourDrawingView];
```

You can always stop the SDK from inspecting touches on a view by unregistering it. This is often done if the user can switch between different drawings in your application and you are creating a new drawing view and discarding the old one. Unregistering a view is very similar to registering it.

```objective-c
[[JotStylusManager sharedInstance] unregisterView:yourDrawingView];
```

You can also use the JotStylusManager to find out if a particular view is registered at any point in time.

```objective-c
BOOL isViewRegistered = [[JotStylusManager sharedInstance] isViewRegistered:yourDrawingView];
```

Now that your view is registered with the SDK, the SDK will start reporting JotTouches to its palmRejectorDelegate. Simply set the palmRejectorDelegate to whatever object you would like to receive these JotTouch events. Typically this is your drawing view, but it could be any object in your application.

```objective-c
[[JotStylusManager sharedInstance] setPalmRejectorDelegate:yourDrawingView];
```

The palmRejectorDelegate must conform to the PalmRejectionDelegate protocol.

The jotStylusTouchBegan/Moved/Ended/Cancelled methods report JotTouches in a very similar manner to the way that iOS reports UITouches. However, JotTouches contain additional information beyond what a UITouch provides.
- Pressure - This is an indication of how hard the user was pressing the stylus against the screen of the device.
- Angle - This is the relative vertical angle between the stylus and the iOS device's screen. You can use this information to create more expressive and realistic brushes.
- Corrected Location -The location of each UITouch needs to be corrected for two different, but important reasons:
   1. Offset - The transmitter in the stylus is not located exactly at the actual tip of the stylus. As a result, the touch location reported by iOS in a UITouch will always be ‘offset’ from the actual end of the stylus. The SDK corrects for this offset and that correction is included in the location reported by each JotTouch.
   2. Wavy Line - As Apple has changed the physical construction of the iPad screen to make it thinner and thinner, our stylus overwhelms the iPads mechanism for determining if a finger is touching the screen. This results in diagonal straight lines drawn across the iPad screen to appear ‘wavy’. The SDK corrects for this waviness and that correction is included in the location reported by each JotTouch.

The jotSuggestsToEnable/DisableGestures methods allow you to temporarily suspend any gestures you may have on your drawing view while the stylus is on screen (such as zooming or panning).

Finally, to only receive JotTouches for touches that are related to the stylus. You’ll need to turn on palm rejection. You can accomplish this by using the rejectMode property of the JotStylusManager.

```objective-c
[[JotStylusManager sharedInstance] setRejectMode:YES];
```

Also consider using the [[Connection and Settings View Controller]] which can display a switch which allows the user to enable and disable palm rejection.