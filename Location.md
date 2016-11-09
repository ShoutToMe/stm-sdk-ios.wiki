#Location
The Shout to Me SDK uses location to tag shouts with lat/lon. It also uses the location for geofences when using notifications.

##Set-up

1. Edit Info.plist
    * Add these keys to the Info.plist:

        [NSLocationUsageDescription] (https://developer.apple.com/library/ios/documentation/General/Reference/InfoPlistKeyReference/Articles/CocoaKeys.html#//apple_ref/doc/uid/TP40009251-SW27)

        [NSLocationAlwaysUsageDescription] (https://developer.apple.com/library/content/documentation/General/Reference/InfoPlistKeyReference/Articles/CocoaKeys.html#//apple_ref/doc/uid/TP40009251-SW18)

        Both are strings and should be set to something like: "Your location is used to find shouts near you."