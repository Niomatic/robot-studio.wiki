# Robot Studio

Robot Studio is a free, open-source desktop studio for designing complete robots. One typed project holds the
mechanics (3D assembly, joints, wires), the electronics (schematics and circuit boards), the firmware and other
code, and the package needed to make the robot: drawings, files for each manufacturing process and a list of what
to buy.

AI agents do most of the design work. They use the studio's built-in **MCP server** (Model Context Protocol, a
standard way for an AI agent to call a program's tools). Every change an agent makes appears in the window as it
happens. You can look inside any part, change it, undo it or take over at any time.

![Hexapod H1 in the Robot place, realistic display](https://raw.githubusercontent.com/Niomatic/robot-studio/main/docs/readme/robot.jpg)

> **Where it stands.** Robot Studio is version 0.1.0 and is developed and tested on Windows. Simple and hobby-class
> robots, such as the six-legged Hexapod H1 sample, can be designed end to end in software. **Nothing designed in
> Robot Studio has been built on real hardware yet.** Checks and simulations help you find mistakes early, but they
> do not prove that a design works. See [[FAQ]] and [[Sample Robots]].

## Start in 3 steps

**1. Install and run** (Windows, with [Git](https://git-scm.com/) and [Node.js 24 LTS](https://nodejs.org/)
installed). In PowerShell:

```powershell
git clone https://github.com/Niomatic/robot-studio.git
cd robot-studio
npm install
npm run dev
```

**2. Connect Claude Code.** In a second terminal, from any folder:

```powershell
claude mcp add --transport http --scope user robot-studio http://127.0.0.1:7801/mcp/compact
```

Then start `claude`. If you start `claude` inside the `robot-studio` folder instead, Claude Code offers the server
from the repository's `.mcp.json`.

**3. Ask for a robot:**

> Use Robot Studio over MCP. Create a new project called "Pan-Tilt" and design a pan-tilt head: an ESP32 and two servos, a printed base and brackets with working joints, the wiring and schematic, a small carrier PCB and firmware that sweeps both axes slowly. Run the checks, fix every issue they find, and tell me what to buy and what to print.

[[Your First Robot]] walks through what happens next.

## Wiki map

| Page | What it covers |
| --- | --- |
| [[Installation]] | Requirements, commands, what `npm install` and `npm run dev` do, updating, where projects are stored, troubleshooting |
| [[Connect an AI Agent]] | The Full (`/mcp`) and Compact (`/mcp/compact`) endpoints, Claude Code, other MCP clients, security |
| [[Your First Robot]] | A first session step by step, what to watch, notes for the agent, checks and undo |
| [[Example Prompts]] | Prompts for mechanics, wiring, PCB, firmware, motion, manufacturing and checking |
| [[The Places]] | Robot, Motion, Schematic, PCB, Code, AI, Parts, Project and Build |
| [[MCP Tools]] | Tool categories with real tool names, approvals, design feedback and notes for the agent |
| [[Project Format]] | The `project.rsproj` package folder and the `.robotstudio` export |
| [[Sample Robots]] | Hexapod H1, Tripod T2 and a CNC belt drive designed over MCP |
| [[Manufacturing]] | Drawings, process rules, 3D printing, PCB fabrication files, the Build place |
| [[External Programs and Add-ons]] | KiCad, PrusaSlicer, OrcaSlicer, arduino-cli, Freerouting, MuJoCo, add-ons, licences |
| [[Development]] | Repository map, commands, tests, sandboxes, contributing, licence |
| [[FAQ]] | Short, honest answers |

## Built on open-source cores

Robot Studio integrates established open-source engines behind its own interfaces:

| Capability | Core |
| --- | --- |
| Solid modelling, STEP, drawings | Open CASCADE through [replicad](https://github.com/sgenoud/replicad) |
| Physics and motion | [MuJoCo](https://github.com/google-deepmind/mujoco) (WebAssembly) |
| PCB checks, routing, fabrication | [KiCad](https://www.kicad.org/) 10, [Freerouting](https://github.com/freerouting/freerouting), [tscircuit](https://github.com/tscircuit/tscircuit) |
| Code editor and C++ intelligence | [Monaco](https://github.com/microsoft/monaco-editor), [clangd](https://clangd.llvm.org/) |
| Firmware build and upload | [arduino-cli](https://github.com/arduino/arduino-cli) |
| Slicing | [PrusaSlicer](https://github.com/prusa3d/PrusaSlicer); [OrcaSlicer](https://github.com/OrcaSlicer/OrcaSlicer) as an add-on |
| 3D view | [three.js](https://threejs.org/) with react-three-fiber |
| Agent protocol | [Model Context Protocol](https://modelcontextprotocol.io/) SDK |

## Links

- Source code: [github.com/Niomatic/robot-studio](https://github.com/Niomatic/robot-studio)
- Progress against the goal: [docs/progress-report.html](https://github.com/Niomatic/robot-studio/blob/main/docs/progress-report.html)
- Bugs and ideas: [Issues](https://github.com/Niomatic/robot-studio/issues)
- Licence: [GNU AGPL v3.0 or later](https://github.com/Niomatic/robot-studio/blob/main/LICENSE). Third-party parts keep their own licences.
