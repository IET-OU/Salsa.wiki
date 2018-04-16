Bluetooth beacons are required to trigger the SALSA app. The SALSA app is 'listening' for transmissions from bluetooth beacons configured to broadcast the correct output.

This section of the guide explains how to set up and configure Bluetooth beacons: we describe the process used with Blue Sense Networks' beacons used in the SALSA trials.

# What you'll need

* Bluetooth beacons: we used Bluesense Networks' [bluebar beacons](http://bluesensenetworks.com/product/bluebar-beacon/)
* Registration on Blue Sense Networks' [ProximitySense website](http://proximitysense.com/). This is provided once you purchase beacons. You will need this to change the beacons' configuration parameters.
* Blue Sense beacon app [Beacon Configuration Utility](https://itunes.apple.com/WebObjects/MZStore.woa/wa/viewSoftware?id=837933983) to set up the beacons. This only works on iOS (8.0 and later), the Android version of the app does not appear to work very well.

## Hardware setting up the beacons
The Bluesense Networks' bluetooth beacons require adding a battery: these are the round pill shaped batteries (3v Lithium CR2450) which will give you an operating life of approximately 18 months to 2 years. The only two settings you have control over to change battery life is the frequency of broadcasting, and the power output. Changing these settings using the configuration software will change the battery life.

## Configuring the beacons (software)
This process took us some getting used to, but becomes a sequence you can follow: you move between the Bluesense Networks website, and the iPhone beacon app.

(1)First, set up a spreadsheet with all your beacons.
**Create a list of your beacons in a spreadsheet.** The Bluesense beacons come with MAC address, Major and Minor IDs, and Serial Number on a label on their cover but we found this can get covered up or rubbed off so you can find yourself in difficulties working out unknown beacons a few months later. While they are new, get these details onto a separate spreadsheet, and add your own identifying labels. 
These are the characteristics we listed:
Name/Major ID/Minor ID/Serial Number/Physical location/Content Path/Content Description

* Name: e.g. SALSA_3-1. For each beacon, set up name. We used the convention Salsa_(Major ID)-(Minor ID), so for example "Salsa_3-1". We labelled the cases of each of the beacons with this ID, as well as the project logo and a contact email address.
* Major ID: e.g. 3 (this value can be set in the Bluesense beacons website). We used the "Major" as a unique identifier for each scenario that was being triggered.
* Minor ID: e.g. 1 (this value can be set in the Bluesense beacons website). We used the "Minor" as the individual instances of each scenario: in most cases we only had one instance of a scenario (e.g. "At the Train Station") but some cases where the same scenario was triggered by more than one beacon, e.g. the same "On the bus" scenario was triggered by each of ten buses serving the same bus route, so we had beacons Salsa_7_1 to Salsa_7-10 with the same Content Path (see below)
* Physical Location: this is where the beacon has been put up
* Content Path: this is the path to the assets linked with the beacons, held within Android Studio, e.g. file:///android_asset/1_council_offices/index.html . This may be empty at the moment and populated later as you configuration the application in Android Studio, and you identify all the elements.
* Content Description: a plain text description of the content that will be associated with the beacon
* Interval:the Advertising Interval, how frequently the beacon broadcasts (explained below)
* Power: the Signal Strength that the beacon broadcasts (how 'loud' the radio broadcasts (explained below)

(2) Second, you need to set up the beacons on the Bluesense Networks' [ProximitySense website](http://proximitysense.com/). When you've purchased your beacons, these will be associated with you. Go to the website, and go through the list of beacons associated with you. If necessary, you may wish to set up groups for different beacons if they are to be used for different purposes, we will assume a simple model here.

(image of the general proximity sense website here)

Click on "Configure" for each beacon in turn: this will open up a window for the individual beacon. You'll notice the Serial Number is greyed out: this can't be changed. Set the Name, Major ID, Minor ID, and add a brief description to remind yourself what content will be associated with the beacon. The two variables that affect how the beacon itself performs are the Advertising Interval in milliseconds) and Signal Strength. As you change these, you will see that the estimated battery lifespan (indicated below these two sliders) changes. 

(image of the configuration pop up window for a single beacon)

We have found that the Advertising Interval (how often the beacon broadcasts its ID) is less than the time in which the smartphone app picks up and registers the beacon: for an Advertising Interval of 750ms, the smartphone app seems to take 2-3 seconds to pick up the beacon. In other words, you need to consider scenarios where it's ok for the smartphone app to have a delay of a couple of second before the user is notified. At first we thought of scenarios where somebody would get a prompt as soon as they entered a small building, e.g. a bus station ticket office, but we found the app might not trigger until the person had been standing in there for a couple of seconds, which changed the type of interaction we might suggest. 

Signal Strength is a crude indicator of how far the signal will travel. However, there are many variables that can affect how far a Bluetooth signal will travel depending on the physical environment, so it is an inexact science that is best calculated through testing in the actual field location: set up beacons in advance of their actual use and see how far the signal will travel, and adjust accordingly. Types of buildings and walls, the presence of vegetation, and the number of people can all affect how far a signal will travel. We recommend you err on the side of caution and turn up the signal higher than you expect, however this does mean that if there are several beacons in the same area, a person may be approaching Beacon A and get a prompt that they are near Beacon B if it is nearby. It is important to map the area where you'll be installing beacons. For the SALSA field trial, we erred on the side of caution, and only had one beacon every  50 metres or so. This meant we could also turn up the strength so people would get a prompt as they approached the location of interest. However this also had unexpected side effects: one participant was standing on the pavement talking with friends when a bus drove past, and their smartphone prompted them that they were near the "On the bus" scenario - a bus had passed by and was broadcasting to a strength that it was reaching the pavement.  We can only recommend that you seek permission to place your beacons in advance of actual usage, and carry out as much experimentation before use, allowing time to reset the signal strength until it is at a suitable level. Be aware that different environmental considtions will affect signal strength, chiefly the presence of people, or vegetation (so, an empty room will give different results from an area full of people, and trees in winter with no leaves will have much less affect on signal strength than when trees and plants have leaves and are in bloom).

Once you have saved the configuration for each beacon, you will see the "In Synch" tick box for each beacon you have worked on is no longer ticked: you need to pass these settings to the beacon unit itself by linking to the beacons from the Beacon Configuration Utility app on a smartphone (we have found only the iOS (iPhone) app to work, not the Android version).

(3) **Setting up the beacons using the Beacon Configuration Utility**
Now, change to your iPhone, with the Beacon Configuration Utility installed. Make sure you have a connection to the internet (either WiFi or via 3G/4G): you will need to bring down settings from the Bluesense Networks proximitysense website and pass these to the beacons. This step will not work if you don't have an internet connection.

You will be asked to login with your Proximity Sense website login and password.

When configuring, make sure you are near the beacons you wish to configure or update: we generally test on the same tabletop, but it will work within a few metres.

(image of app screen with request to pair with beacon)

The app will scan for beacons nearby that are broadcasting. By default each Blue Sense Beacon will indicate its generic model name (e.g. Bluebar) and all beacons will indicate their serial number: as noted earlier, it's a good plan to write down the serial numbers of all beacons in a spreadsheet in case the external label on the case becomes damaged.

(image of scanning screen)

Click on the beacon you wish to configure.  The first time you use the app to configure a beacon you've not used with that installation of the app before, you'll be asked to pair with the beacon. Once you've done this the first time, you won't be asked to do it again.

You will be shown a configuration screen for the specific beacon.

(image of beacons details screen)

Click on 'Update' (the bottom left icon on the page) and the phone app will update the beacon with the settings you have configured in the Blue Sense Proximity Sense website. Click on the 'Refresh' icon (the  bottom centre icon on the page) and the new details will appear. 

The best way to confirm settings are taking effect is to configure the beacons once you have configured the SALSA app (link to 'setting up content') , and loaded it onto an Android phone. This should then be set up near the beacon you are configuring, and as changes are made using the Beacon Configuration Utility, the Android smartphone SALSA app will register the updated beacon nearby and indicate the presence of the changed beacon.

You have now configured the beacons, and they are ready for deployment in the field (link to deployment hints page from here).



