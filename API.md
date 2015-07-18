## Configuring Rivus

Rivus SDK is initialized at UIApplicationDelegate's didFinishLaunchingWithOptions method:

```
#import ​<RivusSDK/RMISDK.h> 

@implementation​AppDelegate

-​­ (​BOOL​)application:(​UIApplication​*)application didFinishLaunchingWithOptions:(​NSDictionary *)launchOptions {

    ​// Override point for customization after application launch.
    ​RMISDK​*sdk = [​RMISDK​​sdkWithPublisherID​:​@"537400488"​​andAppName​:​@"RivusDemo" andTargetingData​:​nil​];
    [sdk ​setLogLevel​:​RMISDKLogLevelBasic​]; ​// set logging, default is RMISDKLogLevelOff

    ​// other code ...
​    return ​​YES​; 
}

```

