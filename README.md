# 🍒 CherryPi Custom Firmware for the Nexfoot MD400

<h2 align="center"><a href="https://stanleygurvich.github.io/NexfootCFW/">👉 Get it here</a></h2>
<p align="center">firmware · Windows flasher · web editor that <b>works over Bluetooth</b></p>
<h3 align="center"><a href="https://stanleygurvich.github.io/NexfootCFW/#emulator">🎛️ Try it in your browser</a>: no pedal needed</h3>
<p align="center">By <a href="https://stanleygurvich.com"><b>Emerald Moon Labs</b></a> · <a href="https://stanleygurvich.github.io/NexfootCFW/landing.html">CherryPi home page</a></p>

<p align="center"><img src="cherrypi/splash.png" width="420" alt="The CherryPi start-up screen on the Nexfoot"></p>

CherryPi is free custom firmware for the **LIVTRA Nexfoot MD400** MIDI foot controller. It keeps everything the stock firmware does
(USB and Bluetooth MIDI, STOMP and MIDI modes, your presets) and adds:

- **A real menu on POWER:** presets, modes, sequencer, setup, Bluetooth, USB-A MIDI passthrough.
- **A 64-step sequencer** with a piano roll on the pedal's screen and 8 pattern slots saved on the pedal:
  accent, ratchet, chance, tie, swing, transpose.
- **A bassline generator:** key, scale, 6 styles, density, and **KEY = IN** to follow the chord you hold
  on a keyboard.
- **Recording** live or step by step from a USB-A keyboard, your DAW over USB-C, or Bluetooth.
- **MIDI clock** in and out, tap tempo, beat LEDs.
- **A web editor that works over Bluetooth** (or USB) for presets and patterns, in Chrome or Edge.
- A cleaner look: CherryPi font, splash, Bluetooth icon and battery percentage.

## Try it in your browser

