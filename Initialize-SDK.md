#### 1. AppDelegate

In your UIApplicationDelegate initialize Rivus SDK and optionally turn on logging:

```objc
#import ​<RivusSDK/RMISDK.h> 

@implementation​AppDelegate

-​­ (​BOOL​)application:(​UIApplication​*)application didFinishLaunchingWithOptions:(​NSDictionary *)launchOptions {

    ​// Override point for customization after application launch.
    ​RMISDK​*sdk = [​RMISDK​​sdkWithPublisherID​:​@"538020539"​​andAppName​:​@"ZenTigers" andTargetingData​:​nil askUser:NO​];
    [sdk ​setLogLevel​:​RMISDKLogLevelBasic​]; ​// optionally set logging, default is RMISDKLogLevelOff

    ​// other code ...
​    return ​​YES​; 
}

```

That's it! When the Rivus SDK is initialized, the SDK starts video caching in a low priority background queue. Depending on the network connection quality, the SDK is ready to service in 3 to 10 seconds. Please note that 538020539 is a test Publisher Id and it'll provide 100% fill rate.

Next Steps
----------

Now you're ready to take the user into the Rivus choice experience by [displaying](https://github.com/RivusMedia/ios-rivus-sdk/wiki/Display-Ads) the controller. 