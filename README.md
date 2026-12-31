# Automated Borewell IOT (ESP8266 + Blynk)

Firmware variants for an **ESP8266-based automated borewell / water-tank motor
controller (BMS)** with Blynk IoT dashboards, manual buttons, and an ultrasonic
water-level sensor.

## Firmware variants

| File | Sensor | Auto-mode behavior |
| --- | --- | --- |
| `ESP8266SOURCECODEABMS` | None | Time-based: toggles the motor every 5 s (`INTERVAL`) in auto mode — early proof of concept |
| `bmswithsensor.final` | HC-SR04 (`NewPing`) | Level-based: turns motor ON below 30% and OFF above 85%, active-low relay (`LOW` = ON) |
| `largemodelbms.cpp` | HC-SR04 (`NewPing`) | Same thresholds as above, adapted for a 6 HP relay with inverted relay logic (`relayState = true` means OFF) |

`bmswithsensor.final` and `largemodelbms.cpp` are the two practical versions;
choose the one matching your relay module's trigger polarity.

## Hardware & pin map

| Component | ESP8266 pin |
| --- | --- |
| Relay control | `D5` |
| Manual motor button (`INPUT_PULLUP`) | `D6` |
| Auto/Manual mode button (`INPUT_PULLUP`) | `D0` |
| Ultrasonic trigger (`bmswithsensor.final`, `largemodelbms.cpp`) | `D1` |
| Ultrasonic echo (`bmswithsensor.final`, `largemodelbms.cpp`) | `D2` |

### Blynk virtual pins

| Pin | Purpose |
| --- | --- |
| `V1` | Relay ON/OFF control (manual mode only) |
| `V2` | Auto/Manual mode toggle |
| `V3` | Relay status |
| `V4` | Mode status |
| `V5` | Water-level gauge percentage (sensor variants) |

Water-level percentage is computed non-linearly from distance (0–200 cm),
giving finer resolution in the 0–50 cm range.

## Setup

1. Install libraries in Arduino IDE: **ESP8266 board package**, `BlynkSimpleEsp8266`,
   and `NewPing` (for the sensor variants).
2. Copy `secrets.h.example` to `secrets.h` and enter your WiFi SSID/password and
   Blynk auth token. `secrets.h` is gitignored.
3. Open the firmware variant for your relay, select your ESP8266 board and port,
   and upload.
4. Configure the Blynk dashboard with virtual pins V1–V5.

**Important:** Real WiFi and Blynk credentials were previously committed in this
repository and have been purged from the current files and full git history.
Treat the old credentials as compromised and **rotate your Blynk token and WiFi
password** before reusing the device.

## Safety warning

Mains-voltage borewell pumps are dangerous. Use a suitably rated contactor,
fuse/MCB, dry-run protection, and qualified electrician supervision. Do not rely
on this prototype for unattended pump control.

## License

MIT — see [LICENSE](LICENSE).
