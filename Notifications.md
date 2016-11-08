#Notifications


##Set-up

1. Implement the `STMDelegate` inside `AppDelegate.h`

    ```objc
    #import <STM.h>

    @interface AppDelegate : UIResponder <UIApplicationDelegate, STMDelegate>
    @property (strong, nonatomic) UIWindow *window;
    @end
    ```

2. Call `setupNotificationsWithApplication:application` to setup notifications inside of `didFinishLaunchingWithOptions` of the AppDelegate.
 
    ```objc
    - (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {
        [STM setupNotificationsWithApplication:application];
    }
    ```

3. Call related Shout to Me notification methods within the Remote Notification callbacks inside of the AppDelegate.

    ```objc
    - (void)application:(UIApplication*)application didRegisterForRemoteNotificationsWithDeviceToken:(NSData*)deviceToken{
        [STM didRegisterForRemoteNotificationsWithDeviceToken: deviceToken];
    }

    - (void)application:(UIApplication *)application didReceiveRemoteNotification:(NSDictionary *)userInfo fetchCompletionHandler:(void (^)(UIBackgroundFetchResult))completionHandler {
        [STM didReceiveRemoteNotification:userInfo ForApplication:application fetchCompletionHandler:completionHandler];
    }
    ```

4.When a STM notification comes in