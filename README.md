# Vision-Guided Behavior — Face Tracking

## Overview
Connects real-time computer vision to physical actuation by detecting a human face in the camera feed, computing horizontal and vertical offsets from the frame center, and driving head or body servos to keep the target centered.

## Key Topics Covered
* **Real-Time Face Detection:** Running lightweight face detection, e.g., Haar cascades, DNN face detector, or MediaPipe, on live camera frames while maintaining responsive FPS.
* **Closed-Loop Visual Servoing:** Converting bounding-box center coordinates into pan, tilt, and optional distance, follow, error signals using proportional or PID control.
* **Stability and Edge-Case Handling:** Applying deadbands to prevent servo jitter, clamping joint angle limits, smoothing noisy detections, and executing safe idle and search behavior when no face is detected.
