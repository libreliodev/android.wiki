*** CURRENTLY BEING UPDATED FOR GRADLE ***


First, customize the app by following the instructions at https://github.com/libreliodev/android/wiki/Customization

### Building the app in Android Studio

### Building the app on the command line with Gradle

./gradlew assembleMagazinesMagazineRelease

//FIXME add signing instructions

### Building the app in Eclipse
#### 1- Replace the following elements:
*  assets directory
*  in res directory, all subdirectories ending with -port-nodpi or -land-nodpi
*  in res/values directory, application_.xml.

#### 2- Rename the package in Eclipse:
As explained on [Stack Overflow](http://stackoverflow.com/questions/3697899/package-renaming-in-eclipse-android-project), press F2 on package name. 
![RenamePackage](RenamePackage.PNG)


#### 3- Update AndroidManifest.xml:
Replace com.niveales.wind by your package name.