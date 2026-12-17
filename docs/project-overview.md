# Project Overview

## Vision-Based Fishing Net Mesh Defect Detection System

### 1. Introduction

The Vision-Based Fishing Net Mesh Defect Detection System is an AI-based project designed to identify defects in fishing net meshes using computer vision.

The system captures images of fishing nets using a mobile camera and processes them using a YOLO-based object detection model. When a defect is detected, an ESP32 triggers an audio alert and updates the defect status on an IoT dashboard.

### 2. Problem Statement

Manual inspection of fishing net meshes is time-consuming and requires considerable human effort. It may also lead to inconsistent results due to human errors.

An automated inspection system is needed to identify mesh defects efficiently and support better quality control.

### 3. Objectives

- Develop an AI-based system for fishing net mesh defect detection.
- Detect defects using a trained YOLO model.
- Generate real-time alerts when defects are identified.
- Integrate ESP32 for communication and audio alerts.
- Display defect status through an IoT dashboard.
- Reduce manual inspection effort and improve quality control.

### 4. Defects Identified

The system focuses on detecting the following defects:

- Broken Mesh
- Enlarged Holes
- Missing Knots

### 5. Proposed Solution

The proposed system uses a camera to capture fishing net images. The Python application processes the images using a YOLO-based detection model.

When a defect is identified, a signal is sent to the ESP32 through Wi-Fi. The ESP32 activates the Bluetooth speaker for an audio alert and updates the Blynk IoT dashboard with the defect status.

### 6. Applications

- Fishing net manufacturing quality inspection.
- Automated mesh defect monitoring.
- Industrial quality control.

### 7. Project Technologies

- Python
- YOLO
- OpenCV
- ESP32-WROOM
- Arduino IDE
- Blynk IoT Dashboard
