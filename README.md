
# Gesture Controlled Robot

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![ESP32](https://img.shields.io/badge/ESP32-E7352C?style=for-the-badge&logo=espressif&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white)
![Arduino](https://img.shields.io/badge/Arduino-00979D?style=for-the-badge&logo=arduino&logoColor=white)
![KiCad](https://img.shields.io/badge/KiCad-314CB0?style=for-the-badge&logo=kicad&logoColor=white)

**Computer Vision | Embedded Systems | Wireless Robotics**

[Hardware](HARDWARE.md) •
[Software](SOFTWARE.md) •
[Demonstration](media/demo.mp4) •
[Dependencies](requirements.txt)

---

<p align="center">
  <img src="media/robot-demo.gif"
       alt="Gesture Controlled Robot Demonstration"
       width="450">
</p>

<p align="center">
  <a href="media/demo.mp4">▶ Full Demonstration</a>
</p>

## Project Overview

The Gesture Controlled Robot is a robotics club project designed to control a mobile robotic vehicle using real-time hand gestures. The system integrates computer vision, embedded systems, and wireless communication to enable intuitive human-robot interaction.

## Key Features

- Real-time hand gesture recognition
- Wireless robot control using Wi-Fi and UDP
- Live video streaming through ESP32-CAM
- Dual control modes — Gesture and Keyboard
- Interactive robot control dashboard
- Custom PCB designed using KiCad
- Four-wheel robotic platform

## Objectives

- Implement real-time hand gesture recognition.
- Enable contactless robotic vehicle control.
- Establish wireless communication between software and hardware.
- Integrate computer vision with embedded motor control.

## System Architecture

```mermaid
flowchart TD
    A[Hand Gestures] --> B[Camera Input]
    B --> C[Hand Gesture Recognition]
    C --> D[Movement Commands]
    D --> E[Wi-Fi Communication]
    E --> F[ESP32 Controller]
    F --> G[Motor Driver]
    G --> H[Robotic Vehicle]
```

## Technologies Used

| Technology | Application |
|---|---|
| Python | Gesture processing |
| MediaPipe | Hand landmark detection |
| Computer Vision | Gesture recognition |
| C++ | Embedded programming |
| ESP32 | Vehicle control |
| Wi-Fi | Wireless communication |

## Working Principle

1. The camera captures hand gestures.
2. The computer vision system processes hand landmarks.
3. Recognized gestures are converted into movement commands.
4. Commands are transmitted wirelessly to the microcontroller.
5. The microcontroller controls the motors through the motor driver.
6. The robotic vehicle moves according to the received commands.


## Project Demonstration

The working prototype demonstrates wireless robotic vehicle control using hand gestures.

### Prototype Testing

[▶ Watch Project Demonstration](media/demo.mp4)

### YouTube Video

[▶ Watch on YouTube](https://youtu.be/O2FhuWiEf8s)


## Applications

- Human-robot interaction
- Contactless robotic control
- Educational robotics
- Assistive robotic systems
- Industrial automation research

## Future Scope

- Obstacle detection and avoidance
- Improved gesture recognition accuracy
- Autonomous navigation

## Project Status

- Working robotic prototype demonstrated
- Source code available
- Hardware and PCB design documented
- Software architecture documented
- Demonstration video available
- Future improvements identified
