#Location
The Shout to Me SDK uses location to tag shouts with lat/lon. It also uses the location for geofences when using notifications.

##Set-up

1. Edit Info.plist
    * Add these keys to the Info.plist:

        [NSLocationUsageDescription] (https://developer.apple.com/library/ios/documentation/General/Reference/InfoPlistKeyReference/Articles/CocoaKeys.html#//apple_ref/doc/uid/TP40009251-SW27)

        [NSLocationAlwaysUsageDescription] (https://developer.apple.com/library/content/documentation/General/Reference/InfoPlistKeyReference/Articles/CocoaKeys.html#//apple_ref/doc/uid/TP40009251-SW18)

        Both are strings and should be set to something like: "Your location is used to find shouts near you."

2. You then need to request permission from the user to use their location. You can use your own location manager to do this or you can use the Shout to Me SDK Location Manager. 
    
    Here's how to use the STM SDK Location Manager:

    ```objc
    [[[STM location] locationManager] requestAlwaysAuthorization];
    ```
    This will ask the user to use their location like so: [[https://github.com/ShoutToMe/stm-sdk-ios/blob/master/screen-shots/notification-example.jpg]]


    If you already have a location manager and want to use that. Inside of the `didChangeAuthorizationStatus` callback, call this Shout to Me method. You will get an error back if the authorization status isn't `kCLAuthorizationStatusAuthorizedAlways` or the user has Location Services disabled.
    ```objc
    - (void)locationManager:(CLLocationManager *)manager didChangeAuthorizationStatus:(CLAuthorizationStatus)status {
        if (status == kCLAuthorizationStatusAuthorizedAlways) {
            NSError *error;
           [[STM location] startWithError:&error];
        }
    }
    ```