No pedal yet, or not ready to flash? [**Open the emulator**](https://stanleygurvich.github.io/NexfootCFW/#emulator) (the Emulator tab in the editor):
a virtual Nexfoot runs the real CherryPi M9 firmware in your browser. Turn the knobs with the mouse wheel or
by dragging, click them to press, and use EDIT and POWER. **Learn** lets you put the knobs and buttons on your
own keys or on a MIDI controller, and **MIDI in** plays a keyboard or your DAW's clock into CherryPi
(recording, KEY = IN, clock in) as if over USB-C. MIDI out and Bluetooth are not emulated yet.

<img src="cherrypi/emulator.png" alt="The Virtual Nexfoot running CherryPi">

## Screens

| | |
|:-:|:-:|
| <img src="cherrypi/home.png" width="380" alt="STOMP home"><br>STOMP home: what each knob sends | <img src="cherrypi/menu.png" width="380" alt="The CherryPi menu"><br>The menu on POWER |
| <img src="cherrypi/seq-step.png" width="380" alt="Sequencer STEP page"><br>STEP: edit a step | <img src="cherrypi/seq-feel.png" width="380" alt="Sequencer FEEL page"><br>FEEL: chance, ratchet, accent |
| <img src="cherrypi/seq-pattern.png" width="380" alt="Sequencer PATTERN page"><br>PATTERN: length, transpose, swing, BPM | <img src="cherrypi/seq-gen-chord.png" width="380" alt="GEN following a chord"><br>GEN with KEY = IN: following a held A minor chord |
| <img src="cherrypi/seq-shift-clock.png" width="380" alt="SHIFT CLOCK page"><br>SHIFT → CLOCK: clock in / out, beat LEDs | <img src="cherrypi/splash.png" width="380" alt="Start-up screen"><br>Start-up |

*Screens rendered by our emulator from the real firmware.*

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

## Install (Windows)

<img src="cherrypi/flasher.png" width="460" align="right" alt="EML CherryPi Flasher">

1. Download the firmware [**EMLCherryPi-m9.jlisd**](downloads/EMLCherryPi-m9.jlisd) and the
   [**EML CherryPi Flasher**](downloads/EMLCherrypiFlasher.exe) (both also on [the CherryPi page](https://stanleygurvich.github.io/NexfootCFW/)).
2. Run the flasher, plug the pedal in by USB and switch it on.
3. Press **Back up** first (keep that file private: it holds your pedal's Bluetooth keys and presets).
4. Press **Flash over USB** and pick the firmware. Switch the pedal off and on.

Your presets and settings stay. Before writing, the flasher saves an undo file: flash it to go back.
Flash over USB didn't switch the pedal? Switch it off, then hold **POWER** for 3 seconds with the USB
cable in, and use **Manual flash**.

<br clear="right">

## Web editor

**The editor works over Bluetooth:** no cable needed. Open [the CherryPi page](https://stanleygurvich.github.io/NexfootCFW/)
in Chrome or Edge (desktop or Android), press **Bluetooth** and pick the pedal. USB works too, and **Demo**
lets you try everything without a pedal.

<img src="cherrypi/editor-connect.jpg" alt="The editor's connect screen with a 3D Nexfoot">

**Download** has its own tab: the firmware and the EML CherryPi Flasher, one click each.

<img src="cherrypi/editor-download.jpg" alt="The editor's Download tab">

**Presets:** all 20 MIDI-mode presets and the pedal-mode banks, each knob's turn and press messages, channels,
ranges and the expression pedal.

<img src="cherrypi/editor-presets.jpg" alt="Editing a preset's four knobs and the expression pedal">

**Sequencer:** the pattern as a piano roll. Double-click to add a note, drag to move it, drag its right edge for
the length; a velocity lane, undo, copy / paste, and the whole 64 steps.

<img src="cherrypi/editor-sequencer.jpg" alt="The sequencer's piano roll">

Below the roll: pattern length and tempo, the same generator as the pedal (key, scale, style, density, new dice),
the pedal's 8 pattern slots, and files: export / import a pattern, back up and restore all 8 slots.

<img src="cherrypi/editor-sequencer-tools.jpg" alt="Pattern, generator, slots and files">

**CherryPi settings:** USB-A MIDI passthrough in / out, Bluetooth, and what your pedal runs.

<img src="cherrypi/editor-cherrypi.jpg" alt="CherryPi settings in the editor">

## About this repository

CherryPi's release files and this README:

| | |
|---|---|
| [`downloads/EMLCherryPi-m9.jlisd`](downloads/EMLCherryPi-m9.jlisd) | CherryPi M9 firmware |
| [`downloads/EMLCherrypiFlasher.exe`](downloads/EMLCherrypiFlasher.exe) | EML CherryPi Flasher (Windows, nothing to install) |
| [`NOTICE.md`](NOTICE.md), [`LICENSES/`](LICENSES) | notices and licences |
| `cherrypi/` | the pictures in this README |
| [the emulator](https://stanleygurvich.github.io/NexfootCFW/#emulator) | runs in the editor; its files are on the CherryPi site (`emulator/`) |

LIVTRA's own firmware source is at [LIVTRA-Audio/Nexfoot](https://github.com/LIVTRA-Audio/Nexfoot).

## Licence and trademarks

CherryPi is a modified version of LIVTRA's Nexfoot firmware, which LIVTRA publishes under the Apache License 2.0
([LICENSES/Apache-2.0.txt](LICENSES/Apache-2.0.txt), LIVTRA's NOTICE in [LICENSES/LIVTRA-Nexfoot-NOTICE.txt](LICENSES/LIVTRA-Nexfoot-NOTICE.txt)).
What else is in it and under which licence: [NOTICE.md](NOTICE.md).

CherryPi is unofficial: it is not made, endorsed or supported by LIVTRA. LIVTRA and Nexfoot are trademarks
of their respective owners; [Emerald Moon Labs](https://stanleygurvich.com) is not affiliated with them.
Provided as is, without warranty: flashing custom firmware is at your own risk.
