# Components and Specifications: Adaptive Traffic Control System

## Overview

This document lists the hardware and software components used in the adaptive traffic control system, along with their specifications and roles in the system.

## Hardware Components

### Traffic Lights

| Component          | Specification                     | Quantity | Role                                                                 |
|--------------------|---------------------------------|---------|----------------------------------------------------------------------|
| Traffic Light      | Standard 3-color (Red/Yellow/Green) | 12      | Control traffic flow in four directions (3 lights per direction)     |
| Power Supply       | 120V/240V AC                     | 1       | Powers traffic lights and control circuits                        |
| Relays/Contactors  | 10A-20A                          | 12      | Isolate high-power traffic light circuits from low-power PLC signals |
| Wiring             | Standard electrical wiring       | As needed| Connects traffic lights, relays, and PLC                            |

### Sensors (Virtual)

| Component          | Specification                     | Quantity | Role                                                                 |
|--------------------|---------------------------------|---------|----------------------------------------------------------------------|
| YOLO11-OBB Model   | Pretrained for vehicle detection | 1       | Detects and counts vehicles in four zones (North, East, South, West) |

### PLC (Programmable Logic Controller)

| Component          | Specification                     | Quantity | Role                                                                 |
|--------------------|---------------------------------|---------|----------------------------------------------------------------------|
| Siemens PLC        | Standard industrial model          | 1       | Executes control logic and interfaces with traffic lights         |
| Digital Outputs    | 24V DC                           | 12      | Controls relays/contactors for traffic lights                   |
| Digital Inputs     | 24V DC                           | 4       | Receives signals from virtual sensors (YOLO11-OBB)               |

## Software Components

### Jupyter Notebook

| Component          | Specification                     | Role                                                                 |
|--------------------|---------------------------------|----------------------------------------------------------------------|
| `traffic_control_system.ipynb` | Python 3.8+                       | Main script for vehicle detection, density calculation, and adaptive control |
| Libraries          | `ultralytics`, `opencv-python-headless`, `pandas` | Core functionality for video processing and data handling |

### Siemens PLC Configuration

| Component          | Specification                     | Role                                                                 |
|--------------------|---------------------------------|----------------------------------------------------------------------|
| `HmiBase.xml`      | Siemens PLC metadata             | Base configuration for HMI and PLC operations                    |
| `Iecpl.xml`        | Siemens PLC metadata             | IEC programming language configuration                           |
| `Siemens.Automation.DomainModel.xml` | Siemens PLC metadata | Domain model for PLC operations                                  |

## Technical Specifications

### Video Input

| Specification      | Value                             |
|--------------------|----------------------------------|
| Resolution         | 640x360 pixels                   |
| Frame Rate         | 30 FPS                           |
| Format             | MP4                               |
| File Size          | ~50MB (example)                   |

### YOLO11-OBB Model

| Specification      | Value                             |
|--------------------|----------------------------------|
| Model Type         | YOLO11-OBB (Oriented Bounding Box) |
| Classes Detected   | Large vehicles (9), Small vehicles (10) |
| Confidence Threshold | 0.25                             |
| Model Size         | ~5.5MB                            |

### Adaptive Control Algorithm

| Specification      | Value                             |
|--------------------|----------------------------------|
| Total Green Budget | 40 seconds                       |
| Minimum Green Time | 5 seconds                         |
| Maximum Green Time | 20 seconds                        |
| Smoothing Window   | 30 frames                         |
| PCU (Large Vehicle)| 2.5                               |
| PCU (Small Vehicle)| 1.0                               |

### Output Data

| Specification      | Value                             |
|--------------------|----------------------------------|
| Annotated Video    | MP4, 640x360, 30 FPS            |
| CSV Data           | Timing data for each frame        |
| PLC Scenarios      | Configuration data for Siemens PLC |

## System Interfaces

### Input Interfaces

