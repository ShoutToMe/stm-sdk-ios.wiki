This page provides all the necessaries to implement the Shout to Me SDK into your project, and to create your first shout!

#Installation

##CocoaPods
The easiest way to install STM is to use CocoaPods. To do so, simply add the following line to your Podfile:

pod 'STM'

##Manual Installation

The other way to install STM, is to drag and drop the Pod folder into your Xcode project. When you do so, check the "Copy items into destination group's folder" box.

#Set-up

Follow the steps below to get everything up and running.

1. Edit Info.plist
    * The STM SDK prefers two keys be added to your app's Info.plist. These aren't required but user location will not be a part of the shout if not added.

        [NSLocationUsageDescription] (https://developer.apple.com/library/ios/documentation/General/Reference/InfoPlistKeyReference/Articles/CocoaKeys.html#//apple_ref/doc/uid/TP40009251-SW27)

        [NSLocationAlwaysUsageDescription] (https://developer.apple.com/library/content/documentation/General/Reference/InfoPlistKeyReference/Articles/CocoaKeys.html#//apple_ref/doc/uid/TP40009251-SW18)

        Both are strings and should be set to something like: "Your location is used to find shouts near you."

    * The STM SDK requires mic permissions if you are going to use the Recording overlay as well.

        [NSMicrophoneUsageDescription] (https://developer.apple.com/library/content/documentation/General/Reference/InfoPlistKeyReference/Articles/CocoaKeys.html#//apple_ref/doc/uid/TP40009251-SW25)

        Set to something like: "Your microphone is used to shout to your favorite radio station."

2. Import "STM.h" to the header of AppDelegate.h:
  ```objc
  //AppDelegate.h

  #import <STM.h>
  ```

3. Initialize STM SDK within `didFinishLaunchingWithOptions` in your AppDelegate.m
  ```objc
  //AppDelegate.m


  - (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {
            
      // Initialize Shout To Me SDK, Replace with your Shout to Me token
      [STM initWithAccessToken:@"STM_ACCESS_TOKEN" andApplication:application andDelegate:self];
      // Optional, this will setup notifications from ShoutToMe (additional steps are required)
      [STM setupNotificationsWithApplication:application];
      // Initialize the STM Location manager, this will ask for the required permissions. Or you can ask for the required location permissions and call this after.
      [STMLocation initAll];
      
      // Set your channel Id
      [STM setChannelId:@"CHANNEL_ID"];
      
      return YES;
  }
  ```