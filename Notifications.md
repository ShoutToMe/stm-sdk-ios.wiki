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

4. Implement the `STMNotificationRecieved` to listen for Shout to Me notifications.

    

    ```objc
    -(void)STMNotificationRecieved:(NSDictionary *)notification {
        // In this case we are posting a location notification so we can handle it in our app.
    
        UILocalNotification *localNotification = [[UILocalNotification alloc] init];
        localNotification.alertTitle = [Utils stringFromKey:@"title" inDictionary:notification];
        localNotification.alertBody = [Utils stringFromKey:@"body" inDictionary:notification];
        localNotification.userInfo = notification;
    
        [[UIApplication sharedApplication] scheduleLocalNotification:localNotification];
    }
    ```