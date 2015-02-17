Here are some examples explaining how to use JCommunique.  Note that these are abbreviated versions of the code in the demo package.

###SimpleManager demo

```java
// makes a factory with the built-in clean theme
NotificationFactory factory = new NotificationFactory(ThemePackagePresets.cleanLight());
// a normal manager that just pops up the notification
NotificationManager plain = new SimpleManager(Location.NORTHEAST);
// plain.setFadeEnabled(true);  this is a feature under testing - it doesn't look good across all platforms

// creates a text notification
SimpleTextNotification notification = factory.buildTextNotification("This is a title", "This is subtext");
notification.setCloseOnClick(true);
// the notification will disappear after 2 seconds, or after you click it 
plain.addNotification(notification, Time.seconds(2));
```

###QueueManager demo