#### 1. Invoke Rivus Controller

Import RMISDK.h and indicate support for RMISDKDelegate. Rivus Ad Unit is displayed using the following method:

```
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

```
if ([[RMISDK sdk] isReady]) {
    [[RMISDK sdk] displayFromViewController:self withDelegate:self withTag:@"RewardLevel1" askUser:NO];
}
```