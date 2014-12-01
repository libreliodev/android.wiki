1. Clone the sourcecode.

2. Customize the app by following the instructions at https://github.com/libreliodev/android/wiki/Customization

### Building in Android Studio

_**Please note that you will need a recent version of Android Studio such as 1.0 RC2 or newer.**_

File > Import Project... > Select "/nomad-android/settings.gradle"

Click the green Run button

### Building with Gradle on the command line

`./gradlew assembleMagazinesMagazineDebug`

OR

`./gradlew assembleMagazinesMagazineRelease`

The APK will be in `main/build/outputs/apk/`

//FIXME add signing instructions