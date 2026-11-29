# Team 3 Novice Drive Code

This document describes how the current PROS/LemLib program is organized and
how control flows through its modules. It documents the software configuration;
it cannot confirm that physical devices are plugged into the declared ports.

![Corrected robot code flow and device map](./robot-code-flow.svg)

## Program flow

```mermaid
flowchart TD
    Boot["PROS program starts"] --> Init["initialize()"]
    Init --> LCD["Initialize PROS brain LCD"]
    LCD --> Calibrate["Calibrate chassis and set drive brake mode"]
    Calibrate --> SetupIntake["setupIntake()"]
    SetupIntake --> SetupArm["setupArm() and tare arm position"]
    SetupArm --> Competition{"PROS competition mode"}

    Competition -->|Autonomous| Autonomous["autonomous()"]
    Competition -->|Driver control| Opcontrol["opcontrol() loop"]
    Competition -->|Disabled| Disabled["disabled()"]
    Competition -->|Competition initialization| CompetitionInit["competition_initialize()"]

    Autonomous --> Empty["Currently empty: no autonomous behavior"]
    Disabled --> NoAction["Currently no behavior"]
    CompetitionInit --> NoAction

    Opcontrol --> ReadDrive["Read left Y and right X sticks"]
    ReadDrive --> Deadband["Apply stick deadband and slow-mode scale"]
    Deadband --> Drive{"Any drive input?"}
    Drive -->|Yes| Arcade["chassis.arcade(throttle, turn)"]
    Drive -->|No| BrakeDrive["Brake left and right motor groups"]

    Arcade --> Toggle["Check Y new press and toggle slow mode"]
    BrakeDrive --> Toggle
    Toggle --> Intake["updateIntake()"]
    Intake --> Arm["updateArm()"]
    Arm --> Warnings["Check match timer and rumble warnings"]
    Warnings --> Delay["Wait 10 ms"]
    Delay --> Opcontrol
```

`initialize()` runs the common setup. PROS dispatches callbacks based on the
competition state; `competition_initialize()` may run while the field is
connected and the robot is disabled. Driver control repeats until the competition
mode changes; `opcontrol()` itself does not contain a mode-exit condition.

## Code modules and device relationships

```mermaid
flowchart LR
    Controller["Master controller"]
    Main["src/main.cpp<br/>PROS callbacks and driver loop"]
    Objects["src/drivecode/objects.cpp<br/>Shared device and LemLib objects"]
    ObjectsHeader["include/drivecode/objects.hpp<br/>Shared declarations"]
    Intake["src/drivecode/intake.cpp<br/>Intake behavior"]
    IntakeHeader["include/drivecode/intake.hpp<br/>Intake function declarations"]
    Arm["src/drivecode/arm.cpp<br/>Arm behavior"]
    ArmHeader["include/drivecode/arm.hpp<br/>Arm function declarations"]
    Drive["LemLib chassis<br/>left and right motor groups"]
    IntakeMotor["Intake motor<br/>smart port 7"]
    ArmMotor["Arm motor<br/>smart port 8"]

    Main -->|uses lifecycle and drive control| ObjectsHeader
    Main -->|calls setup and update functions| IntakeHeader
    Main -->|calls setup and update functions| ArmHeader
    Objects --> ObjectsHeader
    Objects --> Drive
    Objects --> IntakeMotor
    Objects --> ArmMotor
    Controller -->|sticks and slow-mode toggle| Main
    Controller -->|R1 / R2| Intake
    Controller -->|L1 / L2 / D-pad| Arm
    Main -->|chassis.arcade| Drive
    Main --> Intake
    Main --> Arm
    Intake --> IntakeMotor
    Arm --> ArmMotor
```

### Device configuration in code

| Software device | Declared port(s) | Configuration |
| --- | --- | --- |
| Left drive motor group | 1, 2, 3 | Blue gearset |
| Right drive motor group | 4, 5, 6 | Blue gearset; negative port numbers reverse direction |
| Intake | 7 | Blue gearset |
| Arm | 8 | Red gearset; position units are degrees |
| Controller | Master controller | Arcade driving and mechanism buttons |

These are unique software port assignments, not evidence that the hardware is
connected or correctly configured. Verify each motor's physical smart-port
connection, cartridge, and direction on the robot.

## Driver controls

| Input | Behavior |
| --- | --- |
| Left stick Y | Drive forward and backward |
| Right stick X | Turn |
| Y button | Toggle reduced-speed mode |
| R1 / R2 | Run intake forward / reverse |
| L1 / L2 | Move arm manually up / down |
| D-pad Up / Right / Down | Move arm to the high, low, or folded preset |

The driver loop also rumbles the controller at 15 seconds and 5 seconds
remaining in its 1:45 timer. This is a local timer started when `opcontrol()`
begins.

## Current limitations

- `autonomous()` is empty, so the robot has no programmed autonomous routine.
- The LemLib odometry sensor set contains only null sensors, and both
  LemLib motion-controller settings are zero. Tracking and autonomous motion
  are not configured.
- The arm's startup tare makes its software position zero equal to its position
  when the program starts. The presets and software travel checks are only
  meaningful if the arm is at the expected reference position; no homing or
  external limit sensor is configured here.
- The drivetrain's track width, wheel size, and motor speed assumptions in
  `objects.cpp` should be checked against the actual robot.

The file map above describes the current source organization. Physical
completeness, wiring, mechanical safety, and whether additional sensors or
mechanisms are required must be checked on the actual robot.
