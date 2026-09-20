# Porting Notes

The original was a Windows Phone Silverlight app: C# and XAML, about 2,300 lines
across two pages, built in Visual Studio against the Windows Phone Toolkit and
WP7Contrib. Its own about page called it *Keep The Rhythm 0.1*.

This page records what each piece of it became.

## Platform mapping

| Windows Phone | iOS |
| --- | --- |
| Silverlight + XAML | SwiftUI |
| `PhoneApplicationPage` navigation | A sheet for settings; there is only one screen |
| `ApplicationBar` send and settings buttons | A send button in the composer, a toolbar item for settings |
| `Panorama` settings page | `Form` |
| `WatermarkedTextBox` | `TextField` with a prompt |
| `ItemsControl` + `MessageContentPresenter` templates | `ForEach` over `MessageViewModel` |
| `Microsoft.Devices.PhotoCamera.FlashMode` | `AVCaptureDevice` torch |
| `System.Threading.Timer` at 33 ms | Deadline-scheduled `Task.sleep`, and touch timestamps |
| `IsolatedStorageSettings` | `UserDefaults` |
| `.resx` resource files | Swift string literals — the app is English-only |
| `MarketplaceReviewTask`, `EmailComposeTask` | Links on the wiki's [Support](Support) page |
| Nothing | `UIApplication.isIdleTimerDisabled` while sending |

## The three rewrites that mattered

**Decoding.** The original built a tree of `Possible` nodes, one chain per sequence,
and walked it recursively, comparing how far each branch reached. Two branches
reaching equally far raised `MessageBox.Show("ambiguois??")` — a dialog, from inside
the decoder, on a background thread. The port keeps a table of every known sequence
sorted longest-first and takes the first that matches. Same answers, no tie to
resolve, and it can be tested without a window. See [Morse Code](Morse-Code).

**Sending.** `MorseInterprete` ran a `System.Threading.Timer` every dot and counted
units down, and each torch switch hopped to the UI thread and blocked on an
`AutoResetEvent` until it came back. At 33 ms units that is a lot of round trips to
stay in rhythm, and any of them being late made the message late. The port collapses
the stream into on/off intervals and schedules each edge against an absolute
deadline on a `ContinuousClock`, so a slow frame costs that interval and not the
rest of the message.

**Keying.** `MorseReader` polled a boolean every 33 ms and counted how long it had
not changed, which is what the `missing <= (unit + 33 * 2)` comparisons in it are.
The port reads the timestamps of the touches themselves and classifies against the
textbook thresholds. Two dead reckonings became one measurement.

## Things dropped

| Dropped | Why |
| --- | --- |
| `Chat.cs`, an Eliza chatbot | Already dead code in the original: `GetResponse` was commented out of the send path. |
| WP7Contrib `GridUtils`, `StringFormatConverter` | SwiftUI needs neither. |
| The `debug` `TextBlock` over a yellow rectangle | It was the keying surface and the readout at once. Now a key pad with its own readout above it. |
| `PhotoCamera` preview plumbing | The port drives the torch directly; it never opens the camera to capture. |
| `.resx` localisation | The original shipped with English strings only. |

## Things added

| Added | Why |
| --- | --- |
| A tone | The original sent light only. A message you can hear is easier to learn by. |
| A full-screen flash | Useful on a device with no torch, and on the Simulator, where there is none. |
| A saved conversation | The original's messages were gone on relaunch. |
| Tap a message to send it again | The obvious thing to want, and free once messages are values. |
| A prosign reference in Settings | The original knew the service signals but never showed them. |
| Tests and previews | See [Building and Testing](Building-and-Testing). |

## Bugs the port fixes

- **Punctuation was never sent.** `translate` split the text on `{'\n',' ',',','.','-',':',';'}`
  before encoding, so a full stop, comma, colon and hyphen were treated as word
  breaks and dropped — despite all four being in the alphabet a few lines above.
  `hi, bob.` now goes out whole, and there is a test named after it.
- **A dash had to be nearly a dot to read as one.** The reader's threshold was
  `unit + 66 ms`, so at a 500 ms dot anything under 566 ms was a dot and everything
  else a dash. The port splits at two units, midway between the two lengths.
- **The decoder could raise a dialog.** See above.

## Faithful details worth keeping

- The alphabet, the figures, the punctuation and the six prosigns are the original's
  tables, from the same ITU recommendation it cited.
- The spacing rules are quoted in the code where they are applied, as they were in
  `MorseEngine.cs`.
- The dot length is still the one setting, and still adjustable from 33 ms to
  2,000 ms, the range of the original's slider.
- Sending still shows the message going out, dot by dot, as the original wrote it
  into the text box.
- The conversation still opens with a line from the other side — `cq cq de morse k`
  where the original used Eliza's greeting.

## Version

The original's about page read 0.1. The port starts a fresh iOS line at **1.0 (1)**.
