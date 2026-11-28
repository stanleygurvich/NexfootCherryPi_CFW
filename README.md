# 🍒 CherryPi Custom Firmware for the Nexfoot MD400

**By [Emerald Moon Labs](https://stanleygurvich.com)**

**Looking for CherryPi? It's here: [stanleygurvich.github.io/NexfootCFW](https://stanleygurvich.github.io/NexfootCFW/)**
(firmware, the Windows flasher, and the web editor, all on one page).

<p align="center"><img src="cherrypi/splash.png" width="420" alt="The CherryPi start-up screen on the Nexfoot"></p>

CherryPi is custom firmware for the LIVTRA Nexfoot MD400 by Emerald Moon Labs. It keeps everything the stock
firmware does (USB and Bluetooth MIDI, STOMP and MIDI modes, your presets) and adds:

- **A real menu on POWER:** presets, modes, sequencer, setup, Bluetooth, USB-A MIDI passthrough.
- **A 64-step sequencer** with a piano roll on the pedal's screen and 8 pattern slots saved on the pedal:
  accent, ratchet, chance, tie, swing, transpose.
- **A bassline generator:** key, scale, 6 styles, density, and **KEY = IN** to follow the chord you hold
  on a keyboard.
- **Recording** live or step by step from a USB-A keyboard, your DAW over USB-C, or Bluetooth.
- **MIDI clock** in and out, tap tempo, beat LEDs.
- **A web editor** for presets and patterns (Chrome or Edge, USB or Bluetooth).
- A cleaner look: CherryPi font, splash, Bluetooth icon and battery percentage.

## How to use

![The Nexfoot's knobs, EDIT and POWER, and what they do on the home screen, in the menu and in the sequencer](cherrypi/how-to-use.png)

**The sequencer** (menu → PLAY → STEP SEQ). Click a knob to open its page; click it again for the page's
action. The top of the screen always shows what each knob turns.

| Page | A | B | C | D | Click again |
|---|---|---|---|---|---|
| **A · STEP** | step | velocity | note | length, TIE | gate on / off |
| **B · PATTERN** | end | transpose | swing | BPM | copy these 16 steps to the next 16 |
| **C · FEEL** | step | chance | ratchet ×1–4 | accent | hear the step |
| **D · GEN** | key (or IN) | scale | style | density | new dice |

**Hold knob A** for SHIFT: **MIDI** (channels, chord hold, chord change), **SLOTS** (load / save / clear),
**REC** (quantise, overdub / replace), **CLOCK** (clock in / out, play from, beat LEDs; click: tap tempo).
**EDIT:** tap = play / stop, hold = record.

## Screens

| | |
|:-:|:-:|
| <img src="cherrypi/home.png" width="380" alt="STOMP home"><br>STOMP home: what each knob sends | <img src="cherrypi/menu.png" width="380" alt="The CherryPi menu"><br>The menu on POWER |
| <img src="cherrypi/seq-step.png" width="380" alt="Sequencer STEP page"><br>STEP: edit a step | <img src="cherrypi/seq-feel.png" width="380" alt="Sequencer FEEL page"><br>FEEL: chance, ratchet, accent |
| <img src="cherrypi/seq-pattern.png" width="380" alt="Sequencer PATTERN page"><br>PATTERN: length, transpose, swing, BPM | <img src="cherrypi/seq-gen-chord.png" width="380" alt="GEN following a chord"><br>GEN with KEY = IN: following a held A minor chord |
| <img src="cherrypi/seq-shift-clock.png" width="380" alt="SHIFT CLOCK page"><br>SHIFT → CLOCK: clock in / out, beat LEDs | <img src="cherrypi/splash.png" width="380" alt="Start-up screen"><br>Start-up |

*Screens rendered by our emulator from the real firmware.*

## Install (Windows)

<img src="cherrypi/flasher.png" width="460" align="right" alt="EML CherryPi Flasher">

1. Download **EML CherryPi Flasher** and the firmware from [the page](https://stanleygurvich.github.io/NexfootCFW/).
2. Run the flasher, plug the pedal in by USB and switch it on.
3. Press **Back up** first (keep that file private: it holds your pedal's Bluetooth keys and presets).
4. Press **Flash over USB** and pick the firmware. Switch the pedal off and on.

Your presets and settings stay. Before writing, the flasher saves an undo file: flash it to go back.
Flash over USB didn't switch the pedal? Switch it off, then hold **POWER** for 3 seconds with the USB
cable in, and use **Manual flash**.

<br clear="right">

## Web editor

<img src="cherrypi/editor.jpg" alt="The CherryPi web editor's piano roll">

Presets for MIDI and STOMP mode, the sequencer as a piano roll (velocity lane, undo, import / export, back
up all 8 slots), and CherryPi's settings. Chrome or Edge, over USB or Bluetooth, or try it with **Demo**.

## About this repository

This is a fork of [LIVTRA-Audio/Nexfoot](https://github.com/LIVTRA-Audio/Nexfoot), LIVTRA's open-source
Nexfoot firmware. The code here is LIVTRA's, unchanged; only this README and the `cherrypi/` pictures are
ours. For LIVTRA's own build and update instructions, see
[their README](https://github.com/LIVTRA-Audio/Nexfoot#readme) and the `docs/` folder.

## Licence and trademarks

LIVTRA's firmware is licensed under the Apache License 2.0 ([LICENSE](LICENSE), [NOTICE](NOTICE)).
CherryPi is a modified version of it; its notices are on the page above.

CherryPi is unofficial: it is not made, endorsed or supported by LIVTRA. LIVTRA and Nexfoot are trademarks
of their respective owners; [Emerald Moon Labs](https://stanleygurvich.com) is not affiliated with them.
Provided as is, without warranty: flashing custom firmware is at your own risk.
