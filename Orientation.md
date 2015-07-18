#### 1. Orientation

You must implement the `application:supportedInterfaceOrientationsForWindow:` in the AppDelegate. It is preferred that the `UIInterfaceOrientationMask` returned must include at least one landscape orientation since the landscape video play is most optimal user experience.

```objc
// Must implement this method. Preferred to return atleast one landscape orientation.
- (NSUInteger)application:(UIApplication *)application supportedInterfaceOrientationsForWindow:(UIWindow *)window {
    if (UI_USER_INTERFACE_IDIOM() == UIUserInterfaceIdiomPad) {
        return UIInterfaceOrientationMaskAll;
    } else {
        return UIInterfaceOrientationMaskLandscape;
    }
}
```

If your app requires only portrait orientation, implement the orientation logic in your parent view controllers. The way this works in iOS6 and beyond should be familiar to most of you and as a quick recap:

- `shouldAutorotate` must return YES
- Implement `supportedInterfaceOrientations` accordingly

Next Steps
----------
You can read more about handling orientation at Apple's iOS developer docs:

https://developer.apple.com/library/ios/featuredarticles/ViewControllerPGforiPhoneOS/RespondingtoDeviceOrientationChanges/RespondingtoDeviceOrientationChanges.html