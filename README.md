# Vision-Based Fishing Net Mesh Defect Detection System

An AI-powered fish net mesh inspection system that combines computer vision and IoT to identify mesh defects, trigger audio alerts, and provide remote monitoring.

## Project Overview

Fish net manufacturing requires consistent mesh quality to ensure durability, reliability, and proper functioning. Traditional manual inspection can be time-consuming, labor-intensive, and prone to human error.

This project proposes a vision-based defect detection system using a YOLO object detection model and IoT integration. A camera captures fish net images, and a Python-based computer vision application processes them to identify mesh defects. When a defect is detected, an ESP32 receives a signal through Wi-Fi, activates an audio alert, and updates the Blynk IoT dashboard.

## Key Features

- AI-based fish net mesh defect detection.
- Camera-based image acquisition.
- YOLO-based object detection.
- Image processing using OpenCV.
- Wi-Fi communication between the detection application and ESP32.
- Bluetooth speaker-based audio alerts.
- IoT dashboard monitoring using Blynk.
- Remote alarm ON/OFF control through the Blynk application.

## Defects Identified

The system focuses on identifying the following fish net mesh defects:

1. **Broken Mesh** – Damaged or broken mesh connections.
2. **Enlarged Holes** – Mesh openings that are larger than the expected pattern.
3. **Missing Knots** – Missing connections at mesh intersections.

## System Architecture

The system follows an integrated computer vision and IoT workflow.

```mermaid
flowchart TD
    A[Camera / Mobile Camera] --> B[Image Acquisition]
    B --> C[Python Application]
    C --> D[YOLO Object Detection]
    D --> E{Defect Detected?}
    E -->|Yes| F[Send Signal through Wi-Fi]
    E -->|No| G[Normal Status]
    F --> H[ESP32 WROOM]
    H --> I[Bluetooth Speaker]
    H --> J[Blynk IoT Dashboard]
    G --> J
```

## Working Methodology

1. **Image Acquisition:** A mobile camera captures images of the fish net mesh.
2. **Image Processing:** The captured images are processed using Python and OpenCV.
3. **Defect Detection:** A YOLO-based object detection model analyzes the mesh patterns and identifies defects.
4. **Signal Transmission:** When a defect is detected, the Python application sends a signal to the ESP32 through Wi-Fi.
5. **Audio Alert:** The ESP32 activates the Bluetooth speaker to notify the operator.
6. **IoT Monitoring:** The ESP32 communicates the defect status to the Blynk IoT dashboard.
7. **Remote Control:** The Blynk application provides remote monitoring and alarm ON/OFF control.

## Technologies Used

### Software

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| YOLO | Mesh defect detection |
| OpenCV | Image processing |
| PyCharm | Python development environment |
| Arduino IDE | ESP32 programming |
| Blynk IoT | Remote monitoring and control |

### Hardware

| Component | Purpose |
|---|---|
| Camera / Mobile Camera | Capturing fish net images |
| ESP32-WROOM | Communication and control |
| Bluetooth Speaker | Audio alert |
| Breadboard | Hardware prototyping |

## Expected System Outputs

### Normal Mesh

- The system identifies a normal mesh pattern.
- No defect signal is sent to the ESP32.
- The alarm remains OFF.
- The IoT dashboard displays the normal status.

### Defective Mesh

- The YOLO model identifies a broken or irregular mesh.
- A signal is transmitted to the ESP32 through Wi-Fi.
- The Bluetooth speaker activates an audio alert.
- The Blynk dashboard displays the defect status.

## Project Demonstration

The following video demonstrates the project setup and working process.

[Watch Project Demonstration](./WhatsApp%20Video%202026-03-18%20at%2009.27.53.mp4)

## Repository Structure

```text
Vision_Based-Fishing-Net-Mesh-Defect-Detection-System/
│
├── README.md
├── docs/
│   ├── project-overview.md
│   ├── methodology.md
│   └── system-architecture.md
│
├── presentation/
│   └── project-presentation.pptx
│
├── demo/
│   └── demo-video.mp4
│
├── images/
│   ├── hardware-setup.png
│   ├── normal-mesh.png
│   ├── defect-detected.png
│   └── iot-dashboard.png
│
├── diagrams/
│   ├── system-architecture.png
│   └── workflow.png
│
└── src/
    └── (Source code to be added)
```

*Note: This is the planned repository structure. Some folders and files are not yet available.*

## Project Status

The project demonstration is available in this repository. Source code, model details, dataset information, and detailed implementation instructions will be added when the corresponding project materials become available.

## Team

**Repository Maintainer**

- Malathi Sreekumar – Project documentation and repository maintenance.

**Project Teammates**

- Prajin I
- Nivesh M S

**Project Mentor**

Dr. Y. P. Arul Teen  
Assistant Professor, Department of Electronics and Communication Engineering.

## References

1. Redmon, J., Divvala, S., Girshick, R., and Farhadi, A. (2016). *You Only Look Once: Unified, Real-Time Object Detection.*
2. Bochkovskiy, A., Wang, C. Y., and Liao, H. Y. M. (2020). *YOLOv4: Optimal Speed and Accuracy of Object Detection.*
3. Gubbi, J., Buyya, R., Marusic, S., and Palaniswami, M. (2013). *Internet of Things (IoT): A Vision, Architectural Elements, and Future Directions.*
4. Szeliski, R. (2010). *Computer Vision: Algorithms and Applications.* Springer.
5. Espressif Systems (2023). *ESP32-WROOM-32 Datasheet.*

---

**Academic Project | Computer Vision | Artificial Intelligence | Internet of Things**
