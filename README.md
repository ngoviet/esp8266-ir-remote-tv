# ESP8266 IR Remote TV

<!-- readme-axi type=esp32 -->

**English** · [Tiếng Việt](README.vi.md)

ESPHome firmware that turns a cheap ESP8266 infrared blaster board into a WiFi TV remote for Home Assistant: each remote key becomes a button entity, and a built-in receiver learns new codes from the original remote.

<p align="center">
  <img src="docs/mach-esp8266-ir.jpg" width="520" alt="ESP8266MOD IR board: ESP-12F module, clear IR LED, black VS838 receiver, USB-C power and a 6-pin serial header">
</p>

## Features

- Up to 14 TV keys as Home Assistant buttons: power, volume up/down, mute, arrows, OK, back, home, input source, menu and YouTube.
- Learn mode: point the original remote at the board and the "Ma IR vua nhan" (last received code) sensor shows the protocol and code, also in the log.
- Send any code from Home Assistant without reflashing: actions for Samsung32 and Pronto on both boards, plus NEC and Sony SIRC on `tv-tang-1`.
- Web page on port 80 with every button, for use without Home Assistant.
- Two ready configs for two TVs (`tv-tang-1`, `tv-tang-2`) that share one pin map.
- CI checks and compiles both configs on every change (ESPHome 2026.7.4).

## Hardware

| Part | Detail |
| --- | --- |
| Module | ESP8266MOD (ESP-12F), 4 MB flash, ESPHome board `esp12e` |
| IR transmitter | Clear IR LED driven by an S8050 transistor, on **GPIO4** |
| IR receiver | VS838 (38 kHz), on **GPIO14**, active low, internal pull-up |
| Power | USB-C 5 V |
| Serial header | GND · IO0 · TX · RX · 5V · GND (holes, no header soldered) |

The pins were traced on the real board: the silkscreen labels for the IR parts are swapped (the LED is marked `IR_RX`), so trust the YAML, not the print.

First flash needs a 3.3 V USB-UART adapter. A CP2102 multi-mode adapter (TTL/RS232/RS485 slide switch) works when set to TTL:

<p align="center">
  <img src="docs/usb-uart-cp2102.jpg" width="420" alt="CP2102 USB-UART adapter with DTR, +5V, 3V3, TXD, RXD and GND pins">
</p>

| Adapter | Board |
| --- | --- |
| +5V | 5V |
| GND | GND |
| RXD | TX |
| TXD | RX |
| — | IO0 to GND while powering up (flash mode) |

## Quick start

1. Install ESPHome and clone the repo:

   ```bash
   pip install "esphome==2026.7.4"
   git clone https://github.com/ngoviet/esp8266-ir-remote-tv
   cd esp8266-ir-remote-tv/tv-tang-2   # or tv-tang-1
   ```

2. Create the secrets file and fill in your WiFi and keys (`api_encryption_key` is 32 random bytes in base64, e.g. `openssl rand -base64 32`):

   ```bash
   cp secrets.yaml.example secrets.yaml
   ```

3. Back up the original firmware before the first flash (wire the adapter, hold IO0 to GND, then plug the adapter in):

   ```bash
   esptool --port COM7 read-flash 0 0x400000 backup/original-4MB.bin
   ```

4. Flash over serial once, then over WiFi from then on:

   ```bash
   esphome run remote-tv.yaml --device COM7            # first time, USB-UART
   esphome run remote-tv.yaml --device 192.168.1.50    # later, OTA by IP
   ```

   Replace `COM7` with your port (`/dev/ttyUSB0` on Linux) and the IP with the board's address. To return the board to stock: `esptool --port COM7 write-flash 0x0 backup/original-4MB.bin`.

## Home Assistant

Home Assistant discovers the board through the ESPHome integration; enter the `api_encryption_key` when asked. You get:

- `button.*` for every key (for example `button.remote_tv_nguon` = power on `tv-tang-2`).
- `sensor.*_wifi` signal strength, `sensor.*_ip` address and `sensor.*_ma_ir_vua_nhan` with the last code received.
- Actions to send codes that have no button yet:

```yaml
action: esphome.remote_tv_gui_samsung     # remote_tv_t1_gui_samsung on tv-tang-1
data:
  code: "0x707030CF"                      # string, so 32-bit codes do not overflow
```

`tv-tang-1` also has `esphome.remote_tv_t1_gui_nec` (`address`, `command`) and `esphome.remote_tv_t1_gui_sony` (`data`, `nbits`); both boards have `gui_pronto` (`data: "0000 006D ..."`).

## Configuration

### Change names and secrets

`substitutions:` at the top of each YAML sets the node `name` and `friendly_name`. Secrets live only in `secrets.yaml` (git-ignored): `wifi_ssid`, `wifi_password`, `api_encryption_key`, `ota_password`, `ap_password`. If WiFi fails, the board opens a fallback hotspot `<name>-ap` with a captive portal.

### IR codes

