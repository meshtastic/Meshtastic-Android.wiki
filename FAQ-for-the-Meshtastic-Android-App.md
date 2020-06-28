If you have questions, feel free to edit this wiki and add them.  Then post in our forum and someone there will edit this page to add an answer!

## Why does my phone warn about "you must enable location services"?  How do I do that?

Android (for privacy reasons) will not allow apps to access or scan for bluetooth devices without turning on location services.  They do this because a clever (but sleazy) app could use the presence and signal strength of nearby bluetooth devices to possibly learn the users location.

But our application needs to talk to our radios over bluetooth.  So you need to:

* Grant the application permissions to get location information (and bluetooth access).  If you don't we will put up a small reminder each time you launch application.
* **Also** you need to enable "High accuracy" location services.

It is not always sufficient to just turn on the "location services" checkbox, because some manufacturers (Chinese clones mostly) seem to default to "only allow GPS access".  So if your location settings screen doesn't say "High accuracy" you'll need to change it.  Here's two example screenshots from a very tiny phone:

![Location settings screenshot](https://github.com/meshtastic/Meshtastic-Android/blob/master/images/location-on.png?raw=true) ![Location mode](https://github.com/meshtastic/Meshtastic-Android/blob/master/images/location-mode.png?raw=true)