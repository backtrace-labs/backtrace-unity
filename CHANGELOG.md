# Backtrace Unity Release Notes

## Version 3.17.2

Improvements
- Android: Updated the bundled native libraries to backtrace-android 3.16.0. The bundled OpenSSL moves from 1.1.1o to 3.5.10 (LTS), and native crash uploads over TLS 1.3 now offer the hybrid post-quantum key exchange `X25519MLKEM768`.
- Android: `libbacktrace-native.so` no longer exports OpenSSL symbols.

Bugfixes
- Windows: Fixed native crash and ANR reports that did not include the files configured in `AttachmentPaths` or the breadcrumbs file.

Upgrade notes
- Android: `libbacktrace-native.so` grows by 2-17% depending on ABI.
- Android: Uploads to Backtrace-hosted endpoints are not affected. For native crash uploads, a self-hosted server can no longer be reached if it presents a DSA or SHA-1-signed certificate, or only offers Camellia, ARIA, SEED or IDEA cipher suites.


## Version 3.17.1

Improvements
- Windows: Updated the Crashpad handler to v0.3.0. The handler and the native wrapper now ship with published debug symbols.
- Android: Updated the bundled native libraries to backtrace-android 3.15.0.

Bugfixes
- Android/Windows: Fixed native crashes that follow an ANR report naming the main thread as the faulting thread.


## Version 3.17.0

This release delivers a major upgrade to Apple-platforms native crash reporting, updates the macOS and iOS integrations to backtrace-cocoa 2.2.0, and improves native-client lifecycle management, Xcode exports, and Android native crash handling. Review the platform requirements and upgrade notes below before upgrading.

### Apple-Platforms

#### Shared integration improvements

- Makes native initialization result-aware and preserves potentially installed crash-handler state until process exit, including partial initialization failures.
- Improves recovery and delivery of pending native crash reports after restarting a Unity player.
- Initializes native capture independently of the managed offline database. Starting with native capture disabled no longer prevents its first initialization when enabled later through `Refresh()`.
- Preserves the native owner across repeated `Refresh()` calls and prevents a duplicate client from stopping another client's active native session.
- Uses explicit UTF-8 interop for native strings and releases returned attribute allocations through the matching native deallocator, including decoding and destination-write failures.
- Coordinates native operations with shutdown so attribute reads finish before native cleanup, and disabling the client does not block the Unity thread waiting for a stalled native ANR report.
- Preserves the native `error.type=Crash` classification after ANR report attempts, including failures.
- Uses a shared V3 Apple native bridge with explicit initialization results, ABI compatibility checks, validated UTF-8 arguments, and deterministic native allocation cleanup.
- Passes Unity's `ReportPerMin` setting to Cocoa on macOS and iOS, including zero for unlimited native admission, instead of using a fixed native limit.
- Shares native-session ownership and the ANR watchdog across the Apple integrations while retaining each platform's storage behaviour. The watchdog uses a monotonic heartbeat, avoids duplicate reports for the same stall, and preserves the base client's update behaviour.
- Adds stage-specific Apple diagnostics without logging submission URLs, credentials, or native exception details. Native initialization failures do not prevent managed reporting.
- Expands regression checks for native ownership, initialization results, Unicode interop, refresh behaviour, shutdown, and repeated iOS project postprocessing. Adds packaged-artifact checks for architectures, ABI exports, runtime linkage, database models, privacy resources, signatures, and package archive round trips.

#### macOS

- Isolates new native crash reports and their metadata from Unity's default PLCrashReporter storage. This addresses missing uploads and relaunch crashes caused by Unity processing Backtrace's pending report before the SDK initializes.
- Replaces the nested, versioned framework with a self-contained universal plugin, removing the framework-symlink dependency that could prevent initialization after Unity package import or player builds.
- Integrates the Backtrace Cocoa 2.2.0 plugin for Apple silicon and Intel, with a private, symbol-prefixed PLCrashReporter 1.12.0 runtime to avoid runtime-name collisions with Unity's copy.
- Uses a sandbox-aware, application-specific cache location and a cooperative process lock so simultaneous instances do not write to the same pending-crash slot. The lock remains held after handler installation for the rest of the process lifetime.
- Includes the database models, privacy manifest, and third-party notices directly in the flat bundle, without a nested Backtrace framework.

#### iOS

- Normalizes framework linking and embedding during repeated Xcode postprocessing without introducing duplicate build entries or a second static PLCrashReporter runtime.
- Preserves application runpaths, including quoted paths and application-only build configurations, when embedding Backtrace.
- Integrates the dedicated Backtrace Cocoa 2.2.0 Unity iOS XCFrameworks, with ARM64 device and ARM64/x86_64 Simulator slices and matching Backtrace dSYMs.
- Preserves the existing pending-report location so an SDK upgrade does not strand previously captured iOS crashes. OOM reporting continues to use Cocoa's Light mode when enabled.
- Links Backtrace to Unity's code target and embeds it in the application. The bridge uses the matching CrashReporter headers while reusing the runtime already incorporated into Backtrace, rather than linking or embedding the static runtime again.
- Scopes ARC, Objective-C exception handling, and disabled header autolinking to the native bridge source instead of changing compiler settings across the project.
- Packages PLCrashReporter privacy declarations and third-party notices in a separate resource bundle, resolving notices from either Assets or Unity Package Manager installations without overwriting the application's privacy manifest.

#### Compatibility and upgrade notes

##### macOS

- Native reporting requires macOS 12.0 or newer.
- Payloads left in the old shared PLCrashReporter cache require controlled recovery before launching the upgraded player. This release does not automatically migrate them or use a runtime rename-and-restore workaround, preserve payloads and accompanying metadata for support.

