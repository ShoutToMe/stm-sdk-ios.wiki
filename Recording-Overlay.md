<p align="center">
[[https://github.com/ShoutToMe/stm-sdk-ios/blob/master/screen-shots/stm-recording-overlay-view-controller.png | height = 300px]]
[[https://github.com/ShoutToMe/stm-sdk-ios/blob/master/screen-shots/stm-recording-overlay-view-controller-sending.png | height = 300px]]
</p>

The SDK provides a `STMRecordingOverlay` view controller to simplify recording shouts and sending them to the API. Follow the steps below to set-up and use the overlay.

___

1. Import "STMRecordingOverlayViewController.h" to the header of your view controller:

    ```objc
    //ViewController.h

    #import <STMRecordingOverlayViewController.h>
    ```
2. Implement the STMRecordingOverlayDelegate and add a overlayController property to the same view controller:
    ```objc
    //ViewController.h

    @interface ViewController : UIViewController<STMRecordingOverlayDelegate>
    @property (nonatomic, strong) STMRecordingOverlayViewController *overlayController;

    @end
    ```

3. Call the Recording overlay, in this case when a button is touched:
    ```objc
    - (IBAction)recordTouched:(id)sender {
        self.overlayController = [[STMRecordingOverlayViewController alloc] init];
        self.overlayController.delegate = self;
        [self presentViewController:self.overlayController animated:YES completion:nil];
    }
    ```

4. [*Optional*] Delegates that you can listen to:
    ```objc    
    #pragma mark - STMRecordingOverlay delegate methods
    /**
    * shoutCreated
    * Called after the response is received from a call to the create
    * shout server endpoint.  This includes the recorded audio being sent to
    * the server.
    * @param shout - the shout created
    * @param err - an error object
    */
    -(void)shoutCreated:(STMShout*)shout error:(NSError*)err {
        if (err) {
            NSLog(@"[shoutCreated] error: %@", [err localizedDescription]);
        } else {
            NSLog(@"Shout Created with Id: %@", shout.str_id);
        }
    }
    /**
    * overlayClosed
    * Called when the STMRecordingOverlay has been closed
    * @param bDismissed - true if the user clicked the top right close button or 
    *                     the audio was too short.
    */
    - (void)overlayClosed:(BOOL)bDismissed {
        NSLog(@"bDismissed: %d", bDismissed);
        self.overlayController = nil;
    }
