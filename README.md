# 16×32 weather display with ESP32 and WS2812B

> 📖 **Full article with wiring diagram, photos and step-by-step explanations (in Italian):**  
> **[16×32 weather display with ESP32 and WS2812B – www.emgi.it](https://www.emgi.it/2026/04/03/meteo-16x32-con-esp32-e-ws2812b/)**
>
> More electronics, Arduino, ESP32, Home Assistant and 3D printing projects at **[www.emgi.it](https://www.emgi.it)**

![16×32 weather display with ESP32 and WS2812B](images/cover-3d.jpg)

In this project I built a weather panel based on an ESP32 WROOM32 and two 8×32 WS2812B LED matrices, stacked to form a 16×32-pixel display.

The panel shows an animated weather icon, temperature and humidity, updated from OpenWeather and synchronised with NTP. Everything can be managed from a web page with real-time updates, without reloading the page.

## Features

- ESP32 WROOM32
- 2 WS2812B 8×32 panels, 16×32 matrix in total
- Vertical serpentine mapping, first pixel at the top left
- Weather from OpenWeather (GPS coordinates)
- Time from NTP with automatic daylight saving time
- Animated 16×16 pixel-art weather icons (8 steps), with night variants
- Moon showing its real phase, calculated on the lunar cycle
- Last weather data kept if the connection drops
- Real-time web server (no page reload)
- Night mode with dimmed brightness and colours
- Programmable automatic restart
- Settings stored in memory (NVS)
- OTA updates from the Arduino IDE
- Network name: weather16x32.local
- Diagnostic messages on the serial port (115200 baud)

## Parts

- ESP32 WROOM32
- 2 × WS2812B 8×32 matrices
- 5 V power supply
- Dupont wires
- (optional) 3D-printed case

## Wiring

Board: **ESP32** (Dev Module). Pin checked against the sketch (`DATA_PIN = 5`, FastLED, 512 WS2812B LEDs = two 8×32 panels chained).

| From | To |
|---|---|
| ESP32 **GPIO 5** | **DIN** of the first panel (a **330–470 Ω** series resistor is recommended) |
| **DOUT** of the first panel | **DIN** of the second panel |
| Power supply **+5V** | **5V** of both panels (inject power into each panel) |
| Power supply **GND** | **GND** of both panels **and the ESP32 GND** |
| Power supply +5V | ESP32 **5V/VIN** (or power the ESP32 from USB) |

- **Ground must be common** between ESP32, panels and power supply, otherwise the data signal does not work.
- Mapping: vertical serpentine, lower panel rotated by 180° (see the mapping function in the sketch).
- Use a 5 V supply rated at least **2.5–3 A** (the sketch limits the matrix current to 2 A with `PSU_MAX_MA`) and a **1000 µF** capacitor between 5V and GND near the panels. Do not power the matrix from the ESP32 5V pin.

## Repository contents

| Path | Description |
|---|---|
| `Weather_16x32/Weather_16x32.ino` | Arduino sketch |
| `images/` | Photos and images |

## How to use it

1. Open [`Weather_16x32/Weather_16x32.ino`](Weather_16x32/Weather_16x32.ino) in the Arduino IDE.
2. Enter your Wi-Fi SSID and password, your (free) **OpenWeather API key** and the coordinates of your town — or put them in a `secrets.h` file next to the sketch.
3. Tools → Partition Scheme → **Default 4MB with spiffs**.
4. After the first upload over USB you can update over the network (port `Weather16x32`).
5. Open `http://weather16x32.local` for brightness, colours, day/night times and icon position.

Wiring diagram, details and troubleshooting: **[article on www.emgi.it](https://www.emgi.it/2026/04/03/meteo-16x32-con-esp32-e-ws2812b/)** (in Italian).

## Images

<p>
<img src="images/weather-icons-16x32.png" width="48%">
</p>

## License

- Code and configuration: [MIT](LICENSE)
- 3D models, diagrams and images: [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

---

**Author:** Massimiliano Sandrin – **[eMGi.it](https://www.emgi.it)** · Questions and comments below the [article on the website](https://www.emgi.it/2026/04/03/meteo-16x32-con-esp32-e-ws2812b/).
