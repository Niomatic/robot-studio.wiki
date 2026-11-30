# Example Prompts

These prompts are written for Claude Code connected to Robot Studio (see [[Connect an AI Agent]]), but any MCP
agent can use them. They name real tools so the agent finds the right path quickly. Through the Compact endpoint
the agent reaches each named tool with `execute_tool` after reading its schema with `describe_tool`.

Tips that apply to every prompt:

- Start with "Use Robot Studio over MCP" so the agent knows which tools to use.
- Ask for one stage at a time when you want to look at each result before going on.
- Ask the agent to say which dimensions and ratings it **assumed**, and to ask you before it guesses anything that
  decides a fit.
- End a design stage with `run_checks` and a `capture_view` of the place you care about.

## New project

**1. A first robot**

> Use Robot Studio over MCP. Create a new project called "Pan-Tilt" and design a pan-tilt head: an ESP32 and two servos, a printed base and brackets with working joints, the wiring and schematic, a small carrier PCB and firmware that sweeps both axes slowly. Run the checks, fix every issue they find, and tell me what to buy and what to print.

**2. Mechanics first, then stop**

> Use Robot Studio over MCP. Create a new project called "Pan-Tilt Head": two SG90 servos and a printed bracket on a printed base, driven later by an Arduino Nano. Build only the mechanics: place the parts with mate_parts, turn the two mates into joints with set_joint (the servos as their actuators), and check both joints with check_joint_travel. Then show me a capture_view of the Robot place and stop.

**3. Start from a sample**

> Use Robot Studio over MCP. Open a copy of the Tripod T2 sample with open_sample, then give me a summary of its sub-assemblies, joints and open issues from get_project_summary and run_checks. Do not change anything.

## A mechanical part from photos

**4. A part from your photos** (attach the photos to your message)

> Use Robot Studio over MCP. These photos show a motor bracket I want to reproduce. Create a new project and model it with create_solid_part. Read the dimensions you can from the photos and list every one you estimated. Use standard fasteners from find_fastener and standard bearings from find_bearing instead of drawing your own. Read get_process_guide for 3d-print first, then give the part its material, print face and route with set_making and its tolerances with set_tolerances. Ask me before you guess anything that decides how it fits.

**5. A machine with a belt drive**

> Use Robot Studio over MCP. Design a belt-driven linear axis for a bench machine: a NEMA 17 stepper with a GT2 20-tooth pulley driving a carriage on a rail. Make the carriage a prismatic joint with set_joint and name the pulley as its transmission, fasten the machine to the bench with set_project_info fixedBase, then run check_joint_travel and simulate_stand and tell me the force the carriage can push.

## Wiring and schematic

**6. Wire it and draw it cleanly**

> Use Robot Studio over MCP. Connect the servos and the supply to the ESP32 with connect_pins, then draw the schematic page with write_schematic_page. Fix what review_schematic_sheet reports until it finds no errors or warnings. Then run run_schematic_erc and review_electrical, and explain each remaining finding in one sentence.

## PCB

**7. A carrier board**

> Use Robot Studio over MCP. Make a two-layer carrier board for the ESP32 and the servo headers: a rounded outline with set_pcb_outline, M3 mounting holes with set_pcb_mounting_hole, the parts placed with place_on_pcb, routed with route_pcb_path, and a GND pour with set_pcb_zone and fill_pcb_zones. Run run_pcb_drc and fix every violation. Then put the board in the robot with place_board_in_robot and mount it by its hole ports with mate_parts.

KiCad must be installed for `run_pcb_drc` and pour filling; see [[External Programs and Add-ons]].

## Firmware

**8. Firmware from the design**

> Use Robot Studio over MCP. Write the ESP32 firmware with write_firmware. Include the generated pins.h and robot_model.h instead of typing pin numbers or joint limits (read them with get_pin_map and get_code_model). Then build it with build_firmware and fix every compiler error. Do not upload it.

The first build asks you to approve downloading arduino-cli and the ESP32 board package.

## Motion and physics

**9. A motion, checked and simulated**

> Use Robot Studio over MCP. Create a motion called "Wave" with set_motion that moves both joints within their limits, check it with check_motion, play it in the window with play_motion, then run simulate_motion and simulate_stand and tell me the highest servo load as a percentage of its stall torque.

## Manufacturing drawings and printing

**10. Ready to make**

> Use Robot Studio over MCP. Read get_process_guide for 3d-print, then make every printed part printable: a real material, the face on the bed and the supports it needs with set_making, heat-set inserts instead of small printed threads, and a general tolerance with set_tolerances. Then check the base's drawing with get_drawing, complete what its coverage and warnings name with add_drawing_dimension, and export it as PDF with export_drawing.

**11. Slice a part for your printer**

> Use Robot Studio over MCP. My printer is a Prusa MK4S and I print PETG. Add it to the workshop with set_machine, slice the base with slice_part, simulate the G-code with simulate_gcode and show: true, and tell me the print time and the filament it needs. Do not send anything to the printer.

**12. The whole build folder**

> Use Robot Studio over MCP. Write how the robot goes together with set_assembly_steps, as someone building it at a table would need it. Then show me get_build_plan, tell me what is still missing in each step, and write everything into a build folder with export_build.

## Checking and fixing

**13. Fix everything the checks find**

> Use Robot Studio over MCP. Run run_checks and fix every error and warning. For each one, tell me what was wrong and what you changed. Then run check_joint_travel and check_wiring, and finish with a capture_view of the Robot place.

**14. Act on your notes**

> Use Robot Studio over MCP. Read my AI Annotate notes with list_annotations, acknowledge each one, do what it asks, and mark it done with a one-sentence reply.

## What the agent cannot do for you

- It cannot click **Allow** in the approval dialog. Downloads, uploads, prints and other real-world actions wait
  for you.
- It does not handle a printer's access code or API key. You enter those in the window (Build → Workshop), and they
  are never shown to an agent.
- It cannot add the address of a library source or an add-on source. You add those in the window (project menu →
  Libraries, and Settings → Add-ons).