##### iOS

- Native reporting requires iOS 15.0 or newer. The postprocessor rejects an unsupported target minimum rather than changing it.
- The existing pending-report location and OOM Light behaviour remain unchanged.

##### Shared across macOS and iOS

- Native disablement is process-lifetime after handler installation. Restart the application before enabling capture again, or after an initialization failure that may have partially installed a handler, repeated `Refresh()` is not an automatic retry mechanism.
- The managed Apple integration requires matching V3 native artifacts, do not combine the new managed sources with an older macOS bundle or iOS bridge.
- Native retry and storage-capacity behaviour remains separate from Unity's managed database configuration. This release does not add native ANR main-thread attribution or guarantee coexistence with arbitrary third-party crash SDKs.

### Android

#### Fixes and improvements

- Resolves the loaded `libbacktrace-native.so` from the path selected by Android's linker, with existing extracted-library, installed ABI-split, and base-APK compatibility fallbacks. This supports traditional APK, Android App Bundle, and split-APK installations, including libraries loaded directly from an APK or ABI split, without opening or parsing APK contents or requiring forced native-library extraction.
- Rejects ambiguous ABI-split candidates instead of selecting one according to package-metadata or filesystem ordering. Candidates are deduplicated and ranked globally, and `x86` is not confused with `x86_64`. Optional linker, application-metadata, and filesystem-provider failures now fall through to the next resolver stage.
- Uses the ABI of the running Unity process for native-library fallback resolution, ABI-split selection, native-capture support checks, and the `device.abi` report attribute. This prevents a 32-bit process on a 64-bit-capable device from selecting an incompatible native library.
- Rolls back partial native initialization when the native bridge returns `false`, JNI cleanup fails after activation, or managed completion fails. Initialization and rollback failures remain nonfatal, and managed Unity exception and message reporting continue.
- Corrects Android native interop so `InitializeJavaCrashHandler` returns a one-byte Boolean while `AddAttribute`, `DumpWithoutCrash`, and `Disable` use their native `void` return types. The declarations use the C calling convention. JNI local references are released deterministically, with every cleanup attempted even when an earlier cleanup operation fails.
- Contains optional native attribute propagation failures so managed attributes remain available, native capture is not disabled solely by an attribute failure, and later `SetAttributes(...)` entries continue to be processed. Low-memory annotation updates also continue to the timestamp when the first native attribute write fails.
- Restores `error.type=Crash` after native ANR dump attempts, including failure paths, and contains JVM attach, detach, attribute, dump, and ANR worker failures.
- Isolates native disablement, ANR shutdown, and Java watcher stop and dispose stages so one failed cleanup operation does not prevent the remaining cleanup.
- Contains crash-handler child environment, native-library loading, and native dispatch failures. The child exits with a failure result when it cannot process a crash.
- Replaces SDK-reserved crash-handler environment entries instead of adding duplicate `CLASSPATH`, `BACKTRACE_UNITY_CRASH_HANDLER`, `LD_LIBRARY_PATH`, or `ANDROID_DATA` variables.
- Updates the bundled native crash-reporting libraries and expands resolver and lifecycle policy coverage for APK-backed paths, installed split metadata, process ABI selection, initialization rollback, native attributes, JNI cleanup, ANR, shutdown, and crash-handler behaviour.
- Verifies that ARM64 IL2CPP App Bundles contain the required IL2CPP and Backtrace native libraries and the Java crash-handler entry class. PlayMode CI requires the Android regression tests to be present and not skipped.

#### Diagnostics

- Adds stable, stage-specific Android native integration log identifiers:
  - setup and runtime: `BT_UNITY_ANDROID_NATIVE_PREPARE_FAILURE`, `BT_UNITY_ANDROID_NATIVE_ROLLBACK_FAILURE`, `BT_UNITY_ANDROID_NATIVE_ATTRIBUTE_FAILURE`, and `BT_UNITY_ANDROID_NATIVE_DUMP_FAILURE`.
  - ANR, JNI, and shutdown: `BT_UNITY_ANDROID_ANR_THREAD_FAILURE`, `BT_UNITY_ANDROID_JNI_DETACH_FAILURE`, `BT_UNITY_ANDROID_ANR_STOP_FAILURE`, `BT_UNITY_ANDROID_NATIVE_DISABLE_FAILURE`, `BT_UNITY_ANDROID_ANR_WATCHER_STOP_FAILURE`, `BT_UNITY_ANDROID_ANR_WATCHER_DISPOSE_FAILURE`, `BT_UNITY_ANDROID_UNHANDLED_WATCHER_STOP_FAILURE`, and `BT_UNITY_ANDROID_UNHANDLED_WATCHER_DISPOSE_FAILURE`.
  - crash-handler child: `BT_HANDLER_ENV_UNAVAILABLE`, `BT_HANDLER_PATH_UNAVAILABLE`, `BT_HANDLER_LOAD_FAILURE`, `BT_HANDLER_DISPATCH_FAILURE`, and `BT_HANDLER_RETURNED_FAILURE`.
- Sanitizes native diagnostics so they identify the failed stage and, where useful, the failure type without exposing exception messages or stack traces, submission URLs, application attribute keys or values, attachment paths, handler arguments, or resolved native-library paths. These codes are log identifiers, not report attributes: expected unsupported or disabled preflight conditions can instead use `Backtrace native integration status`.

#### Compatibility and upgrade notes

