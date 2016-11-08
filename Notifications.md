#Notifications


##Set-up

####1. Call `setupNotificationsWithApplication:application` to setup notifications inside of `didFinishLaunchingWithOptions` of the AppDelegate.
 
```objc
- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {
    [STM setupNotificationsWithApplication:application];
}
```

####2. Call related Shout to Me notification methods within the Remote Notification callbacks.

```objc

- (void)application:(UIApplication*)application didRegisterForRemoteNotificationsWithDeviceToken:(NSData*)deviceToken{
    [STM didRegisterForRemoteNotificationsWithDeviceToken: deviceToken];
}

- (void)application:(UIApplication *)application didReceiveRemoteNotification:(NSDictionary *)userInfo fetchCompletionHandler:(void (^)(UIBackgroundFetchResult))completionHandler {
    [STM didReceiveRemoteNotification:userInfo ForApplication:application fetchCompletionHandler:completionHandler];
}
```