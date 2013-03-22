**_This Page is in progress and will be updated periodically over the next week. 
If you have any questions please submit an issue to the project with the label "Question"._**
- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - 
#Table of Contents
- [Jot Stylus Manager](#wiki-JotStylusManager)
- [Jot Shortcut](#wiki-JotShortcut)
- [Jot Touch](#wiki-JotTouch)
- [Palm Rejection Delegate](#wiki-PalmRejectionDelegate)

#<a name="JotStylusManager"/> Jot Stylus Manager
- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - 
##Jot Stylus Manager Overview
The JotStylusManager is a singleton class that is the main interface through which you interact with the Jot Styluses. The manager normalizes the interface for various version of Jot Touch.

- The Jot Touch (which is the BT2.1 version), has to connect through the Bluetooth headset audio channel. This version does not support palm rejection.
- The Jot Touch 4 (which is the BT4 version), connects directly to the running application. This version will support palm rejection and also exposes battery level information.

Additionally, the manager will persist certain settings for your application automatically. It will also share some settings between different apps that integrate the SDK. 

Persisted for your app

- Palm Rejection Enabled
- Button 1 shortcut
- Button 2 shortcut

Shared between all apps implementing the SDK

- Palm Rejection Orientation
- Preferred Stylus Type
- Preferred Stylus (if Jot Touch 4)

The manager has 5 different connection states that it can be in. This state is stored in the connectionStatus property. When the state changes a notification is dispatched, a macro is defined in the JotStylusManager that you can use to listen for this notification.
The status types are represented by the JotConnectionStatus enums:

###JotConnectionStatusOff
The manager is only in this state when it is not enabled.

###JotConnectionStatusDisconnected
This state means that we have a preferred stylus, but that stylus is not currently connected. If the preferred stylus was a Jot Touch, then we are only looking to connect to a Jot Touch. If the preferred stylus was a Jot Touch 4 then we are only scanning for that particular Jot Touch 4.

###JotConnectionStatusScanning
This state means that we have no preferred stylus and that we are looking to connect to any stylus available. With Jot Touch 4's, the stylus has to be within a particlar distance to the iPad, this is so that we don't connect to someone elses Jot Touch 4.

###JotConnectionStatusConnected
There are two possibilities for this state:

- We have a preferred stylus, and we are connected to it
- We were in scanning mode and we found a stylus, but we are still scanning for others. In this mode once the tip of the stylus is engaged that stylus becomes the preferred stylus.

###JotConnectionStatusPairing
If we are in the connected state and still scanning, if another stylus connects we move into this pairing state. In the pairing state we wait until one of the connected stylus tips is depressed, at that point that stylus becomes preferred and we move to the connected state.

The manager has 3 different types for preferred stylus. This state is stored in the preferredStylusType property. The types are represented by the JotPreferredStylusType enums

####JotPreferredStylusBT21

- The preferred stylus is a Jot Touch

####JotPreferredStylusBT40

- The preferred stylus is a Jot Touch 4

####JotNoPreferredStylus

- There is no preferred stylus

In order for the manager to get access to the screen touch events you need to register a view with the manager. Once registered all screen touch events are piped into the manager, which then will call the appropriate methods on the palmRejectionDelegate.

##<a name="JotStylusManagerEnums"/>Jot Stylus Manager Enums

###JotPalmRejectionOrientation
```objectivec		
JotPalmRejectionLeftHanded
```
The palm rejection mode is for left handed users.

```objectivec
JotPalmRejectionRightHanded
```
The palm rejection mode is for right handed users.

###JotConnectionStatus
```objectivec
JotConnectionStatusOff
```
The manager is disabled

```objectivec
JotConnectionStatusScanning
```
The manager is not connected to any stylus and there is no preferred stylus

```objectivec
JotConnectionStatusPairing
```
There are multiple styluses connected and the manager is waiting for the tips of one of the styluses to be depressed

```objectivec
JotConnectionStatusConnected
```
The manager is connected to a stylus

```objectivec
JotConnectionStatusDisconnected
```
The manager has no connected stylus, but has a preferred stylus set and it is looking only to connect with that particular stylus.


###JotPreferredStylusType
```objectivec
JotPreferredStylusBT21
JotPreferredStylusBT40
JotNoPreferredStylus
```

##<a name="JotStylusManagerMacroConstants"/>Jot Stylus Manager Macro Constants

```objectivec
JOT_MIN_PRESSURE
```
The minimum value that comes out for the stylus pressure, currently 0

```objectivec
JOT_MAX_PRESSURE
```
The maximum value that comes out for the stylus pressure, currently 2047
	
###Jot Stylus Manager Macro Notification Names

```objectivec
JotStylusManagerDidChangeConnectionStatus
```
A notication name that is broadcast when the connection status changes

```objectivec
JotStylusManagerDidChangeBatteryLevel
```
A notification name that is broadcast when the battery level changes



##<a name="JotStylusManagerMethods"/>Jot Stylus Manager Methods

```objectivec
+(JotStylusManager *)sharedInstance
```
Used to get the singleton instance of the manager.




```objectivec
-(void)registerView:(UIView*)view
```
Sets up the manager to receive incoming touch events from the view. These touch events can then be used to drive palm rejection.




```objectivec
-(void)touchesBegan:(NSSet *)touches
-(void)touchesMoved:(NSSet *)touches
-(void)touchesEnded:(NSSet *)touches
-(void)touchesCancelled:(NSSet *)touches
```
Internal Use only




```objectivec	
-(void)addShortcutOption:(JotShortcut *)shortcut
```
Adds a shortcut to the shortcut array

```objectivec
-(void)addShortcutOptionButton1Default:(JotShortcut *)shortcut
```
Adds a shortcut to the shortcut array but also sets it as the default for button1

```objectivec
-(void)addShortcutOptionButton2Default:(JotShortcut *)shortcut
```
Adds a shortcut to the shortcut array but also sets it as the default for button2




```objectivec		
-(uint)getPressure
```
This will return the pressure of the current connected stylus or will return the unconnectedPressure if there is no stylus connected.




```objectivec
-(BOOL)isStylusConnected
```
Tells you whether or not there is a connected stylus.



```objectivec
-(void)forgetAndTurnOffStylus
```
This will disconnect from the current stylus and go back into scanning mode, clearing out the preferred stylus.

- If connected to a Jot Touch 4 this will turn off the stylus
- If connected to a Jot Touch the manager will wait 5 seconds to connect to another Jot Touch





```objectivec
-(void)launchHelp
```
This will send the user to a help page in the iOS browser, the page will be dependant on the current state of the connection and preferred stylus type.

##<a name="JotStylusManagerProperties"/>Jot Stylus Manager Properties

```objectivec
(readonly) NSString *SDKVersion
```
The current SDK version



```objectivec
(readwrite) BOOL enabled
```
Whether the manager is on or off 

```objectivec
(readonly) JotConnectionStatus connectionStatus
```
Current connection status

```objectivec
(readonly) JotPreferredStylusType preferredStylusType
```
Current preferred stylus type.



```objectivec
(readwrite) uint unconnectedPressure
```
When no stylus is connected, the pressure will be set to whatever value this is. Defaults to 0.




```objectivec
(readonly) NSArray *shortcuts
```
Array of the shortcuts registered with the manager

```objectivec
(readwrite) JotShortcut *button1Shortcut
```
The current shortcut set to fire when button 1 is pressed.

```objectivec
(readwrite) JotShortcut *button2Shortcut
```
The current shortcut set to fire when button 2 is pressed.




```objectivec
(readwrite) id<JotPalmRejectionDelegate> palmRejectorDelegate
```
Delegate for the palm rejection methods to be called on

```objectivec
(readwrite) BOOL rejectMode
```
Whether or not the manager will be in palm rejection mode when connected to a Jot Touch 4

```objectivec
(readwrite) JotPalmRejectionOrientation palmRejectionOrientation
```
Current palm rejection orientation, left or right handed.




```objectivec
(readonly) uint batteryLevel
```
Current battery level, returns the following: 10,20,40,60,80,100


#<a name="JotShortcut"/> Jot Shortcut
- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - 
##Methods

```objectivec
-(id)initWithShortDescription:(NSString *)shortDescription key:(NSString *)key target:(id)target selector:(SEL)selector
-(id)initWithShortDescription:(NSString *)shortDescription key:(NSString *)key target:(id)target selector:(SEL)selector repeatRate:(NSTimeInterval)repeatRate
```

```objectivec		
-(id)initWithShortDescription:(NSString *)shortDescription key:(NSString *)key target:(id)target selector:(SEL)selector usableWithStylusDepressed:(BOOL)usableWhenStylusDepressed
-(id)initWithShortDescription:(NSString *)shortDescription key:(NSString *)key target:(id)target selector:(SEL)selector repeatRate:(NSTimeInterval)repeatRate usableWithStylusDepressed:(BOOL)usableWhenStylusDepressed
-(void)start
-(void)stop
```

##Properties

```objectivec	
(readwrite) NSString *shortDescription
```

```objectivec
(readwrite) NSString *key
```

```objectivec
(readwrite) SEL selector
```

```objectivec
(readwrite) id target
```

```objectivec
(readwrite) BOOL repeat
```

```objectivec
(readwrite) NSTimeInterval repeatRate
```

```objectivec
(readwrite) BOOL usableWhenStylusDepressed
```

#<a name="JotTouch"/> Jot Touch
- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - 
##Methods

```objectivec
+(JotTouch *)jotTouchFor:(UITouch *)touch
```

```objectivec
-(id)initWithTouch:(UITouch *)touch
```

```objectivec
-(CGPoint)locationInView:(UIView *)view
-(CGPoint)previousLocationInView:(UIView *)view
-(void)syncToTouchWithPressure:(uint)pressure
```
##Properties

```objectivec
(readonly) UITouch* touch
```

```objectivec
(readwrite) uint pressure
```

```objectivec
(readwrite) CGPoint windowPosition
```

```objectivec
(readwrite) CGPoint previousWindowPosition
```

```objectivec
(readwrite) NSTimeInterval timestamp
```

```objectivec
(readwrite) BOOL fromQueue
```

```objectivec
(readwrite) BOOL fromQuickPickup
```

#<a name="PalmRejectionDelegate"/> Palm Rejection Delegate
- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - 
##Delegate Methods
```objectivec
-(void)jotStylusTouchBegan:(NSSet *) touches
```

```objectivec
-(void)jotStylusTouchMoved:(NSSet *) touches
```

```objectivec
-(void)jotStylusTouchEnded:(NSSet *) touches
```

```objectivec
-(void)jotStylusTouchCancelled:(NSSet *) touches
```

```objectivec
-(void)jotSuggestsToDisableGestures
```

```objectivec
-(void)jotSuggestsToEnableGestures
```