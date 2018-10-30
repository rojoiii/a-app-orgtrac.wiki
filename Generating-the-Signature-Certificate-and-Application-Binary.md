In order to generate the application binary file (.apk) that we will publish to the Google Play Store we need to create a Keystore that we will use in Android Studio to digitally sign the binary file. The keystore file can be stored anywhere but I advise storing the keystore file, keystore password, keystore alias, and keystore alias password in a secure location NOT in the project.

The keystore we use must be useßd every time the application binary is generated. The only way to update the application binary in the Google Play Store requires uploading a new binary signed by the same signature file. It's important to protect this keystore and the data associated with it since it is the only way to update the binary in the store and it can be used nefariously if a bad party gets a hold of it.

We will generate the keystore and binary using Android Studio with our project opened.

### Generating Signature Certificate (The Keystore) and Generating Application Binary
***
The process of building an application binary includes signing it with a keystore. During the process of building the binary we have the ability to create a new keystore or using an existing keystore. The process will always be the same with the exception of the first time where we will create the new keystore. Subsequent binary generation for updates will involve selecting the keystore we created the first time.

We start by selecting _Build_ then choosing _Generate Signed Bundle / APK..._ in the dropdown.

![Build Dropdwon](https://github.com/rojoiii/a-app-orgtrac/blob/develop/images/sig_build_01.png)

We will be shown the **Generate Signed Bundle or APK** dialog. We will start by choosing _APK_ then clicking _Next_.

![Generate Signed Bundle or APK - Choose APK](https://github.com/rojoiii/a-app-orgtrac/blob/develop/images/sig_build_02.png)

The first time around we will need to create our organizaiton's keystore by clicking _Create new..._. If you have already created a keystore previously this screen will already be populated with the correct values or you will need to select _Choose existing_ and enter the values you created in the _Create new..._ steps that follow.

![Generate Signed Bundle or APK - Choose Create New](https://github.com/rojoiii/a-app-orgtrac/blob/develop/images/sig_build_03.png)

We will now see the **New Key Store** dialog. Here we will enter all the required information. In _Key store path_ be sure to pick a location that is secure and a name that makes sense to you, the example in the image is a good choice, do not use spaces, and preferably pick a location NOT in the project directory. You can leave _Validity (years)_ at 25 as this is the standard value. _Country Code (XX)_ for the United States of America is 01. The most important parts of this are the _Keystore password_ (first password on the screen), _Alias_, and the _Alias Password_ (second password on the screen). These are the values that you must know when choosing the keystore to sign the application binary with. These should be saved in a safe location and protected. When you are done
