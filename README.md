# Adaptive Traffic Control System (ATCS) - AI-Driven 4-Way Intersection

## Project Overview

The **Adaptive Traffic Control System (ATCS)** is a sophisticated industrial automation and electronics project designed to optimize urban traffic flow. Utilizing advanced computer vision (**YOLO11-OBB**) and industrial control logic (**Siemens PLC**), this system replaces traditional fixed-timer traffic signals with a dynamic, demand-responsive control strategy.

By counting vehicles in real-time and calculating traffic density across four intersection zones (North, East, South, West), the system intelligently allocates green light durations to minimize congestion and maximize throughput.

---

## Introduction

Urban congestion is a significant challenge in modern cities. Traditional traffic lights operate on fixed cycles that do not account for varying traffic demands throughout the day. This project addresses this inefficiency by integrating **Artificial Intelligence (AI)** for sensing and **Programmable Logic Controllers (PLC)** for robust industrial execution.

The system processes a 4-way intersection video feed, detects vehicles using oriented bounding boxes for high precision, and translates this visual data into actionable timing parameters for industrial-grade traffic controllers.

---

## Project Objectives

- **Reduce Congestion**: Dynamically adjust timings based on actual traffic volume.
- **AI-PLC Integration**: Demonstrate the bridge between high-level computer vision and low-level industrial hardware.
- **Accurate Sensing**: Use Oriented Bounding Boxes (OBB) to accurately count vehicles even in crowded or angled aerial views.
- **Safety and Reliability**: Implement fail-safe interlocking and strict phase sequencing common in industrial environments.
- **Data-Driven Insights**: Generate detailed CSV scenarios for traffic pattern analysis and PLC simulation.

---

## Key Features

- **Real-Time Vehicle Counting**: High-precision detection of small and large vehicles using YOLO11-OBB.
- **PCU-Based Density Calculation**: Uses Passenger Car Units (PCU) to weight large vehicles (2.5x) more heavily than small cars (1.0x).
- **Dynamic Green Light Allocation**: Automatically computes green times between 5s (minimum) and 20s (maximum) within a 40s total budget.
- **Moving Average Smoothing**: A 30-frame smoothing window prevents rapid signal flickering due to momentary detection gaps.
- **Industrial Metadata Export**: Generates TIA Portal-compatible CSV logs for Siemens PLC tag integration.
- **Annotated Visual Feedback**: Provides a processed video output highlighting zones and detection results.

---

## System Architecture

The ATCS operates through a multi-layered architecture, transitioning from visual data acquisition to industrial logic execution.

### High-Level Data Flow

```mermaid
graph TD
    A[Video Input / Camera] --> B[YOLO11-OBB Detection]
    B --> C[Zone Filtering & PCU Weighting]
    C --> D[Moving Average Smoothing]
    D --> E[Adaptive Timing Algorithm]
    E --> F[PLC Scenario CSV & Annotated Video]
    F --> G[Siemens PLC Implementation]
```

### Components and Technologies

- **Vision Core**: YOLO11-OBB (Oriented Bounding Boxes) for detection.
- **Processing Engine**: Python-based Jupyter environment using OpenCV and Pandas.
- **Control Hardware**: Siemens Simatic S7 Series (Targeted Implementation).
- **Documentation/UI**: TIA Portal (Metadata) and HMI Base configuration.

---

## Industrial Automation Concepts

### 1. Demand-Responsive Control
Unlike open-loop fixed timers, this is a **closed-loop feedback system** (where the "sensor" is the camera) that adapts its output (green time) based on the measured input (vehicle density).

### 2. Sequential Phase Control
The system adheres to a strict industrial phase order: **North → East → South → West**. This ensures predictability and allows for consistent interlocking logic to prevent collisions.

### 3. Interlocking and Safety Constraints
- **Minimum Green (5s)**: Ensures pedestrian safety and prevents driver confusion.
- **Maximum Green (20s)**: Prevents "starvation" of directions with lower traffic.
- **Yellow/Red Clearances**: Fixed durations for safe intersection clearing.

---

## Industrial Electronics Concepts

