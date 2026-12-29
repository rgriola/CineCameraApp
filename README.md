# CineVideoApp (CineCameraApp)

A SwiftUI + AVFoundation iOS camera app that records HD (1920×1080) or 4K (3840×2160) video at 24p or 30p with synchronized audio, saves recordings to the Photo Library, and sends a **clean** (UI-free), fixed-landscape 1080p video + audio feed to an external monitor over a USB‑C/Lightning → HDMI adapter. Recording uses H.265/HEVC where supported, with H.264 fallback.

> Built as a single-purpose "cine camera" tool with SwiftUI camera controls and `@Observable` state. The landscape interface uses translucent phone-only overlays over the full, uncropped aspect-fit preview; portrait retains the existing dock layout pending its separate redesign. The HDMI feed stays clean, fixed-landscape, and independent of phone controls.

## Key Features (Implemented)

- **HD/4K recording** — selectable 24p/30p, H.265/HEVC with hardware-dependent H.264 fallback, recorded with synchronized audio from the active system input via `AVCaptureMovieFileOutput`. Unsupported format combinations fall back with applied-format feedback.
- **Landscape camera chrome** — a Photos-unavailable / Settings / Zoom / Focus rail, large Record/Stop, a confirmed-start monotonic REC timer, and direct HD/4K and 24p/30p cycling. Zoom and EV toggle inline vertical and horizontal sliders respectively; both start hidden. Zoom is capped at 8x or the lower device maximum in both orientations. The combined Lock tool is hidden. ISO, shutter, white balance, audio-source/meter, and Photos browsing are unavailable. No decorative animations in the landscape chrome. See [landscape UI plan](landscape-ui-plan.md); the separate portrait redesign is deferred.
- **Permission onboarding gate** — sequential camera → microphone → Photo Library (add-only) permission cascade on first launch, with a status checklist and an "Open Settings" fallback button if anything is denied/restricted.
- **Save to Photo Library** — finished recordings are saved via `PHAssetCreationRequest` (add-only scope), with the temp file cleaned up afterward and save errors surfaced as an in-app alert.
- **Live rotation-following preview & recording** — an `AVCaptureDevice.RotationCoordinator` drives both the on-device preview layer and the movie output's connection as the device is turned, using the non-deprecated `videoRotationAngle` API.
- **Orientation lock during recording** — starting a recording freezes preview, recording, and the app's own supported-interface-orientations mask (via `AppDelegate` + a shared `OrientationLock`) until the recording stops, then catches both back up to the device's current angle. The app supports **Portrait + Landscape Right only** (no Landscape Left, no upside-down).
- **Clean HDMI/USB-C mirror (no app UI)** — when an external display connects, a dedicated `UIWindowSceneSessionRoleExternalDisplayNonInteractive` scene (`ExternalDisplaySceneDelegate` → `ExternalDisplayController`) presents a bare `UIWindow`/`UIViewController` hosting only an `AVSampleBufferDisplayLayer` — replacing iOS's default full-device mirror immediately on connect, before the capture session even finishes configuring. Frames are delivered through a dedicated `AVCaptureVideoDataOutput` (a second preview-layer connection isn't possible on a non-multicam session), and the HDMI connection's rotation angle is set **once, to a fixed landscape value, and never changes again** — regardless of device orientation or the recording lock.
- **Audio-follows-video on HDMI** — since `AVCaptureAudioPreviewOutput` doesn't exist on iOS, `AudioMirror` taps the session's audio via `AVCaptureAudioDataOutput` and plays it back live through `AVAudioEngine`/`AVAudioPlayerNode`, with a full graph rebuild on `AVAudioEngineConfigurationChange` (e.g. when the HDMI route changes).
- **Centralized OSLog logging** — categorized `Logger` instances (`Camera`, `Recording`, `Permissions`, `ExternalDisplay`, `Orientation`) instead of `print()`, filterable in Console.app.
- **Dependency-injected permission cascade** — `CameraManager`'s camera/mic/Photos permission sequencing runs against an injectable `PermissionsService` protocol (`SystemPermissionsService` in production), making the cascade's ordering/short-circuit logic unit-testable without real hardware or prompts.
- **Extracted pure capture policy** — codec selection, format selection/fallback across HD and 4K, zoom/exposure math, and recording-URL generation are pulled out into small, hardware-independent, unit-tested value types (`CapturePolicy.swift`, `CineFormat.swift`, `ControlPolicy.swift`) separate from the AVFoundation orchestration code.
- **Multi-lens capture device with a stable 1× starting zoom** — the capture device is the richest available back camera (`.builtInTripleCamera` → dual-wide → dual → wide-angle fallback), required for zoom across focal lengths. On a virtual multi-lens device `videoZoomFactor == 1.0` is the ultra-wide lens ("0.5×"); the app explicitly anchors to the 1× equivalent on launch and after every format change, so framing never silently widens.
- **User-selectable recording format** — `CameraManager.setFormat(_:)` switches between HD (1920×1080) and 4K (3840×2160) at 24p or 30p, with hardware fallback and actual applied-format feedback. Changes are blocked during startup, recording, and stopping; successful formats persist via `@AppStorage`. Landscape has direct cycling buttons and Settings pickers; portrait uses the existing format panel.
- **Combined focus/exposure lock backend** — requests both device modes together and confirms lock after readback; unlock restores continuous AF/AE. Explicit combined lock blocks touch and VoiceOver point requests, while ordinary one-shot focus/metering remains repeatable. The landscape combined Lock tool is currently hidden; this is not a currently exposed landscape action.

