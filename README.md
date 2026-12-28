# Autonomous VTOL Drone

A small winged drone that takes off vertically, tilts all four motors to fly forward like a plane, then lands vertically. The size limit is 24 × 24 in and the weight limit is 1 kg.

**Status:** planning. There is no code here yet. The airframe design above and the four pieces under [What we are building](#what-we-are-building) are decided. The off-the-shelf tools are proposals.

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

## What we are building

### Mission state machine (Python)

Runs each flight as a series of explicit states: takeoff, transition, survey, return, and land. Lost link, low battery, and a failed transition each have a defined response, so the drone always has a known next step.

### Safety monitor (C++)

A separate program that watches telemetry and tells the flight controller to abort when a limit is broken. It must react within a fixed time limit, which we will set and measure in testing. It is written in C++ for predictable timing, and it runs apart from the mission code so that a software failure there doesn't stop it.

### Simulation test system

Runs many simulated flights in parallel, each in its own container, including flights with injected faults. Every code change is flown in CI and scored on measures such as mission success and path error. A change that makes the drone fly worse can't be merged.

### Ground station web app (TypeScript and React)

A backend API and a web page that show live position, mission status, and past flights. It is for monitoring only. Setup, tuning, and route planning stay in QGroundControl.

## What we are building on

| Component | What it does | Proposed tool |
|---|---|---|
| **Flight software** | Stabilizes the drone, tilts the motors, and flies GPS routes | [ArduPilot Plane](https://ardupilot.org/plane/docs/guide-tilt-rotor.html), which supports tilting all four motors |
| **Simulator** | Runs the real flight software with a virtual drone | [ArduPilot SITL](https://ardupilot.org/dev/docs/using-sitl-for-ardupilot-testing.html) |
| **Communication** | Carries commands to the flight controller and status back | [MAVLink](https://ardupilot.org/dev/docs/raspberry-pi-via-mavlink.html) |
| **Setup and tuning** | Configures the flight controller and plans routes | [QGroundControl](https://docs.qgroundcontrol.com/master/en/) |
| **Vision** | Finds landing markers and objects in camera images | OpenCV for markers, [Raspberry Pi AI Camera](https://www.raspberrypi.com/documentation/accessories/ai-camera.html) for objects |

### Notes

- **Layers of safety:** we will also configure ArduPilot's own [failsafes](https://ardupilot.org/plane/docs/apms-failsafe-function.html), so a lost radio signal, low battery, or slow transition is handled even if the companion computer stops. A person with the handheld controller must always be able to take over.
- **Simulation** uses a generic aircraft. SITL's `quadplane-tilthvec` frame tilts all four motors, but the real drone will still need its own tuning.
- **Marker landing** also needs ArduPilot's [precision landing script](https://github.com/ArduPilot/ardupilot/blob/master/libraries/AP_Scripting/applets/plane_precland.md) on the flight controller. Our vision code sends it the marker's position.

## Build order

1. Fly a takeoff, transition, and landing in the simulator.
2. Build the mission state machine and fly GPS routes with it in simulation.
3. Add the simulation test system and CI, so later changes are checked automatically.
4. Add the safety monitor, tested with injected faults.
5. Build the ground station web app.
6. Fly the real drone in stages: hover, forward flight, transition, then full missions.
7. Land on a printed marker using the camera.
8. Detect objects with AI, then avoid obstacles. Obstacle avoidance is the hardest step and may need a stronger computer.

## Still to decide

- ArduPilot or PX4 for the flight software
- Companion computer and camera
- Which extra sensors to carry
