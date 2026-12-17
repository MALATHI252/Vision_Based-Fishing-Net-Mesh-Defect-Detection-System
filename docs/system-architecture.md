# System Architecture

## 1. Overview

The Vision-Based Fishing Net Mesh Defect Detection System consists of a camera, a Python-based YOLO detection application, an ESP32 microcontroller, a Bluetooth speaker, and a Blynk IoT dashboard.

These components work together to detect fishing net mesh defects and generate alerts.

## 2. System Components

### Camera
- Captures images of the fishing net mesh.
- Provides input images for defect detection.

### Python Application
- Receives and processes the captured images.
- Uses the YOLO-based object detection model to identify mesh defects.

### ESP32-WROOM
- Receives defect signals from the Python application through Wi-Fi.
- Controls the audio alert.
- Sends defect status to the Blynk IoT dashboard.

### Bluetooth Speaker
- Produces an audio alert when a defect is detected.
- The alarm can be stopped when the defect is cleared or through the Blynk application.

### Blynk IoT Dashboard
- Displays the current defect status.
- Shows online/offline status.
- Supports remote alarm ON/OFF control.

## 3. System Workflow

1. The camera captures an image of the fishing net mesh.
2. The Python application processes the image.
3. The YOLO model detects whether a mesh defect is present.
4. If a defect is detected, a signal is sent to the ESP32 through Wi-Fi.
5. The ESP32 activates the Bluetooth speaker.
6. The ESP32 updates the Blynk dashboard with the defect status.
7. If no defect is detected, the dashboard displays "No Defect" and the alarm remains OFF.

## 4. System Output

| Condition | ESP32 Action | Dashboard Status | Audio Alert |
|---|---|---|---|
| Normal Mesh | No defect signal | No Defect | OFF |
| Defective Mesh | Receives defect signal | Defect Detected | ON |

## 5. Communication

The Python detection application communicates with the ESP32 through Wi-Fi. The ESP32 manages the audio alert and communicates the defect status to the Blynk IoT dashboard.

## 6. Technologies Used

- Python
- YOLO
- OpenCV
- ESP32-WROOM
- Wi-Fi
- Bluetooth Speaker
- Blynk IoT
