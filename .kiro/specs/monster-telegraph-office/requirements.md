# Requirements — Monster Telegraph Office

## Introduction
A Frankenstein stitch of three dead communication technologies — Morse
telegraph (1844), typewriter-era telegram style, and the modern chat box —
as a fictional, offline, single-file web app for Kiroween 2026.

## Requirements

### 1. Telegraph transmission
The app SHALL convert a typed message (A–Z, 0–9, basic punctuation) to
International Morse and transmit it with a flashing signal lamp, WebAudio
beeps and a live ticker-tape readout, at an adjustable 8–30 wpm following
PARIS timing (dot 1, dash 3, letter gap 3, word gap 7 units). Transmission
SHALL be stoppable ("Cut the wire") and SHALL report sent/skipped counts.

### 2. Manual telegraph key
The app SHALL provide a hold-to-key button (pointer and SPACE key) that
classifies presses by duration (< 250 ms = dot, otherwise dash), groups
symbols into letters after a 700 ms pause, inserts word spaces after a
further 900 ms pause, and decodes the result live.

### 3. Stitch transforms
The app SHALL offer three one-click transforms of the message:
(a) Telegram body — uppercase, periods become STOP, word count with an
1844 price gag; (b) Gothic body — blackletter (fraktur) letter mapping;
(c) Monster body — a published friendly-to-fiendish word-swap table plus
alternating case. A copy button SHALL copy the current creature.

### 4. Morse decoding
The app SHALL decode pasted Morse (letters separated by spaces, words by
"/") back to text, marking unknown codes visibly.

### 5. Code chart
The app SHALL render the full A–Z and 0–9 Morse chart, and tapping a cell
SHALL play that character on the wire (lamp + sound).

### 6. Portability and honesty
The app SHALL run by opening index.html, with zero dependencies and no
network requests, and SHALL state plainly that it runs fully offline.
