# Zetro-1 🤖

**Zetro-1** is an expressive, ultra-low-cost (~$5 / ₹500–₹700) interactive desk companion powered by an ESP32-C3 microcontroller. Designed with personality over physical complexity, Zetro-1 uses motion sensing and dynamic 1-bit pixel art animations to react to how you handle it—shaking, tilting, tapping, or leaving it idle.

It also features a built-in Wi-Fi Access Point web dashboard for seamless manual remote control during live demonstrations.

---

## 🌟 Key Features

* **Interactive Motion Response:** Reads 6-axis real-time IMU data to trigger expressive state transitions (Idle/Blink, Surprised, Looking, Sleepy).
* **Portable Power Management:** Integrated LiPo charging via TP4056 with an dedicated power switch circuit.
* **Dual-Mode Control:** 
  * **Autonomous Mode:** Sensor-driven state machine using acceleration filtering.
  * **Showcase Remote Mode:** Hosted local Wi-Fi web interface (`192.168.4.1`) for live demo overrides.
* **Compact Form Factor:** Breadboard/perfboard compatible, designed for custom 3D-printed or mini acrylic enclosures.

---

## 🛠️ Bill of Materials (BOM)

| Component | Model / Specs | Qty | Function |
|---|---|---|---|
| **Microcontroller** | ESP32-C3 SuperMini | 1 | Main processing, I2C driver, Wi-Fi web server |
| **Motion Sensor** | MPU-6050 (GY-521) | 1 | 6-axis accelerometer & gyroscope |
| **Display** | 0.96" Monochrome I2C OLED (SSD1306, 128x64) | 1 | Expressive 1-bit pixel face UI |
| **Battery** | 3.7V 500mAh LiPo Cell | 1 | Wireless portable power source |
| **Charge Controller**| TP4056 USB-C Module with Protection | 1 | LiPo charging and discharge protection |
| **Power Switch** | SS12D00 SPDT Mini Slide Switch | 1 | System hardware ON/OFF toggle |
| **Feedback (Opt.)** | 5V Active Buzzer / Mini Vibration Disc | 1 | Haptic and audio responses |
| **Audio Amplifier** | PAM8403 Mini Audio Amplifier Module | 1 | Low cost amplifier |

---

## 🔌 Hardware Wiring & Pin Mapping

### Shared I2C Bus Mapping (ESP32-C3)
Both the OLED Display and MPU-6050 sensor connect in parallel to the ESP32-C3 hardware I2C pins:

| ESP32-C3 Pin | SSD1306 OLED | MPU-6050 IMU |
|---|---|---|
| **3.3V / 5V** | VCC | VCC |
| **GND** | GND | GND |
| **GPIO 8** | SDA | SDA |
| **GPIO 9** | SCL | SCL |

*Optional Peripherals:*
* **Buzzer / Haptic Motor:** `GPIO 4`
* **Battery Voltage Monitor (ADC):** `GPIO 2` via 100kΩ / 100kΩ voltage divider.

---

## ⚡ Power Circuit Topology
