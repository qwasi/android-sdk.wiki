The QWASI Open Source Android SDK; which is distributed with either this GitHub repository, or through maven central. 

The QWASI OS Android SDK contains these main components.

[`qwasi.getInstance();`](#initalization)

[`qwasi.getContext();`](#initalization)

[`qwasi.qwasiWithConfig();`](#initalization)

[`qwasi.registerDevice();`](#registerDevice)

[`qwasi.setPushEnabled();`](#registerDevice)

[`qwasi.setLocationEnabled();`](#registerDevice)

[`qwasi.unregisterDevice();`](#registerDevice)

[`qwasi.fetchMessageForNotification();`]

[`qwasi.fetchUnreadMessage();`]

[`qwasi.postEvent();`]

[`qwasi.fetchLocationsNear();`]

[`qwasi.subcribeToChannel();`]

[`qwasi.sendMessage();`]

[`qwasi.setUserToken();`](#getters)

`qwasi.deviceValueKey();`

`qwasi.memberValueForKey();`

`qwasi.memberUserName();`

`qwasi.memberAuthUser();`

[`qwasi.interface();`](#interface)

### Initalization
<a id="initalization-hash"></a>

To start using the library you will need a pointer to a QWASI object; this object has many other interior classes that handle things like RPC client communication. To get the pointer to this object one needs to simply call `getInstance(Application Application);`. Where the application is application where your MainActivity exists. By default, the Qwasi object will try and configure itself from the shared Preferences stored by the PrefercesManager, after which it will load from a file if provided, and finally if both of those options fail it will load from the manifest meta-data.

```java
public static Qwasi getInstance(Application application);
public static Context getContext();
public Qwasi qwasiWithConfig(QwasiConfig config);
```

### DeviceRegister
<a id="device-hash"></a>

Registering a device is necessary when you first install your application. When doing this when this is the first time with passing nulls in the parameters will use default values. Saving the DeviceToken that is returned from the `onSuccess` on the `QwasiInterface` passed to the `Qwasi.deviceRegister`.  In order to get push Notifications your GCM token will need to be passed to the server by calling `Qwasi.setPushEnabled(Boolean boolean, QwasiInterface interface)`.

```java
Qwasi.registerDevice(String deviceToken, String name, String userToken, HashMap<String, Object> userInfo, QwasiInterface qwasiinterface);
Qwasi.setPushEnabled(Boolean pushEnabled, QwasiInterfae interface);
Qwasi.setLocationEnabled(boolean enabled);
Qwasi.unregisterDevice(String DeviceToken, QwasiInterface interface);
```

Most of these listed functions have multiple overloaded for different levels of information avaiable.

