# Railway Vibration Monitoring System

Developed as the course project for Embedded System Design (BECE403E), a discipline elective we took in the fifth semester (between July 2025 to Dec 2025) of my B.Tech in Electronics and Communication Engineering at VIT Chennai.

A prototype that measures vibration with an accelerometer, tags readings with GPS location and sends a Telegram alert over Wi-Fi when a threshold is crossed. Built on the TI CC3200 LaunchPad (ARM Cortex-M4 with integrated Wi-Fi).

## How it works

1. The CC3200 reads three analog accelerometer axes every 5 seconds and calculates the overall magnitude.
2. It reads the latest position from the GPS module.
3. Each reading is stored in a 200-entry log in RAM. When the log is full, the oldest entry is overwritten.
4. If the magnitude crosses the threshold, the board sends an HTTP request to a Python server, at most once every 30 seconds.
5. The server writes the event to `events.log` and forwards it to Telegram, with a map link if a GPS position is available.

```mermaid
flowchart LR
    A[Accelerometer] --> C[CC3200]
    G[GPS module] --> C
    C --> L[RAM log]
    C -->|HTTP over Wi-Fi| S[Flask server]
    S --> F[events.log]
    S --> T[Telegram alert]
```

## Hardware

- TI CC3200 LaunchPad
- Analog 3-axis accelerometer (X: pin 60, Y: pin 59, Z: pin 58)
- NEO-6M GPS module (UART, 9600 baud)

## Project structure

```text
firmware/railway_monitor.ino   CC3200 firmware (Energia, C/C++)
server/alert.py                Flask server and Telegram forwarding
```

## Running it

**Server**

```bash
pip install flask requests
export TELEGRAM_BOT_TOKEN="your-bot-token"
export TELEGRAM_CHAT_ID="your-chat-id"
python server/alert.py
```

On Windows PowerShell, use `$env:TELEGRAM_BOT_TOKEN="your-bot-token"` and the same form for the chat ID. Recorded events can be viewed at `http://localhost:5000/logs`.

**Firmware**

1. Open `firmware/railway_monitor.ino` in Energia.
2. Set the Wi-Fi name, Wi-Fi password and server IP address at the top of the file. Do not commit your real values.
3. Select the CC3200 LaunchPad and upload.

**Serial commands (115200 baud)**

| Key | Action |
|---|---|
| `d` | Print the log |
| `c` | Clear the log |
| `s` | Send the whole log to the server again |
| `p` | Print the last GPS position |

## Current limitations

- The log is held in RAM, so it is lost when the board loses power. SD card storage is not implemented in this code.
- Overspeed detection is not implemented. Only vibration triggers an alert.
- One reading every 5 seconds is enough to demonstrate the alert path, but too slow to analyse track vibration.
- The accelerometer scaling and threshold have not been calibrated.
- Alerts are sent over plain HTTP without authentication, so the server should only run on a trusted local network.

## Future work

- Sample at a much higher rate and use RMS or frequency analysis
- Add overspeed detection using GPS speed
- Store the log on an SD card
- Calibrate the accelerometer

## Team and Contributions

We planned, integrated and tested the system together, with each member focusing on one area:

| Member | Main focus |
|---|---|
| **Janaki R** | Software: CC3200 firmware for accelerometer and GPS reading, event logging, threshold detection and Wi-Fi alerts |
| **V Shreya** | Hardware: circuit connections and assembly, with Sameeksha Ramesh |
| **Sameeksha Ramesh** | Hardware: circuit connections and assembly, with V Shreya |
