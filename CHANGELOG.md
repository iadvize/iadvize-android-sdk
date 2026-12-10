# 3.2.2 (Jonchée)

### Release date 2026/12/10

**Features**

- **AI disclosure**. While the respondent is a bot, the conversation footer shows "You're chatting with an AI" (EU AI Act compliance).
- **Unread messages**.
  - The chat button badge shows how many respondent messages arrived while the chatbox was closed.
  - When the chatbox opens, a divider sits above the first unread message, and the conversation scrolls to it.

**Bug fixes**

- Fix a crash at the first use of the SDK when the device language has a three-letter code, such as Filipino (`fil`), Hawaiian (`haw`) or Cantonese (`yue`).
- Fix two conversations being created, and `onOngoingConversationUpdated` being called twice, when the visitor sent two messages in a row before the first conversation was created.
- Fix the error screen shown after a logout or a chatbox close while the connection was still opening.
- Fix `onNewMessageReceived` being called again for old messages each time the SDK joined a conversation.
- Fix multiple visitor messages sent in a quick row, sometimes being received in a different order.

**Dependencies**

*The SDK now requires Android Gradle Plugin 9.1 or newer (it was 8.12) and Kotlin 2.3 or newer (it was 2.2) in your app. See UPGRADING.md.*

- Gradle `9.7.1` > `9.9.3`
- Android Gradle Plugin `9.3.2` > `9.5.3`
- Kotlin `2.3.21` > `2.4.21`
- Compose BOM `2026.06.01` > `2026.09.00` (Compose `1.11.4` > `1.12.1`)
- AndroidX Core `1.18.0` > `1.19.1`
- AndroidX Lifecycle `2.10.0` > `2.11.1`
- AndroidX Navigation `2.10.0` > `2.10.2`
- AndroidX Emoji2 `1.6.0` > `1.7.0`
- Apollo `5.1.0` > `5.2.0`
- OkHttp `5.5.0` > `5.5.1`
- Gson `2.14.0` > `2.15.0`
- Play Services Basement `18.11.0` > `18.12.1`
- Compose Markdown `0.7.2` > `0.7.3`
- Coil `3.4.0` > `3.6.3`
- Glide `5.0.9` > `5.0.10`
- Haze `1.7.2` > `1.7.3`
- TouchImageView `3.7.2` > `3.7.3`
- Firebase BOM `35.2.0` > `35.3.0`

- The SDK no longer brings Smack's OpenPGP module (`smack-openpgp`) into your app, nor what it pulled in: PGPainless `0.1.0` and Bouncy Castle `1.65` (`bcprov-jdk15on`, `bcpg-jdk15on`), which carry known vulnerabilities such as CVE-2020-28052. The SDK never used OpenPGP. If your app uses Bouncy Castle itself, declare it as a direct dependency.

# 3.2.1 (Jonchée)

### Release date 2026/09/10

**Bug fixes**

- Fix obfuscation issue for annotations

# 3.2.0 (Jonchée)

### Release date 2026/09/08

**Features**

- **Add-To-Cart**. The Add-To-Cart feature allows visitors to add a product directly to their cart from a conversation with the Assistant. Its goal: to simplify the shopping experience without leaving the chat, by reducing frictions linked to traditional navigation.
  - The Assistant recommends products to the visitor.
  - The visitor clicks on "Add to cart" without leaving the conversation.
  - The product is immediately added to the cart on your e-commerce website.
  - A confirmation message is displayed in the conversation.
- **Scroll-to-bottom button**. When the conversation is not scrolled to bottom, a button appears to quickly reach the bottom of the conversation.
- **Async APIs**. This version adds modern asynchronous APIs: existing methods that relies on a completion closure now have `async` counterparts. All existing APIs are still available so there is no breaking change.

**Bug fixes**

- Fixed conversation history loss after consecutive logouts

**Dependencies**

*Update to Android 37*
- Android SDK `36.0.0` > `37.0.0`
- Gradle `9.5.1` > `9.6.1`
- Android Gradle Plugin `9.2.1` > `9.3.2`

# 3.1.1 (Immanente)

### Release date 2026/06/04

**Bug fixes**

- Fixed wrong text content being sent via XMPP

# 3.1.0 (Immanente)

### Release date 2026/06/04

**Features**

