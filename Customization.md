### Preparing the assets for customization
General design guidelines are given on the [Android website](http://developer.android.com/design/style/iconography.html). 

On Android, unlike on iOS, graphic files with different sizes should have the same name, but be located in different directories (see Supporting Multiple Screens in the [Android documentation](http://developer.android.com/guide/practices/screens_support.html)). We use the following directories:
* drawable-normal-port: elements for screens larger than 470dp x 320dp in portrait mode
* drawable-normal-land: elements for screens larger than 470dp x 320dp in landscape mode
* drawable-large-port: elements for screens larger than 640dp x 480dp dp in portrait mode
* drawable-large-land: elements for screens larger than 640dp x 480dp in landscape mode
* drawable-xlarge-port: elements for screens larger than 960dp x720dp in portrait mode
* drawable-xlarge-land: elements for screens larger than 960dp x720dp in landscape mode
* drawable-port: graphic elements for other screens in portrait mode
* drawable-land: graphic elements for other screens in in landscape mode
* google-play: elements for google play

#### Launcher Icon
The app launcher icon needs be named ic_launcher.png and to be provided in 5 different sizes:
* drawable-mdpi - 48 x 48px
* drawable-hdpi - 72 x 72px
* drawable-xhdpi - 96 x 96px
* drawable-xxhdpi - 144 x 144px
* in directory google-play: 512x512px

#### Splash screen
The splash screen appears briefly when the app is launched. It needs to be named startup_background.png, and to be provided in 4 versions:
* in directory drawable-port: 320x480px
* in directory drawable-normal-port: 480x800px
* in directory drawable-large-port: 600x976px
* in directory drawable-large-land: 1024x552 px
* in directory drawable-xlarge-port: 800x1232px
* in directory drawable-xlarge-land: 1280x752px

#### Grid background
The  grid background needs to be named magazines_background.png and to be provided in 4 versions:
* in directory drawable-port: 320x480px
* in directory drawable-land: 480x320px
* in directory drawable-normal-port: 480x800px
* in directory drawable-normal-land: 800x480px
* in directory drawable-large-port: 600x976px
* in directory drawable-large-land: 1024x552 px
* in directory drawable-xlarge-port: 800x1232px
* in directory drawable-xlarge-land: 1280x752px

### Customizing the app in Eclipse
#### 1- Replace the following elements:
*  assets directory
*  in res directory, all subdirectories ending with -port or -land
*  in res/values directory, application_.xml

#### 2- Rename the package in Eclipse:
As explained on [Stack Overflow](http://stackoverflow.com/questions/3697899/package-renaming-in-eclipse-android-project), press F2 on package name. 
![RenamePackage](RenamePackage.PNG)


#### 3- Update AndroidManifest.xml:
Enter the new package name.