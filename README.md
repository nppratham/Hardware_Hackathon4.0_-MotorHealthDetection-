# MachineGuard — Hardware Hackathon 4.0

> **Project status:** Working prototype for Hardware Hackathon 4.0 (PCB Cupid x LionCircuits), 16–19 Dec 2026, Kumaraguru College of Technology, Coimbatore. Items marked `TODO` need information only the team has.

MachineGuard is a retrofit, IoT-based machine-condition monitor for the **Predictive Maintenance for Industrial Machinery** problem statement. It clips onto a motor or machine housing and flags abnormal operating conditions using vibration, temperature and sound measurements, by comparing live readings against a baseline recorded on the machine itself.

## Problem statement
Unexpected machine faults cause downtime, maintenance costs and safety risks. Routine manual inspection is periodic and cannot continuously catch gradual changes in machine behaviour such as bearing wear, imbalance or overheating.

## Proposed solution
MachineGuard uses an ESP32-S3 controller and three sensors to collect:
- Vibration/motion data from an MPU6050.
- Temperature from a DS18B20.
- Sound samples from an ICS43434 I2S microphone.

The controller computes vibration RMS, temperature and a relative sound level, classifies the machine as Normal / Attention / Critical, and publishes readings and alert states to a Blynk dashboard over Wi-Fi once credentials are configured. The device has no display; status is read from the dashboard (and Serial Monitor during development).

## Target users
Small workshops, educational laboratories, maintenance teams and industrial-machine operators evaluating a low-cost condition-monitoring prototype.

## Hardware bill of materials

| Component | Purpose | Notes |
|---|---|---|
| ESP32-S3 Mini (Glyph), ESP32-S3-MINI-1 based | Main controller and Wi-Fi | Confirm exact board pinout and logic voltage |
| MPU6050 | Accelerometer/gyroscope | I2C; address 0x68 (AD0 low) or 0x69 (AD0 high) |
| DS18B20 | Temperature | OneWire data line; requires pull-up resistor |
| ICS43434 | Digital microphone | I2S; verify module pin labels |
| 4.7 kΩ resistor | DS18B20 pull-up | Between DATA and 3V3 |
| 12 V DC adapter | Machine-side power input | Stepped down before the ESP32 |
| Buck converter (12 V → 5 V) | Power regulation | Set and verify 5 V output with a multimeter before connecting the ESP32 |
| Breadboard/jumper wires | Prototyping | Use common ground |
| Enclosure (about 100 × 74 mm, 2 mm walls) | Mounting on the motor | Open box with laser-cut lid (DXF) |

## Wiring

The GPIOs below are the **proposed defaults** for an ESP32-S3-MINI-1 based board. They avoid the USB pins (GPIO19/20), the strapping pins (GPIO0, 3, 45, 46) and flash/PSRAM pins. Confirm they are broken out on your Glyph board before connecting anything, and change them in `Firmware/config.h` if needed.

| Sensor signal | Firmware setting | Connection |
|---|---:|---|
| MPU6050 SDA | `PIN_I2C_SDA` | GPIO8 |
| MPU6050 SCL | `PIN_I2C_SCL` | GPIO9 |
| DS18B20 DATA | `PIN_DS18B20` | GPIO4; 4.7 kΩ pull-up to 3V3 |
| ICS43434 BCLK/SCK | `PIN_I2S_BCLK` | GPIO5 |
| ICS43434 WS/LRCL | `PIN_I2S_WS` | GPIO6 |
| ICS43434 SD/DOUT | `PIN_I2S_DATA` | GPIO7 |
| ICS43434 L/R | — | GND (left channel) |
| All sensor GND | — | ESP32 GND |
| Sensor VCC | — | 3V3 for all three sensors; do not assume 5 V tolerance |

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
4. In `Firmware/config.h`, confirm the GPIOs from the wiring table (or set ones that are exposed and available on your board).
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
| Sound (relative to baseline) | < +6 dB above baseline | +6 to +12 dB above baseline | > +12 dB above baseline |

Sound is judged relative to the dBFS level recorded during baseline capture on the healthy machine, because an uncalibrated digital microphone has no meaningful absolute level. The +6 / +12 dB steps are demonstration values to be tuned on the target machine.

## Repository contents

- `Firmware/`: Arduino sketch and configuration.
- `PCB/`: folders for the real KiCad/EasyEDA source and Gerbers.
- `CAD/`: location for actual exported STEP files and the enclosure DXF.
- `FirmGen/`: location for the genuine FirmGen export and screenshots.
- `Photos/`: location for actual prototype/team photos.
- `Demo/`: location for the recorded demonstration video.

## CAD and PCB links

- CAD STEP files: TODO — add links to actual uploaded STEP files.
- Enclosure DXF (laser-cut lid): TODO — add link once exported.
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
- Proposed GPIO assignments depend on the ESP32-S3 Mini Glyph revision and must be verified.
- Sound level is a relative digital microphone estimate, not a calibrated sound-pressure-level measurement.
- Motor current sensing is not included in this build; monitoring covers vibration, temperature and sound only.
- No actual PCB/CAD design or test evidence is included until the project-specific files are added.

## Team

- Team name: 1phoniex
- Members: Prarham NP , Mohammed Ashiq PR, Inchara S , Nishchitha HS
- Institution: Kumaraguru College of Technology, Coimbatore

## License

Choose a license before public release. Do not claim third-party library ownership.
