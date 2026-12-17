
# Digitribe · Electribe 2 REBORN
<img width="528" height="272" alt="2" src="https://github.com/user-attachments/assets/bb93d5d3-4137-4322-bb0d-a8ec7799b35c" />
<img width="528" height="272" alt="1" src="https://github.com/user-attachments/assets/acb46142-69c2-495c-9a1f-6176a709180d" />

**Publisher: Sk0ll0 Tek** · Firmware 91r2 · Studio 2.5 · 91r2 rev3 · Experimental

**BUONASSSSEEEEEEEEEEEEEEEEERAAAA** 

# NONE OF THIS COULD HAVE BEEN DONE WITHOUT BANGCORRUPT BREAKING THE CHAINS OF THE ELECTRIBE IN THE FIRST PLACE, NEVER FORGET THIS

Digitribe is alternative firmware for the KORG Electribe 2 Sampler (E2S) and Electribe 2 Synth (e2). Digitribe Studio is its desktop companion. It sets up the E2S, edits sounds, maps ten-hit kits, backs up projects and reads diagnostics. Studio never writes the E2S internal flash.
<img width="5120" height="3840" alt="IMG260514-172551-000014F" src="https://github.com/user-attachments/assets/6c89c8d5-2333-476c-b758-acfbf3c03b43" />
## Download Studio 2.5 · 91r2 rev3

