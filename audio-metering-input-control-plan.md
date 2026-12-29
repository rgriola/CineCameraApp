# Audio Metering and Input Control

Status: proposed; awaiting user approval and a user-created implementation branch.
Date: 2026-10-22
Target branch: not yet selected.

This document records the planning review only. No application code has been
changed for this feature. Implementation must not begin until the user creates
the new branch and approves the scope.

## Purpose and references

Replace the landscape microphone placeholder with a functional audio meter and
input controls, using the supplied PromptCam screenshot and implementation as
the visual and interaction reference.

This plan complements [the landscape UI plan](landscape-ui-plan.md).
It does not replace that plan or expand the deferred portrait redesign.

Reference project: [promptcam-fixer](../promptcam-fixer/).

## Current implementation

### CineCameraApp

- [CameraManager.swift](CineVideoApp/CineVideoApp/CameraManager.swift) already
  configures audio capture alongside movie recording. External microphones
  work according to the user's existing device experience; this planning review
  did not independently verify hardware. << user did validate external mic >>
- [LandscapeCameraChrome.swift](CineVideoApp/CineVideoApp/LandscapeCameraChrome.swift)
  contains the unavailable landscape microphone control to replace.
- [AudioMirror.swift](CineVideoApp/CineVideoApp/AudioMirror.swift) already receives
  capture audio through an `AVCaptureAudioDataOutput` for HDMI playback.
- [ExternalDisplayController.swift](CineVideoApp/CineVideoApp/ExternalDisplayController.swift)
  currently ties that audio-output attachment to HDMI availability. Metering
  therefore needs ownership independent of the external display.
- Recording has starting, recording, and stopping guards. Input changes must
  respect the entire interval, not only the active-recording flag.

### Reference implementation

- [VUMeterView.swift](../promptcam-fixer/PromptCam/Views/Camera/VUMeterView.swift)
  provides vertical mono/stereo bars, the dB scale, colored levels, a marker,
  and source indication.
- [AudioSourcePickerView.swift](../promptcam-fixer/PromptCam/Views/Camera/AudioSourcePickerView.swift)
  provides input selection. Its name-based selected-state comparison should
  become stable-ID-based selection in CineCameraApp.
- [AudioMeterService.swift](../promptcam-fixer/PromptCam/Services/AudioMeterService.swift)
  implements metering with an independent microphone-input engine, RMS
  calculation, stereo handling, and throttled updates. It also exposes hardware
  gain adjustment, but no gain slider was found in the reference views.
- The reference service explicitly notes possible external-microphone
  contention: meters may move while recorded audio is silent. Its displayed
  peak hold follows RMS rather than actual sample peak.

Reuse the reference's presentation and interaction patterns, not its independent
microphone engine or its full recovery machinery.

## Proposed initial scope

- Landscape-first meter in the existing leading-side placeholder region.
- Live metering during preview and recording.
- Available-input selection and actual active-route feedback.
- Hardware gain control only where the input supports it.
- Route-change, interruption, and unavailable/stale-signal feedback.
- Preservation of existing recording and HDMI audio/video behavior.

Deferred unless separately approved:

- Portrait UI redesign.
- Source or gain changes during a take.
- Expanded Bluetooth routing or audio-session category-option changes.
- Persistent microphone preferences across app launches.
- Digital gain processing of recorded audio.

These are recommendations pending approval, not previously approved decisions.

## Architecture

Keep audio-session and capture ownership in the existing camera infrastructure.
Use one shared capture audio-data output for metering and HDMI playback. Note: HDMI is always available it is not optional. The primary purpose of this app is to provide a live camera/audio output via HDMI.

```text
Existing microphone input
  -> Capture session
       -> Movie recording
       -> Shared audio-data output
            -> Meter measurements
            -> HDMI playback, when enabled
```

- Do not start a second microphone-input engine.
- Metering must not enable microphone playback or change recorded gain.
- HDMI disconnection must disable only its playback consumer, not metering.
- Process audio on a dedicated queue and publish bounded scalar snapshots to
  main-actor UI state. Do not pass capture buffers into SwiftUI.
- Keep meter lifetime independent of landscape-view creation and dismissal.
- Serialize input/gain operations through existing capture ownership and
  recheck recording guards when commands execute.
- Preserve existing audio-session configuration initially.

Proposed responsibilities, with final file boundaries determined during
implementation:

| Surface                                               | Planned responsibility                                             |
| ----------------------------------------------------- | ------------------------------------------------------------------ |
| Existing camera manager                               | Capture ownership, input/gain commands, recording guards           |
| Shared capture-audio monitor                          | Audio-data output, buffer processing, optional HDMI delivery       |
| Meter state and calculation helpers                   | Levels, sample peaks, hold/decay, route/capability state           |
| Existing audio mirror and external-display controller | Consume shared audio without owning metering lifetime              |
| Meter and input-control views                         | Reference-inspired display and native controls                     |
| Existing landscape chrome/layout                      | Replace placeholder while preserving preview geometry and controls |

