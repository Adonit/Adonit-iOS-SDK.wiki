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

##Jot Stylus Manager API

##Enums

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

###Macro constants

```objectivec
JOT_MIN_PRESSURE
JOT_MAX_PRESSURE
```
	
###Macro notification names

```objectivec
JotStylusManagerDidChangeConnectionStatus
JotStylusManagerDidChangeBatteryLevel
```

##Methods

```objectivec
-(void)registerView:(UIView*)view
```

```objectivec
-(void)touchesBegan:(NSSet *)touches
-(void)touchesMoved:(NSSet *)touches
-(void)touchesEnded:(NSSet *)touches
-(void)touchesCancelled:(NSSet *)touches
```

```objectivec	
-(void)addShortcutOption:(JotShortcut *)shortcut
-(void)addShortcutOptionButton1Default:(JotShortcut *)shortcut
-(void)addShortcutOptionButton2Default:(JotShortcut *)shortcut
```

```objectivec		
-(uint)getPressure
```

```objectivec
-(BOOL)isStylusConnected
```

```objectivec
-(void)forgetAndTurnOffStylus
```

```objectivec
-(void)launchHelp
```

##Properties

```objectivec
(readonly) NSString *SDKVersion
```

```objectivec
(readwrite) uint unconnectedPressure
```

```objectivec
(readonly) NSArray *shortcuts
```

```objectivec
(readwrite) JotShortcut *button1Shortcut
(readwrite) JotShortcut *button2Shortcut
```

```objectivec
(readwrite) id<JotPalmRejectionDelegate> palmRejectorDelegate
(readwrite) BOOL enabled
(readwrite) BOOL rejectMode
(readwrite) JotPalmRejectionOrientation palmRejectionOrientation
```

```objectivec
(readonly) uint batteryLevel
```

```objectivec
(readonly) JotConnectionStatus connectionStatus
```

```objectivec
(readonly) JotPreferredStylusType preferredStylusType
```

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