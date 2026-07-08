# ZC32S-CAN-display
CAN display showing parameters like RPM, Speed, Coolant temp, Accelerator %, Steering angle, Brake pressure, and TPMS tire pressures/temperatures.

## Hardware
For this project I used:
- ESP32 WROOM — main microcontroller that runs the firmware.
- MCP2515 CAN controller — used to connect to the car's CAN network.
- SSD1306 OLED display — used to show the vehicle data.
- Rotary encoder — used to switch between display modes and adjust settings.
- Shift light composed of 8 WS2812 LEDs — used as the RPM/shift indicator.
- Built-in ESP32 Bluetooth (BLE) — used to passively receive data from the car's 4 OEM TPMS sensors.

## Build & Upload
Required libraries (install via Arduino Library Manager):
- Adafruit SSD1306
- Adafruit GFX
- Adafruit NeoPixel
- MCP2515 (MCP2515 CAN controller library)
- ESP32 BLE Arduino (BLEDevice / BLEScan / BLEAdvertisedDevice — bundled with the ESP32 board package)

You'll also need an `arduino_secrets.h` file alongside the sketch (not committed to the repo) for any private constants used at build time.

Steps:
1. Open the Arduino IDE and install the libraries listed above.
2. Select board: `ESP32 Dev Module` (or the ESP32 WROOM variant you use).
3. Connect the ESP32 and upload the sketch located at `src/main.ino`.

Wiring notes (summary):
- MCP2515 CS -> GPIO5, SCK -> GPIO18, MISO -> GPIO19, MOSI -> GPIO23
- SSD1306 I2C -> SDA/SCL (Wire), GPIO21 (SDA) and GPIO22 (SCL)
- NeoPixel data -> GPIO27 (use a level shifter if required)
- Rotary encoder -> CLK: GPIO25, DT: GPIO33, SW/KEY: GPIO32

## CAN Frames & Decoding
The firmware expects these CAN message IDs and decodes fields as shown below.

- **RPM**
	- CAN ID: `0x124`
	- Raw: `(data[1] << 8) | data[2]`
	- RPM: `RPM = raw / 4`
- **Wheel Speed** (per-wheel, all four corners)
	- CAN ID: `0x1B8`
	- FR: `(data[0] << 8) | data[1]`
	- FL: `(data[2] << 8) | data[3]`
	- RR: `(data[4] << 8) | data[5]`
	- RL: `(data[6] << 8) | data[7]`
	- Convert each to km/h: `speed = raw * 0.0276923`
	- Note: an MCP2515 hardware filter dedicates receive buffer RXB0 to the coolant ID (`0x310`) so this frame's much higher rate (100 Hz vs. coolant's 10 Hz) can't overwrite it.
- **Coolant Temperature**
	- CAN ID: `0x310`
	- Temp (°C): `TempC = data[1] - 40`
- **Accelerator Pedal**
	- CAN ID: `0x122`
	- Pedal %: `Pedal% = data[1] * 100.0 / 255.0`
- **Steering Angle**
	- CAN ID: `0x119`
	- Raw: `(data[2] << 8) | data[3]`
	- Center ≈ 32768, full lock ≈ ±495° (left ≈ 37792, right ≈ 27808)
- **Brake Pressure**
	- CAN ID: `0x1AF`
	- Raw (signed): `(data[6] << 8) | data[7]`

These match the decoding logic implemented in `src/main.ino`.

## TPMS (Bluetooth)
The ESP32's BLE radio passively scans for the car's 4 OEM tire pressure sensors, identified by fixed MAC address (front-left, front-right, rear-left, rear-right). Scanning runs in its own FreeRTOS task so it can't block CAN processing.

From each sensor's BLE manufacturer data:
- Pressure (bar): `((data[3] << 8 | data[4]) / 10.0 * 0.0689476) - 1.0`
- Temperature (°C): signed byte `data[2]`

## Display Modes & Controls
Turning the rotary encoder cycles through display pages: RPM, Speed, Coolant, Accelerator, TPMS, Brake, Steering. A long press (3s) on the encoder button opens a settings menu (start RPM, redline, LED brightness, LED direction, flash speed, and a toggle to show/hide the brake & steering pages), with values saved to flash and restored on boot.

## 3D Printed Parts
- **Screen housing** — mounts the SSD1306 OLED, printed to fit a 3D scan of the dash cavity. 
- **LED diffuser** — diffuses the WS2812 shift-light strip for even light spread. 
Printed in PETG on a Bambu Lab A1. Recommended settings: 0.16mm layer height, 3 walls, 20% infill.

https://github.com/user-attachments/assets/3c2a652c-353d-43b9-ad7c-e4669d6e1302