The shared output's coexistence with movie recording must be verified on
physical hardware. If that gate fails, revisit the architecture before
substituting another microphone engine.

## User-facing behavior

### Meter

- Translucent leading-side vertical panel matching the reference's visual
  language without cropping or resizing the camera preview.
- Scale marked 0, -6, -12, -20, -30, and -40; values represent dBFS, not
  acoustic sound-pressure level.
- Colored RMS level bars, held sample-peak marker, and clipping indication.
- One or two bars according to delivered capture channels. Do not imply the
  recorded file's channel layout without verifying it.
- Source icon/button opens audio controls.
- Distinguish quiet audio from missing or stale buffer delivery.

### Input controls

- Native controls showing System Default and currently available inputs.
- Active-route indication based on stable input IDs, not display names.
- Verify the actual route after requesting a preferred input; a successful
  preference request alone is not confirmation.
- Hardware gain slider only when supported, initialized and refreshed from
  actual input gain. Otherwise show that gain is controlled by the device.
- Preserve system routing until the user explicitly selects an input.
- Retain explicit selection intent for the current camera session only.
- Disable source and gain changes from recording start through completion.
- On disconnect or failed selection, show actual route/status and an explicit
  warning. Do not claim uninterrupted recording without evidence.
- Prefer route notifications and explicit refresh over continuous polling;
  add bounded polling only if device testing demonstrates a need.

### Accessibility

Provide meaningful source/level summaries, selected-state semantics, a minimum
44-point activation target, readable control text, and clipping feedback that
does not depend on color alone. Respect contrast and reduced-transparency
preferences. Do not announce every meter update through VoiceOver.

## Implementation phases and gates

### Phase 1: Approval, branch, and baseline

- User creates the implementation branch and approves initial scope.
- Establish built-in and currently working external-microphone recording
  baselines, including HDMI audio/video.
- Confirm available device hardware for acceptance testing.

### Phase 2: Shared capture-audio delivery

- Introduce shared audio delivery and adapt HDMI playback ownership.
- Verify live measurements and audible recorded files before adding controls.
- Gate: external-microphone recording remains functional, with and without HDMI.

### Phase 3: Meter state, routing, gain, and recovery

- Implement measurements, peak behavior, throttled publication, and stale state.
- Add stable-ID input selection, gain capability/readback, and recording guards.
- Handle route changes and interruptions with ordered, bounded recovery.
- Ensure rotation and HDMI teardown do not stop metering or recording.

### Phase 4: Landscape UI

- Replace the placeholder with the meter and native input/gain controls.
- Preserve safe areas, existing camera controls, and aspect-fit preview.
- Keep portrait composition unchanged.

### Phase 5: Tests, specialist review, and device acceptance

- Add focused deterministic tests for calculations and routing/state policies.
- Run the smallest relevant build/test commands.
- Obtain concurrency-specialist review for isolation, queue ownership, and
  callback ordering.
- Obtain accessibility-specialist review for the new SwiftUI controls.
- Complete physical-device and recorded-file acceptance checks.

## Validation matrix

| Area               | Required checks                                                                                                                                       |
| ------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| Meter calculations | Known amplitudes, silence, clipping, RMS versus sample peak, normalization, hold/decay, mono/stereo, supported PCM layouts, format changes            |
| Input policy       | Duplicate names with different IDs, failed selection, actual-route readback, unsupported gain, gain bounds/readback, recording-transition races       |
| Physical inputs    | Built-in microphone, currently working external microphone, USB mono/stereo interface where available, wired headset where available                  |
| Bluetooth          | Test inputs exposed under existing configuration; do not promise additional profile support                                                           |
| Routes/lifecycle   | Attach before launch and during preview, unplug/reconnect during recording, explicit built-in selection, interruptions, background/foreground         |
| HDMI               | Connect/disconnect during preview and recording, uninterrupted metering, preserved clean feed, no new playback without HDMI                           |
| Saved files        | Audible correct source, verified channel count, no silent takes or new corruption/truncation/A/V drift; compare measurements with decoded-file levels |
| UI/accessibility   | Small landscape devices, safe areas, rotation, Dynamic Type, VoiceOver, contrast/transparency preferences                                             |

Simulator tests cannot establish microphone-routing or recorded-audio
correctness. A moving meter alone is not acceptance.

The project currently targets iOS 18 with Swift 6; the test target explicitly
requires iOS 26.5. Account for available runtimes without silently changing
deployment settings.

## Completion criteria

- The placeholder is replaced by a functional landscape meter and input controls.
- Existing external-microphone recording and HDMI behavior remain verified.
- Displayed source, gain capability, levels, and error states reflect reality.
- Automated checks and required reviews pass.
- Device recordings satisfy the validation matrix for available hardware;
  untested hardware combinations are explicitly documented.
- Implementation status and remaining limitations are updated in this plan.

## Approval checkpoint

Awaiting approval for landscape-first, shared capture-backed metering and
capability-aware input controls, with source/gain changes locked during takes.
No implementation is authorized by creation of this document alone.
