# AI Agent Status Desk Display

![managents desk display: a 4 inch touch screen in its printed stand showing AI agent status](images/cover.jpg)

A 4 inch touch screen on your desk that shows what your AI coding agents are doing: one card per open session, green while it works, yellow when it waits for you, red on an error and dark when idle, with a bar for how full the context window is. It works with Claude Code, OpenCode, Codex CLI and ZCode. A small helper program on your Mac or Linux computer sends only short status lines over USB; the display has no Wi-Fi and nothing goes over the network.

Remix of [managents](https://github.com/tonylook/managents) by Antonio Alvino (tonylook), updated/refurbished for modern use. Print files unchanged.

## Install and build guide

Files of the original project that this guide mentions (firmware, helper, enclosure sources, docs) are in `source/upstream/` of this repository, under the same folder names; the print files are in `print-files/`.

### What you are building

A 4 inch touch screen on a 45 degree desk stand that shows what your AI coding agents are doing: one card per open session, coloured by state (working, waiting for you, error, idle). It works with Claude Code, OpenCode, Codex CLI and ZCode. A small helper program on your computer reads the agents' local session state and sends only short status lines over USB. The display has no Wi-Fi and no settings, and nothing goes over the network.

The parts to buy are in the Bill of Material PDF. You also need a 3D printer (or a print service), a Phillips or Torx screwdriver that fits your screws, and a Mac or Linux computer.

### 1. Get the right display

The firmware and the stand are made for one board: the **LCDWiki 4.0 inch ESP32-32E display, model E32R40T**. Before you order, check that the listing says:

- **4.0 inch**, **480 x 320** (or 320 x 480), **ST7796**, **resistive touch**, **ESP32-32E** (ESP32-WROOM-32E);
- ideally the model name **E32R40T**. The R stands for the touch version. The E32N40T has no touch and is untested;
- photos that show a portrait board with the USB-C port in the middle of the bottom edge and the ESP32 antenna at the top, like the vendor page https://www.lcdwiki.com/4.0inch_ESP32-32E_Display.

The 2.8 and 3.5 inch ESP32 displays sold next to it have different pins and will not work. A listing that bundles a speaker, cable or battery is fine: only the board is needed.

### 2. Install the helper and flash the display (do this first)

The helper runs on your computer. The display firmware is built into the helper, so you only install one thing.

**macOS and Linux:**

```sh
curl -fsSL https://github.com/tonylook/managents/releases/latest/download/install.sh | sh
```

The installer downloads the helper for your system, checks its SHA-256, puts it in `~/.local/bin/managents` and installs a user service that starts at login. It needs no `sudo`. If `~/.local/bin` is not on your `PATH`, the installer tells you how to add it.

Check it:

```sh
managents version
managents service status
```

**Linux:** your user must be in the `dialout` group (or `uucp` on some distributions) to open the serial port. Add it and log in again.

**Windows:** only an untested binary is offered (`managents_windows_amd64.zip` on the release page), without a service. Start `managents.exe run` yourself and install the CH340 driver if the display is not found.

**Flash the display.** Plug the bare board into the computer with a USB-C **data** cable (many cheap cables only charge) and run:

```sh
managents flash
```

It takes about 13 seconds, checks the result against the chip's checksum and restarts the service. It overwrites whatever firmware the board shipped with. With several boards connected, list them with `managents devices` and choose one with `--port`.

Within a couple of seconds every open agent session appears as a card. Leave the board connected and check that the screen works before you build it into the stand.

### 3. Print the stand

Choose one version. Both use the same bezel, screws and feet.

| Version | Files | Filament / time (upstream, Cura) |
|---|---|---|
| Wedge | `managents-body.stl` + `managents-bezel.stl` | body about 72 g, about 6 h |
| Light case | `managents-tray.stl` + `managents-stand.stl` + `managents-bezel.stl` | tray 23 g + stand 10 g, about 3 h |

Upstream settings: PLA or PETG, 0.2 mm layers, 4 walls, 15 % infill, no supports. Print every part as exported: the body and the stand standing on their base, the bezel face down, the tray on its back. A textured PEI sheet gives the bezel a matte front.

The wedge is 120 x 88 x 57 mm plus the 6 mm bezel; the light case is 120 x 88 x 54 mm plus the bezel.

### 4. Assemble

1. **Board in.** Drop the board into the body (or the tray), screen up, with the USB-C port towards the side opening.
2. **Bezel and screws.** Put the bezel on and drive the four **ST2.9 x 9.5 mm** pan head self-tapping screws into the corner pilot holes. They cut their own thread in the plastic. Work in two passes, a little at a time across the diagonals, and **stop as soon as the screw head touches the bezel**: the printed thread strips if you keep turning. The bezel presses only on the board's mounting pads, not on the glass, so the touch panel stays free. If a screw bites too hard, run a 2.5 mm drill bit through the pilot hole by hand first. A thread-forming 3.0 x 10 mm pan head screw for plastic also works.
3. **Feet.** Stick the four 10 mm rubber feet (at least 2 mm thick) into the recesses under the base. They are needed: without them a tap on the screen slides the stand across the desk.
4. **Light case only.** Stick the feet under the stand's corners, then set the tray into the stand: the side frames slide into the two grooves on the back of the tray and its lower edge rests on the front pads. Carry the display by the stand; lifting the tray lifts it out.

The BOOT and RESET buttons and the microSD slot end up inside the case. You never need them: the USB bridge handles reset and flashing.

### 5. Cable and placement

The side opening fits USB-C plugs with an overmold up to about 13 x 8.5 mm. A right-angle plug keeps the cable flat on the desk.

The panel is a TN type and looks best from its left in this orientation, so place the display to the right of your line of sight.

### 6. Using it

| Card | Meaning |
|---|---|
| WORKING (green) | the agent is running a turn |
| WAITING (yellow) | it needs you: a permission prompt, a question or a finished turn |
| ERROR (red) | the last turn ended in an API or model error; blinks for the first minute |
| IDLE (dark) | open but untouched for more than 2 hours |

Each card shows the agent's logo, the folder name, how long it has been in that state, and a bar along the bottom for how full the context window is. Nine cards fit on a page: **tap anywhere** to turn the page; it goes back to page 1 after 30 seconds. When every agent has been idle (or there are none) for five minutes the backlight dims; a tap wakes it.

Status screens: **Connecting** right after power-up, **Setup needed** with a QR code when the helper has not been heard from for 15 seconds, and **Reconnecting** when the helper stops talking (usually the computer went to sleep).

The board's RGB LED sits on the back of the board, so it only glows through the back grille. Do not count on it as an indicator.

### 7. Upgrade and uninstall

- **Upgrade:** run the install one-liner again. If `managents devices` or the log says the display firmware is out of date, run `managents flash`.
- **Uninstall:** `managents service uninstall`, then delete `~/.local/bin/managents`.

### 8. Troubleshooting

Start with `managents service status` (is the helper running, plus its latest log lines) and `managents status` (the sessions it detects right now). The log is `~/Library/Logs/managents.log` on macOS and `journalctl --user -u managents` on Linux.

| Symptom | Fix |
|---|---|
| Setup needed (QR code) | The helper is not installed or not running: install it, or `managents service start`. |
| Connecting for a long time, then Setup needed | Use a USB-C data cable; try another port. |
| Reconnecting | Wake the computer; if it is awake, check `managents service status`. |
| `managents devices` lists nothing | Another cable or port; on Windows the CH340 driver; on Linux the `dialout` group. |
| "not a managents display (new board? run: managents flash)" | Run `managents flash`. |
| "in use by another program" | Normal while the service runs. Stop it (`managents service stop`) only if you need the port yourself, and start it again afterwards. |
| No agents open | `managents status` is empty: check that the agent's local session folder exists (see the upstream troubleshooting page). |
| A name shows `?` | The display fonts are ASCII-only; accents are dropped and other characters show `?`. |
| macOS service will not start | System Settings > General > Login Items & Extensions: allow managents in the background, then `managents service start`. Do not install the binary in Desktop, Documents or Downloads. |
| Flash fails | Data cable, nothing else holding the port, try `--baud 115200`, pick the board with `--port`. |

## Bill of Material and build guide (PDF)

- **Bill of Material (web page):** [open in the browser](https://toolknox.github.io/hawkridge-managents-ai-agent-desk-display/bill-of-material.html) - click straight through to each part.
- More Hawkridge builds: [browse every project with its parts list](https://toolknox.github.io/?utm_source=github&utm_medium=readme&utm_campaign=managents-ai-agent-desk-display)
- [Bill of Material (PDF)](docs/AI%20Agent%20Status%20Desk%20Display%20-%20remix%20of%20managents%20-%20Bill%20of%20Material.pdf) - every part to buy, with shop links.
- [Build Guide (PDF)](docs/AI%20Agent%20Status%20Desk%20Display%20-%20remix%20of%20managents%20-%20Build%20Guide.pdf)

## Repository contents

- `print-files/` - the body, bezel, tray and stand (STL), unchanged from the original.
- `source/upstream/` - the original managents repository at commit `cbe570a2`: the display firmware under `firmware/`, the helper under `helper/`, the protocol under `protocol/`, the enclosure (OpenSCAD and STL) under `enclosure/`, documentation under `docs/`, the installer, README, `THIRD_PARTY_NOTICES.md` and the MIT `LICENSE`.
- `docs/` - this build guide as Markdown and PDF, the Bill of Material PDF, and the upstream file manifest with hashes.
- `images/` - cover image.

## Credits and license

Original design, files and photos: Antonio Alvino (tonylook), managents - https://github.com/tonylook/managents (commit `cbe570a2`).

Based on managents by Antonio Alvino (https://github.com/tonylook/managents), released under the MIT License (Copyright (c) 2026 Antonio Alvino). This guide is new text written for this remix; the print files are unchanged. The original author is not affiliated with this remix and does not endorse it. Claude and Claude Code are trademarks of Anthropic, Codex is a trademark of OpenAI and OpenCode belongs to its authors; they are named only to say which tools the display works with.

Licensed under the MIT License - see `LICENSE` (the upstream licence text, (c) 2026 Antonio Alvino, also kept at `source/upstream/LICENSE`). Third-party components keep their own licences, listed in `source/upstream/THIRD_PARTY_NOTICES.md`. Claude and Claude Code are trademarks of Anthropic, Codex of OpenAI; they are named only to say which tools the display shows.

Changes in this repository: a new build guide and Bill of Material, and the print files collected in `print-files/`. The firmware, helper and enclosure files are unchanged.
