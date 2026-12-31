# Automated Borewell IOT — ESP8266 + Blynk Motor Controller

> **Specialty:** Embedded **ESP8266 firmware** for automated borewell / overhead
> tank motor control with **ultrasonic water-level sensing, manual/auto modes,
> debounced push-buttons, and Blynk IoT telemetry**.

## What this repository is

Three Arduino/ESP8266 firmware iterations for an automated borewell motor
management system (BMS). The project progressed from a timed relay proof-of-concept
to a sensor-driven level controller with inverted relay logic for a heavier
6 HP contactor.

## Firmware variants & evolution

| File | Stage | Sensor | Auto-mode logic | Relay logic |
| --- | --- | --- | --- | --- |
| `ESP8266SOURCECODEABMS` | Early PoC | None | Toggles relay every `INTERVAL = 5000` ms | `relayState ? LOW : HIGH` (active-low, OFF at boot) |
| `bmswithsensor.final` | Sensor version | HC-SR04 via `NewPing` (D1/D2, 2–200 cm) | Motor ON when gauge `< 30%`, OFF when `> 85%`, sampled every 1 s | `relayState ? LOW : HIGH` (active-low, OFF at boot) |
| `largemodelbms.cpp` | 6 HP contactor version | HC-SR04 via `NewPing` | Same 30% / 85% hysteresis thresholds | **Inverted:** `relayState = true` means OFF, `LOW` = OFF; Blynk states inverted to match |

`bmswithsensor.final` and `largemodelbms.cpp` are the practical versions; pick the
one whose relay polarity matches your hardware.

## Specialties & engineering details

- **Non-linear level gauge:** `calculateEnhancedGauge(distance)` maps 50–200 cm to
  0–50% linearly, and 2–50 cm to 50–100% quadratically for higher resolution near
  the top of the tank; invalid readings (0 or >200 cm) return 0
- **Hysteresis control:** separate ON (30%) and OFF (85%) thresholds prevent rapid
  relay chatter around a single setpoint
- **Non-blocking timing:** `millis()`-based sensor and auto-mode intervals (no
  long `delay()` loops); `DEBOUNCE_DELAY = 50` ms for buttons
- **Dual control:** physical `INPUT_PULLUP` buttons plus Blynk virtual pins;
  Blynk relay control is ignored while in auto mode for safety
- **Telemetry:** V5 sends computed gauge percentage; V3/V4 report relay/mode status
- **Credentials externalized:** `#include "secrets.h"` (gitignored) with
  `secrets.h.example` template

## Hardware & pin map

| Component | ESP8266 pin |
| --- | --- |
| Relay control | `D5` |
| Manual motor button (`INPUT_PULLUP`) | `D6` |
| Auto / Manual mode button (`INPUT_PULLUP`) | `D0` |
| Ultrasonic trigger (`bmswithsensor.final`, `largemodelbms.cpp`) | `D1` |
| Ultrasonic echo (`bmswithsensor.final`, `largemodelbms.cpp`) | `D2` |

### Blynk virtual pins

| Pin | Direction | Meaning |
| --- | --- | --- |
| `V1` | In | Relay control (manual mode only) |
| `V2` | In/Out | Auto/Manual mode toggle & status |
| `V3` | Out | Relay status |
| `V4` | Out | Mode status |
| `V5` | Out | Water-level gauge % (sensor variants) |

## Setup

1. Arduino IDE → install **ESP8266 board package**, `BlynkSimpleEsp8266`, and
   `NewPing` (for the sensor variants).
2. `cp secrets.h.example secrets.h` and fill in your WiFi SSID/password and Blynk
   auth token. `secrets.h` is gitignored.
3. Open the firmware matching your relay, select board/port, upload.
4. Configure a Blynk dashboard with virtual pins V1–V5.

> **Security:** real WiFi/Blynk credentials were previously committed here and have
> been purged from all files and git history. Treat them as compromised and
> **rotate your Blynk token and WiFi password**.

## Safety warning

Mains-voltage borewell pumps are dangerous. Use a properly rated contactor,
fuse/MCB, dry-run protection, and qualified electrician supervision. Do not rely
on this prototype for unattended pump control.

## License

MIT — see [LICENSE](LICENSE).
