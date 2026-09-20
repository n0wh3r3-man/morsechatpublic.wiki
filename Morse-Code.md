# Morse Code

Everything the app knows about Morse comes from
[ITU-R M.1677-1](https://www.itu.int/dms_pubrec/itu-r/rec/m/R-REC-M.1677-1-200910-I!!PDF-E.pdf),
the same document the Windows Phone original cited in a comment at the top of
`MorseEngine.cs`.

## Timing

One dot is the unit. Everything else is a multiple of it:

| | Length |
| --- | --- |
| Dot | 1 unit lit |
| Dash | 3 units lit |
| Between the signals of a letter | 1 unit dark |
| Between letters | 3 units dark |
| Between words | 7 units dark |

The dot length is the one setting that matters, adjustable from 33 ms to 2,000 ms.
Speed is quoted in words per minute against the usual PARIS yardstick, where one
word is 50 units: `wpm = 60000 / (dot × 50)`. So 500 ms is 2.4 wpm, 60 ms is 20 wpm.

## The alphabet

| | | | |
| --- | --- | --- | --- |
| a `·−` | b `−···` | c `−·−·` | d `−··` |
| e `·` | f `··−·` | g `−−·` | h `····` |
| i `··` | j `·−−−` | k `−·−` | l `·−··` |
| m `−−` | n `−·` | o `−−−` | p `·−−·` |
| q `−−·−` | r `·−·` | s `···` | t `−` |
| u `··−` | v `···−` | w `·−−` | x `−··−` |
| y `−·−−` | z `−−··` | é `··−··` | |

| | | | | |
| --- | --- | --- | --- | --- |
| 1 `·−−−−` | 2 `··−−−` | 3 `···−−` | 4 `····−` | 5 `·····` |
| 6 `−····` | 7 `−−···` | 8 `−−−··` | 9 `−−−−·` | 0 `−−−−−` |

| | | | |
| --- | --- | --- | --- |
| . `·−·−·−` | , `−−··−−` | : `−−−···` | ? `··−−··` |
| ' `·−−−−·` | - `−····−` | / `−··−·` | ( `−·−−·` |
| ) `−·−−·−` | " `·−··−·` | = `−···−` | + `·−·−·` |
| @ `·−−·−·` | | | |

## Prosigns

The service signals, sent as one run with no letter gap inside them. They are listed
in **Settings → Prosigns**, and the decoder recognises them:

| Signal | |
| --- | --- |
| Understood | `···−·` |
| Error (eight dots) | `········` |
| Invitation to transmit | `−·−` |
| Wait | `·−···` |
| End of work | `···−·−` |
| Starting signal | `−·−·−` |

A decoded prosign appears in the conversation in brackets — `[UNDERSTOOD]` — so it
cannot be mistaken for the letters it would otherwise read as.

## How a message is encoded

`MorseEngine.encode(_:)` turns text into a stream of `.dot`, `.dash` and `.silence`,
one `.silence` per dark unit. Text is split on whitespace, each word's letters are
looked up, and the gaps above are inserted. Characters that are not in the alphabet
are skipped; runs of whitespace collapse to one word gap.

The stream is deliberately naive — one symbol per unit of silence — because that is
what makes it easy to read back. The transmitter collapses it into on/off intervals
only at the point of playing it.

## How a message is read

`MorseEngine.decode(_:)` walks the stream with a greedy longest-match over a table
of every sequence the app knows: the alphabet with its one-unit internal gaps, the
prosigns, a seven-silence run for a word gap, a three-silence run for a letter gap.
Longest first, so `···−·` reads as `[UNDERSTOOD]` rather than `s` followed by
whatever the rest becomes, and a seven-unit gap is a space rather than two letter
gaps.

Anything matching nothing — a single stray silence, noise from a hesitant hand — is
stepped over one symbol at a time. That is what lets a message keyed unevenly still
come through mostly readable.

The original built a tree of `Possible` nodes for this, one chain per sequence,
walked recursively with a `MessageBox.Show("ambiguois??")` if two branches ever tied.
The table is the same thing with the ambiguity resolved by ordering, and it is small
enough that the linear scan does not matter — a message is a few hundred symbols and
the table has some sixty entries.

## How keying is read

The key pad measures each press and each gap from its timestamps and classifies them
against the dot length:

| Held | |
| --- | --- |
| up to 2 units | dot |
| beyond 2 units | dash |

| Gap | |
| --- | --- |
| up to 2 units | inside a letter (1 silence) |
| up to 5 units | between letters (3 silences) |
| beyond 5 units | between words (7 silences) |
| 8 units | the message is finished and decoded |

The thresholds sit midway between the lengths they separate, which is what makes a
hand that is slightly fast or slightly slow still readable. The original compared
against `unit + 66 ms`, which at 500 ms meant a dash had to be under 566 ms to read
as a dot — heavily biased towards dots.
