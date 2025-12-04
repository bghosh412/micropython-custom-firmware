# Custom MicroPython Firmware for ESP32

**Frees up additional ~80KB RAM**.

This repository contains a custom-built MicroPython firmware for ESP32, optimized for maximum available RAM and minimal features. The firmware is specifically tailored for IoT and embedded projects where memory efficiency is critical.

## Key Features

- **Bluetooth (BLE) Removed**: No Bluetooth stack, freeing up significant RAM.
- **LAN Support Removed**: No Ethernet/LAN drivers included.
- **ESPNow Removed**: No ESPNow protocol support.
- **Increased Heap Size**: Heap size increased to **96KB** for user applications.
- **WiFi Only**: Supports 2.4GHz WiFi (STA/AP modes).
- **Minimal Build**: Only essential MicroPython modules included (e.g., `machine`, `network`, `os`, `time` etc.).
- **Optimized for OTA and IoT**: Ideal for projects requiring OTA updates, HTTP servers, and sensor/actuator control.

## Usage

1. **Download the Firmware**

   - Get the latest firmware binary from the [Releases](https://github.com/bghosh412/Feeder/releases) section.
2. **Flash to ESP32**

   - Use [esptool.py](https://github.com/espressif/esptool) to delete existing the firmware:
     ```bash
     esptool.py --chip esp32 --port /dev/ttyUSB0 erase_flash
     ```

## Flashing the Firmware to ESP32

To flash the custom MicroPython firmware to your ESP32, use the following recommended method (multi-partition flash):

```bash
# Erase flash first
esptool.py --chip esp32 --port /dev/ttyACM0 erase_flash

# Flash bootloader, partition table, and firmware
esptool.py --chip esp32 --port /dev/ttyACM0 write_flash -z \
  0x1000 <<your_downloaded_file_location>>/bootloader.bin \
  0x8000 <<your_downloaded_file_location>>/partition-table.bin \
  0x10000 <<your_downloaded_file_location>>/micropython.bin
```

> Replace `/dev/ttyACM0` with your ESP32's serial port if different.
> Replace `<<your_downloaded_file_location>>` with the folder where you saved the extracted firmware files.

## Why Minimal Firmware?

Removing unused features (Bluetooth, LAN, ESPNow) frees up RAM and flash, allowing:

- Larger Python scripts
- More concurrent tasks
- Reliable OTA updates
- Better performance for sensor/actuator projects

## Included & Tested MicroPython Modules

The following MicroPython modules are included in this custom firmware and have been tested in the Feeder project:

- `gc` (garbage collection)
- `os` / `uos` (filesystem operations)
- `machine` (hardware control: Pin, PWM, etc.)
- `network` (WiFi networking)
- `socket` (TCP/UDP networking)
- `utime` / `time` (timing, delays)
- `uasyncio` (async I/O)
- `urequests` (HTTP client)
- `ntptime` (NTP time sync)
- `re` (regular expressions)
- `sys` (system functions)
- `traceback` (error handling)

All modules above are compatible with MicroPython and have been validated on ESP32 with this firmware build.

## Support & Contributions

- Issues and feature requests: Use the [GitHub Issues](https://github.com/bghosh412/micropython-custom-firmware/issues)
- Pull requests welcome for further optimizations or bug fixes

## License

This project is released under the MIT License. See [LICENSE](LICENSE) for details.


For questions or custom builds, open an issue or contact via GitHub.
