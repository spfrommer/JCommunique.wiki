JCommunique offers several Notifications and NotificationManagers.  If you're not sure what these are, take a look at the API Explanation section.  Of course, you can always create your own Notifications and NotificationManagers.

## Notifications
* TextNotification - displays a title and a subtitle with themed Fonts
* IconNotification - same as TextNotification, but with an additional method for setting the ImageIcon
* AcceptNotification - allows for user feedback via accept and decline buttons
* ProgressNotification - shows a progress bar to the user

## NotificationManagers
* SimpleManager - shows Notifications in one location with optional fading
* QueueManager - scrolls Notifications with optional fading
* SlideManager - slides Notifications to their standard locations from the side of the screen
* SequenceManager - this queues up a number of Notifications which it will show one after another