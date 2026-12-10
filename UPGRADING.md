## 3.2.1 > 3.2.2

- **Android Gradle Plugin 9.1 or newer is now required** in your app (previously 8.12). Compose 1.12 and AndroidX Core 1.19, which the SDK uses, declare this minimum, and Gradle enforces it on your build. React Native 0.87 and later already ship AGP 9.2.1. On React Native 0.86 or older, upgrade React Native first.
- **Kotlin 2.3 or newer is now required** in your app (previously 2.2). The SDK is built with Kotlin 2.4, and a Kotlin compiler cannot read the metadata of a standard library more than one minor version ahead of it. React Native 0.89 ships Kotlin 2.3.21. On React Native 0.88 or older, upgrade React Native first, or set `kotlinVersion` to 2.3 or newer in your root `build.gradle`.
- Unchanged: compileSdk 37, minSdk 24, Java 17.

## 3.2.0 > 3.2.1

*Nothing to report*

## 3.1.1 > 3.2.0

- Optional: add support for the **Add to cart** button in conversation. Check the documentation for guidance.
- Optional: migrate to the **new coroutine APIs**.
  - Every asynchronous callback API now has a **suspend** counterpart suffixed with Async (`IAdvizeSDK.activateAsync` `NotificationController.enablePushNotificationsAsync`...). They throw an `IAdvizeSDK.Error` on failure instead of reporting it through a callback. The existing callback APIs are unchanged and now delegate to these coroutine APIs internally.
  - Added **Flow** APIs alongside the existing listeners (`ConversationController.ongoingConversationFlow`, `TargetingController.activeTargetingRuleAvailabilityFlow`...). The listener APIs are unchanged.
  - The integrator-implemented handlers now accept a **suspend** implementation: `AuthenticationOption.JWEProvider.onJWERequested()` and `AddToCartHandler.onAddToCartRequested(productId)`. You can implement either the coroutine variant or the existing callback variant; the callback variants (including the AddToCartHandler lambda form) are unchanged.

## 3.1.0 > 3.1.1

*Nothing to report*

## 3.0.0 > 3.1.0

*Nothing to report*

## 2.16.7 > 3.0.0

### New `ChatboxConfiguration` APIs

This major new version includes a completely new chat interface, offering a cleaner, more intuitive
interface to your visitors. Consequently, the APIs of `ChatboxConfiguration` have evolved.

- `toolbarBackgroundColor` is removed. The navigation bar of the Chatbox now uses the background
  color set by the system/app.
- `toolbarMainColor` is removed. The elements in the navigation bar of the Chatbox now use the color
  set by the system/app.
- `toolbarTitle` is renamed to `title`.
- `incomingMessageAvatar` is replaced by `avatar`. The `avatar` you define is displayed
  in the navigation bar of the Chatbox, above the `title`. There is no avatar displayed next
  to incoming messages anymore.
- `incomingMessageBackgroundColor` is removed. Incoming messages now always have the same background
  color. It is not customizable.
- `incomingMessageTextColor` is removed. Incoming messages now always the same text color. It is not
  customizable.
- `incomingMessageBorderColor` is removed. Incoming messages cannot have borders anymore.
- `outgoingMessageBackgroundColor` is removed. Use the new `primaryColor` to customize the outgoing
  messages background color.
- `outgoingMessageTextColor` is removed. Use the new `primaryTextColor` to customize the outgoing
  messages text color.
- `outgoingMessageBorderColor` is removed. Outgoing messages cannot have borders anymore.
- `accentColor` is removed. Use the new `secondaryColor` and `secondaryTextColor` to customize the
  colors of some elements such as the Send button and other buttons displayed in the Chatbox.
- `smallerChatboxEnabled` is removed.
- `fontPath` is updated to use a `android.graphics.Typeface` instead of a String font path from
  assets.

### Removal of video conversations

This version removes support for video conversations. Only chat conversations are supported. As a
consequence, you do not need to specify the `ConversationChannel` anymore when creating a targeting
rule.

