#Table of Contents
- [JotStylusManager](#wiki-JotStylusManager)
- [JotShortCut](#wiki-JotShortcut)
- [JotPalmRejectionDelegate](#wiki-PalmRejectionDelegate)
- [JotTouch](#wiki-JotTouch)
- [Detailed Documentation](#wiki-Docset)

#<a name="JotStylusManager"></a> Jot Stylus Manager
- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - 
The JotStylusManager is the main interface through which you can interact with Jot styli. The manager normalizes the interface for various version of Jots. Additionally, the JotStylusManager handles all touch events for the palmRejectionDelegate. 

###Persistence
The Jot Stylus Manager persists certain settings for your application automatically. Those settings are:
- SDK Enabled / Disabled
- Bluetooth Power On Alert Enabled / Disabled
- Palm Rejection Enabled / Disabled
- Button Shortcuts
- Writing Style
- Preferred Stylus Name

###Connection Management
The JotStylusManager has 5 different possible connection states. The current state is reflected in the connectionStatus property. When the state changes a JotStylusManagerDidChangeConnectionStatus is dispatched. The status types are represented by the [JotConnectionStatus Enum](#wiki-JotConnectionStatus)

###Palm Rejection Delegation
In order for the JotStylusManager to get access to touch events you need to register a view with the manager. Once registered all screen touch events are piped into the manager, which then will call the appropriate methods on the palmRejectionDelegate.

To register your view so that the JotTouchSDK can listen to these events, call the registerView: method on the JotStylusManager, as below:

```objective-c
[[JotStylusManager sharedInstance] registerView:yourDrawingView]
```

You can always undo this with a similar call to unregisterView:
```objective-c
[[JotStylusManager sharedInstance] unregisterView:yourDrawingView]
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
                                                        repeatRate:0.1]];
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

#<a name="PalmRejectionDelegate"></a> Palm Rejection Delegate
- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - 
When you set the palmRejectorDelegate on the manager, the manager will execute methods on the delegate when the stylus is used.

- If a Jot Touch 4 is connected and rejectMode is on, only screen touches that are determined to be the stylus are passed through to the delegate. Otherwise all screen touches are passed through these methods
- Instead of a set of UITouch objects being sent to the methods, a set of [JotTouch](#wiki-JotTouch) objects are sent.
- If your application uses its own gestures (for example a pinch to zoom), the user putting their palm on the screen to draw can cause problems. We suggest that you disable any gestures when jotSuggestsToDisableGestures is called, and to re enable them when jotSuggestsToEnableGestures is called.

#<a name="JotTouch"> </a> Jot Touch
- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - 
The methods on the palmRejectorDelegate are each called with a set of JotTouch objects.

- A JotTouch object is a proxy for a UITouch, and the UITouch can be retrieved from the JotTouch if desired.
- The locationInView and previousLocationInView methods are just like the ones in UITouch only the returned points are offset to line up with the stylus tip.

#<a name="Docset"></a> Detailed Documentation
For complete documentation on the JotTouchSDK:
 1. Download and uncompress this [docset](documentation/net.adonit.jottouchsdk.JotTouchSDK.docset.zip)
 2. Copy that docset to ~/Library/Developer/Shared/Documentation/DocSets
 3. Restart Xcode
 4. Open the 'Documentation and API Reference' window 