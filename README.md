<p align="center">
  <a href="https://qanaries.com/developers/sdk#ios"><img src=".github/assets/banner.png" alt="Qanary SDK for iOS: measures how testers use your app in a paid test, and records nothing for anyone else" width="100%"></a>
</p>

<p align="center">
  <a href="https://github.com/meex-works/qanary-ios-sdk/tags"><img src="https://img.shields.io/github/v/tag/meex-works/qanary-ios-sdk?label=SwiftPM&color=FFD23F&labelColor=16150F" alt="Latest Swift package tag"></a>
  <a href="#requirements"><img src="https://img.shields.io/badge/iOS-13%2B-FFD23F?labelColor=16150F" alt="iOS 13 or later"></a>
  <a href="Package.swift"><img src="https://img.shields.io/badge/dependencies-none-FFD23F?labelColor=16150F" alt="No dependencies"></a>
  <a href="#license"><img src="https://img.shields.io/badge/license-free_with_Qanary,_not_open_source-FFD23F?labelColor=16150F" alt="License: free to use with Qanary, not open source"></a>
  <a href="https://qanaries.com/docs/developer/iphone-install/"><img src="https://img.shields.io/badge/docs-qanaries.com%2Fdocs-FFD23F?labelColor=16150F" alt="Docs"></a>
</p>

<p align="center">
  <a href="https://qanaries.com"><b>qanaries.com</b></a> ·
  <a href="https://qanaries.com/docs/developer/"><b>Docs</b></a> ·
  <a href="https://qanaries.com/developers/sdk#ios"><b>SDK guide</b></a> ·
  <a href="https://qanaries.com/console"><b>Console</b></a> ·
  <a href="https://github.com/meex-works/qanary-android-sdk"><b>Android SDK</b></a>
</p>

# Qanary SDK for iOS

