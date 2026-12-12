<h1 align="center">Uccnc - Windows CNC Control Software for Windows 10/11</h1>
​
<p align="center"><img src="https://img.shields.io/badge/Status-Active-2ea44f?style=flat" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1668b0?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-4c9a2a?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-3178c6?style=flat" alt="Version v1.0"></p>
​
<p align="center"><i>Uccnc - CNC control software, milling machines, lathes, motion control, Windows CNC</i></p>

<p align="center"><img src="./assets/cover.png" alt="Uccnc on Windows, reference page banner" width="100%"></p>

<h2 align="center">📥 Install Now</h2>

<p align="center">
  <a href="https://andi-gray37.github.io/uccnc/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>
​
## About Uccnc

Uccnc is CNC control software from CNCdrive that runs milling machines and lathes from a Windows PC through motion control hardware such as the UC100, UC300, and UC400 controllers. It reads G-code, drives steppers and servos, and provides the operator screen for jogging, homing, and running jobs.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 7 32-bit | Windows 10/11 64-bit |
| CPU | Dual-core 1.6 GHz | Quad-core 2.5 GHz or faster |
| RAM | 2 GB | 8 GB |
| GPU / Display | 1024x768 display | 1920x1080 display |
| Storage | 200 MB free space | SSD with 1 GB free space |
| Hardware | UC100 or UC300 motion controller | UC300ETH with Ethernet connection |

## Recipes

### Recipe 1: Configure a motion controller for the first time

Get Uccnc talking to your UC-series controller before anything moves.

1. Open Uccnc and click **Configuration > Axis Setup**.
2. Select the connected controller profile, for example UC100 or UC300ETH, from the device list.
3. Set steps per unit for each axis to match your lead screw or belt pitch.
4. Click **Apply**, then **Save Settings**, and restart Uccnc.

**Gotcha:** If the controller is not detected, install the driver from the Uccnc install folder and reconnect the USB cable before reopening the software.

### Recipe 2: Load and run a G-code job

Send an existing toolpath file to the machine safely.

1. Click **File > Open** and select your `.tap` or `.nc` G-code file.
2. Use the **3D view** and the program listing to inspect the toolpath.
3. Jog the machine to a safe start position and click **Zero X/Y** as needed.
4. Press **Cycle Start** and watch the first cuts before walking away.

**Gotcha:** Feed rate and spindle speed overrides stay active between jobs, so reset the sliders to 100 percent before a new run.

### Recipe 3: Set work offsets and tool zero

Establish part zero and tool length so cuts land where you drew them.

1. Jog the tool to the X/Y corner of the part and click **Zero X/Y** on the offsets panel.
2. Lower the tool to the stock surface, touch off with a feeler gauge or probe, and click **Zero Z**.
3. Open **Configuration > Tool Table** and enter the length offset if using multiple tools.
4. Verify the DRO reads 0.000 on all axes at your touch-off point.

**Gotcha:** Work offsets are stored per fixture, so confirm the active offset number (G54 through G59) before zeroing.

### Recipe 4: Jog the machine safely

Move the axes by hand without crashing into hard limits.

1. Press the **Jog** button on the main screen and pick a step mode such as Continuous or Step.
2. Set the jog feed rate in the axis control panel.
3. Use the X, Y, and Z buttons or keyboard hotkeys to move the axis.
4. Release the button or press **Stop** to halt motion immediately.

**Gotcha:** Continuous jog at full rapid speed will trip soft limits, so use Step mode when approaching the machine envelope.

### Recipe 5: Probe a workpiece for automatic zeroing

Use a touch probe to set part zero without manual touch-off.

1. Open **Probe** on the main screen and choose the probing routine, such as Z surface or corner find.
2. Set the probe tip diameter and retract distance in the probe dialog.
3. Click **Start Probe** and let the machine touch off automatically.
4. Confirm the DRO updates and save the result to the active work offset.

**Gotcha:** Probe routines require an input pin configured for the probe in **Configuration > Input Signals**, or the routine stalls waiting for a trigger.

### Recipe 6: Save and restore your machine profile

Keep a backup of working settings before you change anything.

1. Open **Configuration > Save Settings** to write the current profile to disk.
2. Use **File > Export Profile** to copy the profile to a backup folder or USB drive.
3. To restore, click **File > Import Profile** and pick the saved file.
4. Restart Uccnc to load the restored configuration.

**Gotcha:** Importing a profile overwrites axis calibration and I/O settings, so back up the current profile first.

## FAQ

### Does Uccnc support lathe mode as well as milling?

Yes. Uccnc includes a lathe screen set and lathe-specific G-code support, selected through the profile in **Configuration**.

### Can Uccnc read G-code generated by Fusion 360 or Vectric?

Yes. Export generic G-code from your CAM package and open the resulting `.nc` or `.tap` file in Uccnc. Check that the post-processor matches your controller.

### What file format does Uccnc use for settings and profiles?

Profiles and settings are stored as `.pro` and `.ini` files in the Uccnc installation folder, and can be exported from the File menu.

### How do I switch between imperial and metric units?

Toggle units in **Configuration > General Settings** or with the unit button on the main screen. The DRO and G-code interpreter both switch.

## Notes

Uccnc is developed by CNCdrive and is a trademark of its respective owner. Motion controller hardware, UC100, UC300, and UC400, are CNCdrive products. Windows is a trademark of Microsoft Corporation. Screen layouts and menu names vary by Uccnc version and active profile.

<!-- m:308c35ceb5 -->
