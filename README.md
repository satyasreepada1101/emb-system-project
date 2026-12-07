# Real-Time Acoustic Source Localization with a Microphone Array

An ESP32-based sound direction tracker. Four analog microphones estimate where a sound is coming from across a 0°–180° front arc, a servo turns to face it, and a live browser dashboard shows the radar, microphone levels, and calibration data over USB serial (Web Serial API).

**Live dashboard:** https://satyasreepada1101.github.io/emb-system-project/

---

## Features

- Four-microphone array with per-microphone noise calibration
- Amplitude-based direction estimation (not TDOA)
- Weighted local estimation with endpoint handling at 0° and 180°
- Adaptive smoothing and multi-reading confirmation to avoid jittery servo motion
- SG90 servo that points toward the detected source
- Browser dashboard with radar, meters, thresholds, and light/dark theme
- Hardware button for recalibration (hold for 2 seconds)
- No cloud service and no serial bridge: the browser talks to the ESP32 directly

## How It Works

```mermaid
flowchart LR
    M[4 × MAX9814<br/>microphones]
    E[ESP32<br/>sampling and processing]
    S[SG90 servo]
    L[Status LEDs]
    T[USB serial<br/>115200 baud, JSON]
    D[Browser dashboard<br/>Web Serial]

    M -->|Analog signals| E
    E -->|Angle| S
    E -->|System and detection| L
    E --> T --> D
```

1. **Calibration:** For about 30 seconds, the firmware measures background activity on each microphone and sets a per-microphone detection threshold from the median noise floor.
2. **Measurement:** Every 600 ms the firmware averages peak-to-peak ADC activity (20 ms windows) on each microphone.
3. **Estimation:** Activity above threshold becomes a strength value. The strongest microphone and its valid neighbours are combined in a weighted average to get the angle.
4. **Confirmation and smoothing:** Two consecutive detections are required. The angle is then smoothed (faster when the source moves more than 25°).
5. **Output:** The servo moves to `180° − angle`, and telemetry is sent to the dashboard.

## Hardware

| Component | Qty | Purpose |
|---|---:|---|
| ESP32-WROOM-32 | 1 | Sampling, processing, control |
| MAX9814 microphone amplifier module | 4 | Analog sound input |
| SG90 servo motor | 1 | Points toward the sound source |
| Push button | 1 | Recalibration |
| Green LED | 1 | System active |
| Yellow LED | 1 | Sound direction detected |
| Resistors, jumper wires, breadboard | – | Wiring |
| USB cable | 1 | Power, programming, serial data |

All modules must share a common ground with the ESP32.

### Pin configuration

| Device | ESP32 GPIO |
|---|---:|
| Microphone 1 | 32 |
| Microphone 2 | 33 |
| Microphone 3 | 34 |
| Microphone 4 | 35 |
| Servo signal | 18 |
| Push button (to GND) | 27 |
| Green system LED | 25 |
| Yellow direction LED | 26 |

### Microphone placement

| Microphone | Direction |
|---|---:|
| Mic 1 | 0° (left) |
| Mic 2 | 60° |
| Mic 3 | 120° |
| Mic 4 | 180° (right) |

The front direction is 90°. The button uses the ESP32 internal pull-up (`INPUT_PULLUP`), so it reads `LOW` when pressed.

## Repository Structure

```text
.
├── code/
│   └── code.ino      ESP32 firmware (Arduino)
├── index.html        Browser dashboard (served via GitHub Pages)
├── .github/          GitHub configuration
├── .gitignore
└── README.md
```

## Firmware

The firmware is in [`code/code.ino`](code/code.ino) and uses the `ESP32Servo` library. Key settings are defined at the top of the file.

| Setting | Value |
|---|---:|
| Calibration duration | 30 s (150 windows) |
| Window length | 20 ms |
| Listening interval | 600 ms |
| Minimum threshold | 180 |
| Minimum noise margin | 100 |
| Noise multiplier | 1.35 |
| Minimum detection strength | 40 |
| Neighbour minimum ratio | 0.12 |
| Endpoint dominance ratio | 1.20 |
| Required consecutive detections | 2 |
| Smoothing (normal / fast) | 0.35 / 0.75 (fast when change ≥ 25°) |
| Servo range | 10° – 170° |
| Minimum servo movement | 3° |
| Button debounce | 50 ms |
| Recalibration hold time | 2 s |

Microphone gains (`micGain`) are currently all `1.0` and can be tuned per microphone.

### Button and LEDs

| Action | Result |
|---|---|
| Short press | No action |
| Hold for 2 seconds | Recalibrate microphones |

| LED | Meaning |
|---|---|
| Green on | System active or calibrating |
| Yellow on | Sound direction detected |

### Serial telemetry

The ESP32 sends newline-delimited JSON at 115200 baud. Example detection message:

```json
{
  "event": "detected",
  "detected": true,
  "strongestMic": 2,
  "angle": 74.5,
  "smoothedAngle": 76.1,
  "servoAngle": 104,
  "mics": [310, 480, 260, 90],
  "strength": [130.0, 300.0, 80.0, 0.0],
  "noiseFloor": [42, 45, 40, 47],
  "thresholds": [180, 180, 180, 180]
}
```

Other event types: `system_ready`, `calibration_started`, `calibration`, `calibration_values`, `calibration_complete`, `recalibration_started`, `system_started`, `button_pressed`, `button_hold`, `button_released`, `button_long_press`, `confirming`, `no_sound`.

## Dashboard

[`index.html`](index.html) is a single-page dashboard that:

- Connects to the ESP32 with the Web Serial API (**Connect device** / **Disconnect**)
- Draws a 0°–180° radar with the current bearing
- Shows the strongest microphone, servo position, and four microphone meters
- Shows noise floors, thresholds, normalized strength, and calibration progress
- Supports light and dark themes

**Browser requirement:** Microsoft Edge or Google Chrome (Web Serial is not supported in Firefox or Safari).

## Running the Project

### 1. Flash the firmware

1. Install the Arduino IDE, the ESP32 board package, and the `ESP32Servo` library.
2. Open `code/code.ino`, select your ESP32 board and COM port.
3. Upload, then wait for the automatic calibration to finish (about 30 seconds).

### 2. Open the dashboard

1. Open https://satyasreepada1101.github.io/emb-system-project/ in Edge or Chrome.
2. Close the Arduino Serial Monitor (only one application can use the serial port at a time).
3. Click **Connect device** and select the ESP32 port.
4. Keep background noise steady during calibration, then make sounds from different directions.

No local server is needed; the page runs entirely in the browser.

## Demonstration Procedure

1. Power the ESP32 and wait for calibration to finish.
2. Keep the microphone array fixed.
3. Connect the dashboard.
4. Make a sound on the left: expect a reading near 0°.
5. Make a sound in front: expect a reading near 90°.
6. Make a sound on the right: expect a reading near 180°.
7. Confirm the servo turns toward the source.
8. Hold the button for 2 seconds to recalibrate.

## Limitations

- Direction is estimated from amplitude, not arrival-time differences, so accuracy is limited.
- Results depend on microphone placement and matching, room acoustics, and reflections.
- Only the 0°–180° front arc is measured.
- Microphone gains are equal by default and may need tuning.
- The dashboard requires a Web Serial-capable browser.

## Future Improvements

- Automatic per-microphone gain calibration
- TDOA or cross-correlation for better localization
- More microphones for finer angular resolution
- Store calibration in non-volatile memory
- Wireless telemetry (Wi-Fi or Bluetooth)
- Frequency-based sound filtering and classification

## Author

**Satya Sreepada**, B.Tech, Semester 5, Embedded Systems project.
