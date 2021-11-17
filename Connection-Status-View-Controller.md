The Connection Status View Controller displays the current connection status of a Sytlus. When a Sytlus is disconnected, the Connection Status View Controller looks like:

![Disconnected State](images/DisconnectedStatus.png)

And when a Jot is connected, the Connection Status View Controller looks like:

![Connected State](images/ConnectedStatus.png)

The Connection Status View Controller is also a gateway to the rest of the Sytlus Connection and Settings UI. When tapped, the Connection Status View Controller presents the [[Connection and Settings View Controller]]. On iPad, the presentation is done within a popover. On iPhone, the presentation is done using a full screen modal.

```objective-c
[UIStoryboard instantiateJotViewControllerWithIdentifier:JotViewControllerUnifiedStatusButtonAndConnectionAndSettingsIdentifier];
```