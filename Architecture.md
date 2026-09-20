# Architecture

MVVM, with the layers kept apart by what each one is allowed to import.

```
MorseChat/
  MorseChatApp.swift         The app, and Composition: the one place services are built
  Morse/                     Domain. Foundation only
    MorseSymbol.swift        Dot, dash, silence — the stream everything speaks in
    MorseEngine.swift        The alphabet, encoding, decoding
  Models/
    Message.swift            One line of the conversation
    AppSettings.swift        Dot length and the four toggles, over an injected UserDefaults
  Services/                  The outside world, each behind a protocol
    Services.swift           SignalOutput, MorseTransmitting, MorseKeying, ConversationStoring
    MorseTransmitter.swift   Plays a stream out, scheduled against a deadline
    MorseKeyer.swift         Reads presses into a stream, off an injected clock
    TorchController.swift    AVCaptureDevice torch
    ToneGenerator.swift      AVAudioEngine sine; ToneRenderer owns the audio thread
    ConversationStore.swift  JSON in the documents directory, plus an in-memory one
  ViewModels/                ObservableObject. No SwiftUI
    ConversationViewModel.swift  The main screen
    SettingsViewModel.swift      The settings sheet
    MessageViewModel.swift       One message, ready to draw
  Views/                     SwiftUI only
    Theme.swift, ConversationScreen.swift, KeyPadView.swift,
    MessageBubble.swift, SettingsView.swift
  Previews/
    PreviewSupport.swift     Silent outputs, sample messages, the live key-pad harness
MorseChatTests/
  MorseEngineTests.swift         The alphabet and the spacing
  MorseKeyerTests.swift          Keying, on a hand-wound clock
  MorseTransmitterTests.swift    Shaping and playing a message
  ConversationViewModelTests.swift, SettingsViewModelTests.swift,
  MessageViewModelTests.swift, AppSettingsTests.swift
  TestDoubles.swift              Transmitter and keyer spies, the test clock
```

## The rules the layering actually enforces

These hold today and are worth keeping:

| Layer | May import | May not |
| --- | --- | --- |
| `Morse/`, `Models/` | Foundation, Combine | SwiftUI, UIKit, AVFoundation |
| `Services/` | whatever the platform needs | the view models |
| `ViewModels/` | Foundation, Combine, the domain, the service protocols | **SwiftUI**, UIKit, AVFoundation |
| `Views/` | SwiftUI, the view models | the domain types, any concrete service |

Worth checking after a change:

```bash
grep -rn "^import SwiftUI" MorseChat/Morse MorseChat/Models MorseChat/Services MorseChat/ViewModels
grep -rn "^import \(UIKit\|AVFoundation\)" MorseChat/ViewModels MorseChat/Views
grep -rn "MorseEngine\|MorseSymbol\|Message(" MorseChat/Views
grep -rn "MorseTransmitter\|MorseKeyer\|ConversationStore" MorseChat/Views
```

All four expect nothing. The last two are the easy ones to break in a `#Preview`,
which is why the posed messages and the live key-pad harness live in
`PreviewSupport.swift` rather than beside the views that use them.

`AppSettings` is the reason the first grep passes. `@AppStorage` would have been the
obvious way to write it and would have put SwiftUI in the model layer; it reads and
writes an injected `UserDefaults` instead, which also means a test gets a store of
its own.

## Domain

`MorseEngine` is a `struct` of static functions with no state:

```swift
static func encode(_ text: String) -> [MorseSymbol]
static func encode(_ prosign: Prosign) -> [MorseSymbol]
static func decode(_ stream: [MorseSymbol]) -> String
```

A `[MorseSymbol]` is the currency of the whole app: the engine produces it, the
transmitter plays it, the keyer produces it, the engine reads it back. One symbol is
one unit of time, which is what makes both directions simple. See
[Morse Code](Morse-Code) for the rules it implements.