- Native crash capture continues to require API level 21 or newer. Supported native ABIs are `arm64-v8a`, `armeabi-v7a`, and `x86_64`. 32-bit `x86` remains unsupported for native capture while managed reporting remains available.
- Fatal native reports are persisted locally and uploaded after the application starts again.
- Restart the Android application process after correcting a native setup, configuration, or packaging problem before testing native capture again.

### Unity — all platforms

- Adds `BT_UNITY_NATIVE_ATTRIBUTE_FAILURE` as a platform-neutral final containment diagnostic for optional native attribute propagation. Contained Android failures use `BT_UNITY_ANDROID_NATIVE_ATTRIBUTE_FAILURE` without emitting a duplicate generic warning.
- Makes Unity PlayMode CI fail if result XML is missing or malformed, no tests execute, or tests fail.

#### Compatibility

- These changes introduce no public API removals, serialized-configuration migrations, or required consumer-code changes.

### Documentation

#### Apple-Platforms

- Documents Apple native reporting requirements, Cocoa 2.2.0 integration, process-lifetime lifecycle behaviour, platform minimums, macOS legacy-payload recovery, and iOS upgrade-validation boundaries.

#### Android

- Adds a dedicated Unity Android native crash integration guide covering requirements, APK and Android App Bundle layouts, process-aware ABI selection, initialization and failure behavior, all Android native diagnostic codes, ProGuard configuration, symbol uploads, report attributes, and troubleshooting.
- Documents `device.abi`, `device.sdk`, `memory.warning`, and `memory.warning.date`: clarifies that a low-memory callback annotates native state but does not immediately create or submit a report, and clarifies that attachment paths for native reports must be configured before native initialization. Attachments added later at runtime affect managed reports only.
- Clarifies that matching debug symbols are required for symbolication rather than native report capture, and that the client-side unwinding setting does not change Android native crash-capture behaviour.

## Version 3.16.2

