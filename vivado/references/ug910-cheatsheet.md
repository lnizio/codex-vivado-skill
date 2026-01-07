# Vivado (UG910) Quick Reference

Practical reminders distilled from AMD UG910 "Vivado Design Suite Getting Started" for day–to–day use.

## Tool Layout and Concepts
- **Flow Navigator** drives every major task: *Project Manager → RTL Analysis → Synthesis → Implementation → Program and Debug*. Each node exposes `Run`, `Open` and `Generate Reports` actions.
- **Project Summary** dashboard shows device, timing/utilization status, active run, and recent messages—use it to catch DRC/timing failures without digging through logs.
- **Source sets**:
  - *Design Sources*: RTL + block designs compiled for synthesis.
  - *Simulation Sources*: separate compilation order for behavioral sims.
  - *Constraints*: XDC timing + physical constraints.
  - *Block Designs/IP Sources*: managed through IP catalogs.
- **Run management**: Synthesis and implementation runs are separate database directories. Duplicate runs when you want to compare strategies without touching the golden run.
- **Tcl Console** echoes every GUI action; right-click any command → *Copy Tcl Script* to reproduce workflows.

## New Project Checklist
1. **Launch**: `vivado -mode gui` (or specify `-source setup.tcl` for scripted runs).
2. **Wizard steps**:
   - *Project Type*: RTL Project vs I/O Planning vs Post-Synthesis.
   - *Sources*: import HDL, netlists, IP, or specify that sources will be added later for empty shells.
   - *Constraints*: attach `.xdc` files, board part constraint files, or mark to add later.
   - *Default Part/Board*: select FPGA by part number or development board; install board files under `$HOME/.Xilinx/Vivado/<ver>/boards/`.
3. **Out-of-context IP**: mark heavy IP cores (DDR, PCIe) to build OOC; speeds up top-level runs.

## Working with IP and Block Designs
- Use **Tools → Create Block Design**. Recommended naming: `<subsystem>_bd`.
- **Add IP** via the catalog or *Diagram → Add IP*. Double-click the block to edit parameters; each change regenerates its output products.
- **Connection automation** wires standard interfaces (AXI, clocks, resets). Inspect the log for skipped connections that need manual attention.
- **Validate Design** before creating HDL wrapper; fix warning-level interface mismatches early.
- **Create HDL Wrapper** (let Vivado manage) so updates propagate automatically.
- For reusable subsystems, **Package IP** to reinsert into other projects or hand off to teammates.

## Simulation Flow (xsim or Third-Party)
1. **Set simulation set** (default is `sim_1`). Organize behavioral vs post-synthesis nets.
2. Use **Flow Navigator → Simulation → Run Simulation** for behavioral, post-synthesis, or post-implementation runs.
3. **xsim tips**:
   - Provide `xelab`/elaboration options via *Simulation Settings → Simulation*.
   - Create wave configurations (`.wcfg`) and save to the project for reuse.
   - Use restart (`run -all`, `restart`) from Tcl console for quick iterations.
4. **3rd-party** (Questa, VCS, Riviera): enable through *Settings → Simulation → Target Simulator*, then generate compile scripts.

## Synthesis and Implementation
1. **Elaborate** after source edits to catch missing files or generics mismatches.
2. **Run Synthesis**; review *Utilization Report* and *Timing Report* immediately. Promote failed DRCs/TIMING to issues before moving on.
3. **Run Implementation**; choose directives (Performance_Explore, AreaOptimized_high, etc.) per run if you cloned strategies.
4. Use **Report Timing Summary** and **Report Power** to confirm closure; cross-probe from reports back into Device view.
5. When satisfied, **Generate Bitstream**; optionally enable *-bin_file* or *-mcs* in *Bitstream Settings*.

## Exporting Hardware
- For Vitis or Petalinux flows, use **File → Export → Export Hardware** and include the bitstream to produce an `.xsa`.
- Keep exported hardware synced with the bitstream revision to avoid lab mismatches.

## Hardware Manager Basics
1. **Open Hardware Manager**, **Open Target → Auto Connect**. Ensure platform cable drivers are installed (`djtgcfg`, `hw_server`).
2. **Program Device** with `.bit` or `.svf`. Record PROM operations under *Add Configuration Memory Device*.
3. **Debug**: add ILA/VIO cores, set trigger conditions before bitstream generation, then use Hardware Manager waveform views for capture.

## Non-Project / Batch Tcl Flow
- Launch `vivado -mode tcl -source run.tcl` for reproducible builds.
- Common commands:
  ```tcl
  create_project <name> <path> -part <xc7...>
  add_files [glob ../src/*.v]
  set_property top <top_module> [current_fileset]
  update_compile_order -fileset sources_1
  create_ip -name axi_dma -vendor xilinx.com -library ip -module_name dma0
  generate_target all [get_ips dma0]
  launch_runs synth_1 impl_1 -to_step write_bitstream
  wait_on_run impl_1
  write_bitstream -force output/top.bit
  ```
- Keep constraints in version control and use `set_property used_in_synthesis false [get_files <file>]` when you need sim-only constraints.

## Troubleshooting Cliffs
- **Part not visible**: install device support via Vivado installer or `xsetup`.
- **Board definition missing**: copy board files to `$HOME/.Xilinx/Vivado/<ver>/boards/board_files/`.
- **Stale IP**: `Report IP Status` → *Upgrade Selected*; commit generated files if using source control.
- **DRC cascade**: fix top error first; many warnings vanish afterwards (e.g., mismatched clocks).
- **Build reproducibility**: archive `.xsa`, constraint set, and Tcl script used to launch runs (<Project → Write Project Tcl>).

## Additional Resources
- UG893 (Tcl Command Reference) for scripting details.
- UG994 (Designing with IP Integrator) for complex block design tips.
- UG908 (Vivado Programming and Debugging) for hardware manager deep dives.
