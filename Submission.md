### Creating a new app
#### Generation of certificates

##### Publisher certificate
* In Terminal, as instructed [here](http://developer.android.com/tools/publishing/app-signing.html) type: 
```
keytool -genkey -v -keystore [client].keystore -alias [client] -keyalg RSA -keysize 2048 -validity 10000
```
It should ask you a password. Please keep the password carefully.

##### Google Play Certificate
* In Google Play, go to the Services & APIs section of the app, and copy and paste the content of the `Base64-encoded RSA public key` and save it to a named `com.[client].[app]_.gkey`.

* Upload it to the S3 server in APP_/CERTIFICATES

#### Submission to Google Play
The process is quite simple. Just click on "+ Add new application" in [Google Play](https://play.google.com/apps/publish), and select "Prepare Store Listing". Then follow the instructions.

### Submitting a subscription
In [Google Play](https://play.google.com/apps/publish), after selecting an app and loading the .apk , select "In-app Products" on the left of the screen. Click on "+ Add new product", and select "Subscription". The Product ID has to be "yearlysubscription" or "monthlysubscription". 

Be very careful when you enter the price of the subscription, as it cannot be changed [for now](http://support.google.com/googleplay/android-developer/bin/answer.py?hl=en&answer=140504). If you need to change the price of a subscription, create a new in App Product, and add an incremental suffix after the original Product ID, for example "yearlysubscription2" or "monthlysubscription2". You will need to republish the app on Google Play for the new subscription(s) to replace the old one(s). Existing subscribers will still be charged at the old price.

If  you are using Librelio's Developer or Publisher [plans](http://www.librelio.com/#pricing), you do not need to set up your own server to handle subscriptions; otherwise, you need to do so.