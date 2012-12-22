In order to create new apps for new magazines, you need to

1- Replace the following elements:
*  assets directory
*  in res directory, all subdirectories ending with -port or -land
*  in res/values directory, application_.xml (unless it can be merged with AndroidManifest.xml?)

2- Rename the package in Eclipse:
As explained on [Stack Overflow](http://stackoverflow.com/questions/3697899/package-renaming-in-eclipse-android-project), press F2 on package name. 


3- Update AndroidManifest.xml:
Enter the new package name.