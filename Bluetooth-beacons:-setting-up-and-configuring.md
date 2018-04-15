Bluetooth beacons are required to trigger the SALSA app. The SALSA app is 'listening' for transmissions from bluetooth beacons configured to broadcast the correct output.

This guide explains how to set up and configure Bluetooth beacons: we describe the process used with Bluesense Networks' beacons used in the SALSA trials.

# What you'll need

* Bluetooth beacons: we used Bluesense Networks' [bluebar beacons](http://bluesensenetworks.com/product/bluebar-beacon/)
* Registration on Bluesense Networks' [ProximitySense website](http://proximitysense.com/). This is provided once you purchase beacons. You will need this to change the beacons' configuration parameters.
* Bluesense beacon app [Beacon Configuration Utility](https://itunes.apple.com/WebObjects/MZStore.woa/wa/viewSoftware?id=837933983) to set up the beacons. This only works on iOS (8.0 and later), the Android version of the app does not appear to work very well.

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

(2) Second, you need to set up the beacons on the Bluesense Networks' [ProximitySense website](http://proximitysense.com/). When you've purchased your beacons, these will be associated with you. Go to the website, and go through the list of beacons associated with you. If necessary, you may wish to set up groups for different beacons if they are to be used for different purposes, we will assume a simple model here.

 We have found the Bluesense staff to be very helpful in offering support, e.g. transferring ownership of beacons. 
Go to the website
GO to list of beacons


(instructions to be added here)