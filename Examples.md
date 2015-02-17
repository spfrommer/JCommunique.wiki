Here are some examples explaining how to use JCommunique.  Note that these are abbreviated versions of the code in the demo package.

##SimpleManager demo
```java
// makes a factory with the built-in clean theme
NotificationFactory factory = new NotificationFactory(ThemePackagePresets.cleanLight());
// a normal manager that just pops up the notification
NotificationManager plain = new SimpleManager(Location.NORTHEAST);
// plain.setFadeEnabled(true);  this is a feature under testing - it doesn't look good across all platforms

// creates a text notification
SimpleTextNotification notification = factory.buildTextNotification("This is a title",
                                                                    "This is a subtitle");
notification.setCloseOnClick(true);
// the notification will disappear after 2 seconds, or after you click it 
plain.addNotification(notification, Time.seconds(2));
```

##QueueManager demo
```java
NotificationFactory factory = new NotificationFactory(ThemePackagePresets.cleanLight());
QueueManager manager = new QueueManager(Location.NORTHWEST);

for (int i = 0; i < 5; i++) {
	IconNotification note = factory.buildIconNotification("Test", "Subtest", 
IconUtils.createIcon("/com/demo/exclamation.png", 50, 50));
	note.setCloseOnClick(true);
	// make it show in the queue for five seconds
	manager.addNotification(note, Time.seconds(5));
	// one second delay between creations
	Thread.sleep(1000);
}
```