- Added response streaming. Messages from the Shopping Assistant are now streamed progressively, allowing visitors to start reading the response before it is fully generated.
- Added thinking indicators. A thinking indicator is now displayed immediately after a visitor sends a message, providing instant visual feedback that the Shopping Assistant has received the request and is processing it. The indicator shows contextual labels depending on the action being performed (e.g. *"Searching for products…*", *"Checking your order details…"*).
- Improved the experience for sending images and files. Visitors can now send images or files along with text. When chatting with an operator, a visitor can send up to 5 images or PDFs in a single message; when chatting with a bot, a visitor can send a single image or PDF.

**Bug fixes**

- Fixed Quick Replies UI when they spread multiple on lines

**Dependencies**

The iAdvize SDK now use non-transitive R class.

- Gradle `8.13` > `9.5.1`
- Android Gradle Plugin `8.13.2` > `9.2.1`
- Kotlin `2.3.20` > `2.3.21`
- Firebase `34.10.0` > `34.14.0`

# 3.0.0 (Herbillette)

### Release date 2026/03/23

**Features**

- This major new version includes a completely new chat interface, offering a cleaner, more
  intuitive interface for your visitors. Consequently, the API of `ChatboxConfiguration` has
  evolved. Check [UPGRADING.md](./UPGRADING.md) for more information.

**Dependencies**

- This version removes support for video conversations, thereby eliminating the dependency on the
  Twilio Video library, which reduces the size of the SDK included in your app. This also removes
  the need to specify the `ConversationChannel`. Check [UPGRADING.md](./UPGRADING.md) for more
  information.

# 3.0.0-beta3 (Herbillette)

### Release date 2026/03/17

**Features**

- This major new version includes a completely new chat interface, offering a cleaner, more
  intuitive interface for your visitors. Consequently, the API of `ChatboxConfiguration` has
  evolved. Check [UPGRADING.md](./UPGRADING.md) for more information.

**Dependencies**

- This version removes support for video conversations, thereby eliminating the dependency on the
  Twilio Video library, which reduces the size of the SDK included in your app. This also removes
  the need to specify the `ConversationChannel`. Check [UPGRADING.md](./UPGRADING.md) for more
  information.

# 2.16.7 (Gaperon)

### Release date 2026/02/03

**Fix**

- Fix empty product card text showing separator when selected

# 2.16.6 (Gaperon)

### Release date 2026/01/27

**Fix**

- Update Romanian localization

# 2.16.5 (Gaperon)

### Release date 2025/12/04

**Features**

- Add romanian localization

**Dependencies**

- Android Gradle Plugin `8.12.2` > `8.13.0`
- Kotlin `2.2.10` > `2.2.20`

# 2.16.4 (Gaperon)

### Release date 2025/09/11

**Dependencies**

Update app target for Android 16

- Android SDK `35.0.0` > `36.0.0`
- Android Gradle Plugin `8.12.0` > `8.12.2`
- Kotlin `2.2.0` > `2.2.10`
- Firebase `34.0.0` > `34.2.0`

# 2.16.3 (Gaperon)

### Release date 2025/08/08

**Features**

- Update chatbox accessibility management (TalkBack message handling, color contrast, icon labels)

**Bug fixes**

- Fix chatbox insets on pre-Android 30

**Dependencies**

- Android Gradle Plugin `8.11.1` > `8.12.0`
- Apollo GraphQL `3.8` > `4.3`

# 2.16.2 (Gaperon)

### Release date 2025/07/24

**Bug fixes**

- Fix chatbox edge-to-edge display on pre-Android 15 devices

**Dependencies**

- Gradle `8.14` > `8.14.3`
- Android Gradle Plugin `8.10.1` > `8.11.1`
- Kotlin `2.1.20` > `2.2.0`
- Firebase `33.14.0` > `34.0.0`

# 2.16.1 (Gaperon)

### Release date 2025/07/07

**Features**

- Add support for AI Quick Replies

**Dependencies**

- Android Gradle Plugin `8.10.0` > `8.10.1`

# 2.16.0 (Gaperon)

### Release date 2025/05/26

**Features**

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

**Dependencies**

- Gradle `8.13` > `8.14`
- Android Gradle Plugin `8.9.2` > `8.10.0`
- Kotlin `2.1.10` > `2.1.20`
- Firebase `33.13.0` > `33.14.0`
- Twilio `7.6.4` > `7.8.0`

This Twilio update ensures that the SDK is now compatible with the new Android `16 KB page sizes`
feature.
https://developer.android.com/guide/practices/page-sizes

