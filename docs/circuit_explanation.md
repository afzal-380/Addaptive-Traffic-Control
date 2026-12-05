# Circuit Explanation: Adaptive Traffic Control System

## Overview

This document explains the electrical and electronic components of the adaptive traffic control system, focusing on the circuit design and control logic for traffic lights.

## Circuit Diagram Analysis

The circuit diagram (`docs/circuit.pdf`) provides a detailed view of the electrical setup for the traffic light control system. Below is a breakdown of the key components and their functions.

### Key Components

1. **Traffic Lights**: Controlled via PLC outputs.
2. **Power Supply**: Provides power to the traffic lights and control circuits.
3. **Relays/Contactors**: Used to switch traffic lights on/off based on PLC signals.
4. **Sensors**: Virtual sensors (YOLO11-OBB) are used for vehicle detection in this implementation.
5. **Control Logic**: Implemented in the PLC and Jupyter notebook.

### Power Supply

- **Voltage**: Assumed to be standard 120V or 240V AC, depending on the intersection infrastructure.
- **Distribution**: Power is distributed to traffic lights and control circuits.
- **Protection**: Includes fuses or circuit breakers to protect against overloads.

### Control Circuits

#### Relay Logic

- **Relays**: Used to isolate high-power traffic light circuits from low-power PLC control signals.
- **Contactors**: May be used for larger loads, such as multiple traffic lights.
- **Coils**: Activated by PLC outputs to energize relays/contactors.

#### PLC Interface

- **Input/Output Modules**: Connect the PLC to traffic lights and sensors.
- **Digital Outputs**: Control relays/contactors for traffic lights.
- **Digital Inputs**: Receive signals from sensors (virtual in this case).

### Traffic Light Control

#### Traffic Light Phases

The system controls traffic lights in four phases:
1. **North-South Phase**: Green for North and South, Red for East and West.
2. **East-West Phase**: Green for East and West, Red for North and South.
3. **Pedestrian Phase**: Optional phase for pedestrian crossing (not implemented in this system).
4. **All-Red Phase**: Brief phase where all lights are red to ensure safety during transitions.

#### Signal Wiring

- **Green, Yellow, Red Lights**: Each direction has three lights, controlled independently.
- **PLC Outputs**: Drive relays/contactors for each light.
- **Interlocking**: Ensures that conflicting signals (e.g., green for North and East simultaneously) cannot occur.

### Safety Features

- **Interlocking Logic**: Prevents conflicting signals.
- **Minimum Green Time**: Ensures no direction gets less than 5 seconds of green light.
- **Maximum Green Time**: Limits green light duration to 20 seconds per direction.

## Wiring Diagrams

### Traffic Light Wiring

Each traffic light is wired to a relay or contactor, which is controlled by the PLC. The wiring includes:
- **Power Supply**: Connected to the relay/contactors.
- **Control Signal**: From the PLC to the relay coil.
- **Output**: From the relay contacts to the traffic light.

### PLC Interface Wiring

The PLC interfaces with traffic lights and sensors via:
- **Digital Outputs**: Connected to relay coils.
- **Digital Inputs**: Connected to sensor outputs (virtual in this case).

## Control Logic

### Sequencer Pattern

The sequencer pattern (`docs/sequencer pattern.pdf`) defines the timing and sequence of traffic light phases. Key points include:

- **Phase Order**: North → East → South → West.
- **Green Light Duration**: Dynamically adjusted based on vehicle density.
- **Yellow Light Duration**: Fixed duration (typically 3-5 seconds) to warn drivers.
- **Red Light Duration**: Fixed duration to ensure safety during transitions.

### Tag Table

The tag table (`docs/tagtable.pdf`) defines the variables used in the PLC configuration:

- **%MW30**: North vehicle density (0-100)
- **%MW32**: East vehicle density (0-100)
- **%MW34**: South vehicle density (0-100)
- **%MW36**: West vehicle density (0-100)

These tags are used by the adaptive control algorithm to compute green light durations.

## Adaptive Control Implementation

### Vehicle Detection

- **YOLO11-OBB**: Detects vehicles in four predefined zones (North, East, South, West).
- **Density Calculation**: Converts vehicle counts to density percentages using PCU (Person Car Units).

### Green Light Allocation

The adaptive algorithm computes green light durations based on vehicle density:

```
# Example: North direction
north_density = smoothed["North"]
total_density = sum(smoothed.values())
if total_density == 0:
    north_green_time = MIN_GREEN_SEC
else:
    north_green_time = round(max(MIN_GREEN_SEC, min(MAX_GREEN_SEC, TOTAL_GREEN_BUDGET_SEC * (north_density / total_density))), 1)
```

### PLC Output

The computed green light durations are written to the PLC as:
- `%MW30`: North green light duration (milliseconds)
- `%MW32`: East green light duration (milliseconds)
- `%MW34`: South green light duration (milliseconds)
- `%MW36`: West green light duration (milliseconds)

## Electrical Specifications

### Power Requirements

- **Traffic Lights**: Typically 120V or 240V AC, depending on the model.
- **Control Circuits**: Low-voltage (e.g., 24V DC) for PLC and relay coils.

### Current Ratings

- **Traffic Lights**: Typically 1-2A per light.
- **Relays/Contactors**: Rated for the traffic light load (e.g., 10A-20A).

### Wiring Standards

- **Color Coding**: Follows standard electrical codes (e.g., black for neutral, red for live, green for ground).
- **Conduit**: Properly enclosed to protect wiring.
- **Grounding**: Properly grounded for safety.

## Troubleshooting

### Common Issues

1. **Traffic Lights Not Changing**: Check PLC outputs and relay coils for proper operation.
2. **PLC Communication Errors**: Verify PLC configuration and wiring.
3. **Vehicle Detection Failures**: Ensure YOLO11-OBB model is properly trained and configured.
4. **Power Supply Issues**: Check for voltage drops or overloads.

### Diagnostic Steps

1. **Visual Inspection**: Check wiring and connections for damage or loose connections.
2. **Multimeter Testing**: Verify voltages and continuity in control circuits.
3. **PLC Diagnostics**: Use PLC diagnostics tools to check for errors.
4. **Software Logging**: Review logs from the Jupyter notebook for detection errors.

## Future Enhancements

- **Physical Sensors**: Integration with inductive loop sensors or cameras for improved detection.
- **Real-Time Communication**: Direct PLC communication for immediate traffic light updates.
- **Energy Efficiency**: Optimize power usage during low-traffic periods.
- **Remote Monitoring**: Cloud-based monitoring and control for smart cities.