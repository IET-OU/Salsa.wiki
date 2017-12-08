# Adding content to the Salsa app

The Salsa app is compiled with the content that it uses and so to add content means the need to recompile the app. To do this you’ll need a copy of the code and also a way of compiling it. Here’s a rundown of what you need to do to set up your environment:

1.	Install Java Development Kit (JDK) 7 or later I’ve installed 8: http://www.oracle.com/technetwork/java/javase/downloads/index.html
a.	Download this to your desktop (e.g. jdk-8u111-windows-x64.exe)
b.	Click on this file to install
c.	Set up JAVA_HOME path on your computer 
i.	Windows: right click on Computer->Properties->Advanced System Settings->Environment Variables->System Variables. “New…” : Variable name ‘JAVA_HOME’ Variable value: [path to where the main directory is, e.g. C:\Program Files\Java\jdk1.9.0_111]
2.	Install Android Studio: https://developer.android.com/sdk/index.html
3.	Create a folder on your C: Drive to store your working SALSA folder, e.g. “AndroidStudioProjects”
4.	Clone the code from GitHub: https://github.com/IET-OU/Salsa.git
 .	Click on “Clone or Download”
a.	Choose “Download zip”, if you are not familiar with using Git. This will download “Salsa-master.zip” to your computer.
b.	Unzip in your preferred place on your computer.
5.	Import the SalsaBeacons project into Android Studio.
 .	“Import project…”
a.	Go to the directory you’ve downloaded, go into it and at near the top you’ll find an Android Studio icon “Ok “ on this
b.	Check proxy settings in Android Studio (details here)
c.	Check JDK path is correct (File->Other Settings->Default Project Structure->JDK Location)

##  The XML config file/s
This file is found under/created in [your_install_directory]\SalsaBeacons\app\src\main\res\xml\ This is the default folder where the english content is placed and is named using the beacon identifier which follows the pattern of salsa_[major id]_[minor id].xml e.g. salsa_0_1.xml 
Make a copy of the beacon_template.xml file to give you a starting point. You’ll also find guidance, as comments, on what each tag is for.

**Translations IMPORTANT - the app won’t compile without a copy for each language present**

You’ll also need to create a copy of the XML config file for each language that the app is translated into. Each language copy resides in a separate directory marked with its language code e.g [your_install_directory]\SalsaBeacons\app\src\main\res\xml-fr\ for the french version. Within the XML config file for each language you’ll need to translate <title> as appropriate and also ensure the <uri> is pointing to the correct content. The other settings, <occurrence_validity_distance> and <occurrence_validity_period> can also be changed if need be but usually they should remain a direct copy of the default english version.
T- how to fork a project
- how to load to github
- how to make sure its synching on github so somebody else could pull down a copy from there
- how to change some of the GUI text (where this resides in the files)
- how to make sure the logo for the app is changed throughout (where this resides)
 
## The actual content
This is placed in [your_install_directory]\SalsaBeacons\app\src\main\assets\ and then referenced from the value you place in <uri> in any of the XML config files. The content to be placed in assets should be written in HTML5 and use relative links for all images, CSS and javascript.
The structure of the assets directory is as follows: 

assets
|---- beacons
|     |---- beacon_1_2
|     |     |---- audio
|     |     |     |---- audio.mp3
|     |     |---- content.html
|     |---- beacon_1_3
|     |     |---- content.html
|---- beacons-fr
|     |---- beacon_1_2
|     |     |---- audio
|     |     |     |---- audio.mp3
|     |     |---- content.html
|     |---- beacon_1_3
|     |     |---- content.html
|---- js
|     |---- kitkat_workaround.js
|---- styles
|     |---- styles.css
|---- images
|     |---- 3-stripe.png
|     |---- salsa-logo.png

## Recompiling the Salsa app
Once you’ve added new content or edited existing you’ll need to recompile the app to include this content. To do this you’ll need to:
1.	Goto Build -> Generate Signed APK… in Android Studio
2.	Use the file called myjavakeystore to generate the APK, located at: \\appleton\IET-Research-and-Scholarship\Innovating-Pedagogy-Programme\External\SALSA 194.2014\Team_Work_Area\WP2-beacon\keystore-for-app-signing - you may want to make a local copy of this
3.	Use Password Gorilla (ask a member of LTT team to set this up) to retrieve the Key alias, Key store password and Key password, found under Projects -> Salsa -> KeyStore
4.	Click next in the wizard in Android Studio after adding the key store details
5.	Then click Finish and wait for the APK to be built
6.	When it finishes click on the ‘Show in Explorer’ button of the dialog window that appears
7.	Copy and rename (to the appropriate version name) the generated app-release.apk file to appleton: \\appleton\IET-Research-and-Scholarship\Innovating-Pedagogy-Programme\External\SALSA 194.2014\Team_Work_Area\WP2-beacon\app-releases

## Installation guidance for the Salsa app
How to install the .apk file on an Android Phone
1.      On your phone, Go to security in settings and check “Unknown Sources” the security section is in different places on different devices, you might find it under the “General tab” is you’ve got one or possibly a section titled “Personal” so it might take a bit of browsing in the settings to find it.
2.      Go to your Gmail account on your device - You’ll need to use the “Gmail” app though as other apps such as “inbox” won’t allow you to install directly from them.
3.      Open the email with the .apk file attached and click on the .apk file attachment.
4.      Follow the on screen instructions to install it.


