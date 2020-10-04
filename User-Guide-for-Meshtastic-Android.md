
# Introduction

Meshtastic is a project that lets you pair your mobile phone with an inexpensive (~$30) GPS LoRa radio.  This allows you to communicate over a mesh network where you don’t have reliable cell/mobile reception or wifi access.
The Meshtastic Android app handles the communication and shows the location of everyone in your private group.
You will also require a LoRa radio device, which works with this app to allow you to communicate.

Use this application if you are interested in trying the Meshtastic project. The radios are great for hiking, skiing, paragliding - essentially any hobby where you don’t have reliable internet access.
Each member of your private mesh can always see the location and distance of all other members and any text messages sent to your group chat. 

This is the user guide for the Meshtastic Android app.   There is also a separate guide for the Meshtastic device.  Currently (September 2020) there is no IOS app.



# Getting Started

This will help you install and connect the app.
There is also a useful [getting started guide here](https://meshtastic.letstalkthis.com/) that explains more about devices and batteries.


## Installation
To install the Android app, just search in the Playstore for "Meshtastic".

image

The application will need access to your Location, and should be permitted as "Allow all the time", and to Notifications.  These permissions are required as the application will "listen" for incoming messages from the radio device in the background.

image settings

ToDo - minimum Android & phone requirements

---
*Note: In your phone Settings, Location Services should be enabled, and Bluetooth should be turned on.*

---
Open the App and you should see a screen like this.  You can move through the tabs but nothing much will be visible until you connect to a radio device.

![App Main screen](https://github.com/qurm/Meshtastic-docs/blob/main/MainScreen1_crop_s.jpg)

If you'd like to take part in testing the latest software as it being developed, you can join this [Google group](https://groups.google.com/forum/#!forum/meshtastic-alpha-testers) and then go [here](https://play.google.com/apps/testing/com.geeksville.mesh) to opt-in to *alpha* testing for the latest version of app.

## Connecting

You will need a device with Meshtastic installed to go any further.  See the Device User Guide, or the project documents on GitHub to get your device ready.

Open the Settings tab (last tab), and it should look similar to the screen below.  It shows any Meshtastic devices that are found over Bluetooth.

![Settings screen](https://github.com/qurm/Meshtastic-docs/blob/main/SettingsDevice1_crop_s.jpg)

1. Select the Device by name, "Meshtastic_a558" in the example below.
2. You will need to "pair" the device by entering a PIN shown on the device screen*.  This can alternatively be done in the phone Bluetooth settings. (If the Device has no screen, the PIN may not be required.  For a development device, it may also be displayed on the PlatformIO terminal.)
2. Edit the "Your name", e.g. to be *"Mike Bird"*.  This is the name that other people will see, so make it unique within your group.
2. The initials e.g. *"MB"* should also be unique and will be used to identify you in the message history and on the map.

![Settings screen](https://github.com/qurm/Meshtastic-docs/blob/main/SettingsDevice2_crop_s.jpg)

5. This should start the communication with the Device.  Check the menu (top-right), open *Debug Panel*, and you should see some messages as shown below.

![Debug Panel](https://github.com/qurm/Meshtastic-docs/blob/main/DebugPanel1_crop_s.jpg)

If there is no Device shown, just the `None (disable)` as below, then the device may be off, or in a sleep mode.  Try to reset, or press a button to wake it.
![Settings screen](https://github.com/qurm/Meshtastic-docs/blob/main/SettingsDevice3_crop_s.jpg)


# Common Tasks  

## Send a message
ToDo
## View your group
ToDo
## Select a Channel
ToDo
## View the map
ToDo


# Advanced Tasks  

## Configure a Channel
ToDo

# Troubleshooting

**Pairing** Pairing

**Permissions** The application will need access to your Location, and should be permitted as "Allow all the time", and to Notifications. These permissions are required as the application will "listen" for incoming messages from the radio device in the background.

# Learn More
ToDo
- Point to the reference documentation.
- Point to the relevant parts of the community documentation.
- Mention support is only community, open source.
- Point to other resources.

## Links

### Meshtastic Project
Discussion group - ask questions here:  https://meshtastic.discourse.group/

### Technology
[LoRa on Wikipedia](https://en.wikipedia.org/wiki/LoRa)
project etc
