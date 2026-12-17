---
title: AppsFlyerLib
excerpt: ''
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
---
## Overview

`AppsFlyerLib` is the main class of the AppsFlyer Android SDK, and encapsulates most of the methods.

Go back to the [SDK reference index](doc:android-sdk-reference).

#### Import the library

```java
import com.appsflyer.AppsFlyerLib;
```



#### Access the SDK instance

Access the SDK singleton instance:

```java
AppsFlyerLib appsflyer = AppsFlyerLib.getInstance();
```



## Methods

### addPushNotificationDeepLinkPath

**Method signature**

```java
void addPushNotificationDeepLinkPath(java.lang.String... deepLinkPath)
```



**Description**  
Configures how the SDK extracts deep link values from push notification payloads.

**Input arguments**

| Type        | Name           | Description                                                               |
| :---------- | :------------- | :------------------------------------------------------------------------ |
| `String...` | `deepLinkPath` | An array of `String`s that corresponds to the JSON path of the deep link. |

**Returns**  
`void`.

**Usage example**  
Basic configuration:

```java
AppsFlyerLib.getInstance().addPushNotificationDeepLinkPath("af_push_link");
```
```kotlin
AppsFlyerLib.getInstance().addPushNotificationDeepLinkPath("af_push_link")
```



Advanced configuration:

```java
AppsFlyerLib.getInstance().addPushNotificationDeepLinkPath("deeply", "nested", "deep_link");
```
```kotlin
AppsFlyerLib.getInstance().addPushNotificationDeepLinkPath("deeply", "nested", "deep_link")
```



This call matches the following payload structure:

```json
{
  "deeply": {
    "nested": {
      "deep_link": "https://yourdeeplink2.onelink.me"
    }
  }
}
```



### anonymizeUser

**Method signature**

```java
void anonymizeUser(boolean shouldAnonymize)
```



**Description**  
Anonymize a user's installs, events, and sessions.

**Input arguments**

| Type      | Name              | Description          |
| :-------- | :---------------- | :------------------- |
| `boolean` | `shouldAnonymize` | Defaults to `false`. |

**Returns**  
`void`

**Usage example**

```java
AppsFlyerLib.getInstance().anonymizeUser(true);
```
```kotlin
AppsFlyerLib.getInstance().anonymizeUser(true)
```



### appendParametersToDeepLinkingURL

**Method signature**

```java
void appendParametersToDeepLinkingURL(java.lang.String contains,
                                                      java.util.Map<java.lang.String,java.lang.String> parameters)
```



**Description**  
Enables app owners using App Links for deep linking (without OneLink) to attribute sessions initiated via a domain associated with their app. 

