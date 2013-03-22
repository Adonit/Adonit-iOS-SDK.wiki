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

##Enums
###JotPalmRejectionOrientation
```objective-c
JotPalmRejectionLeftHanded
// The palm rejection mode is for left handed users.
```
```objective-c
JotPalmRejectionRightHanded
// The palm rejection mode is for right handed users.
```

###JotConnectionStatus
```objective-c
JotConnectionStatusOff
// The manager is disabled.
```
```objective-c
JotConnectionStatusScanning
// The manager is not connected to any stylus and there is no preferred stylus
```
```objective-c
JotConnectionStatusPairing
/* There are multiple styluses connected and the manager is waiting for the tips of 
   one of the styluses to be depressed */
```
```objective-c
JotConnectionStatusConnected
// The manager is connected to a stylus
```
```objective-c
JotConnectionStatusDisconnected
/* The manager has no connected stylus, but has a preferred stylus set and it is looking 
   only to connect with that particular stylus. */
```
###JotPreferredStylusType
```objective-c
JotPreferredStylusBT21
```
```objective-c
JotPreferredStylusBT40
```
```objective-c
JotNoPreferredStylus
```

##Macro Constants 
```objective-c
JOT_MIN_PRESSURE
//  The minimum value that comes out for the stylus pressure, currently 0
```
```objective-c
JOT_MAX_PRESSURE
// The maximum value that comes out for the stylus pressure, currently 2047
```

##Macro Notification Names 
```objective-c
JotStylusManagerDidChangeConnectionStatus
// A notication name that is broadcast when the connection status changes
```
```objective-c
JotStylusManagerDidChangeBatteryLevel
// A notification name that is broadcast when the battery level changes
```
##Methods 
```objective-c
+(JotStylusManager *)sharedInstance
// Used to get the singleton instance of the manager.
```
```objective-c
-(void)registerView:(UIView*)view
/* Sets up the manager to receive incoming touch events from the view. These touch 
   events can then be used to drive palm rejection.*/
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



```objective-c
- (void)touchesMoved:(NSSet *)touches
//comentasdkfj and other things to say 
```
```objective-c
- (void)touchesMoved:(NSSet *)touches
//comentasdkfj and other things to say 
```