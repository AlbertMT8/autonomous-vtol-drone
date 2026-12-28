# Autonomous VTOL Drone

A small winged drone that takes off vertically, tilts all four motors to fly forward like a plane, then lands vertically. The size limit is 24 × 24 in and the weight limit is 1 kg.

**Status:** planning. There is no code here yet. The design above is decided, but the software choices below are proposals.

## How it fits together

```mermaid
flowchart LR
    subgraph Drone
        CAM[Camera] --> VIS
        subgraph PI["Companion computer (Raspberry Pi 5)"]
            VIS[Vision] --> AUTO[Autonomy program]
        end
        AUTO <-->|MAVLink over serial| FC["Flight controller (ArduPilot)"]
        FC --> ACT[Motors and tilt servos]
        SENS[GPS and motion sensors] --> FC
    end
    GCS["Laptop (ground station)"] <-->|MAVLink over radio| FC
    RC[Handheld controller] -->|Manual control| FC
```

The flight controller keeps the drone stable. Our code on the companion computer decides where it should go.

## Components

| Component | What it does | Proposed tool | Our work |
|---|---|---|---|
| **Flight software** | Stabilizes the drone, tilts the motors, flies GPS routes, and handles failsafes | [ArduPilot Plane](https://ardupilot.org/plane/docs/guide-tilt-rotor.html), which supports tilting all four motors | Configure and tune |
| **Ground station** | Sets up the flight controller, plans routes, and shows live status | [QGroundControl](https://docs.qgroundcontrol.com/master/en/) | Use as is |
| **Simulator** | Runs the real flight software with a virtual drone, so we can test without hardware | [ArduPilot SITL](https://ardupilot.org/dev/docs/using-sitl-for-ardupilot-testing.html) | Set up, write test flights |
| **Communication** | Carries commands to the flight controller and status back | [MAVLink](https://ardupilot.org/dev/docs/raspberry-pi-via-mavlink.html), using the pymavlink library | Write a thin wrapper |
| **Autonomy program** | Runs the mission step by step and reacts to position, battery, and vision | Python | Write |
| **Vision** | Finds landing markers and objects in camera images | OpenCV for markers, [Raspberry Pi AI Camera](https://www.raspberrypi.com/documentation/accessories/ai-camera.html) for objects | Write, choose or train a model |

### Notes

- **Failsafes** for a lost radio signal or low battery are set up in ArduPilot, so they don't depend on our code. A person with the handheld controller must always be able to take over.
- **Simulation** uses a generic aircraft. SITL's `quadplane-tilthvec` frame tilts all four motors, but the real drone will still need its own tuning.
- **Marker landing** also needs ArduPilot's [precision landing script](https://github.com/ArduPilot/ardupilot/blob/master/libraries/AP_Scripting/applets/plane_precland.md) on the flight controller. Our vision code sends it the marker's position.
- **Object detection** runs on the AI Camera itself, which leaves the Pi free for other work.

## Build order

1. Fly a takeoff, transition, and landing in the simulator.
2. Fly GPS routes from our Python code, first simulated, then real.
3. Land on a printed marker using the camera.
4. Detect objects with AI.
5. Avoid obstacles. This is the hardest step and may need a stronger computer.

## Still to decide

- ArduPilot or PX4 for the flight software
- Companion computer and camera
- Which extra sensors to carry
