# Sequential Companion

**[▶ Open the app](https://shoogaze.github.io/sequential-companion/)**  ·  works in the browser, installs to the Home Screen

[Producer Companion](https://github.com/SHOOGAZE/producer-companion) &nbsp;·&nbsp; **Sequential Companion** &nbsp;·&nbsp; [Patch Companion](https://github.com/SHOOGAZE/patch-companion) &nbsp;·&nbsp; [Chord Companion](https://github.com/SHOOGAZE/chord-companion)

A single-file mobile web app that writes step-sequencer patterns for Digitakt 2 and other 16-step grooveboxes, in the Companion look: Braun-notebook monochrome, one orange lamp, IBM Plex type, dot-matrix logo, glass LCD windows.

It does not play sounds from the patterns and it is not a sequencer. It makes a pattern card you read and punch into your own machine. The only sounds are the mechanical key clicks of the interface itself.

<!-- Demo: in the GitHub editor, drag extras/demo.mp4 here; it is uploaded and plays inline. -->

## Features

- **Library**: 164 hand-written presets across 28 genres (Techno, House, DnB, UKG, Hip-Hop, Trap, Electro, Latin, Ambient, Dub, Footwork, Kraut, Breaks, Trance, Synthwave, Afro, Dubstep, Jungle, Drill, Reggaeton, Disco, Gabber, Jersey, Trip-Hop, EBM, Amapiano, IDM, Dancehall), each with BPM, swing and a suggested key
- **Generator**: a seeded pattern engine with per-genre DNA. Density, chaos, trig conditions and parameter locks are sliders; the same seed always gives the same card
- **Variations**: every card comes as A, B and FILL (a snare roll into the next bar) from the same seed
- **Groove info**: micro-timing shift per track, polymeter track lengths (for example a 12-step perc against 16), probability conditions (`75%`, `50%`, `25%`) next to `1:2`, `3:4`, `NEI`, `PRE`, `!FILL`
- **MIDI export**: a 4-bar `.mid` file (A A B FILL), one MIDI channel per track, tempo, swing and micro-timing included. Conditions and parameter locks stay on the card, MIDI cannot carry them
- **Seed codes**: every card has a code like `DT2-CIKM5C`. Paste it on any device to get the same pattern back; −1 / +1 step through neighbours, Mutate nudges the card
- **Track locks**: pin a track (kick, snare, hats...) and it survives Roll and Mutate
- **Pattern card**: 8 tracks × 16 steps with ghost / normal / accent levels, trig conditions and parameter-lock markers, per-track counts and a plain-text version to copy
- **Mood**: on top of any genre, besides Neutral there are **Tight** (clean, no ghosts, straight timing), **Dusty** (lazy swing, ghost notes, late snares), **Broken** (conditions, p-locks, shifted hits), **Hypnotic** (sparse, polymetric track lengths) and **Push** (driving off-beat hats, accented kick). The mood is part of the seed code (`DT2-9HDROE-D`), so a shared code reproduces the same card
- **Library vs. generator**: the library is a shelf of 164 hand-built reference presets (cards are numbered by preset); the generator builds new patterns with a seed code. **Mutate in generator** takes any library preset and bends it into a new, reproducible variation.
- **Share and print**: every card exports as a **PNG picture** (on a phone it opens the system Share sheet, so it goes straight to Telegram, Messages or AirDrop; on a desktop it downloads) and prints as a clean **one-page A4 card**. Variation tabs and folded sections are left out of the print. MIDI and copy-as-text are there too
- **Saved**: keep cards on the device and reload them later
- **Fidget**: triple-tap the logo for a step-pad toy with 16 trig keys, nothing else
- **Installable**: add to the Home Screen and it works offline (PWA)

Interface in RU / EN · light, grey and dark skins · two boot screens (a dot-matrix grid that writes a pattern and folds into the app, and a rarer card printer that prints the card line by line; force one with `?bv=mx` or `?bv=pr`) · generation animations that erase and write the pattern step by step · phone, tablet and desktop layouts.

Keys: `1` `2` `3` switch Library / Generator / Saved, `G` or `Space` generate, `←` `→` step through presets or seeds, `A` `B` `F` variations, `S` save, `E` MIDI, `C` copy, `M` toggle sound.

## Screenshots

<p align="center">
  <img src="screenshots/01-boot-matrix.png" alt="Boot" width="23%">
  <img src="screenshots/03-library.png" alt="Library" width="23%">
  <img src="screenshots/04-generator.png" alt="Generator" width="23%">
  <img src="screenshots/14-mood.png" alt="Mood" width="23%">
</p>
<p align="center"><sub>Boot &nbsp;·&nbsp; Library &nbsp;·&nbsp; Generator &nbsp;·&nbsp; Mood</sub></p>

<p align="center">
  <img src="screenshots/05-variations.png" alt="Variations" width="23%">
  <img src="screenshots/06-groove-midi.png" alt="Groove and MIDI" width="23%">
  <img src="screenshots/07-dark-library.png" alt="Dark skin" width="23%">
  <img src="screenshots/09-fidget.png" alt="Fidget" width="23%">
</p>
<p align="center"><sub>Variations &nbsp;·&nbsp; Groove and MIDI &nbsp;·&nbsp; Dark skin &nbsp;·&nbsp; Fidget</sub></p>

### Share as a picture, print on A4

<p align="center">
  <img src="screenshots/10-share-png.png" alt="Shared PNG" width="44%">
  <img src="screenshots/11-print-a4.png" alt="A4 print" width="30%">
</p>

### Desktop and tablet

<p align="center">
  <img src="screenshots/12-desktop.png" alt="Desktop" width="65%">
  <img src="screenshots/13-tablet.png" alt="Tablet" width="29%">
</p>

## The Companion family

Four single-file apps in one design language. Each answers one question about a track and works on its own.

| App | Question | What it does | Live |
|---|---|---|---|
| [Producer Companion](https://github.com/SHOOGAZE/producer-companion) | What is the track? | genre, tempo and mood → concept, structure, names | [open](https://shoogaze.github.io/producer-companion/) |
| **Sequential Companion** (this one) | What is the beat? | pattern cards for 16-step sequencers | [open](https://shoogaze.github.io/sequential-companion/) |
| [Patch Companion](https://github.com/SHOOGAZE/patch-companion) | What is the sound? | knob-position cards for 50 hardware synths | [open](https://shoogaze.github.io/patch-companion/) |
| [Chord Companion](https://github.com/SHOOGAZE/chord-companion) | What are the chords? | chord and harmony teacher to keep next to a synth | [open](https://shoogaze.github.io/chord-companion/) |

### How they link

Every app has a row at the bottom, `PRODUCER · SEQUENTIAL · PATCH · CHORD`. Following it carries the current choice along:

| From | To Producer | To Sequential | To Patch | To Chord |
|---|---|---|---|---|
| **Producer** | — | genre | mood, sound type | genre, tempo, key, mode |
| **Sequential** | genre, tempo | — | mood, sound type | genre, tempo |
| **Patch** | — | — | — | sound type |
| **Chord** | progression's genre, tempo | progression's genre | mood or sound type | — |

Chord sends this from its Harmony screen (the sound type from the Synthesis lab). A dash means the app simply opens.

## Run

Live build: https://shoogaze.github.io/sequential-companion/

Open `index.html` in a browser. No build step. For GitHub Pages: Settings → Pages → deploy from branch `main`, root.

**Install on iPhone:** open the site in Safari → Share → Add to Home Screen. It then runs full-screen and offline. Keep `manifest.webmanifest`, `sw.js` and the `icons/` folder next to `index.html`.

## License

[MIT](LICENSE) © 2026 Kirill Kinderhart
