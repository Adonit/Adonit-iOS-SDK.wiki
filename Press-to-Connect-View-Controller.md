The Press to Connect View Controller manages the connection process for a Stylus.

<img src="images/PressToConnectViewController.jpg" alt="Press to Connect View Controller" style="zoom:50%;" />

Its possible to change the font used for the instructional text to the right of the connection target. Simply use the _pressToConnectFont_ property on the view controller.

Its also possible to disable the instructional text entirely setting the _showPressToConnectInstructionalText_ property to NO. You may wish to do this if you want to provide your own text or if you want to fit this view into a smaller frame. If you decide to disable the text, the connection target will be centered in the view as shown below.

<img src="images/PressToConnectViewControllerNoText.jpg" alt="Press to Connect View Controller No Text" style="zoom:50%;" />

```objective-c
[UIStoryboard instantiateJotViewControllerWithIdentifier:JotViewControllerPressToConnectIdentifier];
```