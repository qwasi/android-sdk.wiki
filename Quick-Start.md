# Android Open Source Example
​
This tutorial walks you through creating the <span class="brand"<i class="fa fa-caret-right"></i>QWASI</span<i class="fa fa-caret-right"></i> Android Push Application in Android Studio.
​
### Requirements
​
To complete this tutorial, it is assumed you have knowledge of programming languages, the _Android SDK_, _Android Studio_ and have an account with _Google Developer_.
​
*  [Android SDK](http://developer.android.com/index.html)
​
*  Android SDK Version 19 or higher
​
*  An **Android Studio** with the proper SDKs installed and a Android Project that is configured for Google Cloud Messaging.   See the [Android Getting Started Guide](Getting Started)
​
*  An Android device connected to your computer.
​
*  A <span class="brand"<i class="fa fa-caret-right"></i>QWASI</span<i class="fa fa-caret-right"></i> _App Id_ and _API Key_ from your [<span class="brand"<i class="fa fa-caret-right"></i>QWASI</span<i class="fa fa-caret-right"></i> Application]() that has GCM configured.
​

### Step 1 - Add the Project to your Application's Gradle
*  Add ```compile: 'com.qwasi:QwasiSDK:2.1.20'``` to your dependencies 
​
*  also include ```compile: com.google.android.gms:play-services-gcm:8.4.0```

### Step 2 - Update the AndroidManifest.xml file
​
Next, modify the `AndroidManifest.xml` to reflect your `appid`, `apikey`, `apiurl` and `gcm.senderid`.
​
```
<meta-data android:name="appID" android:value="<hexdecimal appid>"/>
<meta-data android:name="apiKey" android:value="<hexdecimal apikey>"/>
<meta-data android:name="apiUrl"
    android:value="https://sandbox.qwasi.com:8443/v1"/>
<meta-data android:name="gcm_senderid" android:value="<your gcm sender id here> "/>
<!--senderid needs to be escaped with a "\ "to make android operating system to be a string-->
​<meta-data android:name="GCMListener" android:value="<custom listener name>"/>
<receiver
            android:name="com.google.android.gms.gcm.GcmReceiver"
            android:exported="true"
            android:permission="com.google.android.c2dm.permission.SEND" >
            <intent-filter>
                <action android:name="com.google.android.c2dm.intent.RECEIVE" />
                <category android:name="<your package name here>"/>
            </intent-filter>
        </receiver>
        <!--this can be pointed at a custom implentation of QwasiGCMListener-->
        <service
            android:name="com.qwasi.sdk.QwasiGCMDefault"
            android:exported="false" >
            <intent-filter>
                <action android:name="com.google.android.c2dm.intent.RECEIVE" />
                <category android:name="<your package name here>"/>
            </intent-filter>
        </service>
        <!--These are optional if your app will be using Locations or Beacons-->
        <service android:name="com.qwasi.sdk.QwasiGeofencehandler"
            android:enabled="true">
        </service>
        <service android:name="com.qwasi.sdk.QwasiBeacons" android:enabled="true"/>
```
​
### Step 3 - Modify MainActivity.java
​
*  <span class="brand"<i class="fa fa-caret-right"></i>QWASI</span<i class="fa fa-caret-right"></i> SDK initialization occurs in the `onCreate()` method of your `MainActivity.java`.
​
* Get a Qwasi Object by calling ```Qwasi.getInstance(Application)```. Followed by ```Qwasi.qwasiWithConfig(new QwasiConfig(this))```.

* Setting ```Qwasi.useLocalNotifications``` to true will make the SDK use the default handler.

* QWASI Library uses SharedPreferences from PreferenceManager, Objects and settings will be loaded by default from there. Custom settings will be saved to this preferences such that messages can be retrieved on closed application state

* Because of the Asyncous structure of the SDK, Interfaces/Callbacks are provided for successful or failure states on most QWASI methods. Devices must be Registered for most functions, so in order to insure code is executed in the required order please use Interfaces.
 
* Calling ```Qwasi.deviceRegister()``` with a null in any of the objects will use the default; if the device token is null one will be created for you.

* Additionally to set your device so that it can receive push notifications, you must call ```Qwasi.setPushEnable(Boolean, QwasiInterface).```

### Step 4 - Connect your Device​
*  You must have a physical device connected to your computer in order to receive push notifications in development.
​
*  Connect your Android Device to your computer with the USB cable.

### Step 5 - Compile and Run your App​
* In _Android Studio_ make sure your Android device is connected to your Mac or PC
​
* In _Android Studio_ select Run <span class="fa fa-long-arrow-right"<i class="fa fa-caret-right"></i></span<i class="fa fa-caret-right"></i> Debug your application

### Step 6 - Send a Push via API
​
```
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
```
<br/><br/>