# Sample Robots

Robot Studio ships with two sample robots, and the repository records one machine designed by an agent over MCP.
They show what a complete project looks like, and they are what the software is tested against.

> **None of these has been built on real hardware.** The checks and simulations below were run in software. They
> find many mistakes, but they do not prove that a robot will work when it is made.

## Opening a sample

- On the Home page, choose **Sample robot · Hexapod H1** or **Sample robot · Tripod T2 · Gen 2**.
- Or ask an agent to use `open_sample` with `hexapod` or `tripod-t2`.

A sample opens as a copy, as a new project of its own. The project you had open stays saved. A fresh install
opens on Hexapod H1.

## Hexapod H1

![Hexapod H1](https://raw.githubusercontent.com/Niomatic/robot-studio/main/docs/readme/robot.jpg)

A complete six-legged walking robot in one project, about 480 parts in 27 sub-assemblies:

- 18 DS3218 servos, three joints per leg (coxa 40 mm, femur 80 mm, tibia 125 mm), every joint held on both sides
  (a servo horn on one, an F693ZZ bearing on the other);
- two printed body plates on standoffs, printed brackets, femurs, tibias and feet, and a printed cover over the
  electronics;
- an ESP32 that runs the gait and Wi-Fi, and a Raspberry Pi Zero 2 W with a camera for vision;
- a 2S battery, a routed carrier board, 31 nets and 39 wires;
- firmware for both controllers, four walking motions, and a remote-control app for the computer as an extension;
- about 2.5 kg.

H1 is designed in code (`src/core/samples/hexapod`) and checked whole by the tests on every run. The tests assert,
among other things, that no two parts share volume, that every joint is free over its travel, that no leg touches
the cover, that the wires are clear and reach while standing and walking, that the design rules pass, that the feet
stand on the ground, and that the firmware's geometry matches the model. `npm run samples` writes it out as the
project package in `samples/hexapod`.

## Tripod T2 · Gen 2

![Tripod T2 · Gen 2](https://raw.githubusercontent.com/Niomatic/robot-studio/main/docs/verification/2026-11-15-tripod-t2-detail-light.png)

A detailed three-legged robot, 546 parts in 15 sub-assemblies:

- three legs at 120°, nine servo-driven joints on bearing-supported pivots;
- twelve removable body and roof panels, curved shin guards and a removable crown;
- two printed electronics decks, separate servo and logic supplies, a fused battery inlet;
- a front camera, a time-of-flight sensor, an IMU and 45 addressable lights;
- 43 wires, 44 nets and three pose motions.

Its ESP32 firmware starts disarmed and refuses to arm until servo calibration is recorded. The generated sketch
compiles with the official Espressif Arduino core 3.3.2.

T2 is an **engineering sample, not a released walking robot**. Three point feet cannot use H1's alternating-tripod
gait. Dynamic balance, power protection, battery undervoltage cutoff, bench fit, thermal endurance and material
creep still need real-world validation. The time-of-flight sensor is connected, but obstacle avoidance is not
written.

## A CNC belt drive designed over MCP

![The motor block](https://raw.githubusercontent.com/Niomatic/robot-studio/main/docs/verification/cnc-belt-drive-v1/motor-block.jpg)

This is not a shipped sample but a record of a real session. An agent connected over MCP built a machine part from
three photos of a CNC table's motor block. It created a new project and designed it entirely through MCP tools:
`new_project`, `create_solid_part`, `define_module`, `set_making`, `set_tolerances`, `add_part`, `mate_parts`,
`set_joint`, `connect_pins`, `write_firmware`, `set_motion` and `set_assembly_steps`.

The design: four 3 mm steel plates on spacers and tie rods, two NEMA 17 steppers, each driving its own GT2 belt loop
to its own carriage on a 2040 rail; the block is fastened at the rail's end. It has 153 parts in 5 sub-assemblies,
12 made parts with material, stock, route and tolerances, an Arduino Nano with two TMC2209 drivers and a 12 V
supply.

The session found missing features, which were then added to the studio:

| Check | Before | After |
| --- | --- | --- |
| A slide driven by a motor through a belt | The physics engine dropped the motor model | The joint names its pulley as its transmission: GT2 20T, 40 mm per turn, so each carriage pushes 92.7 N |
| `simulate_stand` | The machine fell over (it sank 4.8 mm and tipped 22°) | The project is marked as fastened to the bench (`fixedBase`): no drop, no tilt |
| `run_checks` | 48 "loose fit" warnings on spacers and washers | 0 issues |
| Firmware | No travel per motor turn | `robot_model.h` gives 40 mm per turn; the firmware computes 80 steps/mm from it |

![The carriages moving](https://raw.githubusercontent.com/Niomatic/robot-studio/main/docs/verification/cnc-belt-drive-v1/carriages-moving.jpg)

Its stated limits:

- No datasheet was found for the exact stepper model; its torque is taken from a sibling model and other figures are
  typical values, all marked as assumed.
- Plate size, spacer lengths and idler positions were estimated from the photos, not measured.
- The firmware was not compiled, because the AVR board package was not installed. There are no end stops yet.
- The carriages are plastic sliders in the rail slots, not wheeled carriages.

The full record is in
[docs/verification/cnc-belt-drive-v1](https://github.com/Niomatic/robot-studio/tree/main/docs/verification/cnc-belt-drive-v1).

## Using the samples

- Open one and ask an agent to explain it: "Use Robot Studio over MCP. Summarise this project with
  get_project_summary and run_checks."
- Change a copy freely. The sample in `samples/` is not changed.
- Look at their files in the Project place to see a complete [[Project Format]] package.
