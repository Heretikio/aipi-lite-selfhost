# Firmware: English UI, English wake word, your OTA

These are ESP-IDF `sdkconfig` overrides for [xiaozhi-esp32](https://github.com/78/xiaozhi-esp32)
that build an AIPI Lite with:

- an English UI (`CONFIG_LANGUAGE_EN_US`),
- the built-in English **"Hi ESP"** wake word (a WakeNet model), and
- OTA/activation pointed at **your** server instead of the vendor cloud.

## Back up the stock firmware FIRST

Before flashing anything, dump the full flash so you can always restore the
device to how it shipped. With the device connected over USB:

```bash
# 16MB flash. Adjust the port to your device.
esptool.py --port /dev/ttyUSB0 --baud 921600 read_flash 0x0 0x1000000 aipi-lite-stock-backup.bin
```

Keep `aipi-lite-stock-backup.bin` somewhere safe. To roll back later:

```bash
esptool.py --port /dev/ttyUSB0 write_flash 0x0 aipi-lite-stock-backup.bin
```

## Prerequisites

- **ESP-IDF >= 5.5.2.** Current xiaozhi-esp32 requires it; older toolchains
  (5.4.x) fail the version check. Install per the
  [ESP-IDF getting-started guide](https://docs.espressif.com/projects/esp-idf/en/stable/esp32s3/get-started/).
- `esptool`, `cmake`, and `ninja` on your PATH.

## Build and flash

```bash
git clone https://github.com/78/xiaozhi-esp32.git
cd xiaozhi-esp32

# Drop the two files from this folder into the repo root, replacing the defaults:
#   sdkconfig.defaults
#   sdkconfig.defaults.esp32s3

# EDIT sdkconfig.defaults: set CONFIG_OTA_URL to your server's LAN address, e.g.
#   CONFIG_OTA_URL="http://192.0.2.10:8003/xiaozhi/ota/"

idf.py set-target esp32s3
idf.py build
idf.py -p /dev/ttyUSB0 flash monitor
```

On first boot the device starts a WiFi setup portal. Join its access point,
give it your WiFi, and it will register against your server's OTA endpoint.

## Two gotchas that cost real time

1. **The target file wins.** ESP-IDF merges `sdkconfig.defaults.esp32s3` *after*
   `sdkconfig.defaults`. If you turn off the Chinese wake word only in the
   generic file, it reverts. The disable line must also appear in
   `sdkconfig.defaults.esp32s3` (it does, in the copy here). This is why the
   wake word "wouldn't change" if you only edit one file.

2. **Prefer built-in WakeNet wake words over custom MultiNet phrases.** WakeNet
   models (like "Hi ESP", `CONFIG_SR_WN_WN9_HIESP`) are trained and reliable.
   Custom MultiNet phrases you type in are hit-or-miss and often will not trigger.
   If you want a different wake word, pick another shipped WakeNet model rather
   than a custom string.

## Files

| File | Purpose |
|------|---------|
| `sdkconfig.defaults` | generic overrides: partitions, LVGL, English UI, OTA URL, wake word |
| `sdkconfig.defaults.esp32s3` | ESP32-S3 target overrides: PSRAM, flash, and the wake-word disable that actually sticks |
