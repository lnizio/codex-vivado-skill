---
name: vivado
description: "Guidance for AMD/Xilinx Vivado Design Suite projects: project setup, IP Integrator, simulation, synthesis/implementation, bitstream export, hardware manager, and Tcl-based automation. Use whenever Codex needs to walk through Vivado FPGA design tasks or reference UG910 quick-start practices."
---

# Vivado

## Overview

Use this skill to run the mainstream Vivado FPGA design workflows described in UG910: create/manage projects, build block designs, simulate RTL, run synthesis/implementation, generate/export bitstreams, and program hardware. Pair the instructions below with the cheat-sheet in `references/ug910-cheatsheet.md` for deeper reminders and Tcl snippets.

## Quick Start: Pick a Flow
- **Fresh RTL project** → follow *RTL Project Flow*.
- **SoC/AXI subsystem** → use *Block Design & IP Integrator* first, then continue with RTL flow once the wrapper exists.
- **Board programming/debug only** → jump to *Hardware Manager & Lab Work*.
- **Fully scripted CI run** → skip GUI and use *Tcl / Non-Project Automation*.

Whichever path you choose, keep the Flow Navigator open and watch the Tcl console to capture reproducible commands.

## RTL Project Flow
1. **Create/Open Project**
   - Launch `vivado -mode gui` and run *Create New Project*. Select *RTL Project*, import HDL + constraint files, and set the correct part/board (see reference for board file paths).
   - Use *Project → Write Project Tcl* right away to capture the baseline state if you’ll need automation later.
2. **Organize Sources**
   - Use *Add Sources* (design), *Add Simulation Sources*, and *Add Constraints* so each fileset stays clean; mark IPs as out-of-context when they rebuild slowly.
   - Verify compile order with *Flow Navigator → Project Manager → Settings → General → Source Sets*; regenerate if you change top modules.
3. **Simulate Early**
   - Run *Simulation → Run Behavioral Simulation* to sanity-check functionality; use `.wcfg` wave configurations for replays.
   - For vendor libraries or Questa/VCS flows, adjust *Settings → Simulation*.
4. **Synthesis**
   - *Run Synthesis* from Flow Navigator. Resolve errors/warnings before promoting results. Generate utilization/timing reports from the run or using Tcl (`report_utilization`, `report_timing_summary`).
   - Duplicate runs if you need alternate strategies (Performance vs Area).
5. **Implementation**
   - Launch implementation (`launch_runs impl_1`). Stop once DRC/timing is clean; compare to spec using Device view cross-probing.
   - When satisfied, *Generate Bitstream*. Customize bitstream (bin/mcs) via *Settings → Bitstream*.
6. **Export Hardware**
   - *File → Export → Export Hardware*, include the bitstream to create `.xsa` for Vitis/PetaLinux.
   - Archive the run directory + exported hardware with the issue/feature ID.

## Block Design & IP Integrator
1. **Create Block Design**
   - *Tools → Create Block Design*. Name it (e.g., `system_bd`). Add IP from catalog; enable connection automation for standard AXI/clock/resets.
2. **Validate and Wrap**
   - Run *Validate Design* until only acceptable warnings remain.
   - *Create HDL Wrapper* (let Vivado manage). The wrapper appears under *Design Sources*—set it as the top if needed.
3. **Regenerate Output Products**
   - Every time parameters change, click *Generate Block Design*. Track generated output in revision control if the team standard requires it.
4. **Handoff**
   - For reuse, *Tools → Create and Package IP* from the block design to drop into other projects.

## Hardware Manager & Lab Work
1. **Connect Hardware**
   - *Open Hardware Manager → Open Target → Auto Connect*. Confirm `hw_server` reaches the board.
2. **Program Device**
   - Use the generated `.bit` or `.svf`. For PROMs, *Add Configuration Memory Device* and pick the right flash family.
3. **Debug Cores**
   - Plan ILA/VIO instantiation before implementation; set trigger conditions under *Debug Probes* and capture traces after programming.

## Tcl / Non-Project Automation
- Launch `vivado -mode tcl -source <script>` for headless builds. Start scripts using *Project → Write Project Tcl* and tailor them.
- Typical structure:
  ```tcl
  create_project proj ./proj -part xczu3eg-sbva484-1-e
  add_files ../src/**/*.vhd
  set_property top top_level [current_fileset]
  import_files -force
  launch_runs synth_1 impl_1 -to_step write_bitstream
  wait_on_run impl_1
  write_hw_platform -fixed -include_bit hw/export.xsa
  ```
- Keep constraints/source control paths relative so CI runners stay portable. Use `set_msg_config -suppress` sparingly; better to fix root causes.

## Reference Material
- Load `references/ug910-cheatsheet.md` whenever you need reminders about tool layout, simulation tips, hardware manager steps, or Tcl snippets.
- For detailed Tcl APIs, cross-reference UG893; for deep dives into programming/debug, pull UG908 separately if the task demands it.
