# CherryPi — notices

CherryPi is custom firmware for the LIVTRA Nexfoot MD400 by Emerald Moon Labs. It is unofficial: it is not
made, endorsed or supported by LIVTRA.

## What CherryPi is built on

**Nexfoot firmware (LIVTRA), Apache-2.0.** CherryPi is a modified version of the Nexfoot application
firmware. Our images start from the stock Nexfoot 1.0.0 firmware and change it; LIVTRA publishes the firmware
source at https://github.com/LIVTRA-Audio/Nexfoot under the Apache License 2.0
([LICENSES/Apache-2.0.txt](LICENSES/Apache-2.0.txt)). Its NOTICE is reproduced in
[LICENSES/LIVTRA-Nexfoot-NOTICE.txt](LICENSES/LIVTRA-Nexfoot-NOTICE.txt); it credits the JieLi AC63
Bluetooth SDK and the JieLi fw-Bootloader (both Apache-2.0).

**What we changed** (Apache-2.0 section 4(b)): CherryPi adds its own code and data in the free flash area
0x3F000..0x47FFF of the image and redirects the stock firmware to it through small patches (about 20 jumps
and call sites, listed in `tools/nexfoot/cfw/cherry_cfw.py` and `cherry.s`). It replaces the user interface
(menu, screens, font, splash, header icons, sequencer, the EDIT button on the main screens), stores its
settings and patterns in the stock preset journal, adds MIDI input handling for recording and the
chord-following generator, and widens the CPU's code range so the new area can run. It does not change the
recovery boot (the first 8 KB) or anything from 0x48000 up. The full history is in
`firmware/nexfoot/CHERRYPI.md`. The images were made from the 1.0.0 binary, not rebuilt from LIVTRA's
1.0.1-community source.

**EML CherryPi Flasher** (`tools/nexfoot/win`):
- embeds the BD19 USB loader `bd19loader.bin` (sha256 faa1b519…df4f), the file shipped in the JieLi AC63
  Bluetooth SDK (https://github.com/Jieli-Tech/fw-AC63_BT_SDK, `cpu/bd19/tools/bd19loader.bin`, Apache-2.0 with
  per-file exceptions) and in jl-uboot-tool;
- talks to the pedal with commands ported from jl-uboot-tool by Andrey Grigoryev (kagaimiq),
  https://github.com/kagaimiq/jl-uboot-tool, MIT licence ([LICENSES/jl-uboot-tool-MIT.txt](LICENSES/jl-uboot-tool-MIT.txt)).

**Web editor** (`web/nexfoot/editor.html`): uses LIVTRA's NanoBridge SysEx protocol (documented in their
repository's `NEXFOOT_SYSEX_API.md`) and embeds the Space Grotesk and Doto fonts (SIL Open Font License 1.1).
Its piano roll follows the design of other editors; its code is our own.

**Virtual Nexfoot** (the editor's Emulator tab, `emulator/` on the CherryPi site; source `web/vpedal`): our own
emulator of the pedal's AC632N chip. Its `rom.js` is the chip's mask ROM rebuilt from `rom.lst` in the JieLi AC63
Bluetooth SDK (https://github.com/Jieli-Tech/fw-AC63_BT_SDK, Apache-2.0). It runs CherryPi M9 (above) and EML
Bricks (our own); both bundles leave out the recovery boot (the first 8 KB).

## Trademarks

LIVTRA, Nexfoot and their logos are trademarks of their respective owners. Emerald Moon Labs is not affiliated
with them; the names are used only to say which pedal CherryPi works with. The Apache License does not grant
trademark rights (section 6).

## No warranty

CherryPi, the flasher and the editor are provided as is, without warranty of any kind (as are the Apache-2.0
and MIT works they build on). Flashing custom firmware is at your own risk.