Improvements
- Android/Windows:
  - Removed the 64-attribute limit from native crash report attributes. Crashpad now enforces its internal annotation limit. (#293)
  - Omitted attributes with empty-string values from native crash reports. Managed reports are unchanged. (#293)

Bugfixes
- Fixed a potential thread-safety issue in `BacktraceLogManager` that could corrupt log data under concurrent access. (#296)
- Windows: Fixed migration of legacy scoped attributes so native crash reports preserve attributes saved by SDK versions before 3.6.0. (#294)


## Version 3.16.1

Bugfixes
- iOS/macOS: Preserved report `error.type` classification when native Apple crash capture is enabled. Client/native dynamic attributes are now applied as defaults before report data is constructed, so report-scoped attributes (`error.type`, `error.message`, `_mod_fingerprint`) are no longer overwritten by native values. Managed exception reports keep their `Exception`/`Unhandled exception` classification, while native crash reports remain `error.type=Crash` (#290).
- Fixed parsing issue with native stack frames without symbol information. Frame parsing is now extracted into a dedicated `BacktraceRawStackTraceParser` with defensive bounds checks and additional unit-test coverage (#278).

## Version 3.16.0

Improvements
- WebGL:
  - Added diagnostics for Unity log-callback exception reports where Unity supplies an exception message but an empty `stackTrace` string.
  - Added WebGL-default observation of original exceptions passed through `Debug.LogException(exception)` by wrapping `Debug.unityLogger.logHandler`.
  - Added stack-source classification for Unity log-callback reports:
    - `original_exception_stacktrace`
    - `unity_log_callback_stacktrace`
    - `unavailable`
  - Added optional browser JavaScript stack-at-capture annotation for stackless Unity log-callback reports. This is disabled by default and is supplemental context only.
  
- Unity: 
  - Preserved Unity log/source context even when a report has no stack frames.
  - Preserved enriched report attributes and annotations through background-thread queueing.
  - Improved thread safety for background log handling and log-manager access.

```
Release notes:

- This release does not synthesize managed C# frames when Unity provides neither a callback stack nor an original exception object with a usable stack. In that case, the report is explicitly classified as stackless and preserves the best available diagnostic context.
```

## Version 3.15.1

Improvements
- WebGL: 
  - Add support for offline reports storage and deferred submission.
  - Ensure offline crash persistence works when Backtrace is initialized while offline.
  - Enable offline persistence by default for WebGL runtime builds initialized via BacktraceClient.Initialize(url).
  - Move WebGL offline replay and filesystem flush logic from BacktraceClient into BacktraceDatabase to better align with SDK architecture.
  - Add write-ahead persistence to the PlayerPrefs-backed fallback queue to prevent data loss when send callbacks do not execute due to browser lifecycle teardown.
  - Improve rate-limit handling by preserving stored records and excluding HTTP 429 responses from retry attempts.
  - Improve WebGL mobile browser stability (Android Chrome / iOS Safari):
    - Avoid per-frame PlayerPrefs compaction to prevent excessive storage I/O, jank, and battery drain.
    - Improve resilience of PlayerPrefs access under browser storage constraints (e.g. browsing-modes / quota limits).
    - Harden IDBFS persistence by debouncing and guarding FS.syncfs calls.
    - Rely on modern browser lifecycle signals (pagehide, visibilitychange, freeze, blur) instead of unreliable unload events.
- macOS: Update Backtrace native plugin bundle layout to comply with Unity and Apple bundle requirements and prevent undefined behaviour during native crash handling

Bugfixes
- Unity 6000.3: Update scene attribute handling to restore compatibility.

## Version 3.15.0

Improvements
- iOS/macOS: Update Unity native integration for Apple platforms.
- Android: Fix native crash handler startup on split APK / OBB / Google Play Asset Delivery installs by resolving the correct APK path for the crash handler.
- Android: Bump bundled Android binaries to the latest Backtrace Android SDK version.

Bugfixes
- Windows: Fix unbounded growth of stored scoped attributes.

## Version 3.14.0

Improvements
- Add support for Android offline native crash replay

## Version 3.13.0

Improvements
- Add 16KB page size support
- Add simulator targets support
- Update cocoa-lite library OOM handling

## Version 3.12.2

Improvements
- Fixed links to the docs in the jp version of the README file.

Bugfixes
- Fixed an invalid generation of the guid attribute on specific platforms. Now, our machine identifier will always generate a valid GUID (#245).


## Version 3.12.1

Bugfixes
- Environment Variables are now optional. The user can still add them by using `Annotations` class. By default they're disabled.

## Version 3.12.0

Improvements
- Exposed an option to get an application.session id via `BacktraceMetrics` (#238).
- Backtrace client now allows to set a key-value pair via `SetAttribute` method (#240).
- The `SetAttributes` method will now set attributes in the managed C# layer and the native layer (#240).

Bugfixes
- Correct links to the docs (#239).
- Fixed a problem where the game on Windows will crash in the release mode, due to lack of Backtrace native libraries (#236).
- Fixed an `error.type` attribute value during handling ANR on Windows (#237).
- Set correct `uname.sysname` for PS5 and Xbox.


## Version 3.11.0

Improvements
- Xbox One support (#230)

## Version 3.10.0

Bugfixes
- Fixed Unity console errors caused by corrupt meta (#224).
- Fixed texture re-rendering during attachments generation (#228).

Improvements
- Mac native support (#225).
- changed the frequency of the internet availability check to 30 seconds (#226).

## Version 3.9.1

Bugfixes
- Fixed potential overflow that can happen during breadcrumb deletion flow (#220).
- Added proguard support for Android uncaught exception captured by the Unity uncaught exception handler (#221).

Improvements
- Native crash reporting binary upgrade - PlCrashReporter upgrade from 1.7.2 to 1.11.2 (#222).
- iOS crash handler: store client attributes in the PlCrashReporter crashData object (#222).
- iOS native attributes: Renaming process.vm.* attributes to vm.* (#222).
- iOS native crash: create a readable crash message - do not use signal number as a report message (#222).

## Version 3.9.0

Bugfixes
- Allow unity to finish capturing uncaught exception generated on the Android native layer (#215).

Improvements
- Proguard Support. Added support for native managed exceptions when ProGuard obfuscation is in use (#216).
- Updated native NDK libraries to the latest version of the backtrace-android library (#217).
- Added support for a new crash flow when the crash handler executable cannot be extracted on Android. The `useLegacyPackaging` is no longer required. (#218).

## Version 3.8.7

Bugfixes
- Changed uname.sysname attribute from IOS to iOS.
- Do not report OOMs generated when application is in background.
 
Improvements
- Added an option to define breadcrumb type.
- Allow to use not available configuration options on specific platform.

## Version 3.8.6

Bugfixes
- Removed warning generated by the graphic card attribute if statement.
- Removed device.name attribute due to PII/bluetooth access issues

Improvements
= Added iOS Privacy info

## Version 3.8.5

Bugfixes
- Fixed populating graphic card attributes, when graphic card is not available.

## Version 3.8.4

Bugfixes
- Unhandled exception handler on Android will now report all type of captured Android exceptions.
- Added the screencapture module as a dependency

Improvements
- Xbox native crash handler now handles more types of crashes 

## Version 3.8.3

Bugfixes
- Fixed android/ios specific code usage on Editor,
- improved metrics management

## Version 3.8.2

Bugfixes
- Fixed a duplicate identifier issue available in the generated xcode project.
- Normalized system attributes on iOS and Android

New functionality
- Added support for uploading Android symbols files on OSes other than Windows.
- SteamDeck support

## Version 3.8.1

Bugfixes
- Fixed an issue with passing non-ASCII characters to the native crash handler on Windows.

## Version 3.8.0

New functionality
- Add support for XBox native crashes.

## Version 3.7.9

Bugfixes

- Bugfix: On Android, managed and native reports generated by the same user now have the same `guid`
- Metrics support allow to override a default Unique event attribute.
- Do not start android native integration if the handler path is not available in the apk.

Maintenance

- Upgraded native crash reporter. The new version should capture crashes generated by the newest version of SDK

## Version 3.7.8

Bugfixes
- Fixed a problem with invalid stack frame type.
- Allow users to use custom Backtrace URls in the configuration.

Maintenance
- Upgraded Android native crash handler.
- Cleaned up documentation images
 
## Version 3.7.7

New functionality
- Improved machine identifier functionality - if default identifier methods fail, a new machine identifier will be stored in the internal storage and will stay the same between game restarts.
- Added a new attribute `application.package` that stores information about an application package id.

Bugfixes

- Fixed a problem with missing breadcrumbs files in the database records after a game restart.
- Fixed a problem with 00000000-0000-0000-0000-000000000000 guid on Xbox and other consoles.

Maintenance

- Upgraded the PLCrashReporter library.

## Version 3.7.6

New functionality

- Added option for enabling or disabling client side unwinding of native crashes on iOS (Unity 2019+) (by default is disabled)

Bugfixes

- Fixes OOM reporting for iOS 15.3.1+ by disabling client side unwinding by default
- Enabled OOM support for iOS 15.3.1+

## Version 3.7.5

Bugfixes

- Disabled OOM support for iOS 15.3.1+

## Version 3.7.4

Bugfixes

- Updates native libraries for Windows.
- Removes native support for x86 games on Windows.
- Improves the background thread exception handler on Android, which allows you to capture managed crashes and forward exception information to other exceptions handlers.
- Handles database paths in the configuration file that end with trailing slashes (“/”).
- Disables the dialog used to upload symbols for Android when Unity is running in batch mode.
- Fixes a problem with nullable breadcrumbs when initializing the Backtrace client.

## Version 3.7.3

Bugfixes

- Fixed the game object name issue used by native integration when ANR or background exception occured,
- fixed invalid cast in the screenshot generation algorithm,
- fixed a problem with the dispose method in the Backtrace Android native integration - now backtrace-unity will dispose native integation only once.
- prevent from throwing an exception from the BacktraceDatabase object if BacktraceDatabaseAttachments object generates attachment and disk is full.

## Version 3.7.2

Bugfixes

- Improves background handler for last caught exceptions.
- Fixed the compilation issue in the native client base class.

## Version 3.7.1

New functionality

- Where not allowed, negative number values in the Backtrace Configuration Asset will automatically be reset to the default value.

Bugfixes

- Fixed redundant ANR detection
- Improved ANR configurability. Client settings not allow you to specify how many seconds of a delay constitutes an ANR. This value can be set dynamically based on the the exact devices, choosing higher values for older devices for example.
- Add iOS cleanup for invalid cached reports
- Backward compatibility support for .NET 3.5

## Version 3.7.0

- When an ANR/Hang is detected, it is now added to the Breadcrumbs on all the platforms we support ANRs for
- Sampling has been enabled in the editor mode.
- Disable API available in the editor mode. API allows to ignore all reports generated in the Unity editor.
- Disable NDK integration when Application.Exit API has been invoked.
- Java background exception handler
- BacktraceConfiguration default options change for DatabasePath and CreateDatabaseDirectory properties.
- Updated Backtrace-Android dependencies to version 3.6.0

## Version 3.6.2

Bugfixes

- Fixed invalid behavior of multi select dropdown in Unity 2017/2018. Now users can select multiple values (instead of one) on multi select dropdowns.
- Fixed invalid escaping of control characters, affecting reports in Chinese to be rendered incorrectly in the Backtrace UI.
- Fixed a bug caused by the Unity API when Backtrace tries to parse Unity message from a background thread.
- General API improvements.

## Version 3.6.1

Bugfixes

- Fixed unhandled exception caused by truncated stack trace

Improvements

- improved client side unwinding support on Android

## Version 3.6.0

New functionality

- Added option for client side unwinding of native crashes on Android for NDK 19+ (Unity 2019+)
- Added support for passing all attributes defined in the managed c# layer to Windows native crashes
- Added Unity engine log buffer to reports objects and updated Debugger view to display the last Log lines again.
- Improved OOM support - memory warnings won't generate and store crash reports.

Bugfixes

- Backward compatibility support for .NET 3.5

## Version 3.5.0

New functionality

- Support for capturing metrics to determine crash free users and sessions for your game. Once enabled, unique application launches and unique player identifiers (default: `guid`) will be submitted to Backtrace so you will be able to get an overview in our web console of how many errors, hangs, crashes and memory problems occur compared to all active users for a given platform, version, etcetera. See the README for more info on functionality and configuration options. This functionality is supported on all Unity supported platforms except WebGL.
- Support for breadcrumbs. Once enabled, various "breadcrumb" events (such as application going to background, log message, network connectivity lost and many more) will be submitted with all types of Backtrace reports and viewable in the web console. It is possible to configure client-side which events to include and from which log level severity. It is also possible to add custom events, like "player completed a level", via the API. By default the breadcrumbs are limited to 64kB, and when the limit is reached, the oldest events will automatically be removed to make space for newer breadcrumbs. See the README for more information on functionality and configuration options. This functionality is supported on all Unity supported platforms.
- Support for controlling the size and quality of the JPEG screenshots captured, to reduce bandwith and storage.
- Support for filtering out DebugLog error messages.

Removed

- Support for .NET 2.0 was removed. .NET 2.0 has been end of life for some time. If support is required for .NET 2.0, please use backtrace-unity 3.4.x

Bugfixes

- Fixed Unity 2020 & 2021 warnings
- Adjusted structure size on the iOS build
- Guess backtrace-android native crash reporter path if appcontext is not available

## Version 3.4.0

- native/managed attachment support - user can add path to attachments via BacktraceClient Initialize method or via Unity Editor in the BacktraceClient's inspector. Once user add them on the initialization method/game object - it will be available in every report that BacktraceClient will send to Backtrace.
- background thread support - now BacktraceClient will report exceptions/unhandled exceptions generated by any background thread.
- ANR detection improvements - BacktraceClient won't report anymore ANRs detected when the application goes to the background.
- `thread.main` attribute support - attribute stores an identifier of a main thread. In this situation user can use value available in this attribute to detect main thread.
- Backtrace native integration will set `_mod_faulting_tid` attribute for ANR reports to set default faulting thread.
- Fixed arabic language bug, that generated an unhandled exception on new Unity message.
- Fixed attachment prefix `attachment__` -> `attachment_`

## Version 3.3.3

- Fixed iOS compilation issue with Backtrace namespace.
- Prevent displaying Backtrace configuration when `Application.isPlaying` is `true`.

## Version 3.3.2

- ANR detection algorithm now uses `Time.unscaledTime` instead of `Time.time` to prevent ANR detection when game is paused.

## Version 3.3.1

- Improved Out-of-memory detection on iOS - Backtrace will report Out-of-memory exceptions when a memory warning occured and the application unexpectly closed. The Out-of-memory watcher will analyse game version, system version, debugger information and even more to determine if application closed by Out-of-memory exception or not.
- Backtrace will no longer send low memory warnings reports from Android or iOS. Instead, Backtrace will utilize iOS OOM detection and extend the embedded native report attributes on Android.
- Users can now enable or disable out-of-memory detection any time via UI/Backtrace API.

## Version 3.3.0

- `BacktraceReport` stack trace now includes the file name of the stack frame.
- Performance improvements:
  - JSON algorithm performance improvements - avoid analyzing data types.
  - improved library attributes management.
  - improved Unity logs management.
- Support for Low Memory error reports on Anrdoid and iOS (these are sometimes referred to as OOM or Out Of Memory errors). If a low memory situation is detected, backtrace-unity will attempt to generate and submit a native error report to the Backtrace instance. The report will have the `error.type` value of `Low Memory`.
- New support for hang detection on Android and iOS. If a game experiences non responsiviness after 5 seconds, backtrace-unity will generate an error report to the Backtrace instance. The report will have the `error.type` value of `Hang`.

## Version 3.2.6

- `BacktraceClient` will apply sampling only to errors lacking exception information.
- Fixed annotations nullable value.
- Renamed `BacktraceUnhandledException` classifier, which was generated from a Debug.LogError call, to `error`.
- Fixed nullable environment annotation value.

## Version 3.2.5

- Added `BacktraceClient` Initialization method that allows developer to intialize Backtrace integration without adding game object to game scene.
- Fixed invalid `meta` file for iOS integration for Unity 2019.2.13f1.
- HTTP communication messages improvements - right now Backtrace-Unity plugin will print only one error message when network failure happen. Backtrace-Unity will stop printing failures until next successfull report upload.
- Sampling skip fraction - Enables a new random sampling mechanism for BacktraceUnhandledExceptions (errors from Debug.LogError), by setting default sampling equal to 0.01 - which means only 1% of randomly sampled Debug.LogError reports will be send to Backtrace. If you would like to send all Debug.LogError to Backtrace - please replace 0.01 value with 1.

**Be aware**

By default Backtrace library will send only 1% of your Debug.LogError reports - please change this value if you would like to send more Debug.LogErrors to server.

## Version 3.2.4

- Fixed Backtrace-Unity NDK integration database path.

## Version 3.2.3

- Backtrace offline database will now store 8 reports by default. Previously this was not set by default.
- HTTP client communication improvements
- Improvements in UPM
- Updated symbolication strategy on iOS crashes

## Version 3.2.2

- Fixed native iOS attributes

## Version 3.2.1

- Android stack trace parser improvements,
- Fixed Android NDK initialization when database directory doesn't exist,
- Added Privacy section to Readme

## Version 3.2.0

- This release adds the ability to capture native iOS crashes from Unity games deployed to iOS. The Backtrace Configuration now exposes a setting for games being prepared for iOS to choose `Capture native crashes`. When enabled, the backtrace-unity client will capture and submit native iOS crashes to the configured Backtrace instance. To generate human readable callstacks, game programmers will need to generate and upload appropriate debug symbols.
- Added default uname.sysname attributes for some platforms. The following is the list of uname.sysname platforms that can be populated. list "Android, IOS, Linux, Mac OS, ps3, ps4, Samsung TV, tvOS, WebGL, WiiU, Switch, Xbox". Note 'Switch' had previously been reported as 'switch'
- Added a new attribute 'error.type' that allows developers to quickly filter error reports based on the type of error - The list includes "Crash, Message, Hang, Unhandled Exception, Exception".
- Updated Android NDK libraries used by Unity plugin.

## Version 3.1.2

- `BacktraceData` allows to edit list of environment variables collected by `BacktraceAnnotations`
- `SourceCode` object description for PII purpose
- `Annotations` class exposes EnvironmentVariableCache dictionary - dictionary that stores environment variables collected by library. For example - to replace `USERNAME` environment variable collected by Backtrace library with random string you can easily edit annotations environment varaible and Backtrace-Unity will reuse them on report creation.

```csharp
Annotations.EnvironmentVariablesCache["USERNAME"] = "%USERNAME%";
```

Also you can still use BeforeSend event to edit collected diagnostic data:

```csharp
  client.BeforeSend = (BacktraceData data) =>
  {
      data.Annotation.EnvironmentVariables["USERNAME"] = "%USERNAME%";
      return data;
  }
```

## Version 3.1.1

- Prevent erroneously extending backtraceClient attributes with backtraceReport attributes.
- Removed randomly generated path to assembly from callstacks.
- Prevent client from multi initialization.

## Version 3.1.0

This release adds an ability to capture native NDK crashes from Unity games deployed on Android. The Backtrace Configuration now exposes a setting for games being prepared for Android OS to choose `Capture native crashes`. When enabled, Backtrace will capture and symbolicate native stack traces from crashes impacting the Unity Engine or any Unity Engine Plugin.

When develoing for Andriod, Unity users who want to debug native NDK crash report can specify a Backtrace Symbols Server Token to support the optional uploading of debug symbols from Unity Editor to Backtrace during build. Uploaded symbols are needed to generate human readable stack trace with proper function names for identifying issues.

Backtrace library now allows to set client attributes, that will be included in every report. In addition to that, Backtrace client attributes will be available in the native crashes generated by Android games.

To setup client attributes you can simply type

```csharp
BacktraceClient["name-of-attribute"] = "value-of-attribute";
```

If you already have dictionary of attributes you can use `SetAttributes` method.

## Version 3.0.4

Preliminary Nintendo Switch support has been introduced. The offline database is not currently supported in this version, but will be included in an upcoming release.

## Version 3.0.3

This release includes significant improvements to performance by way of report filtering as well as improved performance diagnostics. Learn more below.

- `BacktraceClient` now supports report filtering. Report filtering is enabled by using the `Filter reports` option in the user interface or for more advanced use-cases, the `SkipReport` delegate available in the BacktraceClient.

Sample code:

```csharp
  // Return true to ignore a report, return false to handle the report
  // and generate one for the error.
  BacktraceClient.SkipReport = (ReportFilterType type, Exception e, string msg) =>
  {
    // ReportFilterType is one of None, Message, Exception,
    // UnhandledException or Hang. It is also possible to
    // to filter based on the exception and exception message.

    // Report hangs and crashes only.
    return type != ReportFilterType.Hang && type != ReportFilterType.UnhandledException;
  };
```

For example, to only get error reporting for hangs or crashes then only return false for Hang or UnhandledException or set the corresponding options in the user interface as shown below.

![Sample report filter](./Documentation~/images/report-filter.PNG)

- Support for backtrace-unity timing observability. To enable sending performance information to Backtrace set the`Enable performance statistics` option in the UI. Attributes are created under the performance.\* namespace, time unit is microseconds:
  - Report creation time (`performance.report`),
  - JSON serialization time (`performance.json`),
  - Database add operation time (`performance.database`),
  - Database single send method time (`performance.send`),
  - Database single flush method time (`performance.flush`)
- Improvements to JIT stack frame parsing.

## Version 3.0.2

- `BacktraceDatabase` now provides a new `Send` method. This method will try to send all objects from the database respecting the client side deduplication and retry setting. This can be used as an alternative to the `Flush` method which will try to send all objects from the database ignoring any client side deduplication and retry settings.
- `BacktraceClient` has been optimized to only serialize data as needed.
- `BacktraceDatabase` `AutoSend` function has been optimized for performance improvements.
- `BacktraceClient` by default will generate configuration file with client rate limit equal to 50.
- Fixed invalid meta file.

## Version 3.0.1

- The `BacktraceDatabase` class will now create database directory before final database validation. Previously, when directory didn't exist, BacktraceDatabase was disabled.
- The `BacktraceDatabase` field now allows users to pass interpolated string in Database options. Developer can use `${Application.dataPath}` or `${Application.persistentDataPath}` to set path to database.
- The backtrace-unity library will generate screenshot image files in .jpg format.
- Optimizations in ANR watchdog and `BacktraceLogManager` initialization - The Backtrace client will now create a class instance of `BacktraceAnrWatchdog` class, instead of creating instance via static class method. The `BacktraceLogManager` (class responsible for storing log data) will be initialized in `CaptureUnityMessages`.

## Version 3.0.0

_New Features_

- The backtrace-unity library (Backtrace) now allows detection of ANR (Application not responding) events on Android devices.
- Unhandled exception output from the Unity runtime and executables is now prominently displayed in the Debugger.
- Backtrace will try to guess unhandled exception classifier based on exception message/stack trace.
- Backtrace now allows you to add Unity player.log file as an attachment.
- Backtrace now allows you to add a screenshot as an attachment when an exception occured.
- Backtrace now allows you to capture last n lines of game logs. You can define how many lines of logs Backtrace should store by settings `Collect last n number of logs` property in the Unity editor.
- Backtrace will capture any native Unity Engine crash dumps on Windows OS.
- Backtrace will capture and index native metadata from the Android OS as Backtrace Attribuces, including vm, system.memory, and device details.
- Backtrace allows you control whether or not a report should send via the BeforeSend event. If you return a null value from a BeforeSend event, Backtrace will discard the report and not send.

_General Improvements_

- `BacktraceClient`, `BacktraceReport`, `BacktraceData`, `BacktraceData` and `BacktraceDatabase` now allow users to pass attributes in dictionary form with string key and string values. Attributes must now be provided with the Dictionary<string, string> data structure to allow the serializer to be as fast as possible.
- Removed dependancy on 3rd party JSON.NET library to reduce the size of the package. Backtrace-unity now provides it's own serializer for BacktraceReport usage.
- Further reduction in size of Backtrace.Unity assembly with BacktraceJObject.
- `BacktraceDatabase` won't try to deserialize `BacktraceReport` anymore - because of that, callback api won't return `BacktraceReport` object in `BacktraceResult`.
- `BacktraceDatabase` won't use anymore `Add` method with BacktraceReport parameter. Instead, `BacktraceDaatabase` will use `Add` method with BacktraceData parameter. Previous `Add` method is deprecated and will be removed in next major release.
- Support has been improved for parsing unhandled exception output from the Unity runtime and Unity executables.

**NOTE:** When migrating from previous releases, there is an API change that developers will want to uptake for attribute submission. Specifically, attribute definitions previously used a signature
attributes: `new Dictionary<string, object>() { { "key", "value" } }`,
In this release, we made a change to require a string for the value instead of an object for faster performance.
attributes: `new Dictionary<string, string>() { { "key", "value" } }`,

_Bug Fixes_

- Annotation name typo - updated `children` from `childrens`

## Version 2.1.6

- Handling special case for string reports fingerprint when stack trace is empty.

## Version 2.1.5

- Backtrace Unity plugin UI improvements - added tooltips, headers and collapsible menu for advanced options.
- Changed Client-side deduplication menu,
- `BacktraceClient` now allows you to choose what type of fingerprint Backtrace should generate for reports without stack trace. `Use normalized exception message` allows you to use a normalized exception message to generate fingerprint, instead of stack trace.
- Added exception source code information to exception and message type of reports.

## Version 2.1.4

- `EnvironmentVariable` class now will handle correctly nullable key/values,
- `BacktraceAttributes` handle correctly nullable values.

## Version 2.1.3

- `BacktraceUnhandledException` will generate environment stack trace if Unity stack trace is empty. BacktraceReport will still generate normalized fingerprint for unhandled exception without stack trace.
- `BacktraceUnhandledException` will provide information from Unity Error logger in source code property, which should improve error analysis in web debugger.
- `BacktraceAttributes` won't try to collect `Annotations` anymore.
- `Annotations` won't use ComplexAttributes property anymore.

## Version 2.1.2

- `BacktraceReport` will generate report fingerprint for exceptions without stack trace.
- Changed game object depth default property value.
- Added Exception information to the Annotation object.

## Version 2.1.1

- UPM modifications - fixed editor assembly definition,
- Hiding Documentation and Scripts folders
- Added Mac and Rider files to .gitignore
- Moved Backtrace Configuration create menu deeper into the hierarchy

## Version 2.1.0

- UPM support - changed project structure and divide Backtrae-unity plugin into assemblies.

## Version 2.0.5

- Unity compatibility patch - .NET2.0, .NET 3.5 support (https://github.com/backtrace-labs/backtrace-unity/pull/10).
- Unity .NET Standard 2.0 support.
- Expose minidump type option to Backtrace Client configuration in the UI.
- Changed values of LangVersion to Mono or IL2CPP, depending on which is deployed.
- Changed `Game object depth` property - default to `-1`, which means not to include Game Objects Hierarchy as an Annotation in the error report. Set the value to `1` to collect one level deep of Gane Object hierarchy, `2` to collect two levels deep, and so on. Setting the value to `0` will collect the full depth, which may be rather large if you have a lot of children.

## Version 2.0.4

- Added Game object depth property that allows developer to filter game object childrens in Backtrace report
- Changed "Destroy client on new scene load" label. Now: "Destroy client on new scene load (false - Backtrace managed),
- added namespaces to `XmlNodeConverter` class,
- Added correct path to source file in `BacktraceUnhnandledException`,
- Changed line endings in `BacktraceDatabase`, `ReportLimitWatcher`, `BacktraceClient` files,
- Changed `ReactTransform` casting to `Component` in `Annotations` class. With this change Backtrace library should correctly send all game objects to Backtrace,
- Changed a way how we guess game assets directory.

## Version 2.0.3

- Annotations object will validate game object before converting it.

## Version 2.0.2

- Fixed invalid cast for nested game objects in Backtrace Attributes,
- BacktraceClient will print message only once per report rate limit hit per 1 minute.
- `BacktraceDatabase` `Send` method will check client rate limit after each send.
- `BacktraceClient` and `BacktraceDatabase` won't generate warning on `Disabled` event.

## Version 2.0.1

- `BacktraceApi` won't print anymore Error message when Backtrace-integration cannot send data to Backtrace. Now `BacktraceApi` will print warning instead.

## Version 2.0.0

- Backtrace-Unity plugin will set `"Destroy object on new scene"` by default to false.
- Backtrace stack trace improvements,
- `BacktraceDatabase` retry method now respect correctly `BacktraceDatabase` `retryInterval` property,
- New `Backtrace Configuration` won't override existing `Backtrace Configuration` in configuration directory.
- Backtrace-Unity plugin tests now won't override some files in Backtrace-Database unit tests,
- Backtrace-Unity plugin now allows you to setup client-side deduplication rules via `Fingerprint`. By using this field you can limit reporting of an error that occurs many times over a few frames.
- Backtrace report limit watcher feature now will validate limits before BacktraceReport creation.
- `BacktraceClient` and `BacktraceDatabase` now expose `Reload` method. You can use this method do dynamically change `BacktraceClient`/`BacktraceDatabase` configurations.

## Version 1.1.5 - 09.01.2019

- Added support to DontDestroyOnLoad property. Right now users might use this property to store `BacktraceClient`/`BacktraceDatabase` instances between all game scenes.
- Added more attributes to `BacktraceReport` object,
- Added scene game objects information to `BacktraceReport` annotations.

## Version 1.1.4 - 27.08.2019

- Added support for servies under proxy (removed backtrace.sp conditions)

## Version 1.1.3 - 07.06.2019

- Removed error log when unity-plugin receive status code: 200 on attachment upload.

## Version 1.1.2 - 06.06.2019

- Changed a way how Unity-plugin upload attachments to Backtrace via `submit.backtrace.io`

## Version 1.1.1 - 28.03.2019

- Detailed log information when Unity plugin cannot send data to Backtrace,
- Unhandled exception condition that wont catch exceptions that starts with string : `[Backtrace]::`,
- Added support for system stack frames,
- Line ending fix.

## Version 1.1.0 - 06.03.2019

- Support for multiple types of Attribute types - string, char, enum, int, float, double....
- Support for submit.backtrace.io
- If you send exception, `BacktraceReport` will generate stack trace based on exception stack trace. We will no longer include environment stack trace in exception reports,
- `BacktraceDatabase` fix for `FirstOrDefault` invalid read,
- Fixed duplicated global exception handler,
- Fixed typo in debug Attribute,
- Fixed stack trace in `BacktraceUnhandledException` object,

## Version 1.0.0 - 21.11.2018

First Backtrace-Unity plugin version
