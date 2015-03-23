To enable diagnostic information reporting simply add this one line of code to your application.

```objective-c
    [[JotStylusManager sharedInstance] setReportDiagnosticData:YES];
```

For users who have concerns over what data may be collected when this feature is collected, please direct them to our [Privacy Policy](http://www.adonit.net/privacy-policy/#sdk).

Also consider using the [[Connection and Settings View Controller]] which allows the user to enable or disable sending this diagnostic data as well as a link to view the Privacy Policy.