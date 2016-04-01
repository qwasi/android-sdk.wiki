The QWASI Open Source Android SDK; which is distributed with either this GitHub repository, or through maven central. 

The QWASI OS Android SDK contains these main components.

[`qwasi.getInstance();`](#initalization)

[`qwasi.getContext();`](#initalization)

[`qwasi.qwasiWithConfig();`](#initalization)

[`qwasi.registerDevice();`](#registerDevice)

[`qwasi.setPushEnabled();`](#registerDevice)

[`qwasi.setLocationEnabled();`](#registerDevice)

[`qwasi.unregisterDevice();`](#registerDevice)

[`qwasi.fetchMessageForNotification();`](#messaging)

[`qwasi.fetchUnreadMessage();`](#messaging)

[`qwasi.subcribeToChannel();`](#messaging)

[`qwasi.sendMessage();`](#messaging)

[`qwasi.postEvent();`](#events)

[`qwasi.fetchLocationsNear();`](#locations)

[`qwasi.setUserToken();`](#getters)

[`qwasi.deviceValueKey();`](#getters)

[`qwasi.memberValueForKey();`](#getters)

[`qwasi.memberUserName();`](#getters)

[`qwasi.memberAuthUser();`](#getters)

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

Most of these listed functions have multiple overloaded for different levels of information available.

### Messaging
<a id="messaging-hash"></a>

The QWASI SDK allows for numerous methods to handle creating, and receiving messages. Most messages delievered by the SDK will be as push notifications. However if the application is not running at all, or push notifications are turned off, messages can be retrieved by using `Qwasi.fetchUnreadMessage()` this allows for messages that were fetched when the application is closed as well. The method `Qwasi.fetchMessageForNotification(String messageId);` is mainly used within the SDK to fetch Rich Content from the server; however if a notification's hexadecimal identifier is known it can be fetched manually. Messages can be sent or received by a large number of devices that are subscribed to a channel. these channels can be added to or removed from the device by calling the method `Qwasi.subscribeToChannel(String Channelname);`. Messages can also be sent between devices, just like they would be from the created and sent from the API; using the `Qwasi.sendMessage(QwasiMessage message, Sring userToken, QwasiInterface interface);`.

```java
Qwasi.sendMessage(QwasiMessage message, String userToken, QwasiInterface interface);
Qwasi.subscribeToChannel(String channel);
Qwasi.unsubscribeFromChannel(String channel);
Qwasi.fetchMessageForNotification(String msgId, QwasiInterface interface);
Qwasi.fetchUnreadMessage(QwasiInterface interface);
```

### Events
<a id="events-hash"></a>

### Locations
<a id="locations-hash"></a>

### Setters/Getters
<a id="getters-hash"></a>

### Interface
<a id="interface-hash"></a>

`Qwasi.QwasiInterface` is provided as a way to handle the Asynchronous Network functions as callbacks for when these functions are successful, or failure. This can allow functions to be called in a Synchronous methodology.  The Object passed back `onSuccess` can be a wide number of types, including QwasiError, as a NoError. Many of these Objects should be saved as the application requires. OnFailure method only returns with a `QwasiError` attempting to explain what went wrong with the method.   

```java
public interface QwasiInterface{
   void onSuccess(Object object);
   void onFailure(QwasiError error);
}
``` 
