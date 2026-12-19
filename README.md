# Τετράγωνον · Tetragonon

![A game of Tetragonon in play: letters built of squares stacked on a white chart, with the signs they make listed beside it](tetragonon-card.png)

A falling-block game made from ancient Greek musical notation. Every piece is a Greek letter built of squares. Turn it, mirror it, square it, halve it or break it, or give it a stroke, a line below or an octave mark. When its figure is one of the signs in Alypius’ tables, it sounds: sung for the vocal notation, plucked for the instrumental. The signs of the diagram in Aristides Quintilianus 1.7 can be added in the settings, and are piped.

This game is a spin-off of the [Greek Notation Workbench](https://github.com/Skatophagos/ancient-greek-music-notation), taken out to be played on its own. A copy will later go back into the workbench, hidden there like the workbench’s other Easter egg. Look for a small falling block.

## Use

`index.html` is the whole game: one file, with all its data inside. Open it in a browser, or put it on any static host. Nothing is installed.

The text faces (Fira Sans, Fira Mono, GFS Didot) load from Google Fonts when the browser is online; without them the page falls back to the system’s faces. The sounds are made in the browser with the Web Audio API; there are no recordings. Settings and the signs you have found are kept in the browser’s local storage and go nowhere else.

## Keys

| Keys | |
|---|---|
| A S D F | half, broken (a stroke missing), square, double |
| Z X C V | mirror, line below, stroke, octave mark |
| ↑, W | turn anticlockwise, turn back |
| ← → ↓, Enter | move, drop |
| Space | hold the letter for later |
| P | pause |

The changes are under the left hand, the moves under the right, and the space bar between them. Every key can be changed under Settings (≡). On a touch screen, drag across the chart to move the piece and tap the chart to turn it.

## Settings

- Which notations are in play: vocal, instrumental, Aristides’ (off at first).
- Which notation sounds when one figure is a sign in more than one.
- For Aristides’ diagram, where one figure stands at several numerals: the upper row, the lower row, or all.
- Genus: enharmonic, chromatic or diatonic, for the second and third sign of each triplet.
- Pitch: Hypolydian natural (Ϲ = a, the usual transcription) or Lydian natural, a fourth lower.
- The pause after a piece that sounds, the size of the chart, and Greek names for the changes.

## Data

- Names, shape codes, strokes and grid values of the signs come from the catalogue of the Greek Notation Workbench (version of 2 December 2026).
- 132 of Alypius’ 140 signs can be built; the other eight need a change that has no key here.
- Aristides’ diagram has 68 signs at 34 numerals, as the workbench catalogues them after Barker’s print; 50 can be built. Numeral n sounds n quarter-tones above A, on Winnington-Ingram’s assumption of a double octave A–a–a′.

The help page (?) of the game says more about each of these.

Version of 18 December 2026.
