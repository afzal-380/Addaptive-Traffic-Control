# System Architecture: Adaptive Traffic Control System

## Overview

This document describes the system architecture of the adaptive traffic control system for a 4-way intersection. The system dynamically adjusts traffic light timings based on real-time vehicle density detected using computer vision.

## System Block Diagram

```mermaid
graph TD
    subgraph Input
        A[Video Input] --> B[YOLO11-OBB Model]
    end
    subgraph Processing
        B --> C[Vehicle Detection]
        C --> D[Density Calculation]
        D --> E[Adaptive Control Algorithm]
    end
    subgraph Output
        E --> F[PLC Scenario Generation]
        E --> G[Annotated Video]
        E --> H[CSV Data]
    end
    subgraph PLC
        F --> I[Siemens PLC Configuration]
    end
```

## Component Breakdown

### 1. Input Layer

- **Video Input**: A 4-way intersection video captured at 30 FPS.
- **Resolution**: 640x360 pixels.
- **Frame Rate**: 30 frames per second.

### 2. Processing Layer

#### Vehicle Detection
- **Model**: YOLO11-OBB (You Only Look Once, Oriented Bounding Box)
- **Classes Detected**: Large vehicles (9) and small vehicles (10)
- **Confidence Threshold**: 0.25
- **Output**: Oriented bounding boxes around detected vehicles

#### Density Calculation
- **Person Car Units (PCU)**:
  - Large vehicles: 2.5 PCU
  - Small vehicles: 1.0 PCU
- **Smoothing**: 30-frame moving average to reduce noise

#### Adaptive Control Algorithm
- **Total Green Budget**: 40 seconds per cycle
- **Minimum Green Time**: 5 seconds
- **Maximum Green Time**: 20 seconds
- **Allocation Formula**:
  ```
  green_time = round(max(MIN_GREEN_SEC, min(MAX_GREEN_SEC, TOTAL_GREEN_BUDGET_SEC * (density / total_density))), 1)
  ```

### 3. Output Layer

- **Annotated Video**: Video with detected vehicles and zone highlighting
- **CSV Data**: Timing data for each frame with adaptive green light durations
- **PLC Scenarios**: Configuration data for Siemens PLC

### 4. PLC Layer

- **PLC Model**: Siemens PLC
- **Configuration Files**:
  - `HmiBase.xml`
  - `Iecpl.xml`
  - `Siemens.Automation.DomainModel.xml`
- **Key Tags**:
  - `%MW30`: North vehicle density (0-100)
  - `%MW32`: East vehicle density (0-100)
  - `%MW34`: South vehicle density (0-100)
  - `%MW36`: West vehicle density (0-100)

## Data Flow

1. **Video Input**: The input video is processed frame-by-frame.
2. **Vehicle Detection**: YOLO11-OBB detects vehicles in each frame.
3. **Density Calculation**: Vehicle counts are converted to density percentages.
4. **Adaptive Control**: Green light durations are computed based on density.
5. **Output Generation**: Annotated video and CSV data are generated.
6. **PLC Configuration**: Generated scenarios are used to configure the Siemens PLC.

## Software Components

### Jupyter Notebook

- **Main Script**: `software/traffic_control_system.ipynb`
- **Libraries Used**:
  - `ultralytics` for YOLO11-OBB
  - `opencv-python-headless` for video processing
  - `pandas` for data handling

### Siemens PLC Configuration

- **Metadata Files**: Located in `plc/traffic light-afzal/`
- **ChangeList Files**: Define PLC configuration and variables

## Hardware Components

### Traffic Lights
- Controlled via PLC outputs
- Four directions: North, East, South, West

### Sensors
- **Virtual Sensors**: YOLO11-OBB for vehicle detection
- **Physical Sensors**: Not used in this implementation (future improvement)

### PLC
- **Model**: Siemens PLC
- **Interface**: Configurable via ChangeList files

## System Interfaces

### Input Interfaces
- **Video Input**: MP4 video file
- **PLC Configuration**: Siemens PLC metadata files

### Output Interfaces
- **Annotated Video**: MP4 video with vehicle detection overlays
- **CSV Data**: Timing data for PLC configuration
- **PLC Scenarios**: Configuration data for Siemens PLC

## System Requirements

### Software
- Python 3.8+
- Jupyter Notebook
- Libraries: `ultralytics`, `opencv-python-headless`, `pandas`

### Hardware
- Computer with GPU for YOLO11-OBB processing
- Siemens PLC for traffic light control

## Deployment

### Local Execution
1. Clone the repository.
2. Install dependencies.
3. Run the Jupyter notebook with the input video.
4. Generate output files.

### PLC Integration
1. Configure Siemens PLC using generated CSV data.
2. Upload PLC configuration files.
3. Test the system in a controlled environment.

## Error Handling

- **Vehicle Detection Errors**: Low-confidence detections are filtered out.
- **PLC Configuration Errors**: Validated against expected tag formats.
- **Video Processing Errors**: Skips frames with errors and continues processing.

## Future Enhancements

- **Real-Time Communication**: Direct PLC communication for immediate updates.
- **Hybrid Detection**: Integration with physical sensors for improved accuracy.
- **Predictive Analysis**: Machine learning for traffic pattern prediction.
- **Cloud Integration**: Remote monitoring and control.