The original interleaved the alphabet with `System.Windows` imports, a `MessageBox`
inside the decoder, and a tree of `Possible` nodes mutated during the walk — it could
not have been tested without a UI. Pulling it into something with no dependencies is
most of the value of the port.

## Services

Every dependency on the platform sits behind a protocol with a real implementation
and a double:

| Protocol | Live | Test / preview |
| --- | --- | --- |
| `SignalOutput` | `TorchController`, `ToneGenerator` | `SilentOutput` |
| `MorseTransmitting` | `MorseTransmitter` | `TransmitterSpy` |
| `MorseKeying` | `MorseKeyer` | `KeyerSpy` |
| `ConversationStoring` | `ConversationStore` | `InMemoryConversationStore` |

Two of them take the awkward part as a parameter rather than reaching for it:

```swift
MorseTransmitter(torch: any SignalOutput, tone: any SignalOutput,
                 keepScreenAwake: (Bool) -> Void)
MorseKeyer(tone: any SignalOutput, now: () -> Date = Date.init)
```

`keepScreenAwake` is the only reason the transmitter would have needed UIKit.
`now` is what makes the keyer's timing testable: the tests wind a clock by hand
instead of sleeping, so the whole suite runs in a tenth of a second.

Each protocol also carries `stateChanged: AnyPublisher<Void, Never>`, which the
concrete types implement from their `objectWillChange`. That is how a view model
that owns three services can still be the single object a view watches.

`Composition`, in `MorseChatApp.swift`, is the only place the live ones are built:

```swift
@MainActor
enum Composition {
    static func conversationViewModel(settings: AppSettings) -> ConversationViewModel
}
```

It is a function rather than a container held in the SwiftUI environment, and the
services are passed as initialiser parameters rather than defaults — a default
argument on a `@MainActor` initialiser is evaluated outside the actor, which does
not compile. See [Building and Testing](Building-and-Testing).

## View models

`@MainActor final class … : ObservableObject`. Each exposes display-ready state and
takes intents as method calls. No SwiftUI, which is what makes them assertable.

`ConversationViewModel` owns the screen:

```swift
var messages: [MessageViewModel]     var isTransmitting: Bool
var draft: String                    var isKeyDown: Bool
var canSend: Bool                    var sentSoFar: String
var keyedNotation: String            var showNotation: Bool
var isKeyerDown: Bool                var screenFlashEnabled: Bool

func send()                          func keyDown()
func replay(_ message: MessageViewModel)   func keyUp()
func stop()                          func syncKeyer()
func makeSettingsViewModel() -> SettingsViewModel
```

`makeSettingsViewModel()` is how the sheet gets the same settings, the same store and
the same transmitter without the view knowing what any of them are. `send()` is the
only place a `Message` is created from a draft, and `receive(_:)` — private, called
from the keyer's `onDecoded` — is the only place one is created from the air.

`MessageViewModel` is a plain value: identity, text, notation, timestamp, and
`isMine`. Because it is a value, `MessageBubble` needs no view model to preview.

## Views

Thin. `KeyPadView` and `MessageBubble` take values and callbacks, not objects:

```swift
KeyPadView(notation: String, isKeyDown: Bool, keyDown: () -> Void, keyUp: () -> Void)
MessageBubble(message: MessageViewModel, showNotation: Bool, replay: () -> Void)
```

`ConversationScreen` holds the one `@StateObject` and hands those down. The screen
flash is an overlay over the whole window with `allowsHitTesting(false)`, and the
Stop control is layered **above** it — otherwise a message in progress covers its own
stop button, which is exactly what the first build did.

## Previews

Every view has at least one. They run against `SilentOutput`, so opening a preview
never lights a torch, starts the audio engine, or writes to the app's settings —
`AppSettings(defaults: .previewing())` gives the canvas its own store.

`LiveKeyPadPreview` wires a real `MorseKeyer` to the pad, so the gesture and the live
readout can be tried in the canvas rather than only in the Simulator.
