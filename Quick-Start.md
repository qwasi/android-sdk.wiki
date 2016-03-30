# Android AcmePush Example
​
This tutorial walks you through creating the <span class="brand"<i class="fa fa-caret-right"></i>QWASI</span<i class="fa fa-caret-right"></i> Android Push Application in *Xcode* from our _AcmePush Project_.
​
### Requirements
​
To complete this tutorial, it is assumed you have knowledge of programming languages, the _Android SDK_, _Android Studio_ and have an account with _Google Developer_.
​
*  [Android SDK](http://developer.android.com/index.html)
​
*  Android 4.2.2 or greater
​
*  An Android Project that is configured for Google Cloud Messaging.  See the [Android Getting Started Guide](portal#doc?android-sdk)
​
*  **Android Studio** configured with the proper SDKs as described in [Android Getting Started Guide](portal#doc?android-sdk)
​
*  An Android device connected to your computer.
​
*  A <span class="brand"<i class="fa fa-caret-right"></i>QWASI</span<i class="fa fa-caret-right"></i> _App Id_ and _API Key_ from your [<span class="brand"<i class="fa fa-caret-right"></i>QWASI</span<i class="fa fa-caret-right"></i> Application](/portal#applications) that has GCM configured.
​
### Step 1 - Download the Project
​
*  Download and Save the project &nbsp;&nbsp;<a class="btn btn-primary" href="downloads/android-acmepush.zip"<i class="fa fa-caret-right"></i><span class="fa fa-cloud-download"<i class="fa fa-caret-right"></i></span<i class="fa fa-caret-right"></i> AcmePush Download</a<i class="fa fa-caret-right"></i>
​
*  Extract the project from the Archive and Open the *acmepush* directory in Android Studio.
​
*  The **sdk.aar** is included in the AcmePush project in the _libs_ directory.
​
### Step 2 - Update the AndroidManifest.xml file
​
Next, modify the `AndroidManifest.xml` to reflect your `appid`, `apikey`, `apiurl` and `gcm.senderid`.
​
```
<meta-data android:name="qwasi.appId" android:value="user:MYAPPLICATION"/<i class="fa fa-caret-right"></i>
<meta-data android:name="qwasi.apiKey" android:value="594fc3fcea3d790885a6c36"/<i class="fa fa-caret-right"></i>
<meta-data android:name="qwasi.apiUrl"
    android:value="https://developer.qwasi.com/v1"/<i class="fa fa-caret-right"></i>
<meta-data android:name="qwasi.gcm.senderid" android:value="{184681090477}" /<i class="fa fa-caret-right"></i>
​
```
​
### Step 3 - Modify MainActivity.java
​
*  <span class="brand"<i class="fa fa-caret-right"></i>QWASI</span<i class="fa fa-caret-right"></i> SDK initialization occurs in the `onCreate()` method of your `MainActivity.java`.
​
* Set the userToken to a unique identifier in the `deviceManager.registerDevice("+12223334455", this);`  We suggest you use a mobile phone number or other unique identifier for the device.  This can be done anywhere in your application.
​
### Step 4 - Connect your Device
​
*  You must have a physical device connected to your computer in order to receive push notifications in development.
​
*  Connect your Android Device to your computer with the USB cable.
​
### Step 5 - Compile and Run your App
​
* In _Android Studio_ make sure your Android device is connected to your Mac or PC
​
* In _Android Studio_ select Run <span class="fa fa-long-arrow-right"<i class="fa fa-caret-right"></i></span<i class="fa fa-caret-right"></i> Debug acmepush
​
### Step 6 - Send a Push via API
​
    curl -X POST -H Content-Type:application/json -H X-QWASI-API-KEY:YOUR_API_KEY -H X-QWASI-APP-ID:YOUR_APP_ID -H Cache-Control:no-cache -H -d '{
        "jsonrpc":"2.0",
        "id":1234,
        "method":"message.send",
        "params":{
            "notification": "hi there",
            "to": ["+14085551212"],
            "payload":"foobar"
        }
    }' https://api.qwasi.com/v1
​
<br/><br/>