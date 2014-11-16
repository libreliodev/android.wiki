*** CURRENTLY BEING UPDATED FOR GRADLE ***


Customize the app by following the instructions at https://github.com/libreliodev/android/wiki/Customization

### Building in Android Studio

Clone the sourcecode.

File > Import Project... > Select "/nomad-android/settings.gradle"

Click the green Run button

### Building with Gradle on the command line

`./gradlew assembleMagazinesMagazineDebug`

OR

`./gradlew assembleMagazinesMagazineRelease`

The APK will be in `main/build/outputs/apk/`

//FIXME add signing instructions