#### 1. Add Framework 

Download the SDK folder and drag RivusSDK.framework from it onto your Xcode project target

![Add Framework to Project](https://s3-us-west-1.amazonaws.com/rivus/Rivus-XCode-Screenshot-001.png)

#### 2. Add iOS frameworks to your project

Add the following frameworks to **Build Phases > Link Binary with Libraries** 

- AdSupport (required for Reporting)
- AVFoundation
- CoreImage
- CoreGraphics
- CoreLocation
- CoreMedia
- CoreTelephony (required for Reporting)
- MediaPlayer
- QuartzCore
- StoreKit (required to keep the user in the app when downloading Advertiser app)
- SystemConfiguration (required for Reporting)
- libicucore.dylib

#### 3. Linker Flags

Add following flag(s) to the project's **Target > Build Settings > Linking > Other Linker Flags**:

- -ObjC

This flag is needed to correctly link categories used in the RivusSDK.framework. If you skip this step then you will get crashes when the SDK tries to access categories.

Next Step
---------

Now you must [initialize](https://github.com/RivusMedia/ios-rivus-sdk/wiki/Initialize-SDK) and invoke the Rivus SDK in your code. You can start here. Sample code is also available, please feel free to download and get a feeling for it.
