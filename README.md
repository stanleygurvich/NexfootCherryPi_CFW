# CherryPi for the Nexfoot MD400 🍒

**Looking for CherryPi? It's here: [stanleygurvich.github.io/NexfootCFW](https://stanleygurvich.github.io/NexfootCFW/)**
(firmware, the Windows flasher, and the web editor, all on one page).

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

**Install (Windows):** download the flasher and firmware from the page, plug the pedal in and switch it on,
press **Back up**, then **Flash over USB** and pick the firmware. Presets and settings stay, and the
flasher saves an undo file first.

## About this repository

This is a fork of [LIVTRA-Audio/Nexfoot](https://github.com/LIVTRA-Audio/Nexfoot), LIVTRA's open-source
Nexfoot firmware. The code here is LIVTRA's, unchanged; only this README is ours. For LIVTRA's own build
and update instructions, see [their README](https://github.com/LIVTRA-Audio/Nexfoot#readme) and the `docs/`
folder.

## Licence and trademarks

LIVTRA's firmware is licensed under the Apache License 2.0 ([LICENSE](LICENSE), [NOTICE](NOTICE)).
CherryPi is a modified version of it; its notices are on the page above.

CherryPi is unofficial: it is not made, endorsed or supported by LIVTRA. LIVTRA and Nexfoot are trademarks
of their respective owners; Emerald Moon Labs is not affiliated with them. Provided as is, without warranty:
flashing custom firmware is at your own risk.
