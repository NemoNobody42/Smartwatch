# Smartwatch

Custom smartwatch firmware for an ESP32-S3 board with a 320x480 touchscreen, written in C on ESP-IDF 5.3,
FreeRTOS and LVGL 8.3.

## What it does

- **Heart rate:** reads a MAX30102 optical sensor, filters the signal, checks for skin contact and a stable
  reading, then estimates BPM. Runs on demand or on a schedule.
- **Phone notifications:** receives notifications and phone battery level over Bluetooth LE (NimBLE), and
  stores text messages on the SD card.
- **Weather and time:** current conditions from OpenWeather, and network time over Wi-Fi.
- **Battery care:** a MAX17048 fuel gauge tracks charge. If the battery is critically low at boot, the watch
  shows a warning and shuts down before starting its radios.
- **On-watch tools:** settings, a live log viewer, and device info (memory, storage, battery drain).

## How it saves power

After you stop touching it, the watch steps down in stages: the screen turns off, then Wi-Fi stops (2 minutes
by default), then Bluetooth stays connected but talks less often (3 minutes by default). The delays get
shorter when the battery is low.

## Hardware

| Part | Used for |
|---|---|
| JC3248W535EN (ESP32-S3, 320x480) | main board and touchscreen |
| MAX30102 | heart rate |
| MAX17048 | battery level |
| microSD card | messages and logs |

## Build it

You need [PlatformIO](https://platformio.org/).

1. Clone the repo and open it in VS Code with the PlatformIO extension.
2. Create `src/secrets/keys.h` and define `OW_API_KEY` as your own OpenWeather key. This folder is ignored by Git.
3. In `platformio.ini`, change `LV_CONF_PATH` to the full path of `src/lv_conf.h` on your computer.
4. Build and upload the `LVGL-320-480` environment.

## Where to look in the code

| Path | What's there |
|---|---|
| `src/watch_heartrate.c` | sensor driver, filtering and beat detection |
| `src/watch_sleep.c` | power stages |
| `src/watch_ble.c` | Bluetooth service and notification messages |
| `src/ui/` | screens |

## Status

Version 0.9.5, a working prototype. The phone app that sends notifications isn't in this repo.

## Credits

Started from [NorthernMan54's PlatformIO build](https://github.com/NorthernMan54/JC3248W535EN) of the
manufacturer's LVGL demo for this board, which got the display and touch working on ESP-IDF 5.3. The watch
features described above were added on top of it. The original project's MIT license is in
[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
