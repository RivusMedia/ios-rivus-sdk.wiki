#### 1. Invoke Rivus Controller

Import RMISDK.h and indicate support for RMISDKDelegate. Rivus Ad Unit is displayed using the following method:

```objc
-(void)displayFromViewController:(UIViewController *)appViewController
                    withDelegate:(id<RMISDKDelegate>)delegate
                  withTag:(NSString *)tag
                         askUser:(BOOL)askUser;
```

The `appViewController` is your ViewController from which Rivus Ad Unit is initiated.

The `delegate` is typically the ViewController class.

The `tag` is a unique tag within your app that you can associate with rewarded video. This becomes relevant when implementing multiple rewards within the same app. You can pass nil as your tag however an empty string will be returned to the delegate.

Use `NO` for `askUser`.

You must check `isReady` prior to displaying the Rivus Ad Unit. Rivus requires at least 2 sponsor choices available for “instant play”. A typical implementation looks like:

```objc
if ([[RMISDK sdk] isReady]) {
    [[RMISDK sdk] displayFromViewController:self withDelegate:self withTag:@"RewardLevel1" askUser:NO];
}
```

#### 2. Implement Delegate

The `RMISDKDelegate` is informed of the events for the SDK lifecycle:

```objc
@protocol RMISDKDelegate <NSObject>
-(void)rivusUserIsSponsoredWithTag:(NSString *)tag;
-(void)rivusUserDidCancelWithTag:(NSString *)tag;
-(void)rivusDidFailWithTag:(NSString *)tag withError:(NSError *)error;
@optional
-(void)rivusDidDisplayWithTag:(NSString *)tag;

@end
```

There are 3 required delegate methods:

- `rivusUserIsSponsoredWithTag:` (ie user was successfully sponsored). Implement code here to provide the user access to what you promised.
- `rivusUserDidCancelWithTag:` (ie user was no sponsored). Handle appropriately.
- `rivusDidFailWithTag:withError:` (ie a failure happened, `RMIErrorCode`). Failure handling is related to business rules and the user-experience you want in your app. Typical implementations will NOT sponsor the user if a failure occurred. Below are some guidelines depending on the type of error encountered:
    - `RMIErrorCodeNotReadyWithEnoughChoices` This is a temporary and self-correcting situation. To avoid this error completely, check isReady prior to displaying Rivus Ad Unit.
    - `RMIErrorCodeUnsupportedIosVersion` iOS version 6.0 and later are supported by Rivus. To avoid this error completely, check `isSupportedIosVersion` prior to displaying Rivus Ad Unit.
    - `RMIErrorCodeNetworkUnreachable` Obviously, the user cannot be sponsored if the device is not connected to a network. Rivus will inform the user that “a network connection is required for sponsorships” prior to notifying the delegate.
    - `RMIErrorCodeSystemError` System errors are incredible rare. If one happens, you may consider sponsoring the user anyway, since it is not their fault.

There are 2 optional methods:
- `rivusDidDisplayWithTag:` This is when the ad-unit view is in progress.
- `rivusUserDidChooseToSkipWithTag:` This is optional in the sense that it is relevant only when you are using the `askUser` feature.

Next Steps
----------

You're ready to monetize! Please login to the Rivus dashboard and view your reports in real time. You can also look at additional topics, such as [Orientation](https://github.com/RivusMedia/ios-rivus-sdk/wiki/Orientation) to further ensure a great experience for your users.