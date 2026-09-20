# Building and Testing

## Requirements

- Xcode 16 or newer. Built and verified against **Xcode 27** with the **iOS 27 SDK**.
- iOS 17.0 deployment target.
- [XcodeGen](https://github.com/yonaskolb/XcodeGen) — `brew install xcodegen`.

## The project file is generated

`MorseChat.xcodeproj` is produced from `project.yml`. Edit the YAML and regenerate;
do not hand-edit the project:

```bash
xcodegen generate
```

`project.yml` is where the bundle id, version, deployment target, Swift version,
`Info.plist` keys and the test target live. Source files are picked up by folder, so
a new file needs a regenerate and nothing else.

One gotcha, paid for once: setting `PRODUCT_NAME: Morse` to get "Morse" under the
icon renames the binary, and XcodeGen derives the test target's `TEST_HOST` from the
target name, so the build fails with

```
Could not find test host for MorseChatTests: TEST_HOST evaluates to
.../MorseChat.app/MorseChat
```

The home-screen name comes from `CFBundleDisplayName` instead, and `PRODUCT_NAME` is
left alone.

## Build and run

```bash
xcrun simctl list devices available | grep Booted
xcodebuild -project MorseChat.xcodeproj -scheme MorseChat \
  -destination 'id=<device-udid>' -derivedDataPath build build

xcrun simctl install <device-udid> build/Build/Products/Debug-iphonesimulator/MorseChat.app
xcrun simctl launch  <device-udid> eu.nowhereman.MorseChat
```

Use the **UDID**. Simulator names repeat across runtimes, and a name that looks
perfectly valid is refused with `Unable to find a device matching the provided
destination specifier` followed by a screenful of everything that did not match.

## What you cannot see in the Simulator

There is no torch. `TorchController.isAvailable` is false, the **Camera flash**
toggle is disabled with a line saying so, and the tone and the screen flash carry
the message instead. Everything else — keying, decoding, timing, the flash, the
conversation — behaves as it does on a device.

Torch control needs no camera permission: the app asks `AVCaptureDevice` for the
torch and never starts a capture session, so there is no `NSCameraUsageDescription`
and no prompt.

## Tests

```bash
xcodebuild -project MorseChat.xcodeproj -scheme MorseChat \
  -destination 'id=<device-udid>' test
```

65 Swift Testing cases in 7 suites. Nothing touches the network, the torch, the
speaker or the UI, and **no test waits on a real second** — the whole run takes about
a tenth of one.

| Suite | What it covers |
| --- | --- |
| `MorseEngineTests` | Round-trips of the whole alphabet; the three gap lengths; prosigns; unknown characters skipped; punctuation that the original dropped; stepping over noise |
| `MorseKeyerTests` | Dot versus dash; the three gaps; the live readout; flush and reset; the tone following the key |
| `MorseTransmitterTests` | The intervals a stream shapes into; a whole message played into recorders; stop; replacing a message in flight; the screen kept awake only while sending |
| `ConversationViewModelTests` | What gets sent and with which settings; the draft trimmed and cleared; an empty draft sending nothing; a keyed message stored; one that decodes to nothing dropped; replay not duplicating; the settings sheet wired to the same services |
| `SettingsViewModelTests` | Opening on what was saved; each toggle written through; words per minute; the sample; clearing the conversation |
| `MessageViewModelTests` | Which side a message sits on, its notation, its accessibility label |
| `AppSettingsTests` | Defaults on a fresh install; values surviving a relaunch; two stores not seeing each other |

### Why they can exist at all

The services take their awkward parts as parameters:

| Double | Stands in for |
| --- | --- |
| `SilentOutput` | The torch and the tone. Records whether it is lit. |
| `TransmitterSpy` | The transmitter. Records each stream, speed and output choice. |
| `KeyerSpy` | The key pad. `deliver(_:)` hands the view model a message as though it had been keyed. |
| `InMemoryConversationStore` | The saved conversation. Persists nothing. |
| `TestClock` | `Date()`. Wound forward by hand, so keying is exact instead of timed. |
| `UserDefaults.volatile()` | `UserDefaults.standard`. A suite per test. |

A keyer test reads as the hand moves:

```swift
keyer.keyDown(); clock.advance(milliseconds: 50);  keyer.keyUp()   // a dot
clock.advance(milliseconds: 400)                                    // a letter gap
keyer.keyDown(); clock.advance(milliseconds: 300); keyer.keyUp()   // a dash
keyer.flush()
#expect(MorseEngine.decode(decoded.value ?? []) == "et")
```

`flush()` exists for this. In the app the idle timer calls it after eight dots of
silence; in a test it is called directly, so nothing sleeps.

### Two gotchas worth knowing

**Do not assert on a timing boundary.** The dash threshold is two units, and

```swift
key(keyer, clock, held: 200)   // at a 100 ms dot: exactly two units
#expect(decoded.value == [.dot])
```

fails. A `Date` advanced by 200 ms reads back as 200.00004 ms, so it classifies as a
dash. The test checks 190 ms and 210 ms instead. The threshold is a judgement about
a human hand; asserting its exact edge tests floating point, not the app.

**A default argument on a `@MainActor` initialiser does not compile.** Defaults are
evaluated in a nonisolated context:

```swift
init(torch: any SignalOutput = TorchController())   // error: call to main
                                                   // actor-isolated initializer
```

That is why the services are passed explicitly and `Composition` exists at all —
see [Architecture](Architecture).

## Previews

Every view has at least one, and they are built from `PreviewSupport.swift`:

| Preview | |
| --- | --- |
| `ConversationScreen` | A short exchange, and an empty conversation |
| `MessageBubble` | Both sides, with and without the dots and dashes |
| `KeyPadView` | Resting, mid-letter, and **live** — `LiveKeyPadPreview` wires a real keyer, so you can key it in the canvas |
| `SettingsView` | With a torch, and on a device without one |

They use `SilentOutput` and `AppSettings(defaults: .previewing())`, so opening one
never lights a torch, starts the audio engine, or writes to the app's own settings.

## Concurrency

`SWIFT_VERSION: 6.0` with `SWIFT_STRICT_CONCURRENCY: complete`. A clean build
produces no warnings.

Everything that touches state is `@MainActor`: the services, the view models and
`Composition`. The app is one screen driven by one hand, so there is no second actor
worth having — the only thread that is genuinely somewhere else is the audio render
thread.

### The one place the compiler will believe a lie

`AVAudioSourceNode`'s render block is not `@Sendable`, so a closure written inline
**inherits the isolation of wherever it was created**. Written in a `@MainActor`
init, it type-checks as main-actor code — and then AVAudioEngine calls it on the
real-time audio thread. It compiles clean under strict concurrency and races anyway:

```swift
// Compiles. Wrong. `self` is @MainActor; this block is not.
AVAudioSourceNode { [weak self] _, _, frames, buffers in
    self?.amplitude += self?.rampPerSample ?? 0
    ...
}
```

The fix is to give the render thread its own state. `ToneRenderer` is a separate
`@unchecked Sendable` class holding the phase and the envelope; the block captures
it and never `self`, and it is marked `@Sendable` so the compiler stops offering to
pretend:

```swift
AVAudioSourceNode { @Sendable _, _, frameCount, audioBufferList in
    renderer.render(into: audioBufferList, frames: Int(frameCount))
    return noErr
}
```

Main thread and audio thread meet at one `OSAllocatedUnfairLock` holding a single
float, the requested amplitude. The render thread reads it with
`withLockIfAvailable`, so it never waits: if the main thread is mid-write, the
envelope keeps the target it already had until the next buffer, which at 5 ms of
ramp is inaudible. Taking a blocking lock on the render thread is the thing to avoid
here, not the race.

The other two closures handed to the platform are honest about where they run. The
keyer's idle `Timer` is scheduled from the main actor onto the main run loop, and
the view model's Combine `sink` only ever receives from `@MainActor` publishers.

## Signing

`project.yml` sets `CODE_SIGNING_ALLOWED: NO`, so Simulator builds need no team. Set
`DEVELOPMENT_TEAM` and drop that flag to build for a device — which you will need
anyway to see the torch work.