- `TargetingRule(id=, conversationChannel=)` is replaced by `TargetingRule(id=)`.
- `ConversationChannel` is removed.
- `OngoingConversation.conversationChannel` is removed.

### Removal of deprecated targeting APIs

The following APIs were deprecated in previous versions. This version completely removes them.

- `TargetingController.registerUserNavigation(navigationOption=)` is removed.
- `NavigationOption` is removed.

Check [2.15.3 > 2.16.0](#2.15.3->-2.16.0) below for guidance on how to replace these APIs.

### Other API updates

- `GDPRListener.didTapMoreInformation` is renamed to `GDPRListener.onMoreInfoClicked`.
- `GDPREnabledOption.LegalUrl` signature is updated to use an `android.net.Uri` instead of a
  `java.net.URI`.

## 2.16.6 > 2.16.7

*Nothing to report*

## 2.16.5 > 2.16.6

*Nothing to report*

## 2.16.4 > 2.16.5

*Nothing to report*

## 2.16.3 > 2.16.4

*Nothing to report*

## 2.16.2 > 2.16.3

*Nothing to report*

## 2.16.1 > 2.16.2

*Nothing to report*

## 2.16.0 > 2.16.1

*Nothing to report*

## 2.15.3 > 2.16.0

The visitor targeting workflow has been simplified.

You do not need to register the visitor navigation anymore.
Thus, the method `registerUserNavigation(navigationOption: NavigationOption)` is now deprecated.

You now manage targeting using only these 2 methods:

- To engage the visitor, call `activateTargetingRule(targetingRule: TargetingRule)` (as you already
  do).
- To stop engaging the visitor, calls `deactivateTargetingRule()` (this is new).

Between these 2 calls, the iAdvize SDK automatically updates the targeting rule availability (every
30 seconds) and updates the chat button accordingly.

If the update fails (e.g.: if there is no connection), you do not need to perform any special
actions. The iAdvize SDK will try to update it again 30 seconds later.

*Activating a new rule*

```
// BEFORE
IAdvizeSDK.targetingController.registerUserNavigation(NavigationOption.ActivateNewRule(yourOtherTargetingRule))

// AFTER: simply activate the new rule
IAdvizeSDK.targetingController.activateTargetingRule(yourOtherTargetingRule)
```

*Deactivating the rule*

```
// BEFORE
IAdvizeSDK.targetingController.registerUserNavigation(NavigationOption.ClearActiveRule)

// AFTER: deactivate the active rule
IAdvizeSDK.targetingController.deactivateTargetingRule()
```

*Register user navigation (new screen)*

```
// BEFORE
IAdvizeSDK.targetingController.registerUserNavigation(NavigationOption.KeepActiveRule)

// AFTER: Nothing to do the SDK handles it
```

## 2.15.2 > 2.15.3

*Nothing to report*

## 2.15.1 > 2.15.2

*Nothing to report*

## 2.15.0 > 2.15.1

*Nothing to report*

## 2.14.5 > 2.15.0

**Smaller Chatbox**

The Chatbox can now be presented in a compact mode, the visitor can resize the chatbox manually by
dragging the toolbar.
The chatbox is automatically expanded when the keyboard opens. This compact mode can be enabled by
using a flag in the `ChatboxConfiguration`:

```
val configuration = ChatboxConfiguration()
configuration.smallerChatboxEnabled = true // Default is false
IAdvizeSDK.chatboxController.setupChatbox(configuration)
```

## 2.14.4 > 2.14.5

*Nothing to report*

## 2.14.3 > 2.14.4

**Automatic Push Notifications Handling**

Push notifications are now **automatically enabled** every time a visitor is activated using
IAdvizeSDK.activate(projectId:authenticationOption:gdprOption:completion:).

- Previously, push notifications were only enabled during the first activation. After logout, they
  were disabled, requiring manual re-enablement on subsequent activations.

- Now, push notifications will automatically re-enable during every activation, regardless of
  whether it’s the visitor’s first or a subsequent activation.

You only need to call NotificationController.enablePushNotifications if you previously disabled them
using NotificationController.disablePushNotifications.

## 2.14.2 > 2.14.3

*Nothing to report*

## 2.14.1 > 2.14.2

This release updates the build configuration to the following:

- Gradle `8.10.2`
- Android Gradle Plugin `8.6.1`
- Java `17`
- Kotlin `2.0.0`
- Android Minimum SDK `24`
- Android Compile SDK `35`
- Android Target SDK `35`
- Android Build Tools `35.0.0`

Depending on your project, you may need to update your configuration to integrate this version.

## 2.14.0 > 2.14.1

*Nothing to report*

## 2.13.1 > 2.14.0

### Debug Info

This releases adds a new `debugInfo` API that returns the status of the SDK at any given moment.
This API could be used for debugging
purposes, you can add the JSON string output to your log reporting tool.

```
IAdvizeSDK.debugInfo()
```

```
{
  "targeting": {
    "screenId": "67BA3181-EBE2-4F05-B4F3-ECB07A62FA92",
    "activeTargetingRule": {
      "id": "D8821AD6-E0A2-4CB9-BF45-B2D8A3CF4F8D",
      "conversationChannel": "chat"
    },
    "isActiveTargetingRuleAvailable": false,
    "currentLanguage": "en"
  },
  "device": {
    "model": "iPhone",
    "osVersion": "17.5",
    "os": "iOS"
  },
  "ongoingConversation": {
    "conversationChannel": "chat",
    "conversationId": "02012815-4BDA-42EF-87DC-5C6ED317AF7F"
  },
  "chatbox": {
    "useDefaultFloatingButton": true,
    "isChatboxPresented": false
  },
  "activation": {
    "activationStatus": "activated",
    "authenticationMode": "simple",
    "projectId": "7260"
  },
  "connectivity": {
    "wifi": true,
    "isReachable": true,
    "cellular": false
  },
  "visitor": {
    "vuid": "d4a57969c7fc4e2a9380f3931fdcee3a965650eb9c6b4",
    "tokenExpiration": "2025-02-27T08:14:11Z"
  },
  "sdkVersion": "2.15.4"
}
```

### Targeting Listener failure callback

This release also adds a callback to notify the integrator about targeting rule trigger failures.
This takes the form of a new callback inside
the `TargetingListener`:

```
interface TargetingListener {
    fun onActiveTargetingRuleAvailabilityUpdated(isActiveTargetingRuleAvailable: Boolean)

    fun onActiveTargetingRuleAvailabilityUpdateFailed(error: IAdvizeSDK.Error)
}
```

This will be called when triggering the targeting rule fails and give the reason of the failure when
possible.
Please note that the targeting rule triggering may fail, but for standard reasons (for instance if
there is no agent availabale to answer). In those cases this
`onActiveTargetingRuleAvailabilityUpdateFailed` callback would not be called, only the usual
`onActiveTargetingRuleAvailabilityUpdated` would be called with a `false` value for
`isActiveTargetingRuleAvailable`.

> To integrate this update you will have to update your code where you use a `TargetingListener` to
> add this new callback.

### Error ecapsulation

The iAdvize SDK errors are now all part of a generic `IAdvizeSDK.Error` object. This is now the type
that is used in the `IAdvizeSDK. Callback` failure method (that is used as an asynchronous return
for multiple APIs).

```
IAdvizeSDK.activate(
  projectId,
  authenticationOption,
  gdprOption,
  object : IAdvizeSDK.Callback {
      override fun onSuccess() {
          // Success
      }

      override fun onFailure(error: IAdvizeSDK.Error) {
          // Error
      }
  })
```

> To integrate this update you will have to update your code where you use an `IAdvizeSDK.Callback`,
> especially in the `initiate`, `activate` ot the notification methods.

## 2.13.0 > 2.13.1

This release adds a new LogLevel.ALL to force the logging of all possible logs of the SDK. This must
be used with caution as latencies may be noticed in the hosting app, so do not use this feature
without iAdvize explicit authorization for live debugging.

## 2.12.9 > 2.13.0

*Nothing to report*

## 2.12.8 > 2.12.9

*Nothing to report*

## 2.12.7 > 2.12.8

*Nothing to report*

## 2.12.6 > 2.12.7

*Nothing to report*

## 2.12.5 > 2.12.6

*Nothing to report*

## 2.12.4 > 2.12.5

The `initiate` API now has a IAdvizeSDK.Callback as an optional argument to inform the host app if
it fails.
Before calling that callback failure method, the API will first retry once, so if the callback
failure is called it means the
API has failed twice to initiate the SDK.

## 2.12.3 > 2.12.4

In this release the Push Notification APIs has been enhanced so that you can now clear the iAdvize
Push Notifications on demand.

The SDK now provides a specific Notification Channel, where all iAdvize push notifications may be
placed. That way, the SDK will automatically clear this notification channel when Chatbox is opened,
and you can clear it manually by calling one of the SDK APIs.

First of all you need to create this noticfication channel:

```
IAdvizeSDK.notificationController.createNotificationChannel(context)
```

Like before, when receiving a notification, you can check if it's an iAdvize push notifications. If
so specify the iAdvize SDK channel id when displaying it :

```
if (IAdvizeSDK.notificationController.isIAdvizePushNotification(remoteMessage.data)) {

  val notification = NotificationCompat.Builder(this, IAdvizeSDK.notificationController.channelId)
    ... // notification config
    .build()
} else {
    // Host app notification handling
}
```

This Notification Channel is automatically cleared when opening the Chatbox, if you want to clear it
manually at another time you can call this API:

```
IAdvizeSDK.notificationController.clearIAdvizePushNotifications()
```

## 2.12.2 > 2.12.3

*Nothing to report*

## 2.12.1 > 2.12.2

*Nothing to report*

## 2.12.0 > 2.12.1

*Nothing to report*

## 2.11.0 > 2.12.0

*Nothing to report*

## 2.10.1 > 2.11.0

This release deprecates the ChatboxConfiguration.mainColor setting and adds new ways to customize
the look and feel of the messages, both the ones from the visitor and the ones from the agent.
Please review the new parameters to customize them to your liking.

This release adds a new LogLevel.NONE to disable all console logs and all logging capture. Please
note that this disables iAdvize functional logs aggregation as well so debugging issues will be made
harder if this mode is chosen.

## 2.10.0 > 2.10.1

*Nothing to report*

## 2.9.2 > 2.10.0

From this release and onward, the possibility to upload files in the conversation is based on the
option
available in the Admin Chatbox Builder. To enable/disable it go to your iAdvize Administration Panel
then :
> Engagement > Notifications & Chatbox > Chatbox (Customize) > Composition box (tab) > Allow the
> visitor to upload images and pdf

## 2.9.1 > 2.9.2

*Nothing to report*

## 2.9.0 > 2.9.1

*Nothing to report*

## 2.8.3 > 2.9.0

*Nothing to report*

## 2.8.2 > 2.8.3

The Kotlin version used in the SDK was updated from `1.7.20` to `1.8.10`. You will need to update
your
Kotlin version accordingly in order for your project to compile.

## 2.8.1 > 2.8.2

*Nothing to report*

## 2.8.0 > 2.8.1

*Nothing to report*

## 2.7.0 > 2.8.0

Release 2.8 added support for chat-to-video escalation. Agents can now during a CHAT conversation
propose a video call to a visitor. The experience and the flow are similar to the VIDEO channel
conversations.

The Chatbox API has seen some minor changes.

`IAdvizeSDK.chatboxController.presentChatbox(context)` now does not open the Chatbox anymore if the
conditions for conversation are not met. The conditions are the same than the ones controlling the
display of the chat button : there should be either an ongoing conversation or an available active
targeting rule. A new API has been added to close the Chatbox programmatically :
`IAdvizeSDK.chatboxController.dismissChatbox()`

## 2.6.0 > 2.7.0

*Nothing to report*

## 2.5.1 > 2.6.0

Release 2.6 added support for secured authentication. Instead of using `Anonymous` or `Simple`
authentication option, you can now choose to use your own authentication system and pass it along to
the SDK. You will need to configure a JWEProvider and pass it to the SDK in the activation method:

```
IAdvizeSDK.activate(
  projectId,
  AuthenticationOption.Secured(object : AuthenticationOption.JWEProvider {
    override fun onJWERequested(callback: AuthenticationOption.JWECallback) {
      // Fetch JWE from your own secure auth process
      callback.onJWERetrieved(jwe)
      // or callback.onJWEFailure(exception)
    }
  }),
  gdprOption,
  callback
)
```

## 2.5.0 > 2.5.1

*Nothing to report*

## 2.4.3 > 2.5.0

Starting with this version 2.5 the SDK added the support for video conversations. This feature made
us review our internal code architecture so updating to this latest release needs some migration
work.

### Package modification

A lot of the SDK classes have be moved to a more straightforward package structure. Here are some
examples :

```
com.iadvize.conversation.sdk.utils.logger.Logger => com.iadvize.conversation.sdk.feature.logger.Logger
com.iadvize.conversation.sdk.model.language.LanguageOption => com.iadvize.conversation.sdk.feature.targeting.LanguageOption
com.iadvize.conversation.sdk.model.auth.AuthenticationOption => com.iadvize.conversation.sdk.feature.authentication.AuthenticationOption
com.iadvize.conversation.sdk.controller.conversation.ConversationListener => com.iadvize.conversation.sdk.feature.conversation.ConversationListener
com.iadvize.conversation.sdk.model.SDKCallback => com.iadvize.conversation.sdk.IAdvizeSDK.Callback
```

### Default Floating Button

All the APIs of the iAdvize default floating button have been moved to dedicated classes (there were
previously part of the ChatboxConfiguration) :

**Before**

```
IAdvizeSDK.chatboxController.setChatButtonPosition(16, 16)
IAdvizeSDK.chatboxController.useDefaultChatButton = true
```

**After**

```
IAdvizeSDK.defaultFloatingButtonController.setupDefaultFloatingButton(
  DefaultFloatingButtonOption.Enabled(
    DefaultFloatingButtonConfiguration(
      anchor = Gravity.START or Gravity.BOTTOM, 
      margins = DefaultFloatingButtonMargins(), 
      backgroundTint = ContextCompat.getColor(this, R.color.colorPrimary),
      iconTint = Color.WHITE,
    )
  )
)
```

### ConversationChannel

In order to manage textual conversation as well as video ones, a `ConversationChannel` object was
added. This information has to be used during the rule activation using the added wrapper
class `TargetingRule`.

**Before**

```
IAdvizeSDK.targetingController.activateTargetingRule(UUID.fromString("your-targeting-rule-id"))
```

**After**

```
private val targetingRule = TargetingRule(
  UUID.fromString("your-targeting-rule-id"), ConversationChannel.CHAT // or ConversationChannel.VIDEO
)
IAdvizeSDK.targetingController.activateTargetingRule(targetingRule)
```

The information is passed along the `ongoingConversation` flag also using an added wrapper
class `OngoingConversation`.

**Before**

```
override fun onOngoingConversationStatusChanged(hasOngoingConversation: Boolean) { 
  Log.d("iAdvize SDK Demo", "SDK update hasOngoingConversation: $hasOngoingConversation")
}
```

**After**

```
override fun onOngoingConversationUpdated(ongoingConversation: OngoingConversation?) { 
  Log.d("iAdvize SDK Demo","SDK update hasOngoingConversation: ${ongoingConversation != null}")
}
```

### Integration documentation

Please refer to our up-to-date public integration documentation if needed, it contains code snippets
for each feature of the SDK:
https://developers.iadvize.com/documentation/mobile-sdk
