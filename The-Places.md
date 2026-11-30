# The Places

Robot Studio's window has nine **places** across the top. Each is a view of the same project: a part added in one
place is the same part in every other. Changes from you and from an agent appear in all of them at once.

| Place | What it is for |
| --- | --- |
| [Robot](#robot) | The 3D assembly |
| [Motion](#motion) | What the robot does over time |
| [Schematic](#schematic) | How the parts are wired |
| [PCB](#pcb) | The circuit boards |
| [Code](#code) | The programs of the robot |
| [AI](#ai) | The robot's AI models |
| [Parts](#parts) | The parts designed for this robot |
| [Project](#project) | The project's files and Git history |
| [Build](#build) | Everything it takes to build the robot |

Any place, or a single source file, can be taken out of the main window into a window of its own, for example on
a second monitor. The windows share the selection, the theme and the groups' visibility. **Settings** (the gear in
the top bar) and the **Home** page sit beside the places.

## Robot

![Hexapod H1 in the Robot place](https://raw.githubusercontent.com/Niomatic/robot-studio/main/docs/readme/robot.jpg)

The 3D assembly: sub-assemblies, parts, and the joints that move as they really can. Wires are laid by a physics
solver as soft rods that keep their length and bend no tighter than their kind allows.

- Every part belongs to one of five standard groups: **structure**, **motion**, **electronics**, **wiring** and
  **cover**. Each group can be shown, faded or hidden.
- A part's details open on request: what it is, how it is made, its route step by step, its files.
- Display modes: edges (the default), shaded, wireframe and realistic; perspective or isometric projection; up to
  three section planes to look inside.
- **Control mode** drives the robot in the MuJoCo physics simulation.

![A made part's details](https://raw.githubusercontent.com/Niomatic/robot-studio/main/docs/readme/part-details.jpg)

## Motion

![The Motion place](https://raw.githubusercontent.com/Niomatic/robot-studio/main/docs/readme/motion.jpg)

Motions as the robot's joints over time (keyframes), with the actions of its code on lanes. A motion is played on
the model and can be run in the MuJoCo physics engine. While a motion plays, a fading trail follows the tip of every
limb it moves. Agents use `set_motion`, `check_motion`, `play_motion` and `simulate_motion`.

## Schematic

![System overview](https://raw.githubusercontent.com/Niomatic/robot-studio/main/docs/readme/system-overview.jpg)

![A schematic page](https://raw.githubusercontent.com/Niomatic/robot-studio/main/docs/readme/schematic.jpg)

Several boards, each with its pages. A **system overview** shows the control boards, actuators, batteries and
modules. Pages use standard symbols, wires drawn by hand and buses. With KiCad installed, KiCad's electrical rule
check (ERC) runs on the sheet and KiCad's symbol libraries can be searched. Every board or module can carry a
picture.

## PCB

![PCB layout](https://raw.githubusercontent.com/Niomatic/robot-studio/main/docs/readme/pcb-layout.jpg)

![The 3D board](https://raw.githubusercontent.com/Niomatic/robot-studio/main/docs/readme/pcb-3d.jpg)

Board layout on KiCad 10's own engines: Push & Shove routing, differential pairs, length tuning, copper pours,
teardrops, via stitching, 1 to 10 copper layers, design-rule checks (DRC) and fabrication files, shown in 2D and as
a realistic 3D board. A board in the robot is one part made from its PCB, so moving a component on the PCB moves it
in the 3D assembly.

The KiCad engines need programs that `npm install` does not provide: KiCad itself for DRC, pours and fabrication
files, the native router helper for interactive Push & Shove routing, and Freerouting for whole-board automatic
routing. See [[External Programs and Add-ons]].

## Code

![The Code place](https://raw.githubusercontent.com/Niomatic/robot-studio/main/docs/readme/code.jpg)

A JetBrains-style code editor on Monaco and clangd, with one folder of sources per controller.

- Builds and uploads Arduino-class firmware with arduino-cli.
- Runs Python on this computer and deploys a controller's files to a Linux computer over SSH.
- A serial monitor.
- Files generated from the design and kept in step with it: `pins.h` (a constant for every wired pin),
  `robot_model.h` (every joint with its travel and how the controller drives it) and `robot_motions.h` (every
  motion as a table). On a Linux computer they are Python modules.

Not yet tried on real hardware: uploading to a real board, the serial monitor against a real board, and deploying
to a real Raspberry Pi.

## AI

The robot's AI models: a walking policy, a vision model, a language or speech model. Models are kept apart from
code. The AI place brings a model in, describes it and puts it on the computer of the robot that runs it. The
code of that computer then gets a generated, read-only `robot_ai.py` (`robot_ai.h` on a microcontroller) that
names the model's file and its inputs and outputs.

- Models come from files on this computer (ONNX, safetensors, GGUF, TensorFlow Lite, PyTorch) or from Hugging Face.
  Both ask for your approval first.
- An ONNX model can be run on this computer with ONNX Runtime to see that it loads and what it returns. Those
  figures are this computer's, not the robot's.
- A policy exported with its wiring can be played on the robot in the MuJoCo simulation.
- Training is done by other programs the studio starts: a training script of your own, or NVIDIA Isaac Lab through
  its add-on (see [[External Programs and Add-ons]]).

## Parts

![The Parts place](https://raw.githubusercontent.com/Niomatic/robot-studio/main/docs/readme/parts.jpg)

The designs made for this robot, grouped by how each one is made. Parts are parametric templates (plate with holes,
L-bracket, NEMA 17 motor mount, shaft, spacer, spur gear, wheel, disc) or B-rep solids built feature by feature on
Open CASCADE. STEP files can be imported. Each made part says its material, stock, route and tolerances, and its
manufacturing drawing is drawn from its solid (see [[Manufacturing]]).

## Project

The project package as files, each shown as what it means: the assembly, the mates and joints, the wires, each
motion, the netlist, the boards, each source file. The project's Git history is here too, once Git versions are
turned on for the project. See [[Project Format]].

## Build

![Build: the Make step](https://raw.githubusercontent.com/Niomatic/robot-studio/main/docs/readme/build-make.jpg)

Everything it takes to build the robot, in the order it is done, each step with what is still missing:

1. **Buy:** the standard parts, and the wire as a cut list, with any supplier listings and approximate prices.
2. **Make:** each made part by shop, with its picture, route and files; and each circuit board: ordering it,
   assembling it and testing it.
3. **Program:** every controller and how its program gets onto it.
4. **Assemble:** the written assembly steps and the kit of each sub-assembly.
5. **Apps & tools:** programs made for this robot, such as a remote control, run with one click.

The **Workshop** holds the machines you have (3D printers, lasers, mills, lathes) with their calibration, slicer
profiles and how files reach them. A printed part can be sliced and its G-code simulated move by move before
anything is sent:

![G-code simulation](https://raw.githubusercontent.com/Niomatic/robot-studio/main/docs/readme/gcode-simulation.jpg)

See [[Manufacturing]].