**Get it from [Releases](https://github.com/sk0ll0-dot/Digitribe-Electribe-2-REBORN/releases/latest)**, or use the links below.

[Windows x64](Digitribe-Studio-2.5-91r2-rev3-Windows.zip) · [Linux x64](Digitribe-Studio-2.5-91r2-rev3-Linux.zip) · [Mac Intel and Apple silicon](Digitribe-Studio-2.5-91r2-rev3-macOS.zip) · [Release guide (PDF)](Manual-91r2-rev3.pdf) · [Full Studio manual (PDF)](Manual.pdf) · [SHA-256](SHA256SUMS-91r2-rev3.txt)

1. Extract the whole ZIP.
2. Start the app:
   * **Windows:** `Digitribe.exe`. SmartScreen may warn: More info → Run anyway.
   * **macOS:** `Digitribe.app`. The first time, right-click → Open.
   * **Linux:** `./Digitribe`.
3. Studio opens in Chrome, Edge or Chromium. Allow MIDI with SysEx when asked.

Studio opens on **Start here**. Pick what you want to do; every tab lists its steps in order.

| What your E2S shows at power-on, no card inside | Use in Studio |
| --- | --- |
| KORG logo, normal sampler or synth (stock) | **Dual boot** once, choosing Sampler or Synth. Bring your own `hacktribe-2.patch` from the Hacktribe repository and the E2S 2.02 system update from KORG. |
| Hacktribe screen | **Dual boot** for a permanent install, or **USB boot** to try Digitribe with no card |
| Digitribe starts when the card is in | **Update** for new builds; Samples, Kit, Engine and Projects for music |

### New in 91r2 rev3

* **Electribe 2 Synth (e2).** The Dual boot tab now makes the dual boot for the e2 synth too: choose *Electribe 2 Synth* in step 1. The firmware is byte-for-byte the sampler dual boot with Hacktribe's synth header (sha256 `c61aacc5…`). USB boot and DIN boot accept the synth identity. **Simulation-tested only.** No e2 synth was available.
* **Five languages.** English, Italiano, Español, Français and Deutsch, from the menu at the top of Studio. The first time, Studio follows your computer's language.

### New in 91r2 rev2

* **Clearer menu.** A Start page, and ten tabs in four groups: Start · Set up the E2S · Make music · Keep it running.
* **Dual boot.** Makes the dual-boot SYSTEM.VSB from your own stock KORG 2.02 or Hacktribe 2 file. Studio checks it by SHA-256. The result is always `40c0b6c6…`. Your E2S's own system update installs it.
* **USB boot.** Starts Digitribe 91r2 over one USB cable, with no SD card and nothing installed. Switching off returns to Hacktribe. DIN boot with a card is under Advanced.
* **Firmware 91r2.** Build 91 plus USB-boot support. It behaves like 91r1 when started from the card.
* **Report a bug** box in Studio, and the soundtrack is back.

### Status

| Item | Evidence |
| --- | --- |
| Dual-boot output, sha `40c0b6c6` | Tested in simulation. The same hook runs on the developer's E2S. |
| USB boot protocol, stage and 91r2 app path | Tested against a simulated E2S and an ARM emulator |
| Linux app | Run, and the full page test passed through it |
| Windows and macOS apps | Cross-compiled. Not run natively. Unsigned / unnotarized. |
| e2 synth dual boot and USB boot | Simulation only: Hacktribe's published synth hash reproduced, hook emulation on the synth image, page tests |
| **USB boot on real hardware, any e2 synth use** | **Untested** |

#### Safety checks before release (rev3)

Run on the exact files in this repository, including the Linux app taken from its ZIP:

| Check | Result |
| --- | --- |
| Boot hook on the sampler image: reaches Digitribe; with no card, no file, a bad trailer or a bad CRC it boots plain Hacktribe | 24/24 pass |
| Boot hook on the synth image (same cases) | 24/24 pass |
| Synth file = Hacktribe synth body + the hook, nothing else changed; checksum valid | 8/8 pass |
| Studio refuses unknown files and unknown devices; restore backup matches the original | pass |
| Full Studio test through the released Linux app | 73/73 pass |
| All 5 languages switch and return to English exactly | pass |
| SHA-256 of every download | 8/8 OK |

Studio never writes the internal flash. The KORG updater writes the file you make. Keep the restore backup Studio gives you.

No KORG firmware, no SYSTEM.VSB and no Hacktribe patch is included. Manufacturer files are available only from [KORG Support](https://www.korg.com/us/support/download/).

## SD card kit

[Digitribe 91r2 SD kit](Digitribe91r2-SD-kit-rev2.zip) is a blank card layout with Digitribe 91r2, the boot selector and the embedded Pulse 10 kit. It is for an E2S with the dual boot installed. Read START.txt first, and copy the contents of SD-ROOT to an empty spare FAT32 card. With no card, Studio's USB boot starts the same 91r2 over USB.

## Source

* [Digitribe Studio 2.5 · 91r2 rev3 source](Digitribe-Studio-91r2-rev3-source.zip): the Studio page, desktop wrapper, USB-boot stage and dual-boot hook
* [Digitribe 91r2 firmware source](Digitribe91r2-firmware-source-rev2.zip): the E2S app and DSP engine, with build instructions

## Report a bug

1. Stop and disarm. On the E2S, choose **MENU → Self test** and press **Right**. Wait for *Done* or *Check*.
2. In Studio, open **Live logs** and choose **Run USB checks + export**. A JSON file downloads. For Dual boot or USB boot problems, also copy the text from that tab's status box.
3. Email the JSON to **[sk0ll0tek@gmail.com](mailto:sk0ll0tek@gmail.com?subject=Digitribe%20bug%20report)** with the subject *Digitribe bug report*. Include:
   * what you did, what you expected and what happened;
   * your computer (Windows, macOS or Linux) and browser;
   * the Studio version (shown at the top of Studio);
   * what your E2S starts (stock, Hacktribe or dual boot).

Send logs only to this address. Don't post them publicly.

## Credits and licence

* **Digitribe** and **Digitribe Studio**: Sk0ll0 Tek (publisher of every file in this release).
* Built on **Freetribe** by bangcorrupt and contributors (AGPL-3.0-or-later). Runs on **Hacktribe 2**.
* Studio soundtrack: **Team AiR – Digital Insanity (Welcome To Our World)**, a tribute to Team AiR. All rights to the track belong to its authors.
* Licence: [AGPL-3.0-or-later](LICENSE). Fonts: see FONT-LICENSE.txt inside the Studio ZIPs.
