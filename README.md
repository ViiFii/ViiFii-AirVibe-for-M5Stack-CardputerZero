# AirVibe for M5Stack CardputerZero (v3.0.0)

Native framebuffer (`320x170`) graphical environmental monitor, altimeter, and VOC air quality dashboard built for **M5Stack CardputerZero** and the **M5Stack Unit ENV-Pro** (Bosch BME688 sensor).

## Features

- **Native Framebuffer UI (`/dev/fb_lcd`)**: Fast, dependency-light rendering via `Pillow` with zero X11 overhead and instant return to `APPLaunch` on exit.<img width="320" height="170" alt="screen_20261226_113643" src="https://github.com/user-attachments/assets/96d59e96-1a8a-428d-92f7-d7834c0db06f" />

- **Live Top Header Readouts**: Displays real-time barometric altitude (`ALT XXXm`) right next to the active clean-air calibration baseline (`CAL XXXk`).
- **Dual-Port Grove Auto-Detection**: Automatically scans all I2C buses and switches the Grove multiplexer so Unit ENV-Pro works out of the box on both the **Cap CC1101 Grove port** and the **side CardputerZero Grove port**.
- **Smart 5V Power Control**: Automatically enables the 5V external power rail (`ext_5v_out` / `grove_5v_out`) on launch and turns it off on exit to preserve battery life.
- **Configurable VOC Audio Alarm (`ALM = 40%` default)**:
  - Press `[5]` (`5:Alm40`) to adjust the Indoor Air Quality alert threshold (`5%`–`95%`) using `[4]` (`-5%`) and `[6]` (`+5%`), then press `[5]` (`5:OK!`) again to confirm and activate.
  - Plays audible alerts directly through the internal **ES8389-Audio** speaker (`plughw:1,0` / `sndio`).
- **Five Interactive Views (`[4]` key)**:
  1. `4:Dash` — 4-card overview: **TEMP**, **HUMIDITY** (with dew point), **AIR QUALITY** (IAQ % & gas resistance in kΩ), and **PRESSURE / ALT**.
  2. `4:Temp` — Full-screen temperature trend graph with automatic `Min / Max` scaling.
  3. `4:Air` — Full-screen 0–100% IAQ history graph with red threshold marker line.
  4. `4:Alt` — Full-screen barometric altitude trend graph.

## Offline use and forecast (`4:Fcst`)

- The BME688 driver is bundled (`vendor/bme680`, MIT). Nothing is downloaded at runtime.
- History: `~/.airvibe_wx_hist.json` (every 5 min, 6 h). City: `~/.airvibe_wx_cfg.json`.
- Forecast needs 10 min of data; `ESTIMATING` until 1 h. It is a pressure-trend heuristic.
- `5`/`A` opens city setup: `4`/`6` or arrows pick a city, `-`/`+` change height by 10 m, digits type it, `Enter` saves.
  While typing, `4`-`8` are digits. To start with 4-8, type a leading `0` (`0500`).

## Screens and external sensors (M5Stack Cap CC1101)

- Order: Fcst (main), Graphs (6 h external temperature and humidity; hidden without Cap or with sensor Off), Dash, Temp, Air, Alt.
- Needs `python3-spidev`, `python3-libgpiod`, SPI0. Without the Cap nothing external is shown.
- On Fcst or Graphs `8` opens sensor setup: `4`/`6` model (first: Off), `7` channel, `5`/`Enter` save. Saved as default.
- 433.92 MHz OOK; Ecowitt WN31/WH31 uses FSK: choose the 868.35 or 433.92 MHz entry.
- Formats follow rtl_433 descriptions. Hama EWS-800 and FanJu are unconfirmed; to record an OOK signal:
  `airvibe --capture 180`.
- Logs: `/tmp/airvibe-{crash,fault,radio}.log`.
<img width="320" height="170" alt="screen_20261226_113643" src="https://github.com/user-attachments/assets/1d75e0e5-e03c-4645-9384-0ec754302184" />
<img width="320" height="170" alt="screen_20261226_113651" src="https://github.com/user-attachments/assets/05bdbc97-ba99-4db7-bf75-f547a9d4012b" />
<img width="320" height="170" alt="screen_20261226_113704" src="https://github.com/user-attachments/assets/b4e34b06-016b-41c4-8600-ff9eb4256ffd" />
<img width="320" height="170" alt="screen_20261226_113711" src="https://github.com/user-attachments/assets/44be2ebe-8820-4f0a-a784-4454971e1b92" />
<img width="320" height="170" alt="screen_20261226_113716" src="https://github.com/user-attachments/assets/8e180108-d1f2-41c9-bc4d-c6dd8e6ff4d9" />
<img width="320" height="170" alt="screen_20261226_113722" src="https://github.com/user-attachments/assets/0c1e5329-4d34-4e30-8a90-84ba8d8b7de3" />
<img width="320" height="170" alt="screen_20261226_113734" src="https://github.com/user-attachments/assets/4b5df364-b7f9-41fb-bf19-48ed63cf1453" />
<img width="320" height="170" alt="screen_20261226_113746" src="https://github.com/user-attachments/assets/61f5eff5-324c-4ac5-8167-6591e1c858d0" />

## Hardware Controls

| Physical Key | Soft-Key Label | Action |
| :--- | :--- | :--- |
| **`4`** / `G` / `→` | `4:Dash` / `4:Temp` / `4:Air` / `4:Alt` | Switch between the 4 display views |
| **`5`** / `A` | `5:Alm40` -> `5:OK!` | Open alarm threshold setup (`[4]` -5%, `[6]` +5%, `[7]` Mute) and press `[5]` again to activate |
| **`6`** / `L` | `6:Log` / `6:Rec` | Toggle timestamped CSV logging to `~/airvibe_log.csv` |
| **`7`** / `C` / `R` | `7:Cal` / `7:5V!` | Calibrate current clean-air baseline (`CAL XXXk`) or retry 5V & I2C scan |
| **`8`** / `ESC` / `Q` | `ESC` | Exit immediately to APPLaunch and power off 5V rail |

## Building the `.deb` Package

```bash
python3 build_deb.py
sudo dpkg -i airvibe_3.0.0_arm64.deb
```

## License

MIT License — see [LICENSE](LICENSE) for details.