[Qanary](https://qanaries.com) is a marketplace for paid app testing: you order a test, real people use your app and
write a report. This Swift package goes inside the app being tested. It measures how testers use your app during a
Qanary test: where they go, how long they stay, where they get stuck. That's what testers are paid for, and what your
struggle report is built from. For everyone else it does nothing. It records only after your app was opened from the
Qanary app for a test.

Swift, iOS 13 and later, no dependencies. The source is public so you can read exactly what it records.

| File | What's in it |
|---|---|
| [`Sources/Qanary/Qanary.swift`](Sources/Qanary/Qanary.swift) | The public API, `Qanary`, and the session it records |
| [`Sources/Qanary/SwiftUISupport.swift`](Sources/Qanary/SwiftUISupport.swift) | `.qanaryScreen(_:)`, to name SwiftUI screens |
| [`Sources/Qanary/Capture.swift`](Sources/Qanary/Capture.swift) | Screens, rage taps, text-field counts and the freeze watchdog |
| [`Sources/Qanary/CrashCapture.swift`](Sources/Qanary/CrashCapture.swift) | Crash signatures: written as the app crashes, sent on the next launch |
| [`Sources/Qanary/EventQueue.swift`](Sources/Qanary/EventQueue.swift) | Batches, the on-disk queue and the one network call |
| [`Sources/Qanary/Event.swift`](Sources/Qanary/Event.swift) | The event format, and the keys a field event may never carry |
| [`Sources/Qanary/SessionLink.swift`](Sources/Qanary/SessionLink.swift) | Reads `myapp://qanary?session=…` links |
| [`Sources/Qanary/Store.swift`](Sources/Qanary/Store.swift) | The SDK's files, its clock and its debug log |
| [`Sources/Qanary/DeviceInfo.swift`](Sources/Qanary/DeviceInfo.swift) | Device model, iOS version, your app's version; app in front or behind |
| [`Sources/Qanary/RageTapDetector.swift`](Sources/Qanary/RageTapDetector.swift) | The rage-tap rule |
| [`Sources/Qanary/PrivacyInfo.xcprivacy`](Sources/Qanary/PrivacyInfo.xcprivacy) | The privacy manifest Xcode merges into your app's privacy report |
| [`Tests/QanaryTests/`](Tests/QanaryTests/) | Unit tests: `swift test` |

## Quickstart

Four steps. You need a [Qanary console](https://qanaries.com/console) account with your app on it.

### 1. Add the package

In Xcode: **File → Add Package Dependencies…**, enter `https://github.com/meex-works/qanary-ios-sdk`, choose
**Up to Next Major Version** from `0.1.2`, and add the **Qanary** library to your app target.

Or in `Package.swift`:

```swift
dependencies: [
    .package(url: "https://github.com/meex-works/qanary-ios-sdk", from: "0.1.2"),
],
targets: [
    .target(name: "MyApp", dependencies: [.product(name: "Qanary", package: "qanary-ios-sdk")]),
]
```

### 2. Give your app a URL scheme

The Qanary app opens your app with `<your scheme>://qanary?session=…`. If your app has no URL scheme yet, select your
target → **Info** → **URL Types** → **+**, and set **URL Schemes** to a name of your own, like `myapp`. In
`Info.plist` that is:

```xml
<key>CFBundleURLTypes</key>
<array>
    <dict>
        <key>CFBundleURLSchemes</key>
        <array><string>myapp</string></array>
    </dict>
</array>
```

Then, in the [console](https://qanaries.com/console), click **Edit** on your app's card and enter your
**App Store link** and the same scheme in **iPhone URL scheme**.

### 3. Start it, and hand it the links your app opens

SwiftUI:

```swift
import Qanary
import SwiftUI

@main
struct MyApp: App {
    init() { Qanary.start() }

    var body: some Scene {
        WindowGroup {
            ContentView()
                .onOpenURL { url in
                    if Qanary.handle(url) { return }   // a Qanary link: nothing else to do with it
                    // your own deep links here
                }
        }
    }
}
```

UIKit with scenes:

```swift
// AppDelegate
func application(_ application: UIApplication,
                 didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?) -> Bool {
    Qanary.start()
    return true
}

// SceneDelegate: a cold launch from a link arrives in connectionOptions, a warm one in openURLContexts.
func scene(_ scene: UIScene, willConnectTo session: UISceneSession, options connectionOptions: UIScene.ConnectionOptions) {
    Qanary.handle(connectionOptions.urlContexts)
}

func scene(_ scene: UIScene, openURLContexts URLContexts: Set<UIOpenURLContext>) {
    Qanary.handle(URLContexts)
}
```

UIKit without scenes:

```swift
func application(_ app: UIApplication, open url: URL,
                 options: [UIApplication.OpenURLOptionsKey: Any] = [:]) -> Bool {
    if Qanary.handle(url) { return true }
    // your own deep links here
    return false
}
```

`handle` returns `true` for a Qanary link and `false` for any other URL, so it sits in front of your own link
handling. A link that arrives before `start()` is kept, and its session starts when `start()` runs.

### 4. Verify your build

A test opens only once the SDK has reported from your build, because testers are paid for the use it measures.

1. Install your build on an iPhone or the Simulator.
2. In the [console](https://qanaries.com/console), choose **Verify the SDK on iPhone** on your app's card. It shows a
   one-day link.
3. Open the link on the iPhone (send it to yourself and tap it). On the Simulator:
   `xcrun simctl openurl booted '<the link>'`.
4. Use your app for a few seconds.

The console then says *"✓ Your build reported 4 events (SDK ios-0.1.2): CheckoutViewController. You're ready to order
a test."*, with your own count and screens, and the card reads **iPhone SDK verified ✓**. The check uses no paid slot.

It counts only for a build with your App Store app's bundle ID: the SDK (0.1.1 and later) sends
`Bundle.main.bundleIdentifier` with every batch, and we compare it with the app behind the App Store link on your
card. A build of another app, or an SDK older than 0.1.1, reports but doesn't verify, and the console says why.

Testers install your **App Store** version: Apple doesn't allow paid testers on TestFlight builds. So the SDK has to
ship in the build that's live on the App Store. The full walkthrough is in
[Verify your build](https://qanaries.com/docs/developer/verify/#verify-iphone).

## Usage in depth

### Screens

UIKit view controllers are named automatically, by their class, when they appear. Only your own: navigation, tab,
split and page containers are skipped, and so are Apple's controllers. A child embedded in another of your screens
counts as part of that screen.

SwiftUI has no view controllers of yours to watch, so name the screens that matter:

```swift
CheckoutView().qanaryScreen("Checkout")
```

That calls `Qanary.screen("Checkout")` when the view appears. You can call `Qanary.screen(_:)` yourself too. Use fixed
names, never user data.

### Text fields

`UITextField`, `UITextView` and SwiftUI's `TextField` are counted automatically: how many times each was focused,
edited, cleared, or left empty after typing. Never the text: the SDK reads its length only, to tell an edit from a
clear.

A field is named by its `accessibilityIdentifier`, else its tag (`field_3`), else `unnamed_field`. Never by its
placeholder, which can hold the person's own words. Give the UIKit fields that matter an identifier:

```swift
emailField.accessibilityIdentifier = "email"
```

SwiftUI's `.accessibilityIdentifier(_:)` doesn't reach the `UITextField` behind a SwiftUI `TextField` (we checked on
iOS 26.5), so SwiftUI fields are counted, but as `unnamed_field`.

For a field the SDK can't see (a custom or drawn one), report it when it loses focus:

```swift
Qanary.field("promo-code", edits: edits, clears: clears)
Qanary.fieldAbandoned("promo-code")   // typed in, then left empty
```

`field` sends nothing when `edits` is 0.

### Crashes and freezes

Both are recorded automatically while a session records.

- **Crashes** are sent on the next launch. An uncaught Objective-C exception sends its name and your app's first frame
  in the stack, never its reason. A fatal signal (`SIGABRT`, `SIGSEGV`, `SIGBUS`, `SIGILL`, `SIGFPE`, `SIGTRAP`)
  sends its name. Both note the screen in front. The crash then goes on to the handler that was there before, such
  as your crash reporter.
- **Freezes**: the main thread not answering for 5 seconds while your app is in front. Reported once per freeze.

### Failed requests

Report the status only, never the URL or the body: 500 and up, or `0` when there was no response.

```swift
do {
    let (data, response) = try await URLSession.shared.data(for: request)
    if let http = response as? HTTPURLResponse, http.statusCode >= 500 { Qanary.requestFailed(http.statusCode) }
    // use data
} catch let error as URLError {
    Qanary.requestFailed(0)   // no response at all
    throw error
}
```

### Tasks

Optional. Mark a test task from inside your app, so the report can show it:

```swift
Qanary.task("task_1", "done")
```

Task ids are the ones in your report form: `task_1`, `task_2` and so on, in order, once the form is saved in the
console. Our standard form, unedited, uses `signup` and `core`. The state is a short word like `started` or `done`.

### Stop a session

`Qanary.stop()` ends the session on this device now: it records `session_end`, sends what's queued, forgets the
session, and stays dormant until your app is opened from Qanary again. A normal test doesn't need it; sessions end on
their own.

### Watch it work

Set `Qanary.debug = true` before `start()`, then filter Xcode's console or the Console app by the subsystem
`com.qanaries.sdk`. On the Simulator you can stream it:

```sh
xcrun simctl spawn booted log stream --predicate 'subsystem == "com.qanaries.sdk"'
```

A verify run logs lines like these:

```text
check session (reports to the developer's verify page) started from a Qanary link
sent 4 events
```

Session tokens are never logged. Every message is listed in
[Troubleshooting](https://qanaries.com/docs/developer/troubleshooting/#log-iphone).

### The whole API

| Member | What it does |
|---|---|
| `Qanary.start(endpoint: URL = defaultEndpoint)` | Call once at launch. Resumes a saved session, otherwise stays dormant. A second call does nothing. |
| `Qanary.handle(_ url: URL) -> Bool` | Takes a Qanary link's session. `true` if it was one. |
| `Qanary.handle(_ urlContexts: Set<UIOpenURLContext>) -> Bool` | The same, for scene delegates. |
| `Qanary.screen(_ name: String)` | Names the screen now in front. Cut to 120 characters. |
| `View.qanaryScreen(_ name: String)` | SwiftUI: names the screen when the view appears. |
| `Qanary.field(_ name: String, edits: Int, clears: Int = 0)` | A field's counts, when it loses focus. Name cut to 60 characters. |
| `Qanary.fieldAbandoned(_ name: String)` | A field typed in, then left empty. |
| `Qanary.requestFailed(_ status: Int)` | A failed request's status. Sends whatever you pass. |
| `Qanary.task(_ id: String, _ state: String)` | A task marker. Id cut to 48 characters, state to 24. |
| `Qanary.stop()` | Ends the session on this device. |
| `Qanary.debug: Bool` | Logging through `os_log`, subsystem `com.qanaries.sdk`. Off by default. |
| `Qanary.isRecording: Bool` | `true` while a session records. |
| `Qanary.sdkVersion` | `"ios-0.1.2"`, sent with every batch. |
| `Qanary.defaultEndpoint` | `https://api.qanaries.com` |

Every call returns at once: the work runs on the SDK's own serial queue, so it never blocks your app. When nothing is
recording, the event calls do nothing.

### What it sends

Batches of up to 500 events go to `https://api.qanaries.com/v1/sdk/events` as JSON, about every 10 seconds, when your
app comes to the front, and when it goes to the background (asking iOS for a little time to finish). A batch looks
like this:

```json
{
  "sessionToken": "qs_…",
  "sdkVersion": "ios-0.1.2",
  "appId": "com.example.myapp",
  "events": [
    { "seq": 117417600, "t": 412, "type": "session_start",
      "data": { "device": "iPhone16,1", "os": "ios", "osVersion": "27.1",
                "appVersion": "1.4.0", "sdkVersion": "ios-0.1.2", "resumed": false } },
    { "seq": 117417601, "t": 905, "type": "screen_view", "screen": "CheckoutViewController" },
    { "seq": 117417602, "t": 4210, "type": "field_focus", "screen": "CheckoutViewController",
      "data": { "field": "promo-code" } },
    { "seq": 117417603, "t": 9874, "type": "field_edit", "screen": "CheckoutViewController",
      "data": { "field": "promo-code", "edits": 7, "clears": 1 } },
    { "seq": 117417604, "t": 10412, "type": "heartbeat" }
  ]
}
```

- `sessionToken` starts `qs_` for a tester's session and `qc_` for your own check.
- `appId` is your app's bundle ID. We use it only for the check, to confirm the build is your App Store app.
- `seq` only ever goes up within a session: by one per event within a launch, and it can skip numbers between launches
  (they're reserved in blocks of 50). A session with no saved state on the device
  starts from a clock-based number (4 a second since 1 January 2026), not 0. Our server keeps the first event for each
  `seq`, so a batch sent twice is stored once.
- `t` is milliseconds since the SDK started in this launch, from the system's uptime clock, never the wall clock.

The event types:

| `type` | When | `data` |
|---|---|---|
| `session_start` | Each launch with a session | `device`, `os`, `osVersion`, `appVersion`, `sdkVersion`, `resumed` |
| `foreground`, `background` | Your app comes to the front, or leaves it | |
| `heartbeat` | About every 10 s while your app is in front | |
| `screen_view` | A view controller appears, or `screen()` | |
| `rage_tap` | 3 or more taps within 0.7 s and 48 points | `taps`, `region` (`top`, `middle` or `bottom`) |
| `field_focus` | A text field starts editing | `field` |
| `field_edit` | A field ends editing after edits, or `field()` | `field`, `edits`, `clears` |
| `field_abandon` | A field is left empty after typing, or `fieldAbandoned()` | `field` |
| `error` | A crash, sent on the next launch | `kind: "crash"`, `signature`, `source` (`exception` or `signal`) |
| `error` | A freeze, once per freeze | `kind: "anr"`, `signature`, `blockedMs` |
| `error` | `requestFailed()` | `kind: "network"`, `status` |
| `task_marker` | `task()` | `taskId`, `state` |
| `session_end` | `stop()` | |

What the SDK does with each answer:

| Answer | What the SDK does |
|---|---|
| `200` (`{"accepted": 5}`) | Removes the batch from its queue |
| `400`, `413`, `422` | Drops the batch: sending it again can't help |
| `404` (unknown session), `410` (session finished) | Stops recording and forgets the session |
| Any other `4xx` (`403`, `408`, `429`), a `5xx`, or no answer | Keeps the batch and tries again on the next send |

The full reference, our server's rules included, is in [the docs](https://qanaries.com/docs/developer/iphone-install/#sending).

## How a test session reaches the SDK

<p align="center">
  <img src=".github/assets/session.png" alt="Diagram: the tester taps Open in the Qanary app, which opens your app with a session link. Qanary.handle(url) keeps the token and starts recording. The SDK sends a batch over HTTPS to api.qanaries.com every 10 seconds and when your app goes to the background. Your console shows reports, active time and the struggle report. Everyone else opens your app as usual: no token, nothing recorded." width="100%">
</p>

Once a session starts, later launches of your app keep recording it, from the home screen too, until it ends: our
server says the tester's work is done (their report is in, the test closed, or their claim expired), 15 days pass, or
your app calls `Qanary.stop()`.

## What it records, and what it never does

- **When:** only after your app was opened with a Qanary link: from the Qanary app for a test, or by your own verify
  link. Your other users are never recorded.
- **What:** each launch's device model identifier (like `iPhone16,1`), iOS version, your app's version
  (`CFBundleShortVersionString`) and the SDK's; app in front or behind; screens viewed and time on each; rage taps;
  how many times each field was focused, edited, cleared or abandoned (counts only); crashes and freezes; the
  failed-request statuses and task markers your app reports; your app's bundle ID with every batch.
- **Never:** text typed into fields, a field's placeholder, exception reasons, request URLs or bodies, screenshots,
  contacts, location, the advertising identifier or any other identifier, or anything outside your app. Our server
  enforces the field rule too: it refuses any field event that carries a `value`, `text`, `input`, `content` or
  `password` key.

It sends only to `https://api.qanaries.com`, over an ephemeral `URLSession` (no cookies, no cache). While a session
exists it keeps a few small files in your app's `Application Support/com.qanaries.sdk` folder: `state.json` (the
session token, when it started, the next sequence number), one events file per session, and `crash.log`. The folder is
excluded from backups, so a session token never goes into an iCloud or computer backup. The SDK uses no
`UserDefaults`, asks for no permissions, and clears its files when the session ends. We keep what it sends for 180
days, then delete it.

## App Store privacy

The package includes a privacy manifest, [`PrivacyInfo.xcprivacy`](Sources/Qanary/PrivacyInfo.xcprivacy), which Xcode
merges into your app's privacy report. It declares no tracking and no tracking domains; **Product Interaction**,
**Crash Data**, **Performance Data** and **Other Diagnostic Data**, each collected, not linked to the person, not used
for tracking, and used for analytics and app functionality; and one required-reason API, system boot time (reason
`35F9.1`), used to time events within a launch.

In App Store Connect → **App Privacy**, declare the same four data types the same way. A sentence you can adapt for
your privacy policy:

> When you join a paid test through Qanary (qanaries.com), the Qanary SDK in this app records how you use it during
> that test: screens viewed, taps, how many times fields were edited (never what you typed), crashes and freezes. It
> sends this to Qanary so we can see where the app is hard to use. It records nothing unless you opened the app from
> the Qanary app for a test.

This is guidance, not legal advice; your own counsel decides what your disclosures say. More in
[Store declarations](https://qanaries.com/docs/developer/store-declarations/#app-store).

## Good to know

- **Keep Qanary links to yourself.** A Qanary link carries a tester's session token. Return as soon as `handle` says
  `true`, and don't pass the link on to analytics, attribution or other SDKs that log opened URLs. Don't use the host
  `qanary` for your own deep links.
- **What it changes in your app.** Until the first session starts, the SDK only watches for your app moving to the
  front or the back. When one starts, it swizzles two methods on the main thread, `UIViewController.viewDidAppear(_:)`
  and `UIWindow.sendEvent(_:)` (to name screens and to watch taps go by, unchanged), and observes the system's
  text-field notifications. Each hook returns at once when nothing is recording. Its crash handlers are installed
  then too, chained to the ones before; outside a session they only pass crashes on.
- **Crash detail is thin on purpose.** A Swift runtime trap reaches the SDK as a signal, so it reports `SIGTRAP` and
  the screen, without a frame. Your own crash reporter still gets the whole crash.
- **Offline.** Unsent events wait on disk. The queue keeps the newest 5,000 and drops the oldest beyond that.
- **Limits.** 500 events a batch. A send gives up after 8 seconds without an answer, 20 seconds in all. Screen names
  are cut to 120 characters, field names to 60. A session lasts 15 days at most on the device.
- **The endpoint.** Leave it at its default. Any endpoint that isn't `https` (plain `http` is allowed only to
  `localhost`, `127.0.0.1` or `::1`, for testing against a local API) keeps the SDK off and logs an error, even with
  `debug` off.

## Requirements

- iOS 13 or later. Swift 5.9 (Xcode 15) or later.
- No dependencies beyond the system frameworks. No permissions to ask for.

To build and test it from this repository:

```sh
swift build
swift test
```

Questions: [hello@qanaries.com](mailto:hello@qanaries.com).

## License

Not open source. Copyright © 2026 SHYGUY LLC. All rights reserved. The source is published so developers can read
exactly what the SDK records.

SHYGUY LLC grants you a limited, non-exclusive, non-transferable license to include this SDK in your apps to run
Qanary tests. Don't modify it to collect more than it's designed to collect, and don't redistribute it except inside
your apps. Any other use needs written permission from SHYGUY LLC. Use of the SDK is also subject to the
[Qanary terms](https://qanaries.com/terms). It's provided as is, without warranty of any kind. The full text is in
[LICENSE](LICENSE).
