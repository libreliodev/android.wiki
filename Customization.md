-
# Preparing the assets for customization
General design guidelines are given on the [Android website](http://developer.android.com/design/style/iconography.html). 

On Android, unlike on iOS, graphic files with different sizes should have the same name, but be located in different directories (see Supporting Multiple Screens in the [Android documentation](http://developer.android.com/guide/practices/screens_support.html)). We use the following directories:
* drawable-port: graphic elements for screens smaller than 960x720 px in portrait mode
* drawable-land: graphic elements for screens less that 960x720 px in landscape mode
* drawable-xlarge-port: elements for screens larger than 960x720 px in portrait mode
* drawable-xlarge-land: elements for screens larger than 960x720 px in landscape mode
* google-play: elements for google play

### Launcher Icon
The app launcher icon needs be named ic_launcher.png and to be provided in 3 different sizes:
* in directories drawable-port and drawable-land: 48x48px. [Exemple](https://github.com/Librelio/android/blob/master/res/drawable-land/ic_launcher.png)
* in directories drawable-xlarge-port and drawable-xlarge-land: 72x72px
* in directory google-play: 512x512px

### Splash screen
The splash screen appears briefly when the app is launched. It needs to be named startup_background.png, and to be provided in 4 versions:
* in directory drawable-port: 480x800px
* in directory drawable-land:  800x480 px
* in directory drawable-xlarge-port: 720x1280px
* in directory drawable-xlarge-land: 1280x720px

### Grid background
The  grid background needs to be named magazines_background.png and to be provided in 4 versions:
* in directory drawable-port: 480x800px
* in directory drawable-land:  800x480 px
* in directory drawable-xlarge-port: 720x1280px
* in directory drawable-xlarge-land: 1280x720px

# Updating the app in Eclipse
### 1- Replace the following elements:
*  assets directory
*  in res directory, all subdirectories ending with -port or -land
*  in res/values directory, application_.xml (unless it can be merged with AndroidManifest.xml?)

### 2- Rename the package in Eclipse:
As explained on [Stack Overflow](http://stackoverflow.com/questions/3697899/package-renaming-in-eclipse-android-project), press F2 on package name. 
![RenamePackage](RenamePackage.PNG)


### 3- Update AndroidManifest.xml:
Enter the new package name.