| Interface          | Specification                     | Role                                                                 |
|--------------------|---------------------------------|----------------------------------------------------------------------|
| Video Input        | MP4 file                         | Provides video feed for vehicle detection                         |
| PLC Configuration  | Siemens metadata files         | Configures PLC for traffic light control                         |

### Output Interfaces

| Interface          | Specification                     | Role                                                                 |
|--------------------|---------------------------------|----------------------------------------------------------------------|
| Annotated Video    | MP4 file                         | Video with vehicle detection and zone highlighting               |
| CSV Data           | CSV file                         | Timing data for PLC configuration                               |
| PLC Scenarios      | Siemens metadata files         | Configuration data for PLC                                       |

## Electrical Specifications

### Power Supply

| Specification      | Value                             |
|--------------------|----------------------------------|
| Voltage            | 120V/240V AC                      |
| Frequency          | 50/60 Hz                          |
| Current            | Depends on traffic light load    |

### Control Circuits

| Specification      | Value                             |
|--------------------|----------------------------------|
| Voltage            | 24V DC                           |
| Current            | 0.1A-0.5A (relay coils)          |
| Wiring             | Standard electrical wiring       |

### Traffic Lights

| Specification      | Value                             |
|--------------------|----------------------------------|
| Voltage            | 120V/240V AC                      |
| Current            | 1-2A per light                    |
| Power              | ~100W per light                   |

## PLC Tags and Variables

### Vehicle Density Tags

| Tag                | Description                      | Range          |
|--------------------|----------------------------------|-----------------|
| `%MW30`            | North vehicle density (%)        | 0-100           |
| `%MW32`            | East vehicle density (%)         | 0-100           |
| `%MW34`            | South vehicle density (%)        | 0-100           |
| `%MW36`            | West vehicle density (%)         | 0-100           |

### Green Light Duration Tags

| Tag                | Description                      | Range (ms)      |
|--------------------|----------------------------------|-----------------|
| `%MW30` (Green)    | North green light duration       | 5000-20000      |
| `%MW32` (Green)    | East green light duration        | 5000-20000      |
| `%MW34` (Green)    | South green light duration       | 5000-20000      |
| `%MW36` (Green)    | West green light duration        | 5000-20000      |

## System Requirements

### Software

| Requirement        | Specification                     |
|--------------------|---------------------------------|
| Python             | 3.8+                             |
| Jupyter Notebook   | Latest version                   |
| Libraries          | `ultralytics`, `opencv-python-headless`, `pandas` |

### Hardware

| Requirement        | Specification                     |
|--------------------|---------------------------------|
| Computer           | GPU for YOLO11-OBB processing   |
| Siemens PLC        | Standard industrial model        |
| Traffic Lights     | 12 standard 3-color lights      |

## Compatibility

### Supported PLC Models

- Siemens PLC (compatible with provided metadata files)

### Supported Video Formats

- MP4 (H.264 codec recommended)

### Supported Operating Systems

- Windows, macOS, Linux (for Jupyter Notebook execution)

## Troubleshooting

### Common Issues and Solutions

| Issue                              | Possible Cause                          | Solution                                                                 |
|--------------------|--------------------------------------|--------------------------------------------------------------------------|
| Traffic lights not changing | PLC output failure or relay issue   | Check PLC outputs and relay coils                                      |
| Vehicle detection failures       | Low video quality or model issue      | Improve video quality or retrain YOLO11-OBB model                      |
| PLC communication errors          | Wiring or configuration issue         | Verify PLC wiring and configuration files                             |
| Power supply issues               | Overload or voltage drop              | Check power supply and wiring for damage or overloads                  |

## Future Enhancements

- **Physical Sensors**: Integration with inductive loop sensors or cameras for improved detection.
- **Real-Time Communication**: Direct PLC communication for immediate traffic light updates.
- **Energy Efficiency**: Optimize power usage during low-traffic periods.
- **Remote Monitoring**: Cloud-based monitoring and control for smart cities.
- **Predictive Analysis**: Machine learning for traffic pattern prediction.
- **Multi-Intersection Coordination**: Synchronization with neighboring intersections for smoother traffic flow.