### 1. PLC Interfacing
The system maps virtual density data to specific PLC memory addresses:
- **%MW30**: North Zone Density
- **%MW32**: East Zone Density
- **%MW34**: South Zone Density
- **%MW36**: West Zone Density

### 2. Circuit Design and Signal Logic
The project includes industrial-standard circuit diagrams for traffic signal control, utilizing relays to isolate low-voltage PLC outputs from high-voltage traffic lamp circuits.

![Circuit Diagram](images/circuit-1.jpg)
*Figure 1: Main Control Circuit Overview*

---

## Hardware Components

| Component | Role |
| :--- | :--- |
| **Siemens PLC** | Central processing unit for traffic signal logic. |
| **Relay Modules** | Used for switching 110V/220V traffic lamps via 24V PLC outputs. |
| **Traffic Signal Heads** | Standard Red, Yellow, Green LED modules for four directions. |
| **High-Res Camera** | Mounted at an intersection for aerial vehicle monitoring. |
| **Power Supply** | Industrial 24V DC for PLC/Control and 220V AC for Signals. |

---

## Working Principle

### 1. Detection Phase
The system uses the **YOLO11-OBB** model, which is superior to standard bounding boxes for traffic as it captures the exact orientation of vehicles, reducing overlap errors in tight intersection zones.

### 2. Decision Phase (The Algorithm)
The controller calculates the "Demand" for each road.
- **Total Budget**: 40 seconds.
- **Calculation**: $GreenTime_{Road} = \frac{Density_{Road}}{TotalDensity} \times Budget$
- **Clamping**: The result is clamped between 5.0s and 20.0s.

### 3. Execution Phase
The results are output to a `plc_scenarios.csv` file, providing a "Watch Table" for the Siemens PLC to follow during operation or simulation.

![Sequencer Pattern](images/sequencer-1.jpg)
*Figure 2: PLC Sequencer Pattern Configuration*

---

## Results and Observations

Processing the sample 4-way intersection video yielded the following adaptive behavior:
- **Low Traffic**: All directions received a balanced ~10s green time.
- **Heavy North/South Traffic**: Timings shifted to 18s-20s for N/S, while E/W were reduced to the 5s minimum.
- **PCU Accuracy**: Large trucks were correctly identified and assigned higher priority (2.5 units), reflecting their slower acceleration and higher road occupancy.

---

## Technical Specifications

- **Model**: YOLO11n-OBB
- **Input Resolution**: 640x360 @ 30 FPS
- **PLC Target**: Siemens S7-1200 / S7-1500
- **PCU Weights**: Small Vehicle: 1.0, Large Vehicle: 2.5
- **Timing Accuracy**: ±0.1 seconds
- **Smoothing Window**: 30 Frames (1.0 second of video time)

---

## Repository Structure

```
Adaptive-Traffic-Control-System/
├── LICENSE
├── README.md
├── .gitignore
├── docs/                      # Technical analysis and specifications
│   ├── circuit.pdf            # Original Circuit Schematics
│   ├── tagtable.pdf           # PLC Tag Definitions
│   └── sequencer_pattern.pdf  # Logic Sequences
├── images/                    # Visual documentation and diagrams
├── software/                  # AI Processing Source Code
│   └── traffic_control_system.ipynb
├── plc/                       # Siemens TIA Portal Metadata
│   └── traffic_light_config/
└── data/                      # Sample input and generated results
```

---

## Setup and Installation

1. **Environment Setup**:
   Ensure you have Python 3.8+ installed.
   ```bash
   pip install ultralytics opencv-python-headless pandas
   ```

2. **Hardware/PLC**:
   The `plc/` directory contains metadata extracted from TIA Portal V15. This can be used to recreate the tag tables and logic structures in your own Siemens project.

---

## How to Run

1. Navigate to the `software/` directory.
2. Open `traffic_control_system.ipynb` in your preferred Jupyter environment (VS Code or Colab).
3. Upload your traffic video (or use the sample provided in `data/`).
4. Execute the cells to generate the `annotated_4way_output.mp4` and `plc_scenarios.csv`.

---

## Author

**Afzal Khan**
Industrial Automation & Electronics Engineer

---

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
