# HelixRF HUD

A remote heads-up display for Icom HF radios, running on ready-made ESP32-P4 and ESP32-S31
touch displays. It shows your radio's frequency, mode, meters and a live spectrum/waterfall
scope, lets you tune and switch bands and modes by touch, decodes digital modes, and
mirrors everything to a web browser on your network.

*Designed by Fazlay Rabby (S21RC).*

> This repository distributes the **compiled firmware** for the HelixRF HUD. Download the
> latest file for your display from the [**Releases**](../../releases/latest) page.
>
> 📖 **User manual with step-by-step instructions:**
> [docs.helixrf.com/helixrf-usb-display-hud](https://docs.helixrf.com/helixrf-usb-display-hud/latest/)
> · [Getting started](https://docs.helixrf.com/helixrf-usb-display-hud/latest/getting-started/)
> · [Setup](https://docs.helixrf.com/helixrf-usb-display-hud/latest/setup/)
> · [Using the app](https://docs.helixrf.com/helixrf-usb-display-hud/latest/using/)
> · [Firmware](https://docs.helixrf.com/helixrf-usb-display-hud/latest/firmware/)

> [!TIP]
> **Looking for the Raspberry Pi option?** The HelixRF HUD also runs on your own Raspberry Pi
> with any HDMI monitor or TV: see [Helixrf/radio_hud_pi](https://github.com/Helixrf/radio_hud_pi)
> and its [manual](https://docs.helixrf.com/helixrf-hud-raspberry-pi/latest/).

> [!TIP]
> **WSJT-X on your Windows PC?** The free [HelixRF Link](https://github.com/Helixrf/helixrf-link)
> program connects WSJT-X to the HUD over your network: audio, frequency and PTT.
> [How to use it](https://docs.helixrf.com/helixrf-usb-display-hud/latest/helixrf-link/)

---

## Hardware

| | |
|---|---|
| **Display** | A compatible ESP32-P4 or ESP32-S31 touch display, bought separately. The list is in the [product description](https://helixrf.com/product/helixrf-external-usb-radio-display-app/). |
| **Radio** | Icom **IC-7300** (connected over USB: CI-V for control, USB audio for RX). Other Icom CI-V models are selectable; Yaesu/Kenwood CAT support is in development. |

## Install

There is one file for each display model and chip revision:

`helixrf-hud-v<version>-<display>-<chip>.bin`

| Part of the name | Choose |
|---|---|
| `<display>` | The model number of your display, as in the [product description](https://helixrf.com/product/helixrf-external-usb-radio-display-app/). |
| `<chip>` | `chipv1` for ESP32-P4 silicon revision v1.x, `chipv3` for revision v3.1 or later. `s31` for the Guition JC1060F570C_I_W_Y (ESP32-S31 chip), the only file for that display. |

To see the chip revision, connect the display over USB, open the
[HelixRF web flasher](https://helixrf.com/tools/esp-flasher/) in Chrome or Edge and click
**Connect**. A file for the other revision will not start. More:
[Which file?](https://docs.helixrf.com/helixrf-usb-display-hud/latest/getting-started/#which-file)

The same file is used for the first install over USB and for every update over Wi-Fi.

### First install (USB)

Write the file at address **0x0** with the
[HelixRF web flasher](https://helixrf.com/tools/esp-flasher/) (Chrome or Edge) or with
Espressif's esptool:

```
esptool.py --chip esp32p4 write_flash 0x0 helixrf-hud-v<version>-<display>-<chip>.bin
```

ESP32-S31 display (JC1060F570C_I_W_Y): the web flasher supports it; with esptool use 5.7 or later,
`esptool --chip esp32s31 write-flash 0x0 helixrf-hud-v<version>-JC1060F570C_I_W_Y-s31.bin`

Step by step, with pictures:
[Getting started](https://docs.helixrf.com/helixrf-usb-display-hud/latest/getting-started/).

### Update (Wi-Fi)

1. Connect the HUD to your Wi-Fi: **Settings → WiFi** on the display.
2. On a device on the same network, open **http://helixrf-hud.local/update**
3. Upload the `helixrf-hud-v<version>-<display>-<chip>.bin` for your display from the
   latest release and wait for it to finish. The HUD refuses a file made for another display
   (versions before 0.8.5 do not check this).

Settings and licence are kept. The HUD keeps the previous firmware in a second slot and
rolls back automatically if a new image fails to start, so an interrupted update will not
brick it.

**Verify your download (optional):**
```
certutil -hashfile helixrf-hud-v<version>-<display>-<chip>.bin SHA256
```
(macOS / Linux: `shasum -a 256 <file>`) and compare against `SHA256SUMS.txt` in the release.

## Features

**Free**
- HUD display: frequency, mode, filter, split/tune state, S / Po / SWR / ALC and voltage/current meters
- Live spectrum + waterfall scope with tap-to-tune
- Band, mode and function (PRE/ATT/AGC/NB/NR, SPLIT, TUNE, A/B) control by touch
- DX cluster: live spots with call / mode / band filters, tap a spot to tune; uses your own
  cluster server or a public one automatically
- Grayline map: day / night shading, DXCC prefixes and the latest cluster spots as lines
- Propagation map (experimental): MUF world map with solar flux, A and K index. One map after each
  power-on; a new map every hour with an activation code or during the trial. It needs the HelixRF
  server and outside data sources, is provided as is, and may change or stop working
- Settings and device info
- **Demo radio:** shows every screen with simulated signals, no radio needed. A new HUD starts with it;
  choose your radio at **Settings → Radio**, or go back to *Demo* at any time

**Premium (activation code)**
- Decoders: CW, FT8, FT4, RTTY
- Web live display (HUD mirror in the browser)
- Network radio server: use WSJT-X on your PC with [HelixRF Link](https://github.com/Helixrf/helixrf-link),
  or connect wfview as if the radio were on the LAN

Unlicensed devices get a short preview of the premium features after each power-on. A
14-day free trial is available on the device (**Settings → Licence**) and on the web
(**Licence** page).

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

1. On the HUD, find your **Device ID** at **Settings → Licence** (or on the web
   **Licence** page).
2. Send the Device ID to HelixRF to receive your activation code.
3. Enter the code on the device (**Settings → Licence**) or on the web **Licence** page.

Details: [Activate your licence](https://docs.helixrf.com/helixrf-usb-display-hud/latest/getting-started/#4-activate-your-licence).

## Thanks

These radio amateurs helped by sending data from their radio with the HelixRF Radio Check:

- EA1HY
- S21RC

## License

The HelixRF HUD firmware is proprietary freeware. See [LICENSE.txt](LICENSE) (End User
License Agreement) — downloading or using the firmware means you accept it. The firmware
includes open-source components under their own licenses; see
[THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt).

## Safety and trademarks

The firmware can command a connected radio to **transmit**. You are responsible for
operating within your amateur-radio license and local regulations.

Icom, Yaesu and Kenwood are trademarks of their respective owners. HelixRF is an
independent product and is **not** affiliated with, endorsed or sponsored by them.
