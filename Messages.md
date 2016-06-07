The SDK provides a Messages class that can be used to retrieve Messages for the current user, or check if they have unread messages.


```objc
// Request all of the users messages for the current user.
- (void)requestForMessagesWithDelegate:(id<MessagesDelegate>)delegate;
// Request the count of unread messages for the current user.
- (void)requestForUnreadMessageCountWithDelegate:(id<MessagesDelegate>)delegate;
// Request a specific message by Id
- (void)requestForMessage:(NSString *)messageId completionHandler:(void (^)(STMMessage *message,
                                                                            NSError *error))completionHandler;
```

####Requesting Messages
1. Import "STM.h" to the header of your view controller:

    ```objc
    //ViewController.h

    #import <STM.h>
    ```
2. Implement the MessagesDelegate:
    ```objc
    //ViewController.h

    @interface ViewController : UIViewController<MessagesDelegate>

    @end
    ```
3. Request messages in your ViewController:
    ```objc
    //ViewController.m

    - (void)viewDidLoad {
        [super viewDidLoad];
        [[STM messages] requestForMessagesWithDelegate:self];
    }
    ```
4. Implement MessagesDelegate MessagesResults delegate:
    ```objc
    //ViewController.m

    #pragma mark - Messages Delegates
    - (void)MessagesResults:(NSArray *)arrayMessages
    {
        // Do something with arrayMessages, load them into a table view data source...ect

        // Update the user's LastReadMessages date
        // If this is not updated, the call to requestForUnreadMessageCountWithDelegate will return 
        // the same number even after the user views their messages.
        [[STM signIn] setLastReadMessages:[NSDate date] withDelegate:self];
    }
    ```

####Get Unread Message Count

1. Import "STM.h" to the header of your view controller:

    ```objc
    //ViewController.h

    #import <STM.h>
    ```
2. Implement the MessagesDelegate:
    ```objc
    //ViewController.h

    @interface ViewController : UIViewController<MessagesDelegate>

    @end
    ```
3. Request unread message count in your ViewController:
    ```objc
    //ViewController.m

    - (void)viewDidLoad {
        [super viewDidLoad];
        [[STM messages] requestForUnreadMessageCountWithDelegate:self];
    }
    ```
4. Implement MessagesDelegate UnreadMessageResults delegate:
    ```objc
    //ViewController.m

    #pragma mark - Messages Delegates
    - (void)UnreadMessageResults:(NSNumber *)count {
        // Do something with count, like setting a label's text, ect...
    }
    ```
