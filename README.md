# AirVibe for M5Stack CardputerZero (v3.3.0)

Offline weather, air quality and altitude monitor with a `320x170` framebuffer UI.
It uses the **M5Stack Unit ENV-Pro** (Bosch BME688) and, optionally, the **Cap CC1101** for outdoor 433/868 MHz sensors.

## Features

- Pressure-trend forecast with weather icons (main screen).
- 6-hour graphs of outdoor temperature and humidity.
- Indoor temperature, humidity, dew point, IAQ, gas resistance, pressure and altitude.
- Speaker volume and mute, remembered between starts (ES8389, ALSA card 1).
- IAQ audio alarm, clean-air calibration, CSV logging.
- Battery level in the top right corner (`+` while charging; hidden if the system reports no battery).
- Works without internet. The BME688 driver is bundled.

## Screens

Switch with `4`, `G`, `Tab` or `→`.

1. **Fcst**: current and expected weather, pressure reduced to sea level, outdoor values in red.
2. **Dash**: four cards with indoor readings.
3. **Graphs**: outdoor temperature and humidity. Shown only with a Cap CC1101 and a selected sensor.
4. **Temp**, 5. **Air**, 6. **Alt**: indoor trend graphs.

## Installation

Install the dependencies once, while online:

```bash
sudo apt install python3-pil python3-smbus i2c-tools alsa-utils fonts-dejavu-core
sudo apt install python3-spidev python3-libgpiod   # only for the Cap CC1101
```

Build and install:

```bash
python3 build_deb.py
sudo dpkg -i airvibe_3.3.0_arm64.deb
```

The package replaces the older `cp0-env-pro`; settings, history and the CSV log are moved on first start.

## Controls

| Key | Where | Action |
| :--- | :--- | :--- |
| `4` / `G` / `Tab` / `→` | all screens | Next screen |
| `5` / `A` | Fcst | City and elevation setup |
| `5` / `A` | other screens | IAQ alarm threshold setup |
| `6` / `L` | all screens | CSV logging on/off |
| `7` / `C` / `R` | all screens | Calibrate clean air, or retry the sensor scan |
| `8` | Fcst, Graphs | External sensor setup (needs the Cap) |
| `8` | other screens | Exit |
| `Fn+A` | all screens | Mute / unmute |
| `Fn+S` / `Fn+D` | all screens | Volume down / up, 10 % steps |
| hold `ESC` | all screens | Exit after 3 s; release earlier to stay |
| `Q` | all screens | Exit at once |

**City setup:** `4`/`6` or arrows pick a city, `-`/`+` change elevation by 10 m, digits type it, `Enter` or `5` saves.
While typing, `4`-`8` are digits; to start with one of them, type a leading `0` (`0500`). Then save with `Enter`.

**Alarm setup:** `4`/`6` change by 5 %, `7` disables, `5` or `Enter` confirms.

**Sensor setup:** `4`/`6` model (first: Off), `7` channel (Auto or a number), `5`/`Enter` saves. The choice is restored at start.

## External sensors

| Entry | Radio | Note |
| :--- | :--- | :--- |
| Hama EWS-800 | 433.92 MHz OOK | exact protocol not confirmed |
| AcuRite 06044M | 433.92 MHz OOK | Tower format assumed |
| Oregon THGR810 / THGN132N | 433.92 MHz OOK | v3 and v2.1 |
| La Crosse TX141TH | 433.92 MHz OOK | Bv2 / BCHv3 |
| Ecowitt WN31/WH31 (868) / (433) | FSK | choose your band |
| Prologue / Nexus | 433.92 MHz OOK | |
| FanJu FJ3378 / FJ3390 | 433.92 MHz OOK | protocol not confirmed |
| EWS/S3318P | 433.92 MHz OOK | |

Packet formats follow the descriptions in [rtl_433](https://github.com/merbanan/rtl_433).
The decoders were tested with synthetic signals only; reports from real hardware are welcome.
If a sensor is not received, record its signal and attach the file to an issue:

```bash
airvibe --capture 180    # writes ~/ews800_capture.txt (OOK only)
```

## Forecast

The forecast is a heuristic based on local pressure, humidity and the pressure change over 3 hours, not a weather service.
It needs 10 minutes of data and shows `ESTIMATING` until 1 hour. Changing altitude distorts it for a few hours.
Without a battery-backed clock, history saved before a power-off may look newer than it is.

## Files

| Path | Content |
| :--- | :--- |
| `~/.airvibe_wx_cfg.json` | city, elevation, sensor, channel |
| `~/.airvibe_wx_hist.json` | 6 h history, one point per 5 min |
| `~/airvibe_log.csv` | CSV log |
| `/tmp/airvibe-{crash,fault,radio}.log` | error logs |

`~` is `/home/pi` when that directory exists.

## Source layout

`src/airvibe` (application), `src/lib/ext_sensor.py` (CC1101 and decoders), `vendor/bme680` (MIT driver),
`assets/`, `packaging/`, `build_deb.py`.

## License

MIT, see [LICENSE](LICENSE).
