For your Unity environment, we offer a prefab and scripting solution to quickly integrate the Rivus SDK. At the moment only iOS plugin is supported for publishing.

#### 1. Download 

The Unity package is available for [download]().

#### 2. Import Assets

From the **Assets > Import Package > Custom Package ...** import the downloaded Unity package into your project's assets.

#### 3. Pre-fab

Drag Rivus Pre-fab into the Scene. Configure PubID, AppName, and LogLevel. For testing purposes, 538020539 may be used for PubID.

![Pre-fab](https://s3-us-west-1.amazonaws.com/rivus/UnityInstructions1.png)

#### 4. Invoke SDK

From a script component, select the Rivus pre-fab GameObject in your scene and invoke `RivusInitializer.Display()` method. This method accepts a tag and when the user has finished watching a video, the delegate is notified via an event with this tag.

![Pre-fab](https://s3-us-west-1.amazonaws.com/rivus/UnityInstructions2.png)

#### 5. Listener

In the Rivus pre-fab, there’s a RivusEventListener, override any of the methods to capture RivusSDK events.

#### 6. iOS Dependencies

When publishing to iOS, add ```libicucore.dylib``` to **Build Phases > Link Binary with Libraries** in the Xcode project.