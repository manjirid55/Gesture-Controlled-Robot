
# Gesture Controlled Robot

## Project Overview

The Gesture Controlled Robot is a robotics club project designed to control a mobile robotic vehicle using real-time hand gestures. The system integrates computer vision, embedded systems, and wireless communication to enable intuitive human-robot interaction.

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
- Real-time camera feedback

## Project Status

Working prototype demonstrated. Detailed hardware and software documentation is in progress.