# 2.15.3 (Fourme)

### Release date 2025/04/29

**Bug fixes**

- Fix smaller chatbox animation possibly running on background thread
- Fix insets trying to apply on a detached view

**Dependencies**

The update of `google-play-services-basement` library to version `18.7` adds the obligation to
activate `coreLibraryDesugaring` inside the apps integrating the iAdvize Mobile SDK (
see https://developers.google.com/android/guides/releases#april_14_2025)

For more information on how to proceed,
see https://developer.android.com/studio/write/java8-support#library-desugaring

# 2.15.2 (Fourme)

### Release date 2025/03/31

**Bug fixes**

- Fix the toolbar color not updating correctly

# 2.15.1 (Fourme)

### Release date 2025/03/10

**Bug fixes**

- Fix gesture navigation insets in chatbox
- Fix some accessibility issues (TalkBack)
- Fix auth token request management to avoid successive call on token expiration

**Dependencies**

- Gradle `8.10.2` > `8.13`
- Android Gradle Plugin `8.6.1` > `8.9.0`
- Kotlin `2.0.21` > `2.1.10`
- Firebase `33.6.0` > `33.10.0`

# 2.15.0 (Fourme)

### Release date 2025/02/17

**Updated**

- The Chatbox can now be presented in a compact mode.

The visitor can then expand the chatbox manually. The chatbox is automatically expanded when the
keyboard opens.
This compact mode can be enabled by using a flag in the `ChatboxConfiguration`:

```
val configuration = ChatboxConfiguration()
configuration.smallerChatboxEnabled = true // Default is false
IAdvizeSDK.chatboxController.setupChatbox(configuration)
```

**Bug fixes**

- Fix default floating button insets for Android 15
- Fix some intempestive logs related to tracking & coroutines

# 2.14.5 (Epoisses)

### Release date 2025/01/31

**Bug fixes**

- Fix crash in image viewer by downsampling bitmaps

# 2.14.4 (Epoisses)

### Release date 2024/12/09

**Features**

- Updated UI to new product carrousel design

**Bug fixes**

- Fix TalkBack focus issue in message list
- Fix push notifications not being enabled on follow-up activations (see explanation below)

**Automatic Push Notifications Handling**

Push notifications are now **automatically enabled** every time a visitor is activated using
IAdvizeSDK.activate(projectId:authenticationOption:gdprOption:completion:).

- Previously, push notifications were only enabled during the first activation. After logout, they
  were disabled, requiring manual re-enablement on subsequent activations.

- Now, push notifications will automatically re-enable during every activation, regardless of
  whether it’s the visitor’s first or a subsequent activation.

You only need to call NotificationController.enablePushNotifications if you previously disabled them
using NotificationController.disablePushNotifications.

# 2.14.3 (Epoisses)

### Release date 2024/11/07

**Features**

- Migrate to Android permission-less Photo Picker

**Bug fixes**

- Fix crash due to missing flag on downloaded files broadcast receiver

# 2.14.2 (Epoisses)

### Release date 2024/10/15

**Feature**

- Implemented Android Media partial access for media picker

**Dependencies**

- Gradle `8.10.2`
- Android Gradle Plugin `8.6.1`
- Java `17`
- Kotlin `2.0.0`
- Android Minimum SDK `24`
- Android Compile SDK `35`
- Android Target SDK `35`
- Android Build Tools `35.0.0`

# 2.14.1 (Epoisses)

### Release date 2024/09/23

**Bug fixes**

- Fix obfuscation folder conflict with external libraries

# 2.14.0 (Epoisses)

### Release date 2024/09/17

**Features**

- Add debug info API to get SDK status
- Add targeting rule trigger failure callback
- Decrease severity of log when registering custom data outside of an ongoing conversation
- Encapsulate iAdvize SDK errors into their own types

# 2.13.1 (Dauphin)

### Release date 2024/07/02

**Features**

- Add a full debug log level (to use with caution, only with iAdvize approval to live debug)

# 2.13.0 (Dauphin)

### Release date 2024/06/11

**Features**

- Migrate the XMPP messaging architecture from MUC/SUB to classic MUC

# 2.12.9 (Cantal)

### Release date 2024/05/28

**Bug fixes**

- Fix isolated markdown deeplink handling

# 2.12.8 (Cantal)

### Release date 2024/05/14

**Bug fixes**

- Fix line feed escaping breaking markdown syntax in bot messages
- Fix text selection breaking markdown link handling

**Dependencies**

# 2.12.7 (Cantal)

### Release date 2024/04/11

**Bug fixes**

- Fix secured preferences initialization issue in case of modified decryption key

# 2.12.6 (Cantal)

### Release date 2024/04/08

**Features**

- Add copy-paste selection in messages

**Bug fixes**

- Fix secured preferences initialization issue with Android auto-backup strategy

# 2.12.5 (Cantal)

### Release date 2024/03/18

**Features**

- Rework the initiate API, adding a callback + implementing retry behavior

**Bug fixes**

- Fix markdown links not triggering the SDK click handler
- Fix a crash occuring when visitor spam messages
- Add some missing obfuscation instructions

# 2.12.4 (Cantal)

### Release date 2024/01/11

**Features**

- Add APIs for managing iAdvize Push Notifications more finely

# 2.12.3 (Cantal)

### Release date 2023/12/20

**Features**

- Support simple Markdown syntax inside QuickReply messages
- Add some translations for GDPR messages (cs, da, pl, sk, sv)

**Bug fixes**

- Fix a display issue on ProductOffer messages when no offer pric is set

**Dependencies**

- Remove deprecated `play-services-safetynet` dependency in favor of `play-services-basement`

# 2.12.2-rnbackport (Cantal)

### Release date 2023/12/05

This is a version created from the `2.12.2` release for integration into the
ReactNative `0.72.7` plugin project.
Please use the `2.12.2` version if you are integrating on native Android.

**Dependencies**

Dependencies were downgraded to be aligned to the ReactNative `0.72.7` standards:

- Gradle `7.6`
- Android Gradle Plugin `7.4.1`
- Java `11`
- Kotlin `1.7.22`
- Android Minimum SDK `21`
- Android Compile SDK `33`
- Android Target SDK `33`
- Android Build Tools `33.0.2`

# 2.12.2 (Cantal)

### Release date 2023/11/27

**Bug fixes**

- Fix potential stuck state during GDPR process
- Fix conversation not being started properly if network disconnects during MUC/SUB subscription
- Remove OnBackPressedHandler which was causing issues in hybrid integrations

**Dependencies**

- Android Target SDK `33` -> `34`
- Android Gradle Plugin `8.1.1` -> `8.1.2`
- Kotlin `1.8.21` -> `1.9.20`
- Twilio `7.6.1` -> `7.6.4`

# 2.12.1 (Cantal)

### Release date 2023/10/23

**Features**

- Remove preview image when it is empty (previously used a placeholder)

**Bug fixes**

- Fix web & markdown links display

# 2.12.0 (Cantal)

### Release date 2023/10/23

**Features**

- Add automatic auth token refresh management

**Dependencies**

- Android Gradle Plugin `8.1.0` -> `8.1.1`

# 2.11.0 (Beaufort)

### Release date 2023/08/07

**Features**

- Allow a more sophisticated message color customization
- Add a LogLevel mode to remove all logs

**Bug fixes**

- Fix conversation management after various network connection issues (phone sleep / app in
  bakground)

**Dependencies**

- Android Gradle Plugin `7.4.1` -> `8.1.0`
- Android Build Tools `33.0.1` -> `33.0.2`
- Kotlin `1.8.10` -> `1.8.21`
- Apollo `3.7.5` -> `3.8.2`
- Firebase `31.0.0` -> `32.1.0`

# 2.10.1 (Angelot)

### Release date 2023/05/31

**Bug fixes**

- Fix font update on several message types

# 2.10.0 (Angelot)

### Release date 2023/05/25

**Features**

- Disable file attachment buttons when it is disabled in Admin chatbox template

**Bug fixes**

- Fix wrong message alignment

# 2.9.2

### Release date 2023/05/03

**Bug fixes**

- Fix crash when message continas an unrecognized deeplink

# 2.9.1

### Release date 2023/03/30

**Bug fixes**

- Fix message alignment on hybrid platforms

# 2.9.0

### Release date 2023/03/28

**Features**

- Disable satisfaction survey after failed bot transfer if parametrized in the admin
- Handle the Estimated Waiting Time messages

**Bug fixes**

- Fix pre-conversation custom data not being sent on conversation start
- Fix targeting process not being fully restarted after conversation end

**Dependencies**

- Apollo `3.6.2` -> `3.7.5`
- Twilio `7.5.1` -> `7.6.1`

# 2.8.3

### Release date 2023/02/08

**Bug fixes**

- Fix file picker permissions on Android 13

**Dependencies**

- Kotlin `1.7.20` -> `1.8.10`
- Android Gradle Plugin `7.3.1` -> `7.4.1`

# 2.8.2

### Release date 2022/12/30

**Bug fixes**

- Fix NPS values to 0-10 (was 1-10)

# 2.8.1

### Release date 2022/12/09

**Features**

- Add support for visitor blocking

**Bug fixes**

- Fix intempestive "new message" badge showing on default floating button
- Fix log levels on several warning stack traces

# 2.8.0

### Release date 2022/10/20

**Features**

- Add support for chat-to-video escalation

**Bug fixes**

- Fix multiple answers on GDPR & Satisfaction messages
- Add a failsafe on presentChatbox() API to prevent opening Chatbox when conditions are not met
- Add a dismissChatbox() API to close the Chatbox programmatically
- Add **FLAG_ACTIVITY_NEW_TASK** flag to SDK activities (issue for ReactNative integrations)

# 2.7.0

### Release date 2022/08/24

**Features**

- Basic Markdown support in messages
- Update preferences library to Android EncryptedSharedPreferences

**Bug fixes**

- Fix default picture showing in empty image cards
- Force UI thread on default floating button APIs

# 2.6.0

### Release date 2022/07/08

- Add secured authentication management
- Add support for georouting cards
- Add visitor event tracking management
- Bug fixes & performance improvements

# 2.5.2

### Release date 2022/06/15

- Fix camera not starting when taking a picture

# 2.5.1

### Release date 2022/05/20

- Add video flow events
- Bug fixes & performance improvements

# 2.5.0

### Release date 2022/05/12

> *⚠️ This release brings breaking API changes.*

- Add support for video conversations
- Bug fixes & performance improvements

# 2.4.3

### Release date 2022/02/24

- Bug fixes & performance improvements

# 2.4.2

### Release date 2022/02/23

- Bug fixes & performance improvements

# 2.4.1

### Release date 2022/02/14

- Update build to support Android 32 / AGP 7.1 / Kotlin 1.6 / Java 11
- Bug fixes & performance improvements

# 2.4.0

### Release date 2022/02/11

- Update build to support Android 31 / AGP 7+ / Kotlin 1.6 / Java 11
- Fix previews in link messages
- Add satisfaction flow
- Fix activation success callback not being called when SDK is already activated

# 2.3.3

### Release date 2022/01/14

- Fix concurrency issues with conversation message list access
- Fix crash when opening attachement in conversation

# 2.3.2

### Release date 2021/12/10

- Allow to maintain the current targeting rule active while registering a user navigation
- Bug fixes & performance improvements

# 2.3.0

### Release date 2021/11/25

- Add a visual indicator on default chat button when there are unread visitor messages
- Add an API to save visitor conversation custom data
- Add typing indicator on visitor and agent side
- Bug fixes & performance improvements

# 2.2.4

### Release date 2021/10/22

- Add chatbox open/close listener
- Bug fixes & performance improvements

# 2.2.3

### Release date 2021/10/08

- Add access to SDK activation status
- Bug fixes & performance improvements

# 2.2.2

### Release date 2021/09/30

- Bug fixes & performance improvements

# 2.2.1

### Release date 2021/09/10

- Bug fixes & performance improvements

# 2.2.0

### Release date 2021/09/10

- Add anonymous authentication
- Add the ability to load past conversations
- Bug fixes & performance improvements

# 2.1.0-beta6

### Release date 2021/08/04

- Various bug fixes & performance improvements

# 2.1.0-beta5

### Release date 2021/08/03

- Pre-recorded links display
- Various bug fixes & performance improvements

# 2.1.0-beta4

### Release date 2021/07/30

- Fix file attachment
- Various bug fixes & performance improvements

# 2.1.0-beta3

### Release date 2021/07/21

- Bug fixes & performance improvements

# 2.1.0-beta2

### Release date 2021/07/16

- Add targeting rule availability polling
- Bug fixes & performance improvements

# 2.1.0-beta1

### Release date 2021/07/07

- Add pro-actives bots
- Hide sensitives information from chatbox
- Bug fixes & performance improvements

# 2.0.0-beta1

### Release date 2021/06/11

- Add new conversation workflow to manage real time conversation & targeting
- Revamp SDK Architecture
