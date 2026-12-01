# Design — Monster Telegraph Office

## Architecture
One self-contained index.html, three layers:
- Data: the MORSE table (letters, digits, basic punctuation) and its
  reverse map; the fraktur maps; the monster word-swap table.
- Wire engine: a WebAudio oscillator (620 Hz sine) gated by a gain node,
  shared by transmission, the manual key and chart playback; a signal lamp
  element mirrors the audio gate. Transmission is an async loop guarded by
  a token so "Cut the wire" cancels cleanly.
- Key decoder: pointer/SPACE press timestamps classify dot vs dash;
  timers (700 ms letter flush, +900 ms word space) assemble letters.

## Timing (PARIS standard)
unit = 1200 / wpm ms. Dot 1 unit on, dash 3 units on, 1 unit off between
symbols, 3 units between letters, 7 units between words.

## Styling
Dark laboratory theme: near-black green panels, volt-green signal colour,
brass bolts in panel corners, dashed "stitched seam" borders, ticker tape
rendered as a cream paper strip in monospace.

## Error handling
Characters with no Morse body are skipped during transmission and reported
by name. Unknown Morse codes decode to a visible replacement character.
Clipboard failures fall back to manual selection with an explanatory note.
