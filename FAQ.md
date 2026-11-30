# FAQ

**What does it cost?**
Nothing. Robot Studio is free, open-source software under the GNU AGPL v3.0 or later. Your AI agent, such as
Claude Code, may have its own costs.

**Which platforms does it run on?**
Windows is the platform it is developed and tested on. Other platforms are not documented or tested, and some
optional parts, such as the native KiCad router and the Freerouting bridge, are verified on Windows x64 only.

**Is there an installer?**
No. You clone the repository and run `npm install` and `npm run dev`. See [[Installation]].

**Which AI agents can use it?**
Any MCP client that supports Streamable HTTP and runs on the same computer. It is developed and tested with Claude
Code. Use the Compact endpoint (`/mcp/compact`) for agents with smaller context windows, and the Full endpoint
(`/mcp`) for clients that apply permission rules to individual tools. See [[Connect an AI Agent]].

**Does it include an AI model?**
No. Robot Studio is the tool an agent works through. You bring the agent. The AI place is for the robot's own AI
models, such as a vision model or a walking policy.

**Can I use it without an AI agent?**
Yes. You can inspect, edit and control the design in the window yourself. The window and agents use the same
validated commands, checks and undo history.

**Does it need the internet?**
`npm install` does. After that, designing works offline. These actions reach the internet, and the ones that
download something ask you first: downloading arduino-cli, board packages, PrusaSlicer or OrcaSlicer; downloading
AI models from Hugging Face; adding libraries or add-ons from a source address; Git push and pull to a remote; and
reading exchange rates to show prices in one currency in the Build place. Printer links and printer discovery stay
on your local network. Your AI agent may need the internet for its own model.

**Can other computers on my network reach it?**
No. The server listens on `127.0.0.1` only and checks every request's Host and Origin headers. There is no password,
so any program on your own computer can reach it. Real-world actions still wait for your approval in the window.

**Has anything designed with it been built on real hardware?**
Not yet. The sample robots and the CNC belt drive example exist in software, checked by the studio's tests and
simulations. Uploading firmware, the serial monitor, deploying to a Raspberry Pi and sending files to printers have
not been tried against real hardware. See [[Sample Robots]].

**Does the simulation prove my robot will work?**
No. MuJoCo physics, joint sweeps, interference checks and electrical reviews find many mistakes early. They are
checks before hardware, not proof. Part data that a datasheet does not give is marked as assumed.

**Do I need KiCad?**
Only for KiCad's checks and outputs: schematic ERC, board DRC, pour filling and fabrication files. KiCad 9 or newer
covers the checks and exports; pour filling and the Freerouting bridge need exactly KiCad 10.0.8. See
[[External Programs and Add-ons]].

**Can it order parts or boards for me?**
No. It writes the shopping list, the board's fabrication files and everything else into a build folder. No export
places an order.

**Can I open my existing KiCad schematic?**
`open_project` opens a KiCad schematic (`.kicad_sch` or `.kicad_pro`) as a new project of one board. Read the
warnings it returns: they name footprints that were not found and parts left out.

**Where are my projects?**
In `%APPDATA%\Robot Studio\projects\`, one folder per project, saved automatically. *Export project…* writes one
`.robotstudio` file you can share. See [[Project Format]].

**How do I undo what the agent did?**
Press Ctrl+Z in the window, or ask the agent to undo. Each place keeps its own history, and the agent's changes are
in it. See [[Your First Robot]].

**What licence is it under?**
The GNU Affero General Public License v3.0 or later. The KiCad-derived parts under `native/pns` and
`third_party/kicad-pns` are GPL-3.0-or-later, and other third-party code and data keep their own licences, listed
in [third_party/](https://github.com/Niomatic/robot-studio/tree/main/third_party).

**How do I report a bug or contribute?**
Open an [issue](https://github.com/Niomatic/robot-studio/issues) or a pull request. Read [[Development]] first.