> 🚧 
> 
> Call this method before calling [`start`](#start)

You must provide the following parameters in the `parameters` `Map`:

- `pid`
- `is_retargeting` must be set to `true`

**Input arguments**

| Type                  | Name         | Description                                               |
| :-------------------- | :----------- | :-------------------------------------------------------- |
| `String`              | `contains `  | A string contained in the deep link URL                   |
| `Map<String, String>` | `parameters` | Attribution parameters to be appended to the matched URLs |

**Returns**  
`void`

**Usage example**

```java
HashMap<String, String> urlParameters = new HashMap<>();
urlParameters.put("pid", "exampleDomain"); // Required
urlParameters.put("is_retargeting", "true"); // Required
AppsFlyerLib.getInstance().appendParametersToDeepLinkingURL("example.com", urlParameters);
```
```kotlin
AppsFlyerLib.getInstance().appendParametersToDeepLinkingURL("example.com",
mapOf("pid" to "exampleDomain", "is_retargeting" to "true")) // Required
```



In the example above, the resulting attribution URL sent to AppsFlyer servers is:

```
example.com?pid=exampleDomain&is_retargeting=true
```



### disableAppSetId
<span class="annotation-added">Added in v6.17.0</span>

**Method signature**
```java
void disableAppSetId()
```
**Description**
Disable the collection of AppSet ID.

**Returns**
`void`



### disableAutomaticDeferredDeepLink
<span class="annotation-added">Added in v7.1.0</span>

**Method signature**

```java
void disableAutomaticDeferredDeepLink()
```

**Description**  
Stops the SDK from sending the Deferred Deep Linking (DDL) request automatically. Use it together with [`performDeferredDeepLinking`](#performdeferreddeeplinking) when the app must wait, for example for user consent, before the request is sent. Direct deep links are still delivered as usual.

Call this method before `init()`, on every launch. The setting isn't saved between launches. If you call it after `init()`, the SDK logs a warning and still applies the setting.

You can also enable this behavior with `"disable_automatic_deferred_deeplink": true` in [`af_init_config.json`](https://dev.appsflyer.com/hc/docs/integrate-android-sdk-7#configuring-the-sdk-with-af_init_configjson).

For the full flow, see [Deferred deep linking in manual mode](https://dev.appsflyer.com/hc/docs/dl_android_unified_deep_linking#deferred-deep-linking-in-manual-mode).

**Returns**  
`void`

**Usage example**

```java Java
AppsFlyerLib.getInstance().disableAutomaticDeferredDeepLink();
AppsFlyerLib.getInstance().subscribeForDeepLink(deepLinkListener);
AppsFlyerLib.getInstance().init("<YOUR_DEV_KEY>", null, this);
```
```kotlin Kotlin
AppsFlyerLib.getInstance().disableAutomaticDeferredDeepLink()
AppsFlyerLib.getInstance().subscribeForDeepLink(deepLinkListener)
AppsFlyerLib.getInstance().init("<YOUR_DEV_KEY>", null, this)
```

### enableFacebookDeferredApplinks

**Method signature**

```java
void enableFacebookDeferredApplinks(boolean isEnabled)
```

**Description**  
Enable the collection of Facebook Deferred AppLinks. Requires Facebook SDK and Facebook app on target/client device.

This API must be invoked before initializing the AppsFlyer SDK in order to function properly.  
**Input arguments**

| Type      | Name         | Description                                                             |
| :-------- | :----------- | :---------------------------------------------------------------------- |
| `boolean` | `isEnabled ` | Should Facebook's deferred app links be processed by the AppsFlyer SDK. |

**Returns**  
`void`

### enableLocationCollection

<span class="annotation-removed">Removed in V6.8.0</span>

**Method signature**

```java
AppsFlyerLib enableLocationCollection(boolean flag)
```

**Description**  
Enable the AppsFlyer SDK to collect the last known location. Requires `ACCESS_COARSE_LOCATION` and `ACCESS_FINE_LOCATION` Manifest permissions.

**Input arguments**

| Type      | Name    | Description |
| :-------- | :------ | :---------- |
| `boolean` | `flag ` |             |

**Returns**  
`void`

### enableTCFDataCollection

**Method signature**

```java
AppsFlyerLib enableTCFDataCollection (boolean flag)
```

**Description**

Enable the collection of Transparency and Consent Framework (TCF) data from `SharedPreferences`. The data was placed in `SharedPreferences` by the device TCF v2.2/2.3 compatible Consent Management Platform (CMP).

**Input arguments**

| Type | Name | Description |
| --- | --- | --- |
| boolean | flag | A boolean value to enable (`true`) or disable (`false`) the collection of TCF data. The SDK collects TCF data when the flag is set to `true`. |

**Returns**
`void`

### getAppsFlyerUID

**Method signature**

```java
java.lang.String getAppsFlyerUID(Context context)
```



**Description**  
Get AppsFlyer's unique device ID. The SDK generates an AppsFlyer unique device ID upon app installation. When the SDK is started, this ID is recorded as the ID of the first app install.

**Input arguments**

| Type      | Name       | Description                     |
| :-------- | :--------- | :------------------------------ |
| `Context` | `context ` | Application / Activity context. |

**Returns**  
AppsFlyer's unique device ID.

**Usage example**

```java Java
String appsFlyerId = AppsFlyerLib.getInstance().getAppsFlyerUID(this);
```
```kotlin Kotlin
String appsFlyerId = AppsFlyerLib.getInstance().getAppsFlyerUID(this)
```



### getAttributionId

**Method signature**

```java
java.lang.String getAttributionId(Context context)
```



**Description**  
Get the Facebook attribution ID, if one exists.

**Input arguments**

| Type      | Name      | Description                     |
| :-------- | :-------- | :------------------------------ |
| `Context` | `context` | Application / Activity context. |

**Returns**  
`void`

**Usage example**

```java Java
String attributionId = AppsFlyerLib.getInstance().getAttributionId(this);
```
```kotlin Kotlin
String attributionId = AppsFlyerLib.getInstance().getAttributionId(this)
```



### getHostName

**Method signature**

```java
java.lang.String getHostName()
```



**Description**  
Get the host name.  
Default value is "appsflyer.com"

**Input arguments**  
This function takes no parameters.

**Returns**

| Type     | Description             |
| :------- | :---------------------- |
| `String` | Currently set hostname. |

**Usage example**

### getHostPrefix

**Method signature**

```java
java.lang.String getHostPrefix()
```



**Description**  
Get the custom set host prefix.

**Input arguments**  
This function takes no parameters.

**Returns**  
Host prefix.

### getInstance

**Method signature**

```java
AppsFlyerLib getInstance()
```



**Description**  
Returns the SDK instance, through which you can access the methods described in this document.

**Input arguments**  
This function takes no parameters.

**Returns**  
AppsFlyerLib singleton instance.

### getOutOfStore

**Method signature**

```java
java.lang.String getOutOfStore(Context context)
```



**Description**  
Get the third-party app store referrer value.

**Input arguments**

| Type      | Name       | Description                     |
| :-------- | :--------- | :------------------------------ |
| `Context` | `context ` | Application / Activity context. |

**Returns**  
`AF_Store` value.

### getSdkVersion

**Method signature**

```java
java.lang.String getSdkVersion()
```



**Description**  
Get the AppsFlyer SDK version used in app.

**Input arguments**  
This function takes no parameters.

**Returns**  
AppsFlyer SDK version.

### init

**Method signature**

```java
AppsFlyerLib init(java.lang.String key,
                                  AppsFlyerConversionListener conversionDataListener,
                                  Context context)
```



**Description**  
Use this method to initialize AppsFlyer SDK. This API should be called inside the Application's `onCreate` method.

**Input arguments**

| Type                              | Name                     | Description                                                                                                  |
| :-------------------------------- | :----------------------- | :----------------------------------------------------------------------------------------------------------- |
| `String`                          | `key`                    | AppsFlyer dev key                                                                                            |
| `AppsFlyerConversionDataListener` | `conversionDataListener` | (Optional) implement the AppsFlyerConversionDataListener to access AppsFlyer's conversion data. Can be null. |
| `Context`                         | `context`                | Application Context.                                                                                         |

**Returns**  
`void`

**Usage example**  
See [initializing the SDK](doc:integrate-android-sdk#initializing-the-android-sdk).

### isPreInstalledApp

**Method signature**

```java
boolean isPreInstalledApp(Context context)
```

**Description**  
Boolean indicator for preinstall by Manufacturer.

**Input arguments**

| Type      | Name       | Description                     |
| :-------- | :--------- | :------------------------------ |
| `Context` | `context ` | Application / Activity context. |

**Returns**  
`boolean`.

**Usage example**

### isStopped

**Method signature**

```java
boolean isStopped()
```

**Description**  
Check if the SDK was stopped.

**Input arguments**  
This function takes no parameters.

**Returns**

| Type       | Description                           |
| :--------- | :------------------------------------ |
| `boolean ` | `true` if stopped, `false` otherwise. |

**Usage example**


### logAdRevenue

<span class="annotation-added">Added in v6.15.0</span>
**Method signature**

```java

public abstract void logAdRevenue(
            @NonNull AFAdRevenueData adRevenueData, 
            @Nullable Map<String, Object> additionalParameters
    );
```

**Description**

The method sends an ad revenue event to AppsFlyer. See more information in [Ad revenue](doc:ad-revenue-1).

**Input parameters**

| Name | Type | Description |
| --- | --- | --- |
| `adRevenueData` | [`AFAdRevenueData`](#afadrevenuedata) | An object that encapsulates all the mandatory parameters of the adRevenue event. The object is passed to the logAdRevenue method. |
| `additionalParameters` | Map<String, Object> | An optional dictionary containing additional parameters to log with the adRevenue event. |

**Returns**

`void`.

#### AFAdRevenueData

An object that encapsulates all mandatory `adRevenue` data received from the mediation network.

**Definition**

```kotlin
data class AFAdRevenueData(
    val monetizationNetwork: String,
    val mediationNetwork: MediationNetwork,
    val currencyIso4217Code: String,
    val revenue: Double
)
```

**AFAdRevenueData parameters**

| Name | Type | Description |
| --- | --- | --- |
| `monetizationNetwork` | String | The monetization network name. |
| `mediationNetwork` | [`MediationNetwork`](#mediationnetwork) | The mediation network enum. |
| `currencyIso4217Code` | String | The ad revenue event currency is a String validated against currencyIso4217Code |
| `revenue` | Double | The ad revenue event amount. |

#### MediationNetwork

| Name | Type | Comments |
| --- | --- | --- |
| ironsource | String |  |
| applovinmax | String |  |
| googleadmob | String |  |
| fyber | String |  |
| appodeal | String |  |
| admost | String |  |
| topon | String |  |
| tradplus | String |  |
| yandex | String |  |
| chartboost | String |  |
| unity | String |  |
| customMediation | String | The mediation solution is not on the list of supported mediation partners. |
| directMonetizationNetwork | String | The app integrates directly with monetization networks without mediation. |

### logEvent

**Method signature**

```java
void logEvent(Context context,
                              java.lang.String eventName,
                              java.util.Map<java.lang.String,java.lang.Object> eventValues)
```



**Description**  
Log an in-app event.

**Input arguments**

| Type      | Name           | Description                    |
| :-------- | :------------- | :----------------------------- |
| `Context` | `context `     | Application / Activity context |
| `String`  | `eventName `   | Event name                     |
| `Map`     | `eventValues ` | Event values                   |

**Returns**  
`void`

**Usage example**

### logEvent

**Method signature**

```java
void logEvent(Context context,
                              java.lang.String eventName,
                              java.util.Map<java.lang.String,java.lang.Object> eventValues,
                              AppsFlyerRequestListener listener)
```



**Description**  
Same as logEvent, with AppsFlyerRequestListener. `HttpURLConnection.HTTP_OK` from  
 server will invoke the AppsFlyerRequestListener#onSuccess()  
 method. AppsFlyerRequestListener#onError(int, String) will return  
 the error in case one occurs

**Input arguments**  
This function takes no parameters.  
**Returns**  
`void`

**Usage example**

### logLocation

**Method signature**

```java
void logLocation(Context context,
                                 double latitude,
                                 double longitude)
```



**Description**  
Manually log the location of the user.

This method creates an `af_location_coordinates` in-app event, with the `af_lat` and `af_long` event parameters.

**Input arguments**

| Type      | Name         | Description                    |
| :-------- | :----------- | :----------------------------- |
| `Context` | `context `   | Application / Activity context |
| `double`  | `latitude `  | Latitude                       |
| `double`  | `longitude ` | Longitude                      |

**Returns**  
`void`

**Usage example**

### logSession

**Method signature**

```java
void logSession(Context ctx)
```



**Description**  
If your app is a background utility app, you can use this API in your Activity’s onCreate() to manually log and send a session.

**Input arguments**

| Type      | Name  | Description                    |
| :-------- | :---- | :----------------------------- |
| `Context` | `ctx` | Application / Activity context |

**Usage example**

```java Java
public void logSession(Context context);
```
```kotlin Kotlin
public void logSession(Context context)
```



**Returns**  
`void`

### onPause

**Method signature**

```java
void onPause(Context context)
```



**Description**  
For Cocos2dx platform only  
 Cocos2dx has his own applicationDidEnterBackground event.  
 Therefore 'onPause' will be called from C++ by JNI

**Input arguments**

| Type      | Name       | Description                    |
| :-------- | :--------- | :----------------------------- |
| `Context` | `context ` | Application / Activity context |

**Returns**  
`void`

**Usage example**

### performDeferredDeepLinking
<span class="annotation-added">Added in v7.1.0</span>

**Method signature**

```java
void performDeferredDeepLinking()
```

**Description**  
Sends the Deferred Deep Linking (DDL) request when the automatic request is turned off with [`disableAutomaticDeferredDeepLink`](#disableautomaticdeferreddeeplink). The result is delivered to [`onDeepLinking`](https://dev.appsflyer.com/hc/docs/deeplinklistener#ondeeplinking), the same as in automatic mode.

The SDK sends the request only if all of the following are true. Otherwise the call does nothing and the SDK logs a warning:

- `disableAutomaticDeferredDeepLink()` was called before `init()`.
- This is the first launch of the install. A call after `start()` in the same process also counts.
- A `DeepLinkListener` is registered with `subscribeForDeepLink`.
- No direct deep link was handled before the call.
- The request wasn't already sent. The SDK sends at most one DDL request per install, so a second call does nothing.

Calling this method before `init()` logs an error and sends nothing.

The method returns right away. The checks run asynchronously.

For the full flow, see [Deferred deep linking in manual mode](https://dev.appsflyer.com/hc/docs/dl_android_unified_deep_linking#deferred-deep-linking-in-manual-mode).

**Returns**  
`void`

**Usage example**

```java Java
// After the user responds to your consent screen
AppsFlyerLib.getInstance().performDeferredDeepLinking();
AppsFlyerLib.getInstance().start(this);
```
```kotlin Kotlin
// After the user responds to your consent screen
AppsFlyerLib.getInstance().performDeferredDeepLinking()
AppsFlyerLib.getInstance().start(this)
```

### performOnAppAttribution

<span class="annotation-deprecated">Deprecated since V6.3.2</span>  
**Method signature**

```java
void performOnAppAttribution(Context context,
                                             java.net.URI link)
```



**Description**  
Used to manually resolve deep links.

**Input arguments**

| Type           | Name       | Description                    |
| :------------- | :--------- | :----------------------------- |
| `Context`      | `context ` | Application / Activity context |
| `java.net.URI` | `link `    | Link to resolve                |

**Returns**  
`void`

**Usage example**

```java Java
AppsFlyerLib.getInstance().performOnAppAttribution(context, uri);
```
```kotlin Kotlin
AppsFlyerLib.getInstance().performOnAppAttribution(context, uri)
```



### performOnDeepLinking

<span class="annotation-added">Added in V6.3.1+</span>

**Method signature**

```java
 public void performOnDeepLinking(@NonNull Intent intent, @NonNull Context context);
```



**Description**  
Enables manual triggering of deep link resolution. This method allows apps that are delaying the call to start to resolve deep links before the SDK starts.

- If a `DeepLinkListener` is registered, supports both deferred and direct deep linking
- If a `AppsFlyerConversionListener` is registered, only supports direct deep linking

It's recommended to call this from an `Activity`'s `onResume`, for activities that can be launched via deep linking.  
**Note**: Direct deep links processed by this API will not be reported to the server.

**Usage example**

```java
@Override
protected void onResume() {
  super.onResume();

  AppsFlyerLib appsflyer = AppsFlyerLib.getInstance();
  appsflyer.performOnDeepLinking(getIntent(),this);
}
```



**Input arguments**

| Type      | Name       | Description                     |
| :-------- | :--------- | :------------------------------ |
| `Intent`  | `intent `  |                                 |
| `Context` | `context ` | Application / Activity context. |

**Returns**  
`void`

### registerConversionListener

**Method signature**

```java
void registerConversionListener(Context context,
                                                AppsFlyerConversionListener conversionDataListener)
```



**Description**  
Register a [conversion data listener](doc:conversion-data-android). You can also use [`init`](#init) to register the listener.

**Input arguments**

| Type                          | Name                     | Description                                           |
| :---------------------------- | :----------------------- | :---------------------------------------------------- |
| `Context`                     | `context `               | Application / Activity context.                       |
| `AppsFlyerConversionListener` | `conversionDataListener` | The `AppsFlyerConversionListener` object to register. |

**Returns**  
`void`

**Usage example**

```java Java
// conversionDataListener is an object of type AppsFlyerConversionListener.
AppsFlyerLib.getInstance().registerConversionListener(getApplicationContext(), conversionDataListener);
```
```kotlin Kotlin
// conversionDataListener is an object of type AppsFlyerConversionListener.
AppsFlyerLib.getInstance().registerConversionListener(getApplicationContext(), conversionDataListener)
```



Here's an [example implementation](doc:conversion-data-android#organic-vs-non-organic-conversions) of `AppsFlyerConversionListener`.

### registerValidatorListener (LEGACY)

**Method signature**

```java
void registerValidatorListener(Context context,
                                               AppsFlyerInAppPurchaseValidatorListener validationListener)
```



**Description**  
Register a validation listener for the `validateAndLogInAppPurchase` API.

**Input arguments**

| Type                                      | Name                 | Description                                                       |
| :---------------------------------------- | :------------------- | :---------------------------------------------------------------- |
| `Context`                                 | `context`            | Application / Activity context.                                   |
| `AppsFlyerInAppPurchaseValidatorListener` | `validationListener` | The `AppsFlyerInAppPurchaseValidatorListener` object to register. |

**Returns**  
`void`

**Usage example**

### sendAdRevenue (LEGACY)
<span class="annotation-deprecated">Deprecated in v6.15.0</span>  

(Supported until SDK v6.14.2 For versions including and above v6.15.0 use [`logAdRevenue`](#logadrevenue))

**Method signature**

```java
void sendAdRevenue(Context context,
                                   java.util.Map<java.lang.String,java.lang.Object> eventValues)
```



**Description**

**Input arguments**

| Type                  | Name                 | Description                     |
| :-------------------- | :------------------- | :------------------------------ |
| `Context`             | `context`            | Application / Activity context. |
| `Map<String, Object>` | `validationListener` |                                 |

**Returns**  
`void`

### sendPushNotificationData

**Method signature**

```java
void sendPushNotificationData(Activity activity)
```



**Description**  
Measure and get data from push-notification campaigns. Call this method inside the `onCreate` method of `Activity`s that are launched from push notifications.

**Input arguments**

| Type       | Name       | Description                                            |
| :--------- | :--------- | :----------------------------------------------------- |
| `Activity` | `activity` | The `Activity` which is launched via the notification. |

**Returns**  
`void`.

### setAdditionalData

> 📘
> Calling `setAdditionalData` before first launch will have the additional data included in installs, sessions, as well as in-app events.

**Method signature**

```java
void setAdditionalData(java.util.Map<java.lang.String,java.lang.Object> customData)
```



**Description**  
Use to add custom data to events' payload. It will appear in raw-data reports.  
**Input arguments**

| Type      | Name         | Description |
| :-------- | :----------- | :---------- |
| `HashMap` | `customData` |             |

**Returns**  
`void`.

### setAndroidIdData

**Method signature**

```java
void setAndroidIdData(java.lang.String aAndroidId)
```



**Description**  
By default, IMEI and Android ID are not collected by the SDK if the Android version is higher than KitKat (4.4) and the device contains Google Play Services. Use this API to explicitly send Android ID to AppsFlyer.

**Input arguments**

| Type     | Name         | Description        |
| :------- | :----------- | :----------------- |
| `String` | `aAndroidId` | Android device ID. |

**Returns**  
`void`

### setAppId

**Method signature**

```java
void setAppId(java.lang.String id)
```



**Description**

**Input arguments**

| Type     | Name | Description     |
| :------- | :--- | :-------------- |
| `String` | `id` | Android App ID. |

**Returns**  
`void`

### setAppInviteOneLink

**Method signature**

```java
void setAppInviteOneLink(java.lang.String oneLinkId)
```



**Description**  
Set the OneLink ID that should be used for attributing user-Invite. The link that is generated for the user invite will use this OneLink as the base link. See [setting OneLink for user-invite attribution](https://support.appsflyer.com/hc/en-us/articles/115004480866-User-invite-attribution-#setting-onelink).

**Input arguments**

| Type     | Name        | Description                                       |
| :------- | :---------- | :------------------------------------------------ |
| `String` | `oneLinkId` | OneLink ID obtained from the AppsFlyer Dashboard. |

**Returns**  
`void`.

### setCollectAndroidID

**Method signature**

```java
void setCollectAndroidID(boolean isCollect)
```



**Description**  
Opt-in to Android ID collection. Forces the SDK to collect Android ID.

**Input arguments**

| Type      | Name        | Description              |
| :-------- | :---------- | :----------------------- |
| `boolean` | `isCollect` | Set to `true` to opt-in. |

**Returns**  
`void`.

### setCollectIMEI

**Method signature**

```java
void setCollectIMEI(boolean isCollect)
```



**Description**  
Opt-in to IMEI collection. Forces the SDK to collect IMEI.

**Input arguments**

| Type      | Name        | Description              |
| :-------- | :---------- | :----------------------- |
| `boolean` | `isCollect` | Set to `true` to opt-in. |

**Returns**  
`void`.

### setCollectOaid

**Method signature**

```java
void setCollectOaid(boolean isCollect)
```



**Description**  
Opt-in/opt-out of OAID collection. By default, the SDK tries to collect OAID.

**Input arguments**

| Type      | Name        | Description                                    |
| :-------- | :---------- | :--------------------------------------------- |
| `boolean` | `isCollect` | Defaults to `true`. Set to `false` to opt-out. |

**Returns**  
`void`.

### setConsentData

**Method signature**

```java
AppsFlyerLib.getInstance().setConsentData(AppsFlyerConsent afConsent)
```

**Description**

Transfers consent data to the SDK.

**Input arguments**

| Type | Name | Description |
| --- | --- | --- |
| [AppsFlyerConsent](https://dev.appsflyer.com/hc/docs/android-sdk-reference-appsflyerconsent) | afConsent | An object containing user consent data |
|  |  |  |

### setCurrencyCode

**Method signature**

```java
void setCurrencyCode(java.lang.String currencyCode)
```



**Description**  
Sets the currency for in-app purchases. The currency code should be a 3 character ISO 4217 code.

**Input arguments**

| Type     | Name           | Description                                     |
| :------- | :------------- | :---------------------------------------------- |
| `String` | `currencyCode` | 3 character ISO 4217 code. Defaults to `"USD"`. |

**Returns**  
`void`.

### setCustomerIdAndLogSession

> ⚠️ Before calling this method, the method [`waitForCustomerUserId`](#waitforcustomeruserid) must be called

**Method signature**

```java
void setCustomerIdAndLogSession(java.lang.String id,
                                                Context context)
```



**Description**  
Use to set customer user id and starts the SDK.

**Input arguments**

| Type     | Name      | Description                     |
| :------- | :-------- | :------------------------------ |
| `String` | `id`      | Customer ID for client.         |
| `String` | `context` | Application / Activity context. |

**Returns**  
`void`

### setCustomerUserId

**Method signature**

```java
void setCustomerUserId(java.lang.String id)
```



**Description**  
Setting your own customer ID enables you to cross-reference your own unique ID with AppsFlyer’s unique ID and other devices’ IDs.  
This ID is available in raw-data reports and in the Postback APIs for cross-referencing with your internal IDs.

**Input arguments**

| Type     | Name | Description             |
| :------- | :--- | :---------------------- |
| `String` | `id` | Customer ID for client. |

**Returns**  
`void`.

### setDebugLog

**Method signature**

```java
void setDebugLog(boolean shouldEnable)
```



**Description**  
Enables Debug logs for the AppsFlyer SDK. Should only be set to true in development environments.

**Input arguments**

| Type      | Name           | Description          |
| :-------- | :------------- | :------------------- |
| `boolean` | `shouldEnable` | Defaults to `false`. |

**Returns**  
`void`.

**Usage example**

### setDisableAdvertisingIdentifiers

<span class="annotation-added">Added in V6.3.2</span>  
**Method signature**

```java
void setDisableAdvertisingIdentifiers(boolean disable);
```



**Description**  
Disables collection of various Advertising IDs by the SDK. This includes Google Advertising ID (GAID), OAID and Amazon Advertising ID (AAID).

**Input arguments**

| Type      | Name      | Description          |
| :-------- | :-------- | :------------------- |
| `boolean` | `disable` | Defaults to `false`. |

**Returns**  
`void`.

### setDisableNetworkData

<span class="annotation-added">Added in V6.7.0</span>  
**Method signature**

```java
void setDisableNetworkData(boolean disable);
```



**Description**  
Use to opt-out of collecting the network operator name (carrier) and sim operator name from the device.

**Input arguments**

| Type      | Name      | Description          |
| :-------- | :-------- | :------------------- |
| `boolean` | `disable` | Defaults to `false`. |

**Returns**  
`void`.

### setExtension

**Method signature**

```java
void setExtension(java.lang.String extension)
```



**Description**  
SDK plugins and extensions will set this field.

**Input arguments**

| Type     | Name        | Description     |
| :------- | :---------- | :-------------- |
| `String` | `extension` | Extension name. |

**Returns**  
`void`.

### setHost

**Method signature**

```java
void setHost(java.lang.String hostPrefixName,
                             java.lang.String hostName)
```



**Description**  
Set a custom host. **Note**: Starting SDK V6.10, if the host is sent with an empty or null value, the API call is ignored.

**Input arguments**

| Type     | Name             | Description  |
| :------- | :--------------- | :----------- |
| `String` | `hostPrefixName` | Host prefix. |
| `String` | `hostName`       | Host name.   |

**Returns**  
`void`.

### setImeiData

**Method signature**

```java
void setImeiData(java.lang.String aImei)
```



**Description**  
By default, IMEI and Android ID are not collected by the SDK if the OS version is higher than KitKat (4.4) and the device contains Google Play Services.

**Input arguments**

| Type     | Name    | Description  |
| :------- | :------ | :----------- |
| `String` | `aImei` | Device IMEI. |

**Returns**  
`void`.

### setIsUpdate

**Method signature**

```java
void setIsUpdate(boolean isUpdate)
```



**Description**  
Manually set that the application was updated.

**Input arguments**

| Type      | Name       | Description |
| :-------- | :--------- | :---------- |
| `boolean` | `isUpdate` |             |

**Returns**  
`void`.

### setLogLevel

**Method signature**

```java
void setLogLevel(AFLogger.LogLevel logLevel)
```



**Description**  
Set the SDK log level.

**Input arguments**

| Type     | Name       | Description |
| :------- | :--------- | :---------- |
| `String` | `logLevel` | Log level.  |

**Returns**  
`void`.

### setMinTimeBetweenSessions

**Method signature**

```java
void setMinTimeBetweenSessions(int seconds)
```



**Description**  
Set a custom value for the minimum required time between sessions.

**Input arguments**

| Type  | Name      | Description                                                                                                                                                          |
| :---- | :-------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `int` | `seconds` | Sets the minimum time that must pass between two app launches to count as two separate sessions. If not set, the default minimum time between sessions is 5 seconds. |

**Returns**  
`void`.

### setOaidData

**Method signature**

```java
void setOaidData(java.lang.String oaid)
```



**Description**  
By default, OAID is not collected by the SDK.  Use this API to explicitly send OAID to AppsFlyer.

**Input arguments**

| Type     | Name   | Description  |
| :------- | :----- | :----------- |
| `String` | `oaid` | Device OAID. |

**Returns**  
`void`.

### setOneLinkCustomDomain

**Method signature**

```java
void setOneLinkCustomDomain(java.lang.String... domains)
```



**Description**  
In order for AppsFlyer SDK to successfully resolve hidden (decoded in shortlink ID) attribution parameters, any domain that is configured as a branded domain in the AppsFlyer Dashboard should be provided to this method.

**Input arguments**

| Type        | Name      | Description                                                                                                   |
| :---------- | :-------- | :------------------------------------------------------------------------------------------------------------ |
| `String...` | `domains` | Array of domains that the SDK should treat as branded domains (the SDK will try to resolve them as OneLinks). |

**Returns**  
`void`.

### setOutOfStore

**Method signature**

```java
void setOutOfStore(java.lang.String sourceName)
```



**Description**  
Specify the alternative app store that the app is downloaded from.

**Input arguments**

| Type     | Name         | Description                 |
| :------- | :----------- | :-------------------------- |
| `String` | `sourceName` | Third-party app store name. |

**Returns**  
`void`.

**Usage example**

```java Java
AppsFlyerLib.getInstance().setOutOfStore("baidu");
```
```kotlin Kotlin
AppsFlyerLib.getInstance().setOutOfStore("baidu")
```



### setPartnerData

**Method signature**

```java
void setPartnerData(@NonNull String partnerId, Map<String, Object> data);
```



**Description**  
Allows sending custom data for partner integration purposes.

**Input arguments**

| Type     | Name        | Description                                                                        |
| :------- | :---------- | :--------------------------------------------------------------------------------- |
| `String` | `partnerId` | ID of the partner (usually suffixed with "\_int").                                 |
| `Map`    | `data`      | Customer data, depends on the integration configuration with the specific partner. |

**Returns**  
`void`.

**Usage example**

```java Java
Map<String, Object> partnerData = new HashMap();
partnerData.put("puid", "123456789");
AppsFlyerLib.getInstance().setPartnerData("test_int", partnerData);
```
```kotlin Kotlin
val partnerData = mapOf("puid" to "123456789")
AppsFlyerLib.getInstance().setPartnerData("test_int", partnerData)
```



### setPhoneNumber

<span class="annotation-removed">Removed in v7.0.1</span>

`setPhoneNumber` is fully removed, not deprecated, starting in v7.0.1. Apps using it must migrate to [`setUserPhone`](#setuserphone).

### setPreinstallAttribution

**Method signature**

```java
void setPreinstallAttribution(java.lang.String mediaSource,
                                              java.lang.String campaign,
                                              java.lang.String siteId)
```



**Description**  
Specify the manufacturer or media source name to which the preinstall is attributed.  
**Input arguments**

| Type     | Name          | Description                                                   |
| :------- | :------------ | :------------------------------------------------------------ |
| `String` | `mediaSource` | Manufacturer or media source name for preinstall attribution. |
| `String` | `campaign`    | Campaign name for preinstall attribution.                     |
| `String` | `siteId`      | Site ID for preinstall attribution.                           |

**Returns**  
`void`.

### setResolveDeepLinkURLs

**Method signature**

```java
void setResolveDeepLinkURLs(java.lang.String... urls)
```



**Description**  
Advertisers can wrap an AppsFlyer OneLink within another Universal Link. This Universal Link will invoke the app but any deep linking data will not propagate to AppsFlyer.

`setResolveDeepLinkURLs` enables you to configure the SDK to resolve the wrapped OneLink URLs, so that deep linking can occur correctly.

**Input arguments**

| Type        | Name   | Description                       |
| :---------- | :----- | :-------------------------------- |
| `String...` | `urls` | Be sure to provide explicit URLs. |

**Returns**  
`void`

**Usage example**

```java
AppsFlyerLib.getInstance().setResolveDeepLinkURLs("clickdomain.com", "myclickdomain.com", "anotherclickdomain.com");
```



### setSharingFilterForPartners

<span class="annotation-added">Added in V6.4</span>  
**Method signature**

```java
void setSharingFilterForPartners(java.lang.String... partners)
```
This function replaces the deprecated [`setSharingFilter`](#setsharingfilter) and [`setSharingFilterForAllPartners`](#setsharingfilterforallpartners)


**Description**  
Lets you configure how which partners should the SDK exclude from data-sharing.

**Input arguments**

| Type        | Name       | Description                                                                                                                          |
| :---------- | :--------- | :----------------------------------------------------------------------------------------------------------------------------------- |
| `String...` | `partners` | One or more partner identifiers you wish to exclude. Must include letters/digits and underscores only. Maximum partner ID length: 45 |

> 📘 **Note**
> 
> Make sure to use the exact partner ID (PID). Failing to do so may result in privacy-preservation breaches.
> 
> To find out the required partner IDs:
> 
> - Run the **Get active integrations API** for a list of all active integrations.  
>   Use the `media_source_name` values from the API response as input values to the method’s `partners` array.
> 
> - **If the partner is not yet active**, you can retrieve the PID from the **Partner Marketplace** in AppsFlyer HQ:  
>   Search for the partner, and the URL for that partner will include the PID (typically in the format `*_int`).  
>   For example, the Meta Ad Network has the URL:  
>   `https://hq1.appsflyer.com/partner-marketplace/partner/facebook_int-ad_network`  
>   In this case, the PID is `facebook_int`.
>
> **Exceptions**:
> - For Twitter, use `twitter` or `twitter_int`

**Usage example**

```java
AppsFlyerLib.getInstance().setSharingFilterForPartners("partner1_int"); // Single partner
AppsFlyerLib.getInstance().setSharingFilterForPartners("partner1_int", "partner2_int"); // Multiple partners
AppsFlyerLib.getInstance().setSharingFilterForPartners("all"); // All partners
AppsFlyerLib.getInstance().setSharingFilterForPartners(); // Reset list (default)
```
```kotlin
AppsFlyerLib.getInstance().setSharingFilterForPartners("partner1_int") // Single partner
AppsFlyerLib.getInstance().setSharingFilterForPartners("partner1_int", "partner2_int") // Multiple partners
AppsFlyerLib.getInstance().setSharingFilterForPartners("all") // All partners
AppsFlyerLib.getInstance().setSharingFilterForPartners("") // Reset list (default)
```



### setSharingFilter

<span class="annotation-deprecated">Deprecated in V6.4</span>  
**Method signature**

```java
void setSharingFilter(java.lang.String... partners)
```
This function is deprecated and has been replaced by [`setSharingFilterForPartners`](#setsharingfilterforpartners)


**Description**  
Stops events from propagating to the specified AppsFlyer partners. 
(Deprecated and replaced by setSharingFilterForPartners)
**Input arguments**

| Type        | Name       | Description                                                                                           |
| :---------- | :--------- | :---------------------------------------------------------------------------------------------------- |
| `String...` | `partners` | One or more partner identifiers. Must include letters/digits and underscores only. Maximum length: 45 |

**Returns**  
`void`

### setSharingFilterForAllPartners

<span class="annotation-deprecated">Deprecated in V6.4</span>  
**Method signature**

```java
void setSharingFilterForAllPartners()
```
This function is deprecated and has been replaced by [`setSharingFilterForPartners`](#setsharingfilterforpartners)


**Description**  
Stops events from propagating to all AppsFlyer partners. Overwrites [`setSharingFilter`](#setsharingfilter).

**Input arguments**  
This function takes no parameters.

**Returns**  
`void`


### setUserEmail
<span class="annotation-added">Added in v7.0.1</span>

**Method signature**

```kotlin
fun setUserEmail(email: String)
```

**Description**

Sets the user's email. The SDK normalizes and SHA-256 hashes the value on-device before appending it to the event payload. The plain-text value is never sent to AppsFlyer servers.

**Input arguments**

| Type | Name | Description |
| --- | --- | --- |
| `String` | `email` | Plain-text email string. |

**Payload field**: `email_hashed`

**Returns**

`void`.

This method replaces the removed `setUserEmail(cryptMethod, email)` overload and `setUserEmails`.

### setUserEmails

<span class="annotation-removed">Removed in v7.0.1</span>

`setUserEmails` is fully removed, not deprecated, starting in v7.0.1. Apps using it must migrate to [`setUserEmail`](#setuseremail).

### setUserFbLoginId
<span class="annotation-added">Added in v7.0.1</span>

**Method signature**

```kotlin
fun setUserFbLoginId(fbLoginId: Long)
```

**Description**

Sets the user's Facebook App-Scoped ID. Unlike the other hashed-PII setters, this value is sent as-is and is not hashed.

**Input arguments**

| Type | Name | Description |
| --- | --- | --- |
| `Long` | `fbLoginId` | Facebook App-Scoped ID, 16 to 18 digits. |

**Payload field**: `fb_login_id` (integer, not hashed)

**Returns**  
`void`.

### setUserFirstName
<span class="annotation-added">Added in v7.0.1</span>

**Method signature**

```kotlin
fun setUserFirstName(firstName: String)
```

**Description**

Sets the user's first name. The SDK normalizes and SHA-256 hashes the value on-device before appending it to the event payload.

**Input arguments**

| Type | Name | Description |
| --- | --- | --- |
| `String` | `firstName` | Plain-text first name. |

**Payload field**: `first_name_hashed`

**Returns**  
`void`.

### setUserLastName
<span class="annotation-added">Added in v7.0.1</span>

**Method signature**

```kotlin
fun setUserLastName(lastName: String)
```

**Description**

Sets the user's last name. Same normalization and processing as [`setUserFirstName`](#setuserfirstname).

**Payload field**: `last_name_hashed`

**Returns**  
`void`.

### setUserPhone
<span class="annotation-added">Added in v7.0.1</span>

**Method signature**

```kotlin
fun setUserPhone(countryCode: String, phoneNumber: String)
```

**Description**

Sets the user's phone number. Pass the country dialing code and local number separately. The SDK concatenates `countryCode` and `phoneNumber` into a single string before normalization, then produces two hashed payload fields from that string.

**Input arguments**

| Type | Name | Description |
| --- | --- | --- |
| `String` | `countryCode` | Dialing code, for example `"1"`, `"44"`, `"380"`. |
| `String` | `phoneNumber` | Local number. May include spaces and symbols. |

| Payload field | Normalization |
| --- | --- |
| `phone_number_hashed` | Strip symbols and letters, strip leading zeros, digits only. |
| `phone_number_e164_hashed` | Strip all non-digit characters, then prepend `+`. |

**Usage example**

```kotlin
AppsFlyerLib.getInstance().setUserPhone("1", "(650) 555-1212")
```

`phone_number_hashed` hashes `16505551212`. `phone_number_e164_hashed` hashes `+16505551212`.

**Returns**  
`void`.

This method replaces the removed `setPhoneNumber`.

### start

**Method signature**

```java
void start(Context context,
                           java.lang.String key,
                           AppsFlyerRequestListener listener)
```



**Description**  
Starts the SDK.

**Input arguments**

| Type                       | Name       | Description                                                                                                                          |
| :------------------------- | :--------- | :----------------------------------------------------------------------------------------------------------------------------------- |
| `Context`                  | `context`  | Application Context if calling in the Application `onCreate` method, Activity Context if calling after Activity's `onResume` method. |
| `String`                   | `key`      | Your AppsFlyer dev key                                                                                                               |
| `AppsFlyerRequestListener` | `listener` | (Optional) Listener for getting the request status.                                                                                  |

**Returns**  
`void`.

**Usage example**  
See [integrating the SDK](doc:integrate-ios-sdk) for an example implementation.

### stop

**Method signature**

```java
void stop(boolean shouldStop,
                          Context context)
```



**Description**  
Once this API is invoked, our SDK no longer communicates with our servers and stops functioning.  
Useful when implementing user opt-in/opt-out.

> 📘 SDK restart
> 
> After `stop(true)` was called, you need to call `stop(false)` and only then call `start()`

**Input arguments**

| Type      | Name         | Description                     |
| :-------- | :----------- | :------------------------------ |
| `boolean` | `shouldStop` | should logging be stopped.      |
| `Context` | `context`    | Application / Activity context. |

**Returns**  
`void`.

### subscribeForDeepLink

**Method signature**

```java
void subscribeForDeepLink(DeepLinkListener deepLinkListener,
                                          long timeout)
```



**Description**

**Input arguments**

[block:parameters]
{
  "data": {
    "h-0": "Type",
    "h-1": "Name",
    "h-2": "Description",
    "0-0": "`DeepLinkListener`",
    "0-1": "`deepLinkListener`",
    "0-2": "",
    "1-0": "`long`",
    "1-1": "`timeout`",
    "1-2": "Optional.  \nUnits in milliseconds"
  },
  "cols": 3,
  "rows": 2,
  "align": [
    "left",
    "left",
    "left"
  ]
}
[/block]

**Returns**  
`void`

### unregisterConversionListener

**Method signature**

```java
void unregisterConversionListener()
```



**Description**  
Unregister a previously registered `AppsFlyerConversionListener`.

**Input arguments**  
This function takes no parameters.

**Returns**  
`void`

### updateServerUninstallToken

**Method signature**

```java
void updateServerUninstallToken(Context context,
                                                java.lang.String token)
```



**Description**  
For developers who use Firebase for purposes other than uninstall measurement. For more information, see [uninstall measurement](https://support.appsflyer.com/hc/en-us/articles/360017822118).

**Input arguments**

| Type      | Name      | Description                     |
| :-------- | :-------- | :------------------------------ |
| `Context` | `context` | Application / Activity context. |
| `String`  | `token`   | Firebase Device Token.          |

**Returns**  
`void`

**Usage example**

```java Java
AppsFlyerlib.getInstance().updateServerUninstallToken(getApplicationContext(), <TOKEN>);
```
```kotlin Kotlin
AppsFlyerlib.getInstance().updateServerUninstallToken(getApplicationContext(), <TOKEN>);
```

### validateAndLogInAppPurchase

<span class="annotation-added">Added in v6.14.0</span>

**Method signature**

```java
public abstract void validateAndLogInAppPurchase(@NonNull AFPurchaseDetails purchaseDetails,
                                                 @Nullable Map<String, String> additionalParameters,
                                                 @Nullable AppsFlyerInAppPurchaseValidationCallback validationCallback);
```

**Description**
The method validates a purchase event with the store and if the validation is successful, the SDK sends an [`af_purchase`](https://dev.appsflyer.com/hc/docs/in-app-events-android#af_purchase) event to AppsFlyer. 

See detailed instructions in [Validate and log in-app purchase](#validateandloginapppurchase).

**Input arguments**

| Name | Type | Description |
| --- | --- | --- |
| `purchaseDetails` * |[`AFPurchaseDetails`](#afpurchasedetails) | An object that encapsulates all data related to the purchase provided to the validateAndLogInAppPurchase method. |
| `additionalParameters` | Map<String, String> | Additional parameters to log with the purchase. |
| `validationCallback` * | [`AppsFlyerInAppPurchaseValidationCallback`](#appsflyerinapppurchasevalidationcallback)` | A callback for delivering validation results. |

**Returns**
void

#### AFPurchaseDetails

An object that encapsulates all data related to the purchase provided to the validateAndLogInAppPurchase method.

```kotlin
data class AFPurchaseDetails(
    val purchaseType: AFPurchaseType,
    val purchaseToken: String,
    val productId: String,
)
```

**AFPurchaseDetails parameters**

| Name | Type | Description |
| --- | --- | --- |
| `purchaseType` | `AFPurchaseType` | Mandatory field to distinguish between one-time purchases and subscriptions. The field can accept either subscription or one-time-purchase. |
| `purchaseToken` | String | Token that uniquely identifies a purchase for a given item and user pair. Part of the Billing Library's [`Purchase class`](https://developer.android.com/reference/com/android/billingclient/api/Purchase). To retrieve the token call the [`getPurchaseToken` API](https://developer.android.com/reference/com/android/billingclient/api/Purchase#getPurchaseToken()) |
| `productId` | String | ID of the product item that has been purchased. Also part of the Billing Library's [`Purchase class`](https://developer.android.com/reference/com/android/billingclient/api/Purchase). |


### validateAndLogInAppPurchase (LEGACY)
<span class="annotation-deprecated">Deprecated in v6.4</span>  

**Method signature**

```java
void validateAndLogInAppPurchase(Context context,
                                                 java.lang.String publicKey,
                                                 java.lang.String signature,
                                                 java.lang.String purchaseData,
                                                 java.lang.String price,
                                                 java.lang.String currency,
                                                 java.util.Map<java.lang.String,java.lang.String> additionalParameters)
```



**Description**  
API for server verification of in-app purchases. An `af_purchase` event with the relevant values will be automatically logged if the validation is successful.

See detailed instructions in [validating purchases](doc:in-app-events-android#validating-purchases).

**Input arguments**

| Type                  | Name                   | Description                                                                                   |
| :-------------------- | :--------------------- | :-------------------------------------------------------------------------------------------- |
| `Context`             | `context`              | Application / Activity context.                                                               |
| `String`              | `publicKey`            | License Key obtained from the Google Play Console.                                            |
| `String`              | `signature`            | data.INAPP_DATA_SIGNATURE from onActivityResult(int requestCode, int resultCode, Intent data) |
| `String`              | `purchaseData`         | data.INAPP_PURCHASE_DATA from onActivityResult(int requestCode, int resultCode, Intent data)  |
| `String`              | `price`                | Purchase price, should be derived from skuDetails.getStringArrayList("DETAILS_LIST")          |
| `String`              | `currency`             | Purchase currency, should be derived from skuDetails.getStringArrayList("DETAILS_LIST")       |
| `Map<String, String>` | `additionalParameters` | Freehand parameters to be logged with the purchase (if validated).                            |

**Returns**  
`void`.

### waitForCustomerUserId

**Method signature**

```java
void waitForCustomerUserId(boolean wait)
```



**Description**  
This method defers the SDK initialization, until a `customerUserID` is provided.  
All in-app events and any other SDK API calls are discarded until the `customerUserID` is provided and logged.

**Input arguments**

| Type      | Name   | Description |
| :-------- | :----- | :---------- |
| `boolean` | `wait` |             |

**Returns**  
`void`.

**Usage example**

```java Java
AppsFlyerLib.getInstance().waitForCustomerUserId(true);
```
```kotlin Kotlin
AppsFlyerLib.getInstance().waitForCustomerUserId(true);
```
