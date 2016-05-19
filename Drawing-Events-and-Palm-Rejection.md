

Palm rejection involves filtering out any touch on the screen that isn’t coming from the stylus. In order for the SDK to accomplish that task, it needs to inspect each touch at the `sendEvent` level. Once we have identified a stylus on screen we send our own `JotStroke` events via the `JotStrokeDelegate`.

Step 1: **Sending Events**  
Step 2: **Hook up Stylus Events**  

## Sending Events

The first integration point is to make sure events are being delivered to the new `AdonitTouchTypeIdentifier` engine, which is used to detect stylus as early in the event delivery flow as possible. The easiest way to do this is to subclass `JotDrawingApplication`, which includes built-in support for this event delivery. In your `main.m`, replace the normal call to `UIApplicationMain` with:

```
#import <AdonitSDK/AdonitSDK.h>

int main(int argc, char *argv[])
{
	@autoreleasepool {
		return UIApplicationMain(argc, argv, NSStringFromClass([JotDrawingApplication class]), NSStringFromClass([AppDelegate class]));
	}
}
```
If you do not want to subclass `JotDrawingApplication`, you can implement your own event delivery in your own `UIApplication` subclass by overriding the `sendEvent` method. Below is the code used in `JotDrawingApplication`.

```
#import "JotDrawingApplication.h"
#import "AdonitTouchTypeIdentifier.h"
#import "JotStylusManager.h"

@interface JotDrawingApplication ()

@property (nonatomic) AdonitTouchTypeIdentifier *touchTypeIdentifier;

@end

@implementation JotDrawingApplication

- (AdonitTouchTypeIdentifier *)touchTypeIdentifier
{
	if (!_touchTypeIdentifier) {
		_touchTypeIdentifier = [JotStylusManager sharedInstance].touchTypeIdentifier;
	}

	return _touchTypeIdentifier;
}

- (void)sendEvent:(UIEvent *)event
{
	[self.touchTypeIdentifier classifyAdonitDeviceIdentificationForEvent:event];
	[super sendEvent:event];
}

@end
```
The critical code is to make sure you call `classifyAdonitDeviceIdentificationForEvent:` before `super`'s `sendEvent:`.

## Hookup Stylus Events

`[[JotStylusManager sharedInstance] enable];`

Most of the stylus integration from this point on is similar to 2.7 of our SDK, but we have changed some names to more closely reflect the purpose and function of our SDK.

`JotPalmRejectionDelegate` ->                                 `jotStrokeDelegate`  
`[JotStylusManager sharedInstance].palmRejectorDelegate` ->   `[JotStylusManager sharedInstance].jotStrokeDelegate`  
`JotTouch` object ->                                          `JotStroke` object  

Similar to the renaming to `JotStroke` Objects and a `JotStrokeDelegate`, the delegate events with stylus information have also been renamed.

`jotStylusTouchBegan:` ->                                     `jotStylusStrokeBegan:`  
`jotStylusTouchMoved:` ->                                     `jotStylusStrokeMoved:`  
`jotStylusTouchEnded:` ->                                     `jotStylusStrokeEnded:`  
`jotStylusTouchCancelled:` ->                                 `jotStylusStrokeCancelled:`  

Also note, that these stylus events now directly provide the stroke object, instead of embedding them within an `NSSet` object.

`- (void)jotStylusStrokeBegan:(nonnull JotStroke *)stylusStroke;`  
`- (void)jotStylusStrokeMoved:(nonnull JotStroke *)stylusStroke;`  
`- (void)jotStylusStrokeEnded:(nonnull JotStroke *)stylusStroke;`  
`- (void)jotStylusStrokeCancelled:(nonnull JotStroke *)stylusStroke;`  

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