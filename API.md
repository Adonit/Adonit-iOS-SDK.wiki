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

##Enums

###JotPalmRejectionOrientation
```objectivec		
JotPalmRejectionLeftHanded
JotPalmRejectionRightHanded
```
		
###JotConnectionStatus
```objectivec
JotConnectionStatusOff
JotConnectionStatusScanning
JotConnectionStatusPairing
JotConnectionStatusConnected
JotConnectionStatusDisconnected
```

###JotPreferredStylusType
```objectivec
JotPreferredStylusBT21
JotPreferredStylusBT40
JotNoPreferredStylus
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