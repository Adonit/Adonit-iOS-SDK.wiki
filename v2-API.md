**NOTE: iOS 7.0 is the target for the Jot Touch SDK.**

- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - 
#Table of Contents
_Jot Stylus Manager:_

- [Overview](#wiki-JotStylusManager)
- [Methods](#wiki-JotStylusManagerMethods)
- [Properties](#wiki-JotStylusManagerProperties)

_Jot Constants:_

- [Enums](#wiki-JotConstantsEnums)
- [Macro Constants](#wiki-JotPalmRejectionMacroConstants)
- [Macro Notification Names](#wiki-JotPalmRejectionMacroNotificationNames)

_Jot Short Cut:_

- [Overview](#wiki-JotShortcut)
- [Methods](#wiki-JotShortcutMethods)
- [Properties](#wiki-JotShortcutProperties)

_Palm Rejection Delegate:_

- [Overview](#wiki-PalmRejectionDelegate)
- [Delegate Methods](#wiki-PalmRejectionDelegateMethods)

_Jot Touch:_

- [Overview](#wiki-JotTouch)
- [Methods](#wiki-JotTouchMethods)
- [Properties](#wiki-JotTouchProperties)



#<a name="JotStylusManager"></a> Jot Stylus Manager
- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - 
The JotStylusManager is a singleton class that is the main interface through which you interact with the Jot pens. The manager normalizes the interface for various version of Jots.

- The Jot Touch 4 connects directly to the running application. This version will support palm rejection and also exposes battery level information.

Additionally, the JotStylusManager handels all screen events for the palmRejectionDelegate. 


###Persistance
The Jot Stylus Manager persists certain settings for your application automatically and will share some settings between different apps that integrate the SDK. 

Persisted for your app:
- Palm Rejection Enabled
- Button 1 shortcut
- Button 2 shortcut
- Palm Rejection Orientation
- Preferred Stylus Type
- Preferred Stylus Name

###Connection Management
The Jot Connection Manager has 5 different connection states that it can be in. This state is stored in the connectionStatus property. When the state changes a notification is dispatched. A macro is defined in the JotStylusManager that you can use to listen for this notification. The status types are represented by the [JotConnectionStatus Enum](#wiki-JotConnectionStatus)

###Preferred Stylus
The manager has 3 different types for preferred stylus. This state is stored in the preferredStylusType property. The types are represented by the [JotPreferredStylusType Enum](#wiki-JotPreferredStylusType).


###Palm Rejection Delgation
In order for the manager to get access to the screen touch events you need to register a view with the manager. Once registered all screen touch events are piped into the manager, which then will call the appropriate methods on the palmRejectionDelegate.

To register your view so that the JotTouchSDK can listen to these events, call the registerView: method on the JotStylusManager, as below:

```objective-c
[[JotStylusManager sharedInstance] registerView:yourDrawingView]
```

You can always undo this with a similar call to unregisterView:
```objective-c
[[JotStylusManager sharedInstance] unregisterView:yourDrawingView]
```

##<a name="JotStylusManagerMethods"></a> Methods - _JotStylusManager_


```objective-c
+(JotStylusManager *)sharedInstance
// Used to get the singleton instance of the manager.
```
```objective-c
-(void)registerView:(UIView*)view
/* Sets up the manager to receive incoming touch events from the view. These touch 
   events can then be used to drive palm rejection.*/
-(void)unregisterView:(UIView*)view
/* The manager will no ignore all touch events that are sent to this view.*/
```
```objective-c
-(void)touchesBegan:(NSSet *)touches
-(void)touchesMoved:(NSSet *)touches
-(void)touchesEnded:(NSSet *)touches
-(void)touchesCancelled:(NSSet *)touches
 // Internal Use only
```
```objective-c
-(void)addShortcutOption:(JotShortcut *)shortcut
// Adds a shortcut to the shortcut array
```
```objective-c
-(void)addShortcutOptionButton1Default:(JotShortcut *)shortcut
// Adds a shortcut to the shortcut array but also sets it as the default for button1
```

```objective-c
-(void)addShortcutOptionButton2Default:(JotShortcut *)shortcut
// Adds a shortcut to the shortcut array but also sets it as the default for button2
```
```objective-c
-(uint)getPressure
/* This will return the pressure of the current connected stylus or will return the 
   unconnectedPressure if there is no stylus connected. */
```
```objective-c
-(BOOL)isStylusConnected
// Tells you whether or not there is a connected stylus.
```

```objective-c
-(void)forgetAndTurnOffStylus
/* This will disconnect from the current stylus and go back into scanning mode, 
   clearing out the preferred stylus.
   - If connected to a Jot Touch 4 this will turn off the stylus
   - If connected to a Jot Touch the manager will wait 5 seconds to connect to another Jot Touch */
```
```objective-c
-(void)launchHelp
/* This will send the user to a help page in the iOS browser, the page will be 
   dependent on the current state of the connection and preferred stylus type. */
```

##<a name="JotStylusManagerProperties"/> </a>Properties - _JotStylusManager_


```objective-c
(readonly) NSString *SDKVersion
// The current SDK version
```

```objective-c
(readonly) NSString *SDKBuildVersion
// The current build number of the SDK version
```

```objective-c
(readwrite) BOOL enabled
// Whether the manager is on or off 
```

```objective-c
(readonly) JotConnectionStatus connectionStatus
// Current connection status
```

```objective-c
(readonly) JotPreferredStylusType preferredStylusType
// Current preferred stylus type [*Deprecated*].
```

```objective-c
(readonly) BOOL isStylusDown
// Quick check if the stylus is currently on screen
```

```objective-c
(readwrite) uint unconnectedPressure
// When no stylus is connected, the pressure will be set to whatever value this is. Defaults to 0.
```

```objective-c
(readwrite) CGFloat palmDetectionTouchDelay
// Delay used to tune re-enabling gestures through palm rjection Delegate jotSuggestsToEnableGestures when a stylus is lifted from the screen, defaults to 1 second.
```

```objective-c
(readwrite) CGFloat palmDetectionTouchDelayNoPressure
// Delay used to tune re-enabling gestures through palm rjection Delegate jotSuggestsToEnableGestures when a stylus is not reporting any pressure (overrides palmDetectionTouchDelay), defaults to 0.25 seconds.
```

```objective-c
(readonly) NSArray *shortcuts
// Array of the shortcuts registered with the manager
```

```objective-c
(readwrite) JotShortcut *button1Shortcut
// The current shortcut set to fire when button 1 is pressed.
```

```objective-c
(readwrite) JotShortcut *button2Shortcut
// The current shortcut set to fire when button 2 is pressed.
```

```objective-c
(readwrite) id<JotPalmRejectionDelegate> palmRejectorDelegate
// Delegate for the palm rejection methods to be called on
```

```objective-c
(readwrite) JotWritingStyle writingStyle
// Property to set the user's writing style setup
```

```objective-c
(readwrite) BOOL rejectMode
// Whether or not the manager will be in palm rejection mode when connected to a Jot Touch 4
```

```objective-c
(readwrite) JotPalmRejectionOrientation palmRejectionOrientation
// Current palm rejection orientation, left or right handed.
```

```objective-c
(readonly) uint batteryLevel
// Current battery level, returns the following: 10,20,40,60,80,100
```

##<a name="JotConstantsEnums"></a> Enums - _JotConstants_



###<a name="JotConnectionStatus"> </a>JotConnectionStatus

``` objective-c
JotConnectionStatusOff
// The manager is disabled.
```
``` objective-c
JotConnectionStatusScanning
/* There is no preferred stylus and the manager is scanning for any stylus in range.
   Note: In this state only, Jot Touch 4's must be within three feet of the iPad to connect */
```
``` objective-c
JotConnectionStatusPairing
/*There are multiple styluses connected and the manager is waiting to identify the proper 
   stylus to use. The manager waits until one of the stylus tips is depressed (the user draws) 
   at which point that stylus becomes preferred and the manager moves to the connected state */
```
``` objective-c
JotConnectionStatusConnected
// The manager is connected to a stylus
```

``` objective-c
JotConnectionStatusDisconnected
/* The manager has no connected stylus, but has a preferred stylus set and it is looking 
   only to connect with that particular stylus. */
```
###<a name="JotPreferredStylusType"> </a> JotPreferredStylusType
```objective-c
JotPreferredStylusBT21
// The preferred stylus is a Jot Touch
```

```objective-c
JotPreferredStylusBT40
// The preferred stylus is a Jot Touch 4
```

```objective-c
JotNoPreferredStylus
// There is no preferred stylus
```

###<a name="JotPalmRejectionOrientation"> </a> JotPalmRejectionOrientation [_Deprecated_]

```objective-c
JotPalmRejectionLeftHanded
// The palm rejection mode is for left handed users.
```
```objective-c
JotPalmRejectionRightHanded
// The palm rejection mode is for right handed users.
```

###<a name="JotWritingStyle"> </a> JotWritingStyle

```objective-c
JotWritingStyleRightUp
// Palm reject right hand, from upper right side
```

```objective-c
JotWritingStyleRightMiddle
// Palm reject right hand, from middle of the side
```

```objective-c
JotWritingStyleRightDown
// Palm reject right hand, from lower right side
```

```objective-c
JotWritingStyleLeftUp
// Palm reject left hand, from upper left side
```

```objective-c
JotWritingStyleLeftMiddle
// Palm reject left hand, from middle of side
```

```objective-c
JotWritingStyleLeftDown
// Palm reject left hand, from lower left side
```


##<a name="JotPalmRejectionMacroConstants"> </a>Macro Constants - _JotConstants_

```objective-c
JOT_MIN_PRESSURE
//  The minimum value that comes out for the stylus pressure, currently 0
```
```objective-c
JOT_MAX_PRESSURE
// The maximum value that comes out for the stylus pressure, currently 2047
```

##<a name="JotPalmRejectionMacroNotificationNames"></a> Macro Notification Names - _JotConstants_


```objective-c
JotStylusManagerDidChangeConnectionStatus
// A notication name that is broadcast when the connection status changes
```
```objective-c
jotStylusButton1Down
// A notification name that is broadcast when button 1 is pressed down
```

```objective-c
jotStylusButton1Up
// A notification name that is broadcast when button 1 is released
```

```objective-c
jotStylusButton2Down
// A notification name that is broadcast when the button 2 is pressed down
```

```objective-c
jotStylusButton2Up
// A notification name that is broadcast when button 2 is released
```


#<a name="JotShortcut"></a> Jot Shortcut
- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - 
When shortcuts are created and they are added to the array of shortcut options in the manager. Each shortcut is setup with a description, key, target and selector.

``` objective-c
[[JotStylusManager sharedInstance] addShortcutOptionButton1Default: [[JotShortcut alloc]
                                          initWithDescriptiveText:@"Undo"
                                 			       key:@"undo"
                                                            target:self 
                                                          selector:@selector(undo)]];  
```
                                  
- The description is the name that will be presented to the user. 
- The key needs to be unique and is used to persist the shortcuts the user selected between sessions
- The target and selector are used to point to the method that will be fired when the shortcut button is pressed

By default the shortcut method is fired when the user presses the button. Optionally you can setup the shortcut to be fired repeatedly while the button is depressed by setting the repeate rate property. 

```objective-c
[[JotStylusManager sharedInstance] addShortcutOptionButton1Default: [[JotShortcut alloc]
                                          initWithDescriptiveText:@"Undo"
                                                               key:@"undo"
                                                            target:self 
                                                          selector:@selector(undo)
                                                        repeatRate:100]];
```

To prevent accidental firings the shortcut buttons by default won't fire while the tip of the stylus is depressed. If you create a shortcut that is designed to be fired while drawing you can use the usableWithStylusDepressed property to allow this.

``` objective-c
[[JotStylusManager sharedInstance] addShortcutOptionButton1Default: [[JotShortcut alloc]
                                          initWithDescriptiveText:@"Undo"
                                                               key:@"Undo"
					                key target:self 
					                  selector:@selector(undo)
                                        usableWithStylusDepressed:YES]];
```

##<a name="JotShortcutMethods"/> </a>Methods - _JotShortcut_

```objective-c
-(id)initWithDescriptiveText:(NSString *)DescriptiveText 
			  key:(NSString *)key
	               target:(id)target 
    	             selector:(SEL)selector
```

```objective-c
-(id)initWithDescriptiveText:(NSString *)DescriptiveText 
		          key:(NSString *)key
		       target:(id)target 
    		     selector:(SEL)selector 
		   repeatRate:(NSTimeInterval)repeatRate
```

```objective-c
-(id)initWithDescriptiveText:(NSString *)DescriptiveText 
 			  key:(NSString *)key
		       target:(id)target 
		     selector:(SEL)selector 
    usableWithStylusDepressed:(BOOL)usableWhenStylusDepressed
```

```objective-c
-(id)initWithDescriptiveText:(NSString *)DescriptiveText 
			  key:(NSString *)key
		       target:(id)target 
		     selector:(SEL)selector 
		   repeatRate:(NSTimeInterval)repeatRate 
    usableWithStylusDepressed:(BOOL)usableWhenStylusDepressed
```

```objective-c
-(void)start
// When a shortcut is setup as a button shortcut, this method is fired when the user presses the button.
// If you choose to extend JotShortcut, overriding this method will let you intercept the button press.
```

```objective-c
-(void)stop
// When a shortcut is setup as a button shortcut, this method is fired when the user releases the button.
// If you choose to extend JotShortcut, overriding this method will let you intercept the button release.
```



```objective-c
(readwrite) SEL selector
// Selector that is called on the target
```

```objective-c
(readwrite) id target
// Target that the selector is called on
```

```objective-c
(readwrite) BOOL repeat
// Whether or not the shortcut will be repeatedly called while depressed
```

##<a name="JotShortcutProperties"/> </a>Properties - _JotShortcut_

```objective-c
(readwrite) NSString *descriptiveText
// Description for the shortcut that the user will see in the shortcut button UI
```
```objective-c
(readwrite) NSString *key
// Unique key that is used for persisting the selected shortcuts between sessions
```

```objective-c
(readwrite) SEL selector
// Selector that is called on the target
```

```objective-c
(readwrite) id target
// Target that the selector is called on
```

```objective-c
(readwrite) BOOL repeat
// Whether or not the shortcut will be repeatedly called while depressed
```

```objective-c
(readwrite) NSTimeInterval repeatRate
// The interval between repeated calls
```
```objective-c
(readwrite) BOOL usableWhenStylusDepressed
// Whether or not the shortcut can be fired while the stylus tip is depressed
```


#<a name="PalmRejectionDelegate"></a> Palm Rejection Delegate
- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - 
When you set the palmRejectorDelegate on the manager, the manager will execute methods on the delegate when the stylus is used.

- If a Jot Touch 4 is connected and rejectMode is on, only screen touches that are determined to be the stylus are passed through to the delegate. Otherwise all screen touches are passed through these methods
- Instead of a set of UITouch objects being sent to the methods, a set of [JotTouch](#wiki-JotTouch) objects are sent.
- If your application uses its own gestures (for example a pinch to zoom), the user putting their palm on the screen to draw can cause problems. We suggest that you disable any gestures when jotSuggestsToDisableGestures is called, and to re enable them when jotSuggestsToEnableGestures is called.

##<a name="PalmRejectionDelegateMethods"/> </a>Delegate Methods - _PalmRejection_

```objective-c
-(void)jotStylusTouchBegan:(NSSet *) touches
// A stylus touch began
```

```objective-c
-(void)jotStylusTouchMoved:(NSSet *) touches
// A stylus touch moved
```

```objective-c
-(void)jotStylusTouchEnded:(NSSet *) touches
// A stylus touch ended
```

```objective-c
-(void)jotStylusTouchCancelled:(NSSet *) touches
// A stylus touch was cancelled
```

```objective-c
-(void)jotSuggestsToDisableGestures
// Suggestion to disable any gestures on the View
```

```objective-c
-(void)jotSuggestsToEnableGestures
// Suggestion to enable any gestures on the View
```

#<a name="JotTouch"> </a> Jot Touch
- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - 
The methods on the palmRejectorDelegate are each called with a set of JotTouch objects.

- A JotTouch object is a proxy for a UITouch, and the UITouch can be retrieved from the JotTouch if desired.
- The locationInView and previousLocationInView methods are just like the ones in UITouch only the returned points are offset to line up with the stylus tip.

##<a name="JotTouchMethods"/> </a>Methods - _JotTouch_
``` objective-c
+(JotTouch *)jotTouchFor:(UITouch *)touch
// If you need to get the JotTouch for a specific UITouch you may use this method
```

``` objective-c
-(CGPoint)locationInView:(UIView *)view
// Returns the touch location relative to the particular view
```

``` objective-c
-(CGPoint)previousLocationInView:(UIView *)view
// Return the touch's previous location relative to the particular view
```

``` objective-c
-(id)initWithTouch:(UITouch *)touch
// Internal Use only
```
``` objective-c
-(void)syncToTouchWithPressure:(uint)pressure
// Internal use only
```
##<a name="JotTouchProperties"/> </a>Properties - _JotTouch_

```objective-c
(readonly) UITouch* touch
// The UITouch object that the JotTouch was created from
```

```objective-c
(readwrite) uint pressure
// The pressure of the stylus
```

```objective-c
(readwrite) CGPoint windowPosition
// Internal use only
```

```objective-c
(readwrite) CGPoint previousWindowPosition
// Internal use only
```

```objective-c
(readwrite) NSTimeInterval timestamp
// The moment the touch event happened 
```
```objective-c
(readwrite) BOOL fromQueue
// Internal use only. For Debugging purposes
```

```objective-c
(readwrite) BOOL fromQuickPickup
// Internal use only. For Debugging purposes
```