Both TVs in this repo answer Samsung32 codes with address `0x70`, even though the floor-1 TV (`tv-tang-1`) is an Android/Google TV:

| Key | Code | Key | Code |
| --- | --- | --- | --- |
| Power | `0x707030CF` | OK | `0x7070629D` |
| Volume + | `0x707028D7` | Back | `0x707026D9` |
| Volume − | `0x7070A857` | Home | `0x70701EE1` |
| Mute | `0x7070B04F` | Input source | `0x7070F00F` |
| Up / Down | `0x707042BD` / `0x7070C23D` | YouTube | `0x707007F8` |
| Left / Right | `0x707022DD` / `0x7070A25D` | Menu (`tv-tang-2`) | `0x70708877` |

### Learn a new key

1. Open `http://<board IP>/` or follow the log (`esphome logs remote-tv.yaml`).
2. Point the original remote at the receiver and press **one key at a time**, 2–3 times.
3. When the code in "Ma IR vua nhan" repeats, add a line under `button:` with the same protocol:

   ```yaml
   - { platform: template, name: "Netflix", icon: mdi:netflix, on_press: [ remote_transmitter.transmit_samsung: { data: 0x7070XXXX } ] }
   ```

If the sensor does not change and the log shows only raw data, add `pronto` to `dump:` in `remote_receiver`, copy the Pronto string from the log and send it with `gui_pronto` or `remote_transmitter.transmit_pronto`.

## Troubleshooting

- **esptool: "No serial data received".** Test the adapter first: bridge TXD and RXD and check that typed text echoes back. With the mode switch in the wrong position the TX LED still blinks but TXD sends nothing.
- **The board does not enter flash mode.** Power-cycle by unplugging the whole adapter from the PC. Pulling only the 5V wire is not enough: idle TXD (3.3 V) back-powers the ESP through its RX pin, so the chip never resets and never reads IO0 again. Sign: the 74880-baud log shows repeated `Fatal exception` and no `ets Jan 8 ... boot mode` line.
- **After `read-flash` the next esptool call cannot connect.** With `--after no-reset` the stub keeps running at the previous baud rate: continue with `--before no-reset-no-sync` at the same baud.
- **Windows says "A device attached to the system is not functioning".** The CP210x driver hangs after hundreds of rapid port opens; unplug and replug the adapter.
- **A learned key sends the wrong action.** When several keys are learned in one pass, a missed press shifts every following code by one. Re-learn the suspect keys one at a time.
- **The TV does not react.** The LED needs line of sight to the TV's IR window; check that the code works from the web page first, then from Home Assistant.

## Project layout

```
tv-tang-1/remote-tv-t1.yaml      floor-1 TV (Android/Google TV): 13 buttons; sends NEC, Samsung, Sony and Pronto; all common decoders
tv-tang-2/remote-tv.yaml         floor-2 TV: 14 buttons; sends Samsung and Pronto
tv-tang-*/secrets.yaml.example   secret keys to copy into secrets.yaml
docs/                            photos of the board and adapter (EXIF stripped)
.github/workflows/esphome.yml    CI: esphome config + compile for both configs
.github/scripts/secrets_gia.py   CI: fake secrets.yaml built from the example keys
```

<!-- support:start -->
## Support the project

<p align="center">
  <img src="https://raw.githubusercontent.com/ngoviet/.github/main/assets/support/banner-v2.svg" width="560" alt="Built and maintained by one person in Việt Nam">
</p>

<p align="center">Free and open source. Your support pays for new device support, faster fixes and every release.</p>

<p align="center">
  <a href="https://buymeacoffee.com/ngoviet"><img src="https://raw.githubusercontent.com/ngoviet/.github/main/assets/support/btn-coffee.svg" height="56" alt="Buy me a coffee"></a>
  &nbsp;
  <a href="https://github.com/sponsors/ngoviet"><img src="https://raw.githubusercontent.com/ngoviet/.github/main/assets/support/btn-sponsors.svg" height="56" alt="GitHub Sponsors"></a>
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/ngoviet/.github/main/assets/support/vietqr-card.svg" width="300" alt="VietQR — MB Bank — NGO DUC VIET — 911051212">
  &nbsp;
  <img src="https://raw.githubusercontent.com/ngoviet/.github/main/assets/support/crypto-card.svg" width="300" alt="Crypto — BNB Smart Chain (BEP20) — 0xcbf0402b232cb24b4d998f09a4884f87b5f74750">
</p>

<p align="center"><b>Crypto wallet, BNB Smart Chain (BEP20) only:</b><br><code>0xcbf0402b232cb24b4d998f09a4884f87b5f74750</code></p>

<p align="center">🇻🇳 VietQR: scan with any Vietnamese banking app, transfer note <code>Ung ho esp8266-ir-remote-tv</code>. Thank you for keeping this project alive!</p>
<!-- support:end -->

## License

[MIT](LICENSE) © Ngô Đức Việt