## Landscape Plan Status

Reviewed against the current source and [landscape UI plan](landscape-ui-plan.md) on 2026-10-22. The landscape implementation was merged into `main` through [PR #1](https://github.com/rgriola/CineCameraApp/pull/1). The plan includes earlier design proposals as well as later device-tuning decisions; the current behavior below takes precedence over those historical descriptions.

| Phase | Current status | Remaining work |
| --- | --- | --- |
| 1. Layout and shared symbols | Implemented: adaptive rail, bottom strip, separate audio/recording views, shared geometry and symbol catalog; aspect-fit preview retained. | Final device layout approval, especially smaller screens and accessibility sizes. |
| 2. Real controls and lifecycle | Implemented: format cycling, capped continuous zoom, EV, focus, recording timer, orientation lock, and combined-lock backend. | Combined Lock is hidden; Reset/AE entries inside the shared exposure view are commented out. Decide whether these should return. |
| 3. Honest future affordances | Implemented: unavailable Photos, audio, ISO/shutter and white-balance indications; no fabricated readings. | Real implementations remain deferred. |
| 4. Review and verification | Automated policy tests, UIKit-hosted layout/input checks, accessibility reviews, simulator tests, and unsigned device-target builds completed during implementation. | Complete the outstanding hardware/assistive-technology acceptance checks below; automated passes do not constitute device sign-off. |
| 5. Portrait adaptation | Deferred. The existing fixed portrait dock remains functional, with continuous zoom and no presets. | Approve landscape, then reconcile the portrait design with slider-only zoom and the temporarily hidden lock/reset controls before implementing it. |
| Audio follow-up (camera-controls Phase 7) | Planning only; see [audio metering/input plan](audio-metering-input-control-plan.md). | Scope approval and a user-created implementation branch; permanent capture-audio ownership, real metering, and input selection are not implemented. |

### Remaining acceptance and documentation gaps

- The landscape plan records device checks for framing, format cycling, zoom limits, future affordances, and saved clips. Its unchecked/uncertain items still include mixed/locked point behavior, zoom/EV under lock, timer failure recovery, rotation/start-stop and HDMI hot-plug scenarios, portrait regression, and VoiceOver/large-text/bright-scene usability. Some require re-exposing the hidden Lock control or testing its backend explicitly.
- Earlier device testing confirmed the HDMI-related landscape-to-portrait recording snap was fixed. That does not replace the full connect/disconnect-during-recording regression matrix.
- Focus taps are now restricted to the displayed video rectangle; confirm the latest boundary behavior on a live device, not only with geometry tests.
- The exposure trigger's accessibility hint still mentions Reset and auto exposure even though those entries are hidden. This is a known UI cleanup item, not a completed accessibility fix.
- The landscape plan still contains superseded descriptions (Settings over the preview, visible Lock, initially visible sliders, preset scale/menu, and portrait presets). Reconcile those before using its older composition/acceptance sections as new implementation instructions.
- Preset metadata/policy helpers and the ramp API remain in the backend without a preset UI. Their removal is optional cleanup, not a prerequisite for the current continuous sliders.

## Architecture & Tech Stack

- **Swift 6.0** language mode (`SWIFT_VERSION = 6.0`), `SWIFT_DEFAULT_ACTOR_ISOLATION = MainActor`, `SWIFT_APPROACHABLE_CONCURRENCY = YES`. `SWIFT_STRICT_CONCURRENCY` has **not** yet been explicitly configured/reviewed (tracked as an open to-do).
- **SwiftUI only** for app UI — no `ObservableObject`; state is modeled with `@Observable`. UIKit is used only at a few deliberately isolated interop points, never for general app structure:
  - `CameraPreview` — a `UIViewRepresentable` wrapping `AVCaptureVideoPreviewLayer`.
  - `AppDelegate` (`@UIApplicationDelegateAdaptor`) — enforces the Portrait/Landscape-Right orientation mask and the recording-time lock.
  - `ExternalDisplaySceneDelegate` / `ExternalDisplayController` — a pure UIKit window + `AVSampleBufferDisplayLayer` host for the external display, since SwiftUI's `WindowGroup` cannot target an external display on iPhone.
- **AVFoundation** for all capture: `AVCaptureSession`, `AVCaptureMovieFileOutput` (recording), `AVCaptureVideoDataOutput` (feeds the HDMI mirror independently of the on-device preview layer), `AVCaptureAudioDataOutput` (feeds the HDMI audio mirror), `AVCaptureDevice.RotationCoordinator` (live rotation).
- **Photos** — `PHPhotoLibrary` add-only authorization and `PHAssetCreationRequest` for saving recordings.
- **Concurrency mental model** (per `mvp-plan.md`):
  - UI / SwiftUI state → normal `@Observable` properties on `CameraManager`, always mutated on the main actor.
  - Background AVFoundation work → `nonisolated` methods on `CameraManager`, invoked via a private serial `sessionQueue.async`. The actual AVFoundation object graph lives in a private plain `NSObject` engine (`CameraSession`, marked `@unchecked Sendable` with `nonisolated(unsafe)` fields, each owned by convention by exactly one serial queue).
  - Delegate callbacks → UI: AVFoundation delegate callbacks (recording start/finish, save errors) hop back to the main actor via `DispatchQueue.main.async` before touching `@Observable` state.
  - The video-frame sample-buffer delegate runs on its **own** dedicated serial queue (`videoDataOutputQueue`), deliberately separate from `sessionQueue`, because sharing a queue between per-frame delivery (~30/sec) and session configuration/rotation work caused frame drops in testing.
- iOS deployment target: **18.0+**. Built with Xcode 26.6 / iOS 26.5 SDK at the time of writing.

### Shared accessibility metadata

Use `accessibilityInfo(label:value:hint:)` from
[`AccessibilityInfo.swift`](CineVideoApp/CineVideoApp/AccessibilityInfo.swift)
for repeated camera-control metadata:

```swift
.accessibilityInfo(
    label: Text("Exposure bias"),
    value: Text(accessibleEVReadoutText),
    hint: Text("Adjusts exposure compensation.")
)
.accessibilityFocused($focusedTrigger, equals: .exposure)
```

The label is required; value and hint are optional. Omitted fields leave existing
metadata intact. Pass `Text` to retain localized literals and interpolations.
Keep focus bindings, grouping, traits, disabled states, and accessibility actions
at the control so the helper does not replace native semantics. Single-field
annotations can continue using the standard SwiftUI modifiers.

### Fixed camera controls

Live camera controls and inline Zoom/Exposure adjustments do not scroll.
Narrow or large-text layouts use compact, accessible icon controls.
The portrait dock puts a continuous horizontal zoom slider above a fixed
Record row; landscape uses the inline vertical zoom slider. Zoom preset
buttons and menus have been removed. Slider drags adjust values only.
The Settings `Form` retains native settings scrolling. ISO/shutter unavailable
affordances remain there when the compact bottom strip omits them.

The landscape rail is ordered Photos (unavailable), Settings, Zoom, Focus.
Settings opens from the rail, not the preview. The combined Lock button is
temporarily hidden without removing the underlying camera capability.
Rail positioning uses the fitted preview's right-hand black margin, centered
with at least 6 points of edge clearance. If the margin is too narrow, it
falls back to the safe trailing edge without shrinking buttons or cropping
the preview. The zoom scale follows the rail; no device-specific offsets
are needed.

In landscape, Zoom toggles an inline vertical slider, hidden initially,
in the former preset-scale area. Drag upward to zoom in; the upright readout
shows the current magnification. The native adjustable control respects the
device-supported range and 8x cap, remains available while recording, and is
disabled until zoom is available. Portrait uses a continuous horizontal slider.

The landscape EV button similarly toggles inline exposure controls, hidden
initially, directly above the quick strip. The EV slider stays horizontal,
with the current signed EV readout. Reset and AE/lock entries are currently hidden.
The shared exposure view also omits those entries in Settings and the portrait
exposure panel; the separate portrait dock AE toggle remains available.

Tap-to-focus/expose accepts touches only inside the preview layer's displayed
video rectangle. Black letterbox/pillarbox margins and an unready preview do
not issue camera commands or display a focus reticle. VoiceOver's in-frame
point actions and the existing combined-lock policy remain unchanged.

## Project Structure

```
CineCameraApp/
├── mvp-plan.md               # Original feature plan, phased implementation steps, decisions
├── camera-clean-feed.md      # HDMI clean-feed bug diagnosis + fix writeup (see "Known Limitations")
├── di-refactor.md            # Dependency-injection refactor plan for unit-testability (Phase 0 + 1 done)
├── camera-controls-plan.md   # Phased plan for camera/format controls: HD-4K, 24p/30p, zoom, focus, exposure, audio
├── landscape-ui-plan.md      # Landscape implementation phases, device checks, deferred portrait redesign
├── audio-metering-input-control-plan.md # Proposed audio follow-up; not implemented
├── first-file.md             # Original task brief + concurrency "mental model"
└── CineVideoApp/
    ├── CineVideoApp.xcodeproj
    ├── CineVideoApp/                      # App target
    │   ├── CineVideoApp.swift             # @main App entry point, wires AppDelegate via @UIApplicationDelegateAdaptor
    │   ├── AppDelegate.swift              # Orientation mask enforcement + OrientationLock (recording-time lock)
    │   ├── ContentView.swift              # Root view: permission gate vs. CameraScreen, error alert
    │   ├── CameraManager.swift            # @Observable camera engine: session setup, format/codec lock, recording,
    │   │                                  #   permission cascade orchestration, HDMI frame-handler registration
    │   ├── CameraPreview.swift            # UIViewRepresentable on-device preview layer + its own RotationCoordinator
    │   ├── CameraScreen.swift             # Composes the live preview with Format/Zoom/Focus/Exposure chrome (camera-controls-plan.md Phase 6) — see "Key Features"
    │   ├── LandscapeCameraChrome.swift    # Landscape rail, quick controls, settings/panels, recording timer
    │   ├── CameraSymbols.swift            # Shared camera-chrome SF Symbol names
    │   ├── AccessibilityInfo.swift        # Reusable label/value/hint modifier
    │   ├── CameraLayout.swift             # Aspect-fit video and adaptive chrome geometry; phone overlays may cover the image without cropping it
    │   ├── Theme.swift                    # Camera-chrome design tokens (colors, radii, spacing, panel spring animation)
    │   ├── ControlPanel.swift             # Reusable popup-panel chrome (header/divider/content/scrim) used by the Format and Exposure-bias popups
    │   ├── FormatControlsView.swift       # Record-format UI: HD/4K toggle + 24p/30p segmented control; wired into CameraScreen's Format popup
    │   ├── ZoomControlView.swift           # Continuous zoom slider and readout, live-updating via KVO; wired into CameraScreen's persistent dock
    │   ├── FocusControlView.swift          # Focus UI: AF/MF toggle badge; wired into CameraScreen's persistent dock. Tap-to-focus itself is already live in CameraPreview.swift.
    │   ├── ExposureControlView.swift       # Shared horizontal EV slider; Reset/AE entries currently hidden; portrait dock AE is separate
    │   ├── CapturePolicy.swift            # Pure, unit-tested policy: CodecSelector, CaptureFormatDescriptor/Selector, FormatResolutionPolicy, VideoDeviceSelector, RecordingURL
    │   ├── CineFormat.swift               # Pure value model: CaptureResolution, CaptureFrameRate, CineFormat (+ @AppStorage keys)
    │   ├── ControlPolicy.swift            # Pure value math: ZoomPolicy, ExposurePolicy, CameraControlSnapshot
    │   ├── PermissionsService.swift       # PermissionsService protocol + SystemPermissionsService (DI seam)
    │   ├── PermissionsGateView.swift      # First-launch permission UI with Settings deep-link fallback
    │   ├── RotationCorrection.swift       # Sensor-mount rotation correction (currently identity) + logging helpers
    │   ├── AudioMirror.swift              # AVCaptureAudioDataOutput → AVAudioEngine playback for HDMI audio
    │   ├── ExternalDisplayController.swift# Clean HDMI window/AVSampleBufferDisplayLayer presentation + wiring
    │   ├── ExternalDisplaySceneDelegate.swift # UIWindowSceneDelegate for the external-display scene role
    │   ├── Logging.swift                  # Centralized OSLog Logger categories
    │   ├── Info.plist                     # Static external-display scene manifest (merged with generated plist)
    │   └── Assets.xcassets
    └── CineVideoAppTests/                 # Swift Testing policy tests + XCTest hosted layout checks
        ├── CameraControlPolicyTests.swift
        ├── LandscapeControlTests.swift
        ├── LandscapeLayoutTests.swift
        ├── CapturePolicyTests.swift
        ├── PermissionCascadeTests.swift
        ├── PermissionGatingTests.swift
        ├── RotationCorrectionTests.swift
        └── CineVideoAppTests.swift
```

## Requirements & Permissions

- A **physical iOS device** running iOS 18.0 or later — the Simulator cannot exercise camera capture, microphone input, or external-display/HDMI output.
- An iPhone with a USB‑C (or Lightning, on older hardware) port and a USB‑C/Lightning → HDMI adapter + external monitor, if testing the HDMI mirror feature. (Verified in development with a Mokin USB hub providing power passthrough + HDMI + USB audio input simultaneously.)
- Permissions requested at first launch, in order, with system-prompt usage strings declared in the build settings:
  - **Camera** (`NSCameraUsageDescription`) — required to record video.
  - **Microphone** (`NSMicrophoneUsageDescription`) — required to record audio with the video.
  - **Photo Library — Add Only** (`NSPhotoLibraryAddUsageDescription`, `PHAccessLevel.addOnly`) — required to save finished recordings; the app never requests full read/write library access.
- If any permission is denied or restricted, the app shows an "Open Settings" button that deep-links to the app's system Settings page.

## Build & Run

1. Open `CineVideoApp/CineVideoApp.xcodeproj` in Xcode (26.6+ recommended; iOS 18.0+ deployment target).
2. Select the **`CineVideoApp`** scheme and target.
3. Select a **physical iOS device** as the run destination (not a simulator — camera, microphone, and HDMI output all require real hardware).
4. Build and run (`⌘R`). On first launch, step through the camera/microphone/Photos permission prompts.
5. To test the HDMI clean feed: connect a USB‑C/Lightning → HDMI adapter with a monitor/TV attached, either before or after launching the app. The external display should show a clean, UI-free, fixed-landscape camera image almost immediately, with camera-mic audio following automatically.

## Testing

The `CineVideoAppTests` target uses **Swift Testing** (`import Testing`, `@Test`) for policy/control tests and **XCTest** for UIKit-hosted SwiftUI layout checks. Tests do not require real camera hardware or permission prompts, but hosted renders need an iOS simulator/device application scene. They do not verify live capture or HDMI:

- **`CapturePolicyTests.swift`** — `CodecSelector` (HEVC-preferred, H.264 fallback) and `RecordingURL` (unique `.mov` URLs in the temp directory). Format-selection coverage migrated to `CameraControlPolicyTests.swift` as part of Phase 2 of `camera-controls-plan.md`.
- **`CameraControlPolicyTests.swift`** — the camera-controls policy layer: `CaptureFormatSelector`/`FormatResolutionPolicy` (HD/4K × 24p/30p selection with fallback across formats and devices), `CineFormat`/`CaptureResolution`/`CaptureFrameRate` (value model, `@AppStorage` keys, Codable round-trip), `ZoomPolicy` (device-space ⇄ display-space conversion, clamping, lens preset-stop derivation), `ExposurePolicy` (EV bias clamping), `CameraControlSnapshot` (device read-back into a `Sendable` snapshot, including crash-safety against inverted/non-finite device-reported bounds), and `VideoDeviceSelector` (multi-lens fallback chain ordering).
- **`PermissionCascadeTests.swift`** — exercises `CameraManager`'s async permission cascade against a scripted `StubPermissionsService`: request ordering (camera → mic → photo), skipping already-granted stages, continuing the cascade after a denial (so the gate UI reflects every status), and correct final `isAuthorized`/`permissionsDenied` state across denied/restricted/limited scenarios.
- **`PermissionGatingTests.swift`** — a parameterized truth table covering `isAuthorized` (AND logic across all three permissions, `.limited` Photos counts as authorized) and `permissionsDenied` (OR logic across denied/restricted), including the "nothing determined yet" middle state and mutual-exclusivity of the two gates.
- **`RotationCorrectionTests.swift`** — a regression guard asserting `sensorMountCorrected` is a pure identity mapping (no fixed offset), per the on-device-verified decision for this camera.
- **`LandscapeControlTests.swift`** — format cycling, zoom caps, combined-lock intent, repeatable/blocked point actions, visible-video tap boundaries, unavailable-preview rejection, VoiceOver action availability, and monotonic elapsed-time formatting.
- **`LandscapeLayoutTests.swift`** — hosted portrait/landscape renders at standard and accessibility sizes, no-scroll checks, slider containment, pillarbox rail placement/fallback, safe-area-parent regression checks, and vertical zoom input mapping. Current landscape renders assert that inline sliders start hidden; the vertical slider is also tested independently.
- **`CineVideoAppTests.swift`** — smoke test confirming `@testable import CineVideoApp` works and a fresh `CameraManager` starts in the correct "nothing determined" permission state.

Run from Xcode (`⌘U`) with a simulator or device destination, or via CLI, e.g.:

```sh
xcodebuild test \
  -project CineVideoApp/CineVideoApp.xcodeproj \
  -scheme CineVideoApp \
  -destination 'platform=iOS Simulator,name=iPhone 17 Pro'
```

Note: the DI refactor (`di-refactor.md`) deliberately stopped after Phase 1 (pure policy extraction + the permission-cascade seam). The rest of `CameraManager`'s AVFoundation session orchestration, `ExternalDisplayController`, and `AudioMirror` are hardware/view glue and are **not** unit-tested — they're verified on-device instead.

## Known Limitations / Current Issues

- **HDMI clean feed — resolved, with a caveat.** The app previously had a bug where the external display showed the entire app UI (the OS's default device mirror) instead of a clean camera image (see `camera-clean-feed.md`). This has been **fixed**: `ExternalDisplayController` now presents the external window immediately on scene-connect, decoupled from capture-session readiness. A residual, benign startup frame-drop transient (`FrameWasLate`, self-heals to 30fps) remains but is not a recurrence of the original bug.
- **No dynamic orientation on HDMI output.** The HDMI mirror's rotation angle is set once, to a fixed landscape value, and never updates — the team explicitly abandoned trying to make the external feed follow device rotation live, judging it too difficult to engineer at this stage (matches how Blackmagic Camera's HDMI output behaves).
- **HDMI output is always 1080p — by design, not a bug.** The external monitor feed stays fixed at 1920×1080 even when recording 4K (see `camera-controls-plan.md`, decision D4). It is deliberately decoupled from the selected record format and is not user-configurable. Together with fixed-landscape rotation, this defines a stable monitoring signal independent of the recording. Please do not change it to track record resolution.
- **Orientation support is Portrait + Landscape Right only**, locked for the duration of any recording (preview, recording, and the app's own UIKit orientation mask all freeze together, then catch back up when recording stops). Note: `mvp-plan.md`'s original plan called for Landscape **Left**, but the shipped `Info.plist`/`AppDelegate` configuration actually locks to Landscape **Right**.
  - The phone lock reads the camera preview's own window scene before starting recording, never the first connected scene (which may be HDMI). The lock covers startup, recording, and stopping; startup rejection or recording completion releases it. Repeated start/stop taps are blocked during transitions. A missing/inactive camera scene or unsupported orientation reports an error instead of defaulting to portrait.
  - External-display orientation is independent of the phone lock and remains landscape, including when the phone records in portrait. The HDMI capture connection remains fixed at its existing landscape angle and 1080p resolution.
  - Device regression check: with HDMI connected, start in Landscape Right and confirm no portrait snap or preview resize; turn the phone during the take, stop, and verify normal rotation resumes. Repeat starting in portrait, without HDMI, and with HDMI connected/disconnected mid-take. Verify saved clip orientation and uncropped framing; HDMI must remain horizontal and UI-free throughout.
- **No camera switching** — back camera only; no front-camera flip. Zoom across the device's available focal lengths works at the backend/service layer (`CameraManager.setZoom(displayed:)`/`rampZoom(toDisplayed:rate:)`) and is wired into the live camera screen via `ZoomControlView`, docked persistently in `CameraScreen` (`camera-controls-plan.md` Phase 6).
- **Record-format switching is now on-screen.** `CameraManager.setFormat(_:)` supports HD/4K × 24p/30p with fallback and persistence (see "Key Features"); `FormatControlsView` is reachable from a tap-to-reveal popup in `CameraScreen` (hard-blocked while recording, D6), replacing the prior "service-layer only" state. ISO/shutter speed adjustment and a STANDARD/CINE mode toggle are not yet implemented; a phased plan for all of these is in `camera-controls-plan.md` (ISO/shutter deferred to a later phase).
- **Tap-to-focus/expose and the AF/focus-lock toggle are implemented.** Taps must fall inside the displayed video, not its black margins, and require an active preview connection. The preview layer converts accepted taps to device coordinates for the shared focus/exposure command. The device can settle from one-shot autofocus into `.locked`, tracked via KVO; this is not explicit combined-lock intent. Focus toggles continuous autofocus versus frozen focus, not manual focus-distance adjustment. VoiceOver users have discrete in-frame point actions.
- **Exposure and EV availability differs by surface.** Landscape EV toggles an inline horizontal slider; Settings and the portrait exposure panel use the shared exposure view. Its Reset and AE entries are currently hidden, while the independent portrait dock AE toggle remains available. Landscape combined Lock is also hidden. Preview requests use `CameraManager.focusAndExpose(at:completion:)` and are rejected under explicit combined lock. Successful requests produce brief feedback, not face tracking or focus-acquisition confirmation.
- **No external/USB microphone selection UI** — capture uses the active system audio route; externally routed microphones may already work, but the app has no input enumeration/selection UI or audio level metering. Input selection is an `AVAudioSession.setPreferredInput` concern, not selection of a different `AVCaptureDevice` proxy. See the proposed [audio metering/input plan](audio-metering-input-control-plan.md); this follow-up has not been implemented.
- **No audio input metering** — there are no VU meters, so there is no way to confirm a mic is live or catch clipping before a take. Planned alongside the source picker in Phase 7 of `camera-controls-plan.md`.
- **Bluetooth microphones are not selectable** — the audio session uses `.allowBluetoothA2DP`, which is output-only. Enabling Bluetooth _input_ requires `.allowBluetooth` (HFP), which would narrowband capture to 8/16 kHz **and** steal audio output from the HDMI route. Deliberately left off; see `camera-controls-plan.md` decision D13.
- **`SWIFT_STRICT_CONCURRENCY` has not been reviewed/configured** — an open item from `mvp-plan.md`.
- **App icon and display name added.** The app now ships a real icon (`Assets.xcassets/AppIcon.appiconset`) and `INFOPLIST_KEY_CFBundleDisplayName = "Cam Vue"`.
- **iOS 27 external-display "scene accessory" path is dormant.** `ExternalDisplaySceneDelegate.swift` contains a fully written `registerSceneAccessory` implementation for the upcoming iOS 27 external-display API, wrapped in `#if false` because those symbols don't exist in the iOS 26.5 SDK this project currently builds against. The static `Info.plist` scene-manifest mechanism (used today) will stop auto-connecting the external-display scene on iOS 27+, so this block must be enabled once building against that SDK.
- **DI refactor stopped at Phase 1.** Per `di-refactor.md`, Phase 2 (a `PhotoLibrarySaving` seam for the Photos-save path) and Phase 3 (a `CaptureSessionControlling` lifecycle abstraction) are explicitly deferred/out of scope; the Photos-save and session-lifecycle code paths remain untested by unit tests.
- **USB-C hub behavior with simultaneous external display + USB microphone input** is called out as an open need in `mvp-plan.md`, not confirmed/implemented.

## Roadmap / To-Do

Pulled from the "To-Do" / "Needs" sections of `mvp-plan.md`, `camera-clean-feed.md`, and `di-refactor.md`:

- [ ] Add external/USB microphone input support + selection UI and VU meters — phased plan in `camera-controls-plan.md` Phase 7. Note the prerequisite refactor (7a): `AudioMirror` currently holds the session's **only** permitted `AVCaptureAudioDataOutput` and installs it only on HDMI connect; metering requires making that tap permanent and toggling only playback.
- [ ] Complete landscape device/assistive-technology acceptance and reconcile superseded sections of `landscape-ui-plan.md`.
- [ ] Implement landscape-plan Phase 5 portrait redesign after landscape approval.
- [ ] Decide whether to restore combined Lock and shared exposure Reset/AE controls; correct the EV accessibility hint while those entries are hidden.
- [ ] Review and explicitly configure `SWIFT_STRICT_CONCURRENCY`.
- [x] Add a real app icon.
- [ ] Confirm USB-C hub behavior for simultaneous external display + USB microphone input.
- [x] Move the capture device to a virtual multi-lens device (`.builtInTripleCamera` → dual-wide → dual → wide-angle fallback), anchored to the 1× equivalent zoom on launch so framing doesn't regress to 0.5× ultra-wide. Verified on-device.
- [x] Backend support for additional record formats: UHD 3840×2160 @24/30p and HD 1920×1080 @24p, with fallback across unsupported combinations and persistence via `@AppStorage`. **HDMI output stays fixed at 1080p regardless** — see "Known Limitations". `FormatControlsView` is wired into `CameraScreen`'s Format popup (Phase 6).
- [x] Wire `FormatControlsView` into the main camera screen (`camera-controls-plan.md` Phase 6 — UI assembly).
- [x] Continuous zoom control: horizontal in portrait, toggled vertical slider in landscape, live KVO readout, hardware-supported bounds capped at 8x, active during recording. Preset UI removed; backend ramp and preset metadata retained.
- [x] Focus / AF-MF toggle: tap-to-focus (`CameraManager.focus(at:)`, live in `CameraPreview` via `captureDevicePointConverted(fromLayerPoint:)`) plus `setAutoFocus(_:)` toggling continuous AF vs. a frozen lock, tracked live via KVO. `FocusControlView`'s AF/MF badge is docked persistently in `CameraScreen` (Phase 6). Includes VoiceOver-equivalent discrete focus-point accessibility actions on the preview.
- [x] Exposure backend and EV slider: device-clamped bias adjustment/reset APIs, independent auto-exposure API, shared `focusAndExpose(at:completion:)` preview taps, and KVO state. EV is inline/toggleable in landscape and in the existing portrait panel; the portrait dock AE badge remains available. Shared-view Reset/AE entries and the landscape combined Lock tool are currently hidden, not completed visible controls.
- [ ] ISO and shutter speed — deferred per `camera-controls-plan.md`.
- [ ] Camera controls, later phase: manual ISO + shutter speed (`setExposureModeCustom`), plus a STANDARD/CINE mode toggle.
- [ ] Enable the dormant iOS 27 `registerSceneAccessory` external-display path once building against the iOS 27 SDK, and verify its API shapes against Apple's current documentation.
- [ ] DI refactor Phase 2 — a `PhotoLibrarySaving` seam for unit-testing the Photos-save path.
- [ ] DI refactor Phase 3 — a narrow `CaptureSessionControlling` lifecycle abstraction (or a deliberate decision to skip it).
- [ ] Gate the per-150-frame debug/warning frame logs behind `#if DEBUG` so Release builds carry zero per-frame logging overhead (currently left in deliberately for diagnostics).
