# MachineGuard — Hardware Hackathon 4.0

> **Project status:** Submission starter package. Replace every `TODO` item with verified project-specific information before publishing.

MachineGuard is an IoT-based machine-condition monitoring prototype intended to help identify abnormal operating conditions using vibration, temperature and sound measurements.

## Problem statement
Unexpected machine faults can cause downtime, maintenance costs and safety risks. Routine manual inspection may not continuously identify changes in machine behaviour.

## Proposed solution
MachineGuard uses an ESP32-S3 controller and sensors to collect:
- Vibration/motion data from an MPU6050.
- Temperature from a DS18B20.
- Sound samples from an ICS43434 I2S microphone.

The controller can publish readings and alert states to a Blynk dashboard after Wi-Fi and Blynk credentials are configured.

## Target users
Small workshops, educational laboratories, maintenance teams and industrial-machine operators evaluating a low-cost condition-monitoring prototype.

## Hardware bill of materials

| Component | Purpose | Notes |
|---|---|---|
| ESP32-S3 Mini Glyph | Main controller and Wi-Fi | Confirm exact board pinout and logic voltage |
| MPU6050 | Accelerometer/gyroscope | I2C; commonly uses address 0x68 or 0x69 |
| DS18B20 | Temperature | OneWire data line; requires pull-up resistor |
| ICS43434 | Digital microphone | I2S; verify module pin labels |
| 4.7 kΩ resistor | DS18B20 pull-up | Between DATA and 3V3 |
| Breadboard/jumper wires | Prototyping | Use common ground |
| USB power supply | Power | Use a stable regulated supply |

## Wiring

The following are **configuration placeholders**, not a verified final wiring diagram. Confirm the actual ESP32-S3 Mini Glyph pinout and your board's available GPIOs before connecting anything.

| Sensor signal | Firmware setting | Connection |
|---|---:|---|
| MPU6050 SDA | `PIN_I2C_SDA` | TODO: selected GPIO |
| MPU6050 SCL | `PIN_I2C_SCL` | TODO: selected GPIO |
| DS18B20 DATA | `PIN_DS18B20` | TODO: selected GPIO; 4.7 kΩ pull-up to 3V3 |
| ICS43434 BCLK/SCK | `PIN_I2S_BCLK` | TODO: selected GPIO |
| ICS43434 WS/LRCL | `PIN_I2S_WS` | TODO: selected GPIO |
| ICS43434 SD/DOUT | `PIN_I2S_DATA` | TODO: selected GPIO |
| All sensor GND | — | ESP32 GND |
| Sensor VCC | — | Use the voltage specified by each module; do not assume 5 V tolerance |

**Important:** MPU6050 uses I2C and cannot be read as an ordinary analog sensor. DS18B20 uses OneWire and also is not an analog sensor. Do not connect I2C/OneWire/I2S signals to analog-only pins expecting analog readings.

## Software requirements

- Arduino IDE 2.x
- ESP32 board support package
- Libraries:
  - Adafruit MPU6050
  - Adafruit Unified Sensor
  - OneWire
  - DallasTemperature
  - Blynk library (only if cloud dashboard is enabled)

The microphone uses the ESP32 I2S driver included with the ESP32 Arduino core. The exact I2S API can vary by core version; compile against the version installed on your computer.

## Build instructions

1. Install Arduino IDE and add ESP32 board support.
2. Install the libraries listed in `Firmware/libraries.txt`.
3. Open `Firmware/MachineGuard.ino`.
4. In `Firmware/config.h`, set GPIOs that are actually exposed and available on your board.
5. Enter Wi-Fi and Blynk credentials in the sketch or use the Blynk template settings.
6. Select the correct ESP32-S3 board and USB/flash options for your board.
7. Upload, open Serial Monitor at 115200 baud, and check each sensor independently.
8. Attach the sensors to a safe test rig and establish baseline readings before using alert thresholds.

## Blynk setup

Create a Blynk template/device and configure datastreams to match the virtual pins in `Firmware/MachineGuard.ino`:
- V0: Temperature (°C)
- V1: Vibration RMS (g)
- V2: Sound level (dBFS estimate)
- V3: Machine status (text)

Replace the placeholder template ID, device name and auth token with values from your Blynk console. Never commit real credentials to a public repository.

## Alert thresholds

The values below are initial demonstration thresholds only. They are not validated industrial safety limits. Calibrate against the specific machine, mounting position, sensor orientation and operating speed.

| Measurement | Normal | Attention | Critical |
|---|---:|---:|---:|
| Vibration RMS | ≤ 0.10 g | 0.10–0.20 g | > 0.20 g |
| Temperature | < 60 °C | 60–75 °C | > 75 °C |
| Sound | TODO | TODO | TODO |

## Repository contents

- `Firmware/`: Arduino sketch and configuration.
- `PCB/`: folders for the real KiCad/EasyEDA source and Gerbers.
- `CAD/`: location for actual exported STEP files.
- `FirmGen/`: location for the genuine FirmGen export and screenshots.
- `Photos/`: location for actual prototype/team photos.
- `Demo/`: location for the recorded demonstration video.

## CAD and PCB links

- CAD STEP files: TODO — add links to actual uploaded STEP files.
- KiCad/EasyEDA project: TODO — add project URL or source-file link.
- Gerber archive: TODO — upload the actual generated Gerbers.

## Photos and demo

Add 4–6 genuine project photos to `Photos/`, including a team photo. Add a 1–2 minute video to `Demo/` or link to an uploaded video here.

## FirmGen deliverables

Export the actual FirmGen conversation using **Export Chat** from the FirmGen Home screen and save it in `FirmGen/`. Add screenshots of the generated task plan and iteration history in `FirmGen/Screenshots/`.

## Current limitations

- Sensor readings and thresholds need calibration on the target machine.
- This prototype is not a certified industrial safety or machine-protection system.
- Wi-Fi/Blynk operation depends on network availability and valid credentials.
- Exact GPIO assignments depend on the ESP32-S3 Mini Glyph revision and must be verified.
- Sound level is a relative digital microphone estimate, not a calibrated sound-pressure-level measurement.
- No actual PCB/CAD design or test evidence is included until the project-specific files are added.

## Team

- Team name: TODO
- Members: TODO
- Institution: TODO
- Mentor: TODO

## License

Choose a license before public release. Do not claim third-party library ownership.
