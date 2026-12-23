
# Software Documentation

## 1. Software Overview

The software subsystem combines real-time computer vision, embedded motor control, UDP communication and wireless camera streaming.

The robot supports two control modes:

- Hand gesture control
- Manual keyboard control

## 2. Technology Stack

| Technology | Purpose |
|---|---|
| Python | Client-side control application |
| OpenCV | Image processing and video display |
| MediaPipe Tasks API | Hand landmark detection |
| NumPy | Image array processing |
| C++ | ESP32 firmware |
| UDP | Wireless movement commands |
| HTTP/MJPEG | Live camera streaming |
| Multithreading | Concurrent processing and communication |

## 3. Source Code Structure

| File | Description |
|---|---|
| Client_code.py | Hand gesture recognition and robot dashboard |
| Client_code_keyboard.py | Keyboard-based manual control |
| hand_landmarker.task | MediaPipe hand detection model |
| ESP32_Dev.ino | Wi-Fi access point and motor control |
| ESP32_Cam.ino | Camera initialization and live streaming |

## 4. Hand Gesture Recognition

The Python application captures images from the local webcam using OpenCV.

MediaPipe detects 21 hand landmarks and identifies which fingers are extended. The resulting finger configuration is converted into a movement command.

### Gesture Mapping

| Gesture | Action | UDP Command |
|---|---|---|
| Open palm | Forward | F |
| Thumb only | Backward | B |
| Index finger | Left | L |
| Index and middle fingers | Right | R |
| Closed fist | Stop | S |
| Unrecognized or absent hand | Stop | S |

## 5. Keyboard Control

| Key | Action |
|---|---|
| W | Forward |
| S | Backward |
| A | Left |
| D | Right |
| Space | Stop |
| Q | Stop and exit |

The keyboard application currently uses POSIX terminal libraries and is intended for Linux or macOS terminals.

## 6. Wireless Communication

The ESP32 DevKit operates as a Wi-Fi access point.

| Parameter | Configuration |
|---|---|
| Network SSID | ESP32_Car |
| Controller IP | 192.168.4.1 |
| Communication protocol | UDP |
| UDP port | 3333 |
| Expected camera IP | 192.168.4.2 |
| Camera protocol | HTTP/MJPEG |
| Stream endpoint | /stream |

The ESP32-CAM connects to the controller's Wi-Fi network in station mode. Its actual IP address must be verified using the serial monitor.

## 7. ESP32 Motor Control Firmware

The ESP32 receives single-character movement commands over UDP.

These commands activate motor-control functions that drive the DRV8833 using four GPIO outputs.

| Firmware variable | GPIO |
|---|---|
| fr_1 | 25 |
| fr_2 | 26 |
| fl_1 | 27 |
| fl_2 | 14 |

## 8. ESP32-CAM Firmware

The camera firmware uses the AI-Thinker ESP32-CAM pin configuration.

- JPEG image format
- QVGA resolution (320 x 240)
- HTTP server on port 80
- Continuous MJPEG streaming
- Access point fallback when station connection fails

## 9. Robot Control Dashboard

The graphical dashboard displays:

- Live robot camera feed
- Local webcam feed
- Detected hand landmarks
- Recognized gesture
- Active movement command
- UDP transmission and receive-log fields

## 10. Installation

Install Python and the ESP32 board support package in Arduino IDE.

Install the Python dependencies:

```bash
pip install -r requirements.txt
```

Open and upload the corresponding Arduino sketches to the ESP32 DevKit and ESP32-CAM.

Configure matching Wi-Fi credentials on both boards and connect the computer to the robot's network.

Confirm the ESP32-CAM IP address and update the Python stream URL if required.

From the repository root:

```bash
cd Code/Python
python Client_code.py
```

Ensure that hand_landmarker.task is available in the same directory.

For keyboard control on compatible operating systems:

```bash
python Client_code_keyboard.py
```

## 11. Known Limitations and Future Improvements

- Implement a motor command watchdog and communication timeout.
- Add command acknowledgements and periodic heartbeat messages.
- Ensure motor shutdown when the application exits or loses connectivity.
- Improve gesture recognition for different hand orientations.
- Use actual millisecond timestamps for MediaPipe video processing.
- Add Windows-compatible keyboard input.
- Improve camera reconnection and stale-frame detection.
- Replace default Wi-Fi credentials before deployment.
