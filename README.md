# HelixRF HUD

A remote heads-up display for Icom HF radios, running on the Guition **JC8012P4A1C**
10.1" touch display board (ESP32-P4, 1280×800). It shows your radio's frequency,
mode, meters and a live spectrum/waterfall scope, lets you tune and switch bands and
modes by touch, decodes digital modes, and mirrors everything to a web browser on your
network.

*Designed by Fazlay Rabby (S21RC).*

> This repository distributes the **compiled firmware** for the HelixRF HUD. Download the
> latest image from the [**Releases**](../../releases/latest) page.

---

## Hardware

| | |
|---|---|
| **Display board** | Guition JC8012P4A1C — ESP32-P4, 32 MB PSRAM, 16 MB flash, 10.1" 1280×800 MIPI-DSI, capacitive touch, ESP32-C6 Wi-Fi |
| **Radio** | Icom **IC-7300** (connected over USB: CI-V for control, USB audio for RX). Other Icom CI-V models are selectable; Yaesu/Kenwood CAT support is in development. |

## Install

The firmware updates over Wi-Fi — no cables or flashing tools needed.

1. Power the HUD and connect it to your Wi-Fi: **Settings → Wi-Fi** on the display.
2. On a device on the same network, open **http://helixrf-hud.local/update**
3. Upload the `helixrf-hud-v<version>-JC8012P4A1C.bin` from the latest release and wait
   for it to finish.

The board keeps the previous firmware in a second slot and rolls back automatically if a
new image fails to start, so an interrupted update will not brick it.

**Verify your download (optional):**
```
certutil -hashfile helixrf-hud-v<version>-JC8012P4A1C.bin SHA256
```
and compare against `SHA256SUMS.txt` in the release.

## Features

**Free**
- HUD display: frequency, mode, filter, split/tune state, S / Po / SWR / ALC and voltage/current meters
- Live spectrum + waterfall scope with tap-to-tune
- Band, mode and function (PRE/ATT/AGC/NB/NR, SPLIT, TUNE, A/B) control by touch
- Settings and device info

**Premium (activation code)**
- Decoders: CW, FT8, FT4, RTTY
- Web live display (HUD mirror in the browser)
- Network radio server (connect wfview as if the radio were on the LAN)

Unlicensed devices get a short preview of the premium features after each power-on. A
14-day free trial is available on the device (**Settings → Station**) and on the web.

## Web interface

Open **http://helixrf-hud.local/** on your network for a live mirror of the HUD with
tap-to-tune, plus pages for settings, firmware updates and device info.

### Web access PIN

To stop others on your network from controlling the radio, set a **4-digit PIN** on the
display at **Settings → Station → Web interface PIN**. Once set, the whole web interface —
live view, tuning, mode/band changes, settings and firmware updates — requires the PIN
(entered on an on-screen number pad that also works with a TV remote or mouse). With no
PIN set, the web interface is open.

The network radio server (wfview) keeps its own separate username and password.

## Licensing / activation

Premium features are unlocked with an activation code tied to your device:

1. On the HUD, find your **Device ID** at Settings → Station (or `/info` on the web).
2. Send the Device ID to HelixRF to receive your activation code.
3. Enter the code on the device or at `/info`.

## License

The HelixRF HUD firmware is proprietary freeware. See [LICENSE.txt](LICENSE.txt) (End User
License Agreement) — downloading or using the firmware means you accept it. The firmware
includes open-source components under their own licenses; see
[THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt).

## Safety and trademarks

The firmware can command a connected radio to **transmit**. You are responsible for
operating within your amateur-radio license and local regulations.

Icom, Yaesu and Kenwood are trademarks of their respective owners. HelixRF is an
independent product and is **not** affiliated with, endorsed or sponsored by them.
