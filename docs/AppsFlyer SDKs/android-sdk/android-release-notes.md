---
title: Android Release Notes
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
## Version 7.1.0

#### New Features

- Added Manual Deferred Deep Linking, which lets the app decide when the SDK sends the Deferred Deep Linking request, using the `disableAutomaticDeferredDeepLink` and `performDeferredDeepLinking` APIs. See [Deferred deep linking in manual mode](https://dev.appsflyer.com/hc/docs/dl_android_unified_deep_linking#deferred-deep-linking-in-manual-mode).
- Added the `AdapterListener` and `AdapterReporter` APIs (`registerAdapterListener` and `unregisterAdapterListener`) for plugin integrations, used by the Adobe and Segment SDK adapters released with this version.

#### Bug Fixes

- Fixed a rare crash that could occur when the SDK reads deep link data from the launch intent.

#### Changed Features

- Updated the `setCustomerUserId` API so that passing an empty string clears the Customer User ID.
- Improved the SDK to retry failed requests once the network connection recovers.
- Starting with this version, the SDK is hosted on the AppsFlyer repository (`https://art.af-sdk.io/android/maven/`) and is no longer published to Maven Central. To upgrade, add the repository to your project. See [Import Android SDK 7](https://dev.appsflyer.com/hc/docs/install-android-sdk-7#install-using-gradle).

## Version 7.0.4

#### Changed Features

- Updated the `setUserEmail` API to improve handling of Gmail email addresses.

## Version 7.0.2

#### New Features

- Added `googleAdManager` and `cloudX` as new mediation partners in the `logAdRevenue` API's `MediationNetwork` enum.
- Added the `af_net_revenue` in-app event parameter constant for net revenue reporting.

#### Technical Update

- Fixed a race condition in internal dependency resolution that could, in rare cases, produce duplicate singleton component instances.
- Stability and performance improvements.

## Version 7.0.1

#### New Features

- Added hashed PII collection for network sharing via `setUserEmail`, `setUserPhone`, `setUserFirstName`, `setUserLastName`, and `setUserFbLoginId`.

#### Changed Features

- Removed the `setUserEmails` and `setPhoneNumber` APIs — full removal, not a deprecation. Use `setUserEmail` and `setUserPhone` instead.

#### Technical Update

- Raised `targetSdkVersion` to 36.

## Version 6.18.1

#### Bug Fixes

- Fixed an issue in the Purchase Connector where purchase validations that failed to be sent due to network connectivity failures were incorrectly cached.

## Version 6.18.0

#### Technical Update

- Fix potential ANRs in SDK startup
- Remove Google Privacy Sandbox code from the SDK

## Version 6.17.6

#### Technical Update

- Fixed an issue where the value of AF_STORE set by the app was not being sent by the SDK.

## Version 6.17.5

#### Technical Update

- Stability improvements and fixes for potential ANRs

## Version 6.17.4

#### Technical Update

- Updated the integration between the SDK and the Advanced Security Module.
  This version is compatible with Security Module v2.0.0 and above

- Improved memory consumption by fixing a potential memory leak

## Version 6.17.3

#### Technical Update

- Stability and performance improvements. This update addresses several ANR issues and memory consumption issues.

## Version 6.17.2

#### Technical Update

- Updated the targetSDKVersion of the SDK to 35

## Version 6.17.1

#### New Features

- Added the Google Play Integrity API as a direct dependency of the SDK to enable device‑integrity verification through Google Play services.
  Note: If your app is distributed outside the Google Play Store, you can safely exclude this dependency by following the instructions [here](https://dev.appsflyer.com/hc/docs/install-android-sdk#google-play-integrity-api).

#### Changed Features

- Updated the validateAndLogInAppPurchase API. In `AFPurchaseDetails`, added a mandatory parameter `AFPurchaseType`, and removed the `revenue` and `currency` parameters.

## Version 6.17.0

#### New Features

- Added the collection of AppSet ID from the device. In order for the SDK to collect AppSet ID, the app needs to add a dependency on the AppSet ID library. See integration instructions [here](https://dev.appsflyer.com/hc/docs/install-android-sdk#collecting-appset-id).

## Version 6.16.2

#### Bug Fixes

- Fixed an issue with building the SDK for apps that use R8 and AGP version lower than 8.2.0.

## Version 6.16.1

#### Changed Features

- Updated the API for sending DMA Consent data manually to AppsFlyer.
  The change includes:
  - New constructor for generating the AppsFlyerConsent object. All of the parameters of the constructor are optional.
  - The new constructor contains a new flag parameter - "ad_storage" to indicate whether the user grants permission to store and access information on the device.
    See developer guide [here](https://dev.appsflyer.com/hc/docs/android-send-consent-for-dma-compliance#manually-collect-consent-data).

## Version 6.16.0

#### New Features

- Added support for Samsung Preload attribution. More information about this can be found [here](https://support.appsflyer.com/hc/en-us/articles/4543811207313-AppsFlyer-preload-referrer-attribution#samsung-preload-referrer)

- Added support for Revenue measurement in the Privacy Sandbox Attribution API (closed beta)

#### Changed Features

- Updated the version of Dexguard to v9.8.12 to resolve some stability issues and enhance security.

#### Bug Fixes

- Fixed a crash related to ClassNotFoundException for classes that are obfuscated with DexGuard.

<br />

## Version 6.15.2

#### Bug Fixes

- Fixed OutOfMemoryError related to usage of ThreadPoolExecutor

#### Changed Features

- Internal updates for the url structure used by Privacy Sandbox Attribution API.

## Version 6.15.1

#### Technical Update

- Updated the targetSDKVersion of the SDK to 34
- Updated Gradle version to v8.7
- Updated Java version to 17

## Version 6.15.0

This version introduces important dependency updates that impact the Purchase Connector and the AdRevenue Connector for Android.

- Apps that use the AdRevenue Connector and update to SDK v6.15.0 (and above) must remove the AdRevenue Connector and migrate to the SDK API. For more details, see [here](https://dev.appsflyer.com/hc/docs/ad-revenue-1).

- Apps that use the Purchase Connector and update to SDK v6.15.0 (and above) must use Purchase Connector v2.1.0 (and above)

#### New Features

- Added the logAdRevenue method to send ad revenue data to AppsFlyer.
  Note: Starting with this version, the AdRevenue Connector should no longer be used.
  For more details, see [here](https://dev.appsflyer.com/hc/docs/ad-revenue-1).

#### Changed Features

- Updated the SDK backup rules in accordance with changes in Android 12 (dataExtractionRules).
  For more information, see [here](https://dev.appsflyer.com/hc/docs/install-android-sdk#merge-backup-rules-in-android-12-and-above)

#### Bug Fixes

- Fixed an issue with Purchase Connector not detecting all purchases made by the app.
  This version is compatible with Purchase Connector v2.1.0.

## Version 6.14.2

<span style={{ color: "#D32F2F" }}>End of support: March 8, 2027</span>

#### Bug Fixes

- Fixed an issue with fetching Meta Install Referrer on apps built with Unity.
  This fix was integrated into Unity Plugin v6.14.4.

## Version 6.14.1

<span style={{ color: "#D32F2F" }}>End of support: March 8, 2027</span>

#### SDK Maintenance

- Internal improvements for how the SDK uses threads to execute server requests.

## Version 6.14.0

<span style={{ color: "#D32F2F" }}>End of support: March 8, 2027</span>

#### New Features

- Added a new `validateAndLogInAppPurchase` API to provide in-app purchase validation and reporting of the purchase to AppsFlyer.
  This API is initially released as closed beta and requires activation before use.
  After the official release, the new API will replace the legacy [validateAndLogInAppPurchase](https://dev.appsflyer.com/hc/docs/in-app-events-android#the-validateandloginapppurchase-method) API.

- Updated Huawei Referrer integration. As part of the new integration, apps that are published on Huawei AppGallery store and would like to use Huawei Referrer need to add a new dependency. Learn more about this [here](https://dev.appsflyer.com/hc/docs/install-android-sdk#huawei-install-referrer).

## Version 6.13.0

<span style={{ color: "#D32F2F" }}>End of support: March 8, 2027</span>

#### New Features

- Added the ability to collect consent data from the user, that is required by Google for DMA compliance.
  The complete guide for sending user consent through the SDK can be found [here](https://dev.appsflyer.com/hc/docs/android-send-consent-for-dma-compliance).

## Version 6.12.5

<span style={{ color: "#D32F2F" }}>End of support: September 7, 2026</span>

#### New Features

- Added "original_link" parameter to DeepLinking callback in ESP resolving flow.
  This parameter contains the original URL that was embedded into the email, and that clicking on it opened the app.

#### Changed Features

- Added the ability to invoke getSDKVersion() API before initializing the SDK.

#### Bug Fixes

- Fix warnings appeared in Strict Mode related to the usage of WindowManager from a non visual context.

- Fix errors being printed to the Log when the app called the stop() API.

For previous versions, see [here](https://support.appsflyer.com/hc/en-us/articles/115001256006-AppsFlyer-Android-SDK-release-notes)