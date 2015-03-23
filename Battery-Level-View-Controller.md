The Battery Level View Controller shows the current battery level for the connected Jot. When the battery level falls below 20%, the battery level is shown in red as an alert to the user.

![Battery Level View Controller](images/BatteryLevelViewController.png)

```objective-c
[UIStoryboard instantiateJotViewControllerWithIdentifier:JotViewControllerBatteryIdentifier];
```