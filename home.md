---
title: Home
permalink: /
description: Build, tune, and repair manual for the Positron V3.2.
published: true
date: 2024-11-21T05:49:52.181Z
tags: 
editor: markdown
dateCreated: 2024-08-02T20:25:10.846Z
---

# Positron V3.2 manual

Build, tune, and repair notes for the LDO Positron kit. The wiki is still being filled in.

<div class="jobs">
  <a href="Printers/Positron/Getting-Started/">
    <span class="eyebrow">Start</span>
    <strong>New kit</strong>
    Tools, supplies, and the words we use for this printer.
  </a>
  <a href="Printers/Positron/Assembly/01PreparingPrintedParts/">
    <span class="eyebrow">Build</span>
    <strong>Assembly</strong>
    Nine steps, starting with the printed parts.
  </a>
  <a href="Printers/Positron/Software/PrinterConfigs/">
    <span class="eyebrow">Tune</span>
    <strong>After the build</strong>
    Sensorless homing, input shaper, and the config file.
  </a>
  <a href="Printers/Positron/Software/PiImaging/">
    <span class="eyebrow">Fix</span>
    <strong>Touchscreen image</strong>
    Flash PosiBerry when the Pi needs a new card.
  </a>
</div>

<img src="positron_v3.2.0_render.png" alt="Positron V3.2, folded open beside the touchscreen">

## Other projects

- **Positron V3.2** is this wiki. [Get started](Printers/Positron/Getting-Started/) if you have a new kit.
- **Prusawire** docs are at [prusawire.positron3d.com](https://prusawire.positron3d.com). It is an unofficial MK3/MK4 to Switchwire conversion, and it is not affiliated with Prusa Research or Voron Design.
- **Gluon Extruder**, CLEAR, CADScope, and the rest are on the [projects page](Projects/).

## After you finish the build

1. Once you've finished your build (including the [z_endstop](Printers/Positron/Mods/Z-Endstop/)), update your Pi with the [latest image](Printers/Positron/Software/PiImaging/) (This will ensure you have the latest updates)
2. Run [PID tuning](https://www.obico.io/blog/klipper-pid-tuning/) on your hotend and bed
3. Hot–tighten your nozzle
4. [Calibrate your Z endstop](https://www.klipper3d.org/Manual_Level.html#calibrating-a-z-endstop)
5. [Level your bed](Printers/Positron/General_Care/Bed_Leveling/)
6. Run [Input Shaper Calibration](Printers/Positron/Software/PrinterConfigs/#input-shaper)
7. [Tune your Sensorless Homing](Printers/Positron/Software/PrinterConfigs/#driver-strengths-sensorless-homing)
8. Download the latest [OrcaSlicer](https://github.com/SoftFever/OrcaSlicer) release, a Positron profile is included! *(Hi Jeff)*
9. Get printing! Here's a [XY Cube made just for Positron](https://www.printables.com/model/936444-positron-posixy-cube)!

## BOM

[Here are all the parts needed to make a Positron V3.2.](https://docs.ldomotors.com/en/Positron/positron_v32/Positron_V32_Bom)

To edit a page, change it on GitHub and commit. If you don't have write access, open a pull request. Questions and build talk stay in [The Positron Discord](https://discord.com/invite/positron).
