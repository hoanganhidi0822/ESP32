<div align="center">

# ESP32 Building Blocks

### Small, focused firmware examples for connected devices

**Phan Van Hoang Anh**

<p>
<img src="https://img.shields.io/badge/ESP32-examples-E7352C?style=flat-square&logo=espressif&logoColor=white" alt="ESP32: examples">
<img src="https://img.shields.io/badge/PlatformIO-projects-F5822A?style=flat-square&logo=platformio&logoColor=white" alt="PlatformIO: projects">
<img src="https://img.shields.io/badge/Arduino-firmware-00878F?style=flat-square&logo=arduino&logoColor=white" alt="Arduino: firmware">
<img src="https://img.shields.io/badge/ESP--IDF-RS--485-E7352C?style=flat-square&logo=espressif&logoColor=white" alt="ESP-IDF: RS-485">
</p>

</div>

---

## TL;DR

One folder, one capability. These experiments became the building blocks of two larger systems: the [multi-room climate monitor](https://github.com/hoanganhidi0822/Milwaukee-IoT-based-Temperature-and-Humidity-project) and the [test chamber gateway](https://github.com/hoanganhidi0822/Milwaukee-Chamber-IoT).

## Examples

| Folder | Demonstrates |
|---|---|
| `SHT30_Sensor` | Temperature and humidity over I²C |
| `INFLUXDB_ESP32_SHT30` | Writing sensor data to InfluxDB |
| `SHT30_SDCARD_MQTT_OTA` | Sensor, SD card settings, MQTT and OTA combined |
| `Temperature_Humidity` | Integrated climate node |
| `HTTP_GET_DEVICE_NAME` | Device configuration over HTTP |
| `Resful_API` | REST requests |
| `NTP` | Network time |
| `SD_Card` | Reading and writing files |
| `Encypt_test` | AES encryption of strings |
| `TFT_test` | Drawing on a TFT display |
| `Chamber`, `RS485_IDF_Chamber` | Serial link to a test chamber, Arduino and ESP-IDF |

## Quick start

```bash
git clone https://github.com/hoanganhidi0822/ESP32.git
cd ESP32/SHT30_Sensor
pio run -t upload
pio device monitor
```

Open `.ino` examples in the Arduino IDE. Replace the Wi-Fi, broker and token values with your own before building, and keep them out of version control.

## Acknowledgements

Third-party libraries included in the example folders keep their original licenses.

---

<div align="center"><sub>Maintained by <a href="https://github.com/hoanganhidi0822">Phan Van Hoang Anh</a> · Questions and bug reports are welcome in Issues.</sub></div>
