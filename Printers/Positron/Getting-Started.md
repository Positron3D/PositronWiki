---
title: Getting Started
description: Prepare to build a Positron.
published: true
date: 2024-11-01T21:31:02.324Z
tags: kit, start, guide, assembly
editor: markdown
dateCreated: 2024-08-01T04:07:12.243Z
---

# Positron V3.2 handbook

This handbook is for the LDO Positron V3.2 kit from The Positron Team and LDO. It is not the Prusawire conversion, and it is not Proton.

Assembly takes about 10 hours, not counting printed parts. The picture guide is the [LDO assembly manual](https://www.ldomotion.com/p/assembly/Positron-V32). The chapters here are the Positron notes that go with it.

## Assemble the printer

Start with the printed parts.

1. [01 Printed parts](../Assembly/01PreparingPrintedParts/)
2. [02 Spool holder](../Assembly/02SpoolHolder/)
3. [03 Touch screen](../Assembly/03TouchScreen/)
4. [04 Bed V holder](../Assembly/04BedVHolder/)
5. [05 Extruder](../Assembly/05Extruder/)
6. [06 Z drive](../Assembly/06ZDrive/)
7. [07 Z column](../Assembly/07ZColumn/)
8. [08 Baseplate](../Assembly/08Baseplate/)
9. [09 Final assembly](../Assembly/09FinalAssembly/)

## After assembly

Work through the [checklist](#after-you-finish-the-build) before a real print. You will also want the [printer configs](../Software/PrinterConfigs/), the [Pi image](../Software/PiImaging/), and [bed leveling](../General_Care/Bed_Leveling/).

## Keep it running

- [Maintenance](../Maintenance/)
- [Cleaning](../Maintenance/Cleaning/)

## When something's wrong

- [Hardware troubleshooting](../Hardware/Troubleshooting/)
- [General troubleshooting](../../General_Troubleshooting/)

## Tools and Supplies
The LDO v3.2 kit comes with all basic tools for assembly, but does not come with the items
below. Some items may become optional if the kit provides them in the future.
-	Printed parts if they weren't ordered with the kit
- Soldering iron for heat set inserts
- Grease for linear rails and some assemblies
- High temp thermal grease
- Thread lock for the motion system bolts (Not permenant)
- Optional organizer for the dozens of bags for bolts
## Assembly Guide

We've estimated that Assembly will take around 10 hours (Minus printing the parts).

The LDO Assembly guide will walk you through the assembly of the printer:  
[https://www.ldomotion.com/p/assembly/Positron-V32](https://www.ldomotion.com/p/assembly/Positron-V32)
## Klipper Firmware
After the printer has been assembled please update the configs before starting a test print or tuning. [Positron Config Github](https://github.com/Positron3D/PositronConfig) 
## Known Issues

Please check the [Known Issues on our Discord](https://discord.com/channels/994721150804443266/1065682739195559956) for notices for information on issues with the assembly process and potential fixes.
Commonly mentioned issues come from the Z drive and Extruder binding. Both of those use an LDO Orbiter drive but have printed parts for the main body and need careful attention to detail when assembling. 

## Colloquial Terms

Let's be real, this printer is strange, so you will encounter some terminology that we use which may be confusing at first. Before we dive into the assembly guide, please preview the following terms;

### Deployed / Folded

These terms are pretty straight forward, when the printer is **Deployed** it is unfolded and ready to print.

When the printer is **Folded** it is ready for storage in a Filament box or the included Travel/Pelican Case.

### The Glass Heat Bed

We often refer to the “Back of the Bed” or “The Back Glass” as the side with the ITO coating. This is the side that faces **UP** when the printer is deployed.

The “Front of the Bed” is the printing surface, it is the side that faces **DOWN** when the printer is deployed.

## THE CAD

Check out the CAD files on our [Github page.](https://github.com/Positron3D/Positron/tree/main/Printed%20Parts%20%26%20CAD%20Models/CAD%20Files)

## After you finish the build

1. Once you've finished your build (including the [z_endstop](../Mods/Z-Endstop/)), update your Pi with the [latest image](../Software/PiImaging/) (This will ensure you have the latest updates)
2. Run [PID tuning](https://www.obico.io/blog/klipper-pid-tuning/) on your hotend and bed
3. Hot–tighten your nozzle
4. [Calibrate your Z endstop](https://www.klipper3d.org/Manual_Level.html#calibrating-a-z-endstop)
5. [Level your bed](../General_Care/Bed_Leveling/)
6. Run [Input Shaper Calibration](../Software/PrinterConfigs/#input-shaper)
7. [Tune your Sensorless Homing](../Software/PrinterConfigs/#sensorless-homing-tuning)
8. Download the latest [OrcaSlicer](https://github.com/SoftFever/OrcaSlicer) release, a Positron profile is included! *(Hi Jeff)*
9. Get printing! Here's a [XY Cube made just for Positron](https://www.printables.com/model/936444-positron-posixy-cube)!

## BOM

[Here are all the parts needed to make a Positron V3.2.](https://docs.ldomotors.com/positron/positron-v32/positron-v32-bom)
