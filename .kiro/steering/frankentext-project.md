# FrankenText — Project Steering

## What this project is
FrankenText: The Monster Telegraph Office stitches three dead communication
technologies — the Morse telegraph (1844), the typewriter-era telegram, and
the modern chat box — into one playful single-page app. Built for the
Kiroween 2026 hackathon, Frankenstein category.

## Hard rules (never violate)
- One self-contained index.html: vanilla HTML/CSS/JavaScript, zero runtime
  dependencies, zero build step, no backend, no accounts, no network calls.
  Sound is synthesized locally with WebAudio.
- Morse timing follows the PARIS standard: unit = 1200 / wpm ms; dot 1 unit,
  dash 3 units, 1 unit between symbols, 3 between letters, 7 between words.
- The telegraph key decodes by timing: press < 250 ms = dot, otherwise dash;
  700 ms pause ends a letter, a further 900 ms pause adds a word space.
- Never claim anything is "live" or connected. All transformations are
  local, deterministic and shown to the user as they happen.
- Stitch transforms must be honest text transforms (case, STOP substitution,
  blackletter mapping, a published word-swap table) — no hidden rewriting.

## Conventions
- English UI (hackathon judges), playful gothic-lab styling, dashed
  "stitched seam" borders and brass-bolt details.
- Every feature must work with mouse, touch and keyboard where sensible
  (SPACE is the telegraph key).
- Any claim in the README must be verifiable from index.html itself.
