##Jot Stylus Manager Enums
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
// There are multiple styluses connected and the manager is waiting for the tips of one of the styluses to be depressed
```
```objective-c
JotConnectionStatusConnected
// The manager is connected to a stylus
```
```objective-c
JotConnectionStatusDisconnected
// The manager has no connected stylus, but has a preferred stylus set and it is looking only to connect with that particular stylus.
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

##Jot Stylus Manager Macro Constants
```objective-c
JOT_MIN_PRESSURE
//  The minimum value that comes out for the stylus pressure, currently 0
```
```objective-c
JOT_MAX_PRESSURE
// The maximum value that comes out for the stylus pressure, currently 2047
```

##Jot Stylus Manager Macro Notification Names
```objective-c
JotStylusManagerDidChangeConnectionStatus
// A notication name that is broadcast when the connection status changes
```
```objective-c
JotStylusManagerDidChangeBatteryLevel
// A notification name that is broadcast when the battery level changes
```
##Jot Stylus Manager Methods
```objective-c
+(JotStylusManager *)sharedInstance
// Used to get the singleton instance of the manager.
```
```objective-c
-(void)registerView:(UIView*)view
// Sets up the manager to receive incoming touch events from the view. These touch events can then be used to drive palm rejection.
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
Adds a shortcut to the shortcut array but also sets it as the default for button2
```
```objective-c
-(uint)getPressure
// This will return the pressure of the current connected stylus or will return the unconnectedPressure if there is no stylus connected.
```
```objective-c
-(BOOL)isStylusConnected
// Tells you whether or not there is a connected stylus.
```
```objective-c
-(void)forgetAndTurnOffStylus
// This will disconnect from the current stylus and go back into scanning mode, clearing out the preferred stylus.
// If connected to a Jot Touch 4 this will turn off the stylus
// If connected to a Jot Touch the manager will wait 5 seconds to connect to another Jot Touch
```
```objective-c
-(void)launchHelp
// This will send the user to a help page in the iOS browser, the page will be dependant on the current state of the connection and preferred stylus type.
```



```objective-c
- (void)touchesMoved:(NSSet *)touches
//comentasdkfj and other things to say 
```
```objective-c
- (void)touchesMoved:(NSSet *)touches
//comentasdkfj and other things to say 
```