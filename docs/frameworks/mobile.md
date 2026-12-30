# Mobile frameworks

These frameworks bind the mobile language packages in [languages/mobile.md](../languages/mobile.md). The Android library is `lib/android/identixia-facesdk-android-core.aar` (Maven `com.identixia:face-sdk-core`). The iOS library is `lib/ios/IdentixiaFaceSDK.xcframework`. Every framework runs the same native library and the same mobile models on the device; only the binding differs.

| Framework | Package source in this release | Evaluation product |
|---|---|---|
| Android app | the core AAR, `face-kit`, `face-ui`, and `packages/android/FaceSdk.java` | `mobile/android/<type>`: Kotlin, Jetpack Compose |
| iOS app | the XCFramework, `IdentixiaFaceKit`, `IdentixiaFaceUI`, and the Swift and Objective-C sources | `mobile/ios/<type>`: SwiftUI |
| Flutter | `packages/flutter` | `mobile/flutter/<type>`: a Flutter plugin over the native library |
| React Native | `packages/react-native/index.js` | `mobile/react-native/<type>`: React Native 0.76 with the `@identixia/react-native-face-sdk` native module |
| Capacitor | the Capacitor plugin in each product | `mobile/capacitor/<type>`: Capacitor 7 with `@identixia/capacitor-face-sdk` |
| Ionic | `packages/ionic/src/index.ts` | `mobile/ionic/<type>`: Ionic on Capacitor 7, the same plugin |
| .NET MAUI | `packages/maui/IdentixiaFaceSdk.cs` | `mobile/maui/<type>`: .NET 10 MAUI, calling the native library through P/Invoke |
| Cordova | `packages/cordova/www/identixia.js` | none |

Each binding calls `open` / `execute` / `close`. `open` takes `mobile.inspect.v1`, `mobile.verify.v1`, `mobile.capture.v1`, or `mobile.pad.v1`. The hybrid products pick the pipeline per operation: `compareFaces`, `verifyFace`, and `extractFaceTemplate` use `mobile.verify.v1`; `detectPresentationAttack` uses `mobile.pad.v1`; sessions use `mobile.capture.v1`; everything else uses `mobile.inspect.v1`.

## How the cross-platform products work

React Native, Ionic, Capacitor, and .NET MAUI products share one workspace page and one engine script. The page runs in the framework's web view and calls a native bridge with four methods: `setup` (install the models from the native package into app storage and write the grant), `activate` (install a license key), `open` (open a pipeline), and `execute` (run a request whose images are passed as named parts). The bridge is the same Java class on Android and the same Swift class on iOS for every framework; .NET MAUI calls the native library directly.

| Framework | Bridge |
|---|---|
| React Native | `NativeModules.IdentixiaFaceSDK`; the web view posts each call with `ReactNativeWebView.postMessage` |
| Capacitor, Ionic | `registerPlugin("IdentixiaFaceSDK")` |
| .NET MAUI | `HybridWebView.InvokeDotNet` into `IdentixiaBridge.cs` |

The on-device gallery is stored in IndexedDB, encrypted with AES-GCM. The saved license key is kept in the web view's local storage under `identixia.license`.

## Licensing on mobile

An Android key is bound to the application id and an iOS key to the bundle id; the machine code of a phone names only that id. The native library reads the id from the running process, so a cross-platform app is bound exactly like a native one, and a key issued for another app is refused with `wrong_app`. A key for another platform is refused with `platform_denied`.

The evaluation products use these ids:

| Framework | Application id and bundle id |
|---|---|
| Android, iOS | `com.identixia.evaluation.<type>` |
| Flutter | `com.identixia.flutter.<type>` |
| React Native, Capacitor, Ionic, .NET MAUI | `com.identixia.<framework>.<type>` (`reactnative`, `capacitor`, `ionic`, `maui`) |

Offline use installs the mobile models with the app. The license token stays off the device log.
