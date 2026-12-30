# IGI SDK — iOS

Embeds the Metabilia / IGI consumer experience (events, marketplace,
auctions, wishlist, mystery boxes, account history) into a host iOS
app as a SwiftUI surface. Distributed as a binary XCFramework via
Swift Package Manager.

## Requirements

| | |
|---|---|
| Minimum iOS deployment target | **17.0** |
| Xcode | **26.2+** (Swift 6.2.3 toolchain) |
| Swift Package Manager | 5.9+ |
| Architecture support | `arm64` device + `arm64` simulator (Apple Silicon Macs) |

The XCFramework does **not** ship an `x86_64` simulator slice. Intel
Macs that run the simulator under Rosetta are not supported targets;
M-series Macs are.

The SDK source itself is compiled in **Swift 5 language mode** with
the Swift 6.2.3 toolchain — see [What's new in 4.1.0](#whats-new-in-410) below for what that
means for partners on Swift 6 language mode.

## Install (Swift Package Manager)

In Xcode: **File → Add Package Dependencies…**, paste:

```
https://github.com/Metabilia-io/igi_sdk_ios.git
```

Select **Up to Next Major Version** from `4.3.0`, then add the
`igi_sdk` library to your app target.

Or in `Package.swift`:

```swift
dependencies: [
    .package(url: "https://github.com/Metabilia-io/igi_sdk_ios.git", from: "4.3.0"),
],
targets: [
    .target(
        name: "MyApp",
        dependencies: [
            .product(name: "igi_sdk", package: "igi_sdk_ios"),
        ]
    ),
]
```

The SPM dependency pulls in **Stripe** (`stripe-ios-spm`) and
**PusherSwift** transitively — you do not need to add them
yourself.

## Initialization

Initialize the SDK exactly once during app launch, before any IGI
view is presented. The SDK requires an API key and a subdomain
slug — both come from Metabilia ops. Pick the matching environment:

| Environment | `sdkMode` constant |
|---|---|
| Development | `IGIManager.IGI_SDK_DEV_MODE` |
| Production | `IGIManager.IGI_SDK_PRODUCTION_MODE` |

```swift
import SwiftUI
import igi_sdk

@main
struct MyApp: App {
    @UIApplicationDelegateAdaptor(MyAppDelegate.self) var appDelegate

    var body: some Scene {
        WindowGroup {
            ContentView()
        }
    }
}

class MyAppDelegate: NSObject, UIApplicationDelegate {
    func application(
        _ application: UIApplication,
        didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]? = nil
    ) -> Bool {
        IGIManager.shared().initialize(
            apiKey: "<API_KEY_FROM_METABILIA>",
            sdkMode: IGIManager.IGI_SDK_PRODUCTION_MODE,
            subDomain: "<SUBDOMAIN_FROM_METABILIA>"
        ) { _, error in
            if let error {
                print("IGI SDK initialization failed: \(error.localizedDescription)")
            }
        }
        return true
    }
}
```

## Hosting the SDK UI

Render the SDK's UI as any other SwiftUI view — typically
`IGIMainTabView` inside the host's content view:

```swift
import SwiftUI
import igi_sdk

struct ContentView: View {
    var body: some View {
        IGIManager.shared().mainView()
            .ignoresSafeArea()
            .transition(.opacity)
    }
}
```

`IGIMainTabView` is a `TabView` with five tabs (events / wishlist /
mystery boxes / account / etc.), each wrapping its own
`NavigationStack`. Wrap it in your own `NavigationStack` only if
you want to push the SDK's surface onto an existing navigation
stack — most hosts use it as the root of a `WindowGroup` directly.

UIKit hosts can render the same view via
`UIHostingController(rootView: IGIMainTabView())`.

## Push notifications

The SDK consumes FCM tokens to deliver item-update / auction
realtime pushes. Wiring is host-owned because the partner already
manages Firebase / APNs. The SDK only needs the FCM token forwarded
once per session.

The integration spans four delegate methods plus an active token
fetch at launch. **All five are necessary** — missing any one
silently degrades push delivery in a different scenario.

### Required `AppDelegate` wiring

```swift
import FirebaseCore
import FirebaseMessaging
import UserNotifications
import igi_sdk

class MyAppDelegate: NSObject, UIApplicationDelegate, UNUserNotificationCenterDelegate, MessagingDelegate {
    func application(
        _ application: UIApplication,
        didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]? = nil
    ) -> Bool {
        FirebaseApp.configure()
        Messaging.messaging().delegate = self
        UNUserNotificationCenter.current().delegate = self

        // Permission prompt — show this at the moment that's right
        // for your UX (post-login, post-onboarding, first launch).
        UNUserNotificationCenter.current()
            .requestAuthorization(options: [.alert, .sound, .badge]) { _, _ in }
        application.registerForRemoteNotifications()

        // ...IGIManager.shared().initialize(...) here...

        // Active FCM token fetch — required because Firebase caches
        // tokens at the Installations layer across reinstalls; the
        // `messaging(_:didReceiveRegistrationToken:)` callback below
        // can quietly skip firing on a fresh install of the same
        // simulator. `IGIManager.setDeviceToken` is idempotent and
        // dedup-guarded, so this is cheap to call on every launch.
        Messaging.messaging().token { token, _ in
            if let token { IGIManager.shared().setDeviceToken(token) }
        }

        return true
    }

    // Hand the APNs device token to Firebase Messaging — without
    // this, FCM token fetches fail with "No APNS token specified
    // before fetching FCM Token". Firebase's method-swizzling is
    // unreliable under SwiftUI's @UIApplicationDelegateAdaptor, so
    // wire it explicitly.
    func application(
        _ application: UIApplication,
        didRegisterForRemoteNotificationsWithDeviceToken deviceToken: Data
    ) {
        Messaging.messaging().apnsToken = deviceToken
    }

    // Foreground push presentation — let the user see the banner
    // even when your app is open.
    func userNotificationCenter(
        _ center: UNUserNotificationCenter,
        willPresent notification: UNNotification,
        withCompletionHandler completionHandler: @escaping (UNNotificationPresentationOptions) -> Void
    ) {
        completionHandler([.sound, .banner, .badge])
    }

    // Tap-routing — fires for both warm taps (app already running)
    // and cold-start taps (app was killed). iOS waits until the
    // window is ready before dispatching on cold-start, so this
    // single handler covers all tap cases. Without it, taps land on
    // your launch screen instead of the right item-detail / receipt
    // screen.
    func userNotificationCenter(
        _ center: UNUserNotificationCenter,
        didReceive response: UNNotificationResponse,
        withCompletionHandler completionHandler: @escaping () -> Void
    ) {
        let userInfo = response.notification.request.content.userInfo
        if !IGIManager.shared().handleRemoteMessage(userInfo) {
            // Fallthrough for non-IGI pushes.
        }
        completionHandler()
    }

    // Forwarded FCM tokens (rotation case).
    func messaging(_ messaging: Messaging, didReceiveRegistrationToken fcmToken: String?) {
        if let fcmToken { IGIManager.shared().setDeviceToken(fcmToken) }
    }

    // Silent / `content-available` data pushes.
    func application(
        _ application: UIApplication,
        didReceiveRemoteNotification userInfo: [AnyHashable: Any],
        fetchCompletionHandler completionHandler: @escaping (UIBackgroundFetchResult) -> Void
    ) {
        if !IGIManager.shared().handleRemoteMessage(userInfo) {
            // Fallthrough for non-IGI pushes.
        }
        completionHandler(.newData)
    }
}
```

The push payloads the SDK recognises are `type` / `event_item_id` /
`item_type` keyed; anything outside that vocabulary falls through to
your own handlers (the `handleRemoteMessage` returns `false`).

### Required Xcode capability

Add the **Push Notifications** capability under your target's
**Signing & Capabilities** tab. This writes the `aps-environment`
entitlement to your `.entitlements` file. Without it, the
AppDelegate wiring above silently fails to deliver pushes.

## Analytics

The SDK is provider-agnostic. It emits string-keyed events through
an `IGIAnalyticsListener` protocol; the host implements that and
forwards to Firebase / Mixpanel / Amplitude / etc. Event names and
payload keys are stable across releases — see
[`Analytics/IGIAnalyticsEvents.swift`](https://github.com/Metabilia-io/igi_sdk_ios)
for the constants.

```swift
import FirebaseAnalytics
import igi_sdk

final class AnalyticsBridge: NSObject, IGIAnalyticsListener {
    static let shared = AnalyticsBridge()

    func trackEvent(_ eventName: String, parameters: [String: Any]?) {
        Analytics.logEvent(eventName, parameters: parameters)
    }
}

// Register after `initialize(...)` succeeds:
IGIManager.shared().setAnalyticsDelegate(AnalyticsBridge.shared)
```

## Theming

Override SDK colors and fonts via a single dictionary keyed by
`IGIManager.IGI_KEY_*` constants. Set it on launch, before the
first SDK view renders:

```swift
IGIManager.shared().themeDictionary = [
    IGIManager.IGI_KEY_PRIMARY_COLOR: UIColor(named: "TeamPrimary")!,
    IGIManager.IGI_KEY_SECONDARY_COLOR: UIColor(named: "TeamSecondary")!,
    IGIManager.IGI_KEY_TEXT_COLOR: UIColor.white,
    IGIManager.IGI_KEY_TEXT_FONT: UIFont(name: "TeamSans-Medium", size: 16)!
]
```

All SDK SwiftUI views read from this dictionary; you don't need to
subclass or override anything else.

## What's new in 4.3.0

Mystery boxes get a scratch-off reveal, bids get vibrations, and the receipt is tidier. No API or setup changes: no new permission, Info.plist entry or dependency.

Built with **Xcode 26.3** (Swift 6.2.4, iOS 26.2 SDK). Minimum iOS is still 17.0; Stripe 25.6.2 and PusherSwift 10.1.5 are unchanged.

```diff
- .package(url: "https://github.com/Metabilia-io/igi_sdk_ios.git", from: "4.2.2"),
+ .package(url: "https://github.com/Metabilia-io/igi_sdk_ios.git", from: "4.3.0"),
```

### Instant mystery boxes

- **Scratch-off reveal.** Buying an instant mystery box, or tapping "Reveal Mystery" on its receipt, opens a full-screen card the buyer scratches with a finger, with sound and vibration. There is a mute button, and "Reveal now" for anyone who would rather not scratch.
- **Golden Ticket.** If the box won one, the ticket is scratched next and both prizes are shown side by side.
- **Shipping address.** Before a box ships, the buyer sees the address it is going to and can change it.
- **Your app's audio.** The scratch sound leaves your audio session alone if your app has configured one.

If your app has its own mystery box screens and calls `shipMysteryBox(requestId:callback:)`, nothing changes for you.

### Bid vibrations

One blip when the user's bid is accepted, two when they are outbid, three when they win. Outbid and won play only while that item's page is open.

### Receipt

- Shipping and payment details are in compact cards, SKU is one line, and Size is gone.
- "Report Problem" stays at the bottom of the screen.
- Credit and discount are listed only when they apply, and tracking only once there is a number.

## What's new in 4.2.2

A bug-fix release. **Use this instead of `4.2.1`, which doesn't compile in Xcode 26.3.** No API or setup changes.

Built with **Xcode 26.3** (Swift 6.2.4, iOS 26.2 SDK). Minimum iOS is still 17.0.

```diff
- .package(url: "https://github.com/Metabilia-io/igi_sdk_ios.git", from: "4.2.1"),
+ .package(url: "https://github.com/Metabilia-io/igi_sdk_ios.git", from: "4.2.2"),
```

- **Builds in Xcode 26.3 again.** The `4.2.1` framework was built with Xcode 27.3 by mistake, so Xcode 26.3 couldn't read its module interface.
- **Account History** shows a new purchase the next time the user opens it. Before, it kept the old list until the user pulled to refresh.

## What's new in 4.2.1

Built with Xcode 27.3 by mistake, so it doesn't compile in Xcode 26.3; use `4.2.2`. Minimum iOS is still 17.0; Stripe 25.6.2 and PusherSwift 10.1.5 are unchanged.

```diff
- .package(url: "https://github.com/Metabilia-io/igi_sdk_ios.git", from: "4.1.1"),
+ .package(url: "https://github.com/Metabilia-io/igi_sdk_ios.git", from: "4.2.1"),
```

### Privacy manifest

`igi_sdk.framework` now ships a `PrivacyInfo.xcprivacy` in both slices, so Xcode includes it in your app's privacy report. No tracking and no tracking domains. Required-reason API: `UserDefaults` (`CA92.1`). Collected data (all linked to the user, not used for tracking, App Functionality only): name, email, phone number, physical address, payment info (Stripe tokens), purchase history, user ID, device ID (push token), search history, and date of birth. Seller payout onboarding uses Stripe's hosted page, so bank and identity details go to Stripe, not the SDK.

Stripe 25.6.2 ships its own privacy manifests. PusherSwift 10.1.5, NWWebSocket and TweetNacl don't ship one; none of them is on Apple's list of SDKs that require a manifest.

### Navigation bars are scoped to SDK screens (behaviour change)

The SDK no longer changes the app-wide `UINavigationBar.appearance()`. It styles only its own navigation stacks (the five tabs, pushed screens, its sheets, and controllers it presents for deep links and push taps). Your own screens keep their bar, or Apple's default (Liquid Glass on iOS 26), before and after the SDK is shown. SDK bars look as before: opaque, in `IGI_KEY_PRIMARY_COLOR`, with the title and bar buttons in `IGI_KEY_TEXT_COLOR`.

- `IGIManager.applyNavigationBarTheme()` is deprecated and now does nothing. Remove the call; if you relied on it to style your own bars, set your own appearance.
- If you embed an individual SDK view inside your own `NavigationStack`, it uses your bar. Present `IGIManager.shared().mainView()` for the branded SDK experience.
- **Status bar:** on SDK screens the clock and battery follow `IGI_KEY_PRIMARY_COLOR`: light over a dark bar, dark over a light one. This needs view-controller-based status bar appearance, the iOS default. If your app sets `UIViewControllerBasedStatusBarAppearance` to `NO`, it picks one style for the whole app: keep `IGI_KEY_PRIMARY_COLOR` dark enough for white status-bar text, or use dark text with a light primary colour and a dark `IGI_KEY_TEXT_COLOR`.

### Address autocomplete works again

The shipping-address form's suggestions came from HERE, called directly from the SDK, and that service is no longer available, so earlier versions show no suggestions. 4.2.1 asks the Metabilia backend instead, which uses Google. Nothing to set up on your side: no API key, no Info.plist entry, no new dependency.

- Suggestions appear after a short pause in typing (300 ms), once Address Line 1 has 4 or more characters. Picking one fills the street, city, state, zip and country.
- Only signed-in users get suggestions; the request carries their session like every other SDK call.
- If a suggestion can't be loaded, the form keeps what the user typed and they can finish it by hand. A failed call never blocks saving.

### Other changes since 4.1.1

- **Payment holds:** buy, bid, raffle, discount and resale actions show an "update your card" sheet when the account is on a payment hold. `IGIUser` decodes `payment_hold`, `payment_hold_reason` and `payment_hold_company_id`.
- **Saved cards:** the card sheet preselects the backend's default card, and buyers can remove their last saved card again.
- **Store-credit notice** on confirmations for items that can't be paid with store credit.
- **Push tokens:** blank or placeholder FCM tokens (under 100 characters) are no longer uploaded.
- **Address form:** autocorrect is off on the State field.
- **Email check:** sign-in, sign-up and forgot-password accept an email only if the whole field is one address, as on Android.
- **`IGIManager.shouldHandleRemoteMessage(_:)`** replaces the misspelled `shouldHandleRemodeMessage(_:)`, which still works but is deprecated.
- **Dark mode** colour fixes on the payment-hold and Settings screens.
- **Confirm buttons** in the bid, buy and other item sheets are solid again on iOS 26; they looked greyed out over the new glass sheets.
- **Push-opened items** close with an X icon instead of a "Dismiss" text button.
- **Light team colours:** Collections tiles, the empty-collections message and Search's "See More Results" switch to standard dark text when `IGI_KEY_PRIMARY_COLOR` is too light to read on the screen background (and in dark mode when it's too dark).

## What's new in 4.1.1

`4.1.1` is a small UX + partner-integration patch. No public API changes; drop-in replacement for `4.1.0`.

```diff
- .package(url: "https://github.com/Metabilia-io/igi_sdk_ios.git", from: "4.1.0"),
+ .package(url: "https://github.com/Metabilia-io/igi_sdk_ios.git", from: "4.1.1"),
```

### Collections shortcut for single-event partners

Partner integrations that expose a single event through the SDK (e.g. a team app with one live drop) previously either flickered through the Collections screen on cold launch or let the user tap the Collections tab to reach an empty-ish list. `4.1.1` treats a single-event fetch as the tab-root content directly:

- **Loading:** centered `ProgressView` while the initial `/events` fetch is in flight.
- **1 event returned:** the tab's root content IS the items list for that event. No push, no back button, no way to reach a Collections screen at all — tapping the Collections tab keeps the user on the items list.
- **> 1 event returned:** the existing Collections screen renders as before (event grid + mini tiles + Exit + search).

The single-event `IGIItemsExploreView` picks up a conditional Exit toolbar button (leading) so users still have an escape hatch out of the SDK. Gated on the same `!isWhiteLabel` check that the Collections screen uses.

Behavior mirrors what the legacy Objective-C SDK did for single-event partners — no partner-side change needed to opt in.

### Legacy-design mode: nav-bar toolbar items now themed for contrast

Partners that opt out of iOS 26's Liquid Glass by setting `UIDesignRequiresCompatibility = YES` in their host Info.plist (the pre-iOS-26 rendering path — many production apps use this while they migrate to the new design language) previously saw the SDK's Exit / search / back-chevron toolbar items render in system blue. On brand-colored nav bars (e.g. Texans navy) that was low-contrast and hard to read.

`4.1.1` detects the flag at runtime and tints the nav-bar toolbar items to match the theme's `textColor` when legacy mode is active. Modern Liquid Glass mode is unchanged — Apple's default rendering with the translucent capsule material stays as designed.

No configuration or code change on the partner side. If your host app is in Liquid Glass mode, you see no difference. If it's in legacy design mode with a branded nav bar, toolbar items now contrast properly.

### Card badge icons render in black

The verified-shield, tradable-arrows, digital-asset-link, and photo-match camera badges on offer cards + item detail no longer inherit the theme's `primaryColor`. They render in black on any theme so partners with dark primaries don't see badge icons blend into the card background. The type-color labels on cards (PURCHASE / MAX BID / FLASH AUCTION / GIVEAWAY / YANKEE AUCTION / etc.) stay in their semantic colors — those are meaningful, not theme-derived.

## What's new in 4.1.0

`4.1.0` is a toolchain-alignment release:

- Built with **Xcode 26.2 / Swift 6.2.3 toolchain** (the producing compiler version recorded in the framework's `.swiftinterface`).
- `IPHONEOS_DEPLOYMENT_TARGET = 17.0` reconciled uniformly across all build configs (previously a mix of 13.0 / 17.6).
- `IGI_SDK_VERSION = "4.1.0+26062801"` injected as the new SDK identity header on every backend request.

**No public API changes** — `4.0.0` integrations continue to compile against `4.1.0` unchanged. The bump is toolchain-only; jump straight to `from: "4.1.0"` without a migration step.

### Compatibility note for partners on Swift 6 language mode

The SDK source itself stays in **Swift 5 language mode** (`SWIFT_VERSION = 5.0`) in `4.1.0`. The published XCFramework's `.swiftinterface` declares Swift 6.2.3 as the producing compiler — which is what consumer build verifies — so partner apps in **Swift 6 language mode** link cleanly and run with identical behavior.

What you may see while compiling your Swift 6 app against this SDK:

- **Sendable-related warnings (not errors)** if your code passes our types (`IGIItem`, `IGIUser`, `IGIBuyItem`, etc.) across actor boundaries — e.g. capturing them in `@MainActor`-isolated closures from a background `Task`.
- **No runtime impact** — the warnings are advisory; your build succeeds.

If the warnings are noisy or you have `-warnings-as-errors`, the one-line workaround is:

```swift
@preconcurrency import igi_sdk
```

This tells the Swift 6 compiler "I'm using a legacy module; soften strict-concurrency diagnostics on imports from it." Standard Swift 6 escape hatch designed exactly for this case.

A future SDK release will adopt Swift 6 language mode end-to-end, at which point `@preconcurrency import igi_sdk` can be removed.

## Migrating from 3.x to 4.x

The 4.x release line replaces the Objective-C SDK that 3.x clients
shipped against with a SwiftUI-native rewrite. **The public API
shape is intentionally close to 3.x** so that most call sites
need only a one-line change; the diff below covers everything you
should expect to touch in a typical 3.x integration. Each item
links back to the source-of-change in the 4.x surface, so if your
project uses an API not listed here, the most likely answer is
"no change."

### Quick checklist

- [ ] Update SPM dependency from `from: "3.x.x"` to `from: "4.1.0"` (and bump the package's `kind = exactVersion` if pinned). `4.1.0` is the current release; jump straight to it without going through `4.0.x`.
- [ ] Drop `#import <igi_sdk/igi_sdk.h>` from your bridging header.
- [ ] `import igi_sdk` stays as-is — 4.x keeps the same module name as 3.x.
- [ ] `IGIManager.shared().initialize(withApiKey:…)` → `IGIManager.shared().initialize(apiKey:…)`.
- [ ] Switch `sdkMode:` argument from a string literal to the typed `IGIManager.IGI_SDK_*_MODE` constant.
- [ ] `IGIManager.shared().startUserSession(forFirstName:…)` → `IGIManager.shared().startUserSession(firstName:…)`.
- [ ] `IGIAnalyticsListener` conformers: drop the `with*` prefix from every `track…` method's first argument label.
- [ ] Add `EXCLUDED_ARCHS[sdk=iphonesimulator*] = x86_64` to your target's build settings if your simulator build includes `x86_64` (Intel Macs, or legacy Xcode templates that still ship `x86_64` in `VALID_ARCHS`). The 4.x XCFramework ships arm64 simulator slices only.
- [ ] Bump deployment target if needed: 4.x requires **iOS 17.0+** (3.x supported iOS 16+).
- [ ] If your app targets Swift 6 language mode, see [Compatibility note for partners on Swift 6 language mode](#compatibility-note-for-partners-on-swift-6-language-mode) above — `@preconcurrency import igi_sdk` silences Sendable warnings emitted from our types.

### Source-level changes

#### 1. Bridging header

The 3.x integration exposed the Obj-C SDK to Swift via a bridging
header import. The 4.x SDK is a pure Swift module — no bridging
needed.

```diff
  // YourApp-Bridging-Header.h
- #import <igi_sdk/igi_sdk.h>
```

You can leave the (now-empty) bridging header in place if your
project's `SWIFT_OBJC_BRIDGING_HEADER` build setting points at it
and you want to avoid touching the project file. Future Obj-C
imports can land here as needed.

#### 2. Swift module import

`import igi_sdk` is unchanged — 4.x keeps the same module name
that 3.x clients shipped against. No edit required.

#### 3. `IGIManager.initialize`

The Obj-C selector was `initializeWithApiKey:sdkMode:subDomain:callback:`,
which Swift imported as `initialize(withApiKey:…)`. The Swift SDK
uses native parameter naming.

```diff
  IGIManager.shared().initialize(
-     withApiKey: "<API_KEY>",
-     sdkMode: "IGI_SDK_PRODUCTION_MODE",
+     apiKey: "<API_KEY>",
+     sdkMode: IGIManager.IGI_SDK_PRODUCTION_MODE,
      subDomain: "<SUBDOMAIN>",
      callback: { _, error in
          if let error { print(error.localizedDescription) }
      }
  )
```

The `sdkMode` change is technically optional — the underlying
constant value is still the string `"IGI_SDK_PRODUCTION_MODE"`, so
a 3.x literal still passes the validity check. Switching to the
typed constant is recommended because it catches typos at compile
time.

#### 4. `IGIManager.startUserSession`

Same Obj-C-bridge naming convention applied; the `for` prefix
goes away.

```diff
  IGIManager.shared().startUserSession(
-     forFirstName: nil,
+     firstName: nil,
      lastName: nil,
      email: "user@example.com",
      dob: nil,
      phoneNumber: nil
  ) { user, error in
      // …
  }
```

#### 5. `IGIAnalyticsListener` conformance

Every `track…` method drops the `with*` prefix from its first
argument label. The method body is unchanged — just the
declaration's signature.

```diff
  class AnalyticsManager: NSObject, IGIAnalyticsListener {
-     func trackPurchase(withTransactionId transactionId: String,
+     func trackPurchase(transactionId: String,
                         userId: String,
                         itemId: String,
                         itemName: String,
                         itemCategory: String,
                         price: Double,
                         quantity: Int,
                         total: Double,
                         currencyCode: String) { … }

-     func trackBid(withTransactionId transactionId: String, …, bidType: String) { … }
+     func trackBid(transactionId: String, …, bidType: String) { … }

-     func trackPromotion(withTransactionId transactionId: String, …) { … }
+     func trackPromotion(transactionId: String, …) { … }

-     func trackAddPayment(withUserId userId: String) { … }
+     func trackAddPayment(userId: String) { … }

-     func trackAddShipping(withUserId userId: String) { … }
+     func trackAddShipping(userId: String) { … }

-     func trackItemListSelection(withItemId itemId: String, …) { … }
+     func trackItemListSelection(itemId: String, …) { … }

-     func trackItemSelection(withItemId itemId: String, …) { … }
+     func trackItemSelection(itemId: String, …) { … }

      func trackEvent(_ eventName: String, attributes: [String: Any]) { … } // unchanged
  }
```

If you're conforming via Obj-C, the method names are still
`trackPurchaseWithTransactionId:…` etc. — the rename is only
visible to Swift clients.

### Project / build settings

#### Apple Silicon-only simulator

The 4.x XCFramework ships **only** `arm64` device + `arm64`
simulator slices. If your sample apps or test targets are built
on an Apple Silicon Mac (most modern setups), this is invisible
— you build arm64 simulator slices anyway. If you build on an
Intel Mac, or if your target is configured to fall back to
`x86_64` for the simulator (the Xcode default in some templates),
you'll see:

```
… is missing architecture(s) required by this target (x86_64), but may still be link-compatible.
… error: unsupported Swift architecture
```

Fix: in your target's **Build Settings → Excluded Architectures**,
under **Any iOS Simulator SDK**, add `x86_64`. Or in
`project.pbxproj`:

```diff
  buildSettings = {
      …
      ENABLE_BITCODE = NO;
+     "EXCLUDED_ARCHS[sdk=iphonesimulator*]" = x86_64;
      …
  };
```

This flows from a deliberate distribution choice on our side —
the SDK fleet is fully Apple Silicon, and shipping `x86_64` would
inflate the framework size for an architecture none of our
deployments use. If a partner needs Intel-Mac simulator support,
file an issue on this repository and we'll discuss adding the
slice back.

#### Deployment target

`Package.swift` declares `platforms: [.iOS(.v17)]`. If your host
app is on iOS 16 or earlier, bump it (`General` tab → `Minimum
Deployments`) before adding the 4.x dependency.

### Validation reference

A complete worked migration from a real 3.x integration is in
[`IGISampleApp_ios/`](./IGISampleApp_ios/) — sample app shipped
alongside the SDK in this repo, consuming `igi_sdk` via SwiftPM
remote URL from `4.3.0` (the same way partner hosts integrate).
Files modified — `AppDelegate.swift`, `ViewController.swift`,
`AnalyticsManager.swift`, `IGISampleApp-Bridging-Header.h`, plus
the `EXCLUDED_ARCHS` line in `project.pbxproj` — cover every
change in this guide.

## Reporting issues

For SDK-level bugs / feature requests, file an issue on this
repository. For credentials, environment access, or API-key
provisioning, contact Metabilia ops directly.
