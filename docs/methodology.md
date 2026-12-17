# Project Methodology

## 1. Image Acquisition

A mobile camera is used to capture images of fishing net meshes. These images are provided as input to the Python-based detection application.

## 2. Image Processing and Defect Detection

The captured images are processed using Python and OpenCV. A YOLO-based object detection model analyzes the images to identify fishing net mesh defects.

The system focuses on three defect categories:

- Broken Mesh
- Enlarged Holes
- Missing Knots

## 3. Defect Identification

The detection system checks whether the captured mesh contains any of the targeted defects.

- **Normal Mesh:** No defect is identified.
- **Defective Mesh:** One or more targeted defects are identified.

## 4. Signal Transmission

When a defect is detected, the Python application sends a signal to the ESP32 through Wi-Fi.

## 5. Audio Alert Generation

The ESP32 activates the Bluetooth speaker to generate an audio alert when a defect is detected.

The alarm can be stopped when the defect is cleared or through the Blynk application.

## 6. IoT Dashboard Update

The ESP32 communicates the defect status to the Blynk IoT dashboard.

The dashboard displays:

- No Defect
- Defect Detected
- ESP32 online/offline status

It also supports remote alarm ON/OFF control.

## 7. Final Output

The system provides automated fishing net mesh defect detection, audio alerts, and IoT-based status monitoring to support quality inspection.

| Detection Result | Audio Alert | Dashboard |
|---|---|---|
| Normal Mesh | OFF | No Defect |
| Defective Mesh | ON | Defect Detected |
