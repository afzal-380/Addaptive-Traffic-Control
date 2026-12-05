# Technical Analysis: Adaptive Traffic Control System

## Overview

This document provides a detailed technical analysis of the adaptive traffic control system implemented for a 4-way intersection. The system dynamically adjusts traffic light timings based on real-time vehicle density detected using YOLO11-OBB object detection.

## System Architecture

### High-Level Block Diagram

```mermaid
graph TD
    A[Input Video] --> B[YOLO11-OBB Vehicle Detection]
    B --> C[Vehicle Counting & Density Calculation]
    C --> D[Adaptive Green Light Timing Algorithm]
    D --> E[PLC Scenario Generation]
    E --> F[Output: Annotated Video & CSV Data]
```

### Components

1. **Input Video**: A 4-way intersection video captured at 30 FPS.
2. **YOLO11-OBB**: Object detection model for identifying and counting vehicles.
3. **Vehicle Counting & Density Calculation**: Processes detected vehicles to calculate density for each direction.
4. **Adaptive Green Light Timing Algorithm**: Adjusts green light durations based on vehicle density.
5. **PLC Scenario Generation**: Generates timing data for Siemens PLC configuration.
6. **Output**: Annotated video and CSV data for analysis.

## Industrial Electronics Concepts

### Circuit Design

The system leverages the following electronic components and concepts:

- **Sensors**: Vehicle detection is achieved through computer vision (YOLO11-OBB) rather than physical sensors.
- **Actuators**: Traffic lights controlled via PLC outputs.
- **Power Supply**: Assumed to be provided by the intersection infrastructure.
- **Control Logic**: Implemented in the Jupyter notebook and PLC configuration.

### Electrical Schematics

The circuit diagram (`docs/circuit.pdf`) includes:
- Traffic light control circuits
- Power distribution for traffic lights
- Interfacing between PLC and traffic lights

### Key Components

- **Traffic Lights**: Controlled via PLC outputs
- **Sensors**: Virtual (YOLO11-OBB) for vehicle detection
- **PLC**: Siemens PLC for executing control logic

## Industrial Automation Concepts

### Control Strategy

The system employs an adaptive control strategy:

1. **Vehicle Detection**: YOLO11-OBB detects vehicles in four predefined zones (North, East, South, West).
2. **Density Calculation**: Vehicle density is calculated using Person Car Units (PCU), where:
   - Large vehicles contribute 2.5 PCU
   - Small vehicles contribute 1.0 PCU
3. **Green Light Allocation**: Green light durations are dynamically adjusted based on vehicle density.
4. **PLC Integration**: Generated scenarios are used to configure the Siemens PLC.

### Control Sequence

1. **Power On**: System initializes and loads the YOLO11-OBB model.
2. **Vehicle Detection**: Video frames are processed to detect vehicles in each zone.
3. **Density Calculation**: Vehicle counts are converted to density percentages.
4. **Green Light Allocation**: Adaptive algorithm computes green light durations.
5. **Output Generation**: Annotated video and CSV data are generated for analysis.

### Interlocking and Safety Logic

- **Strict Phase Order**: Traffic lights follow a strict sequence (North → East → South → West).
- **Minimum Green Time**: Ensures no direction gets less than 5 seconds of green light.
- **Maximum Green Time**: Limits green light duration to 20 seconds per direction.

## Working Principle

### Adaptive Green Light Timing Algorithm

The algorithm dynamically allocates green light durations based on the following:

- **Total Green Budget**: 40 seconds per cycle
- **Vehicle Density**: Calculated as a percentage of the maximum possible density
- **Smoothing Window**: 30-frame moving average to mitigate short-term fluctuations

The formula for green light allocation is:

```
raw_time = MIN_GREEN_SEC if total_demand == 0 else TOTAL_GREEN_BUDGET_SEC * (density / total_density)
green_time = round(max(MIN_GREEN_SEC, min(MAX_GREEN_SEC, raw_time)), 1)
```

### Vehicle Density Calculation

Vehicle density is calculated as:

```
# Large vehicles (2.5 PCU) and small vehicles (1.0 PCU)
raw_pcu = {road: 0.0 for road in REGION_POINTS}
for vehicle in detected_vehicles:
    weight = 2.5 if vehicle.is_large else 1.0
    road = determine_road(vehicle.position)
    raw_pcu[road] += weight

# Smoothing
smoothed = {road: round(sum(history[road]) / len(history[road]), 2) for road in REGION_POINTS}
```

## Siemens PLC Integration

### PLC Configuration

The Siemens PLC configuration includes:
- **Tag Table**: Defines variables for vehicle counts and density percentages.
- **Sequencer Patterns**: Configures the timing sequences for traffic lights.
- **HMI Base**: User interface for monitoring and control.

### Key PLC Tags

- `%MW30`: North vehicle density (0-100)
- `%MW32`: East vehicle density (0-100)
- `%MW34`: South vehicle density (0-100)
- `%MW36`: West vehicle density (0-100)

### PLC Scenario Generation

The generated CSV file (`data/plc_scenarios.csv`) includes:
- Timestamp (seconds)
- Vehicle counts for each direction
- Density percentages for each direction
- Green light durations (milliseconds) for each direction

## Applications

This system can be applied to:
- Smart traffic management in urban areas
- Adaptive traffic control for intersections with varying traffic patterns
- Integration with smart city infrastructure

## Limitations

- **Computer Vision Dependency**: Relies on YOLO11-OBB for vehicle detection, which may not be as accurate as physical sensors in all conditions.
- **PLC Configuration**: Requires Siemens PLC for execution.
- **Video Quality**: Performance depends on video resolution and quality.

## Future Improvements

- Integration with physical sensors for hybrid detection
- Real-time PLC communication for immediate traffic light updates
- Machine learning for predictive traffic pattern analysis
- Integration with traffic management systems for broader control