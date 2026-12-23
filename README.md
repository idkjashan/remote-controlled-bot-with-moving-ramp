# remote-controlled-bot-with-moving-ramp

Wi-Fi controlled SumoBot with a dual-servo front ramp, built on a 15 cm × 15 cm chassis with two geared DC motors (mounted 6 cm from the rear end), an **L298N** motor driver, and an ESP8266 microcontroller.

![Remote controlled bot with moving ramp](./robo.jpg)

## Firmware Summary (`remotecontrolled.ino`)

- **Wi-Fi Access Point Mode:** Starts a soft AP (`Bot-Control_1`, password configured in `remotecontrolled.ino`) and serves an embedded HTTP web UI on port `80` (`/`).
- **L298N Motor Drive:** Differential drive via `ENA`/`ENB` PWM pins (`D1`, `D2`) and direction pins (`D5`–`D8`). Supports forward (`F`), backward (`B`), left (`L`), right (`R`), stop (`S`), and live PWM speed slider (`0–255`, default `200`) through `/action?cmd=...` and `/speed?val=...`.
- **Dual-Servo Ramp State Machine:** Two opposing servos on `D3` and `D4` (`RAMP_UP_POS = 10°`, `RAMP_DOWN_POS = 90°`) driven by a non-blocking state machine (`RAMP_STOPPED`, `RAMP_MOVING_UP`, `RAMP_MOVING_DOWN`) stepping every `15 ms` for smooth actuation via hold buttons (`U`, `D`, release `H`).

## Usage

1. Open `remotecontrolled.ino` in the Arduino IDE with the ESP8266 board package installed.
2. Flash to the NodeMCU / ESP8266 board.
3. Connect to the `Bot-Control_1` Wi-Fi network and open the AP IP printed on Serial (`115200` baud; typically `http://192.168.4.1`).
