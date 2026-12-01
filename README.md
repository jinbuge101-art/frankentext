# FrankenText — The Monster Telegraph Office

> Three dead ways to talk, stitched back to life: the Morse telegraph (1844) × the typewriter age × the modern chat box.
>
> A Frankenstein-category entry for the Kiroween 2026 hackathon. One self-contained HTML file. No server, no account, no network — the monster never phones home.

**Live demo:** https://jinbuge101-art.github.io/frankentext/

## What it does

1. **Transmit by Telegraph** — Type a message and send it the 1844 way: the signal lamp flashes, the wire beeps (WebAudio), and the Morse streams onto a paper ticker tape, at an adjustable 8–30 wpm.
2. **The Telegraph Key** — Hold the big brass key (or hold SPACE) and key in Morse yourself: short press = dot, long press = dash, pauses split letters and words. Your keying is decoded live.
3. **Stitch It, Doctor!** — One message, three monster bodies:
   - **Telegram body**: ALL CAPS, periods become STOP, and you are billed at honest 1844 rates (10¢ a word, payable to the graveyard).
   - **Gothic body**: every letter re-stitched in blackletter (𝔣𝔯𝔞𝔫𝔨𝔢𝔫𝔱𝔢𝔵𝔱).
   - **Monster body**: friendly words swapped for fiendish ones (friend → fiend, hello → greetings mortal), then taught to sHoUt and whisper at once.
4. **Decode a Wire** — Paste Morse (dots, dashes, spaces, / between words) and read it back in plain letters.
5. **The Code Chart** — The full A–Z, 0–9 Morse chart; tap any cell to hear it on the wire.

## How to run

Open `index.html` in any browser. That is the whole installation guide. Everything (sound included) is generated locally by vanilla HTML/CSS/JavaScript — zero dependencies, zero build step.

## How it was built (Kiro)

Built spec-first with Kiro:

- `/.kiro/steering/frankentext-project.md` — the steering doc that locks the project rules: single file, offline only, Morse timing per the PARIS standard, no fake "live" claims.
- `/.kiro/specs/monster-telegraph-office/` — requirements, design and task list the implementation was checked against (transmit timing, key debounce windows, decode rules, stitch transforms).

## Files

| File | What |
| --- | --- |
| `index.html` | The whole app |
| `/.kiro/` | Kiro steering + specs used to build it |
| `LICENSE` | MIT |

## License

MIT — see `LICENSE`.
