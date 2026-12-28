# Autonomous VTOL Drone

A small winged drone that takes off vertically, tilts all four motors to fly forward like a plane, then lands vertically. The size limit is 24 × 24 in and the weight limit is 1 kg.

**Status:** planning. There is no code here yet. The airframe design above and the four pieces under [Software Breakdown](#software-breakdown) are decided. The existing tools in the table there are proposals.

## How it fits together

```mermaid
flowchart LR
    subgraph Drone
        CAM[Camera] --> VIS
        subgraph PI["Companion computer (Raspberry Pi 5)"]
            VIS["Vision"] --> AUTO["Mission state machine (Python)"]
            SAFE["Safety monitor (C++)"]
        end
        AUTO <-->|MAVLink| FC["Flight controller (ArduPilot)"]
        FC -->|Telemetry| SAFE
        SAFE -->|Abort| FC
        SENS[GPS and motion sensors] --> FC
        FC --> ACT[Motors and tilt servos]
    end
    subgraph Laptop
        API[Backend API] --> WEB["Web app (React)"]
        QGC[QGroundControl]
    end
    FC -->|Telemetry over radio| API
    QGC <-->|MAVLink over radio| FC
    RC[Handheld controller] -->|Manual control| FC
```

The flight controller keeps the drone stable. Our code on the companion computer decides where it should go.

## Software Breakdown

| Component | What it does | Proposed tool |
|---|---|---|
| **Flight software** | Stabilizes the drone, tilts the motors, and flies GPS routes | [ArduPilot Plane](https://ardupilot.org/plane/docs/guide-tilt-rotor.html), which supports tilting all four motors |
| **Simulator** | Runs the real flight software with a virtual drone | [ArduPilot SITL](https://ardupilot.org/dev/docs/using-sitl-for-ardupilot-testing.html) |
| **Communication** | Carries commands to the flight controller and status back | [MAVLink](https://ardupilot.org/dev/docs/raspberry-pi-via-mavlink.html) |
| **Setup and tuning** | Configures the flight controller and plans routes | [QGroundControl](https://docs.qgroundcontrol.com/master/en/) |
| **Vision** | Finds landing markers and objects in camera images | OpenCV for markers, [Raspberry Pi AI Camera](https://www.raspberrypi.com/documentation/accessories/ai-camera.html) for objects |

### Mission state machine (Python)

Runs each flight as a series of explicit states: takeoff, transition, survey, return, and land. Lost link, low battery, and a failed transition each have a defined response, so the drone always has a known next step.

The code for individual missions is also written in Python and runs on top of the state machine.

### Safety monitor (C++)

A separate program that watches telemetry and tells the flight controller to abort when a limit is broken. It must react within a fixed time limit, which we will set and measure in testing. It is written in C++ for predictable timing, and it runs apart from the mission code so that a software failure there doesn't stop it.

### Simulation test system

Runs many simulated flights in parallel, each in its own container, including flights with injected faults. Every code change is flown in CI and scored on measures such as mission success and path error. A change that makes the drone fly worse can't be merged.

### Ground station web app (TypeScript and React)

A backend API and a web page that show live position, mission status, and past flights. It is for monitoring only. Setup, tuning, and route planning stay in QGroundControl.
