---
title: Get started
description: Tools, terms, the LDO assembly guide and the first print checklist.
---

# Get started

This is for the LDO Positron V3.2 kit. Building it takes about 10 hours, not counting the printed parts.

<figure class="shot"><img src="/assets/photos/community-1.jpg" alt="Kit parts laid out in their cardboard tray" loading="lazy"><figcaption>Parts in the kit tray</figcaption></figure>

## 1. Get your parts and tools ready
{: #1-get-your-parts-and-tools-ready}

The kit includes the basic tools. You also need:

- Printed parts, if you didn't order them with the kit. See [printed parts](/Printers/Positron/Hardware/PrintedParts/).
- Soldering iron, for the heat-set inserts
- Grease for the linear rails and some assemblies
- High temp thermal grease
- Thread lock for the motion system bolts (not permanent)
- Optional: an organizer for the dozens of bags of bolts

Check your kit against the [LDO bill of materials](https://docs.ldomotors.com/positron/positron-v32/positron-v32-bom).

## 2. Learn the words
{: #2-learn-the-words}

This printer is strange, so a few terms may be new.

- **Deployed**: unfolded and ready to print.
- **Folded**: ready to store in a filament box or the included travel case.
- **Back of the bed**: the side of the glass with the ITO coating. It faces **up** when deployed.
- **Front of the bed**: the printing surface. It faces **down** when deployed.

## 3. Check the known issues
{: #3-check-the-known-issues}

The Z drive and extruder are the usual trouble spots, because both can bind. They use an LDO Orbiter drive in a printed body, so take your time on those two.

See [known issues on Discord](https://discord.com/channels/994721150804443266/1065682739195559956) before you start.

## 4. Build it
{: #4-build-it}

<div class="cards"><div class="card"><h4>LDO assembly guide</h4><p>The current step-by-step guide with pictures. It runs in order, from the first part to folding the finished printer.</p><a class="go" href="https://ldomotion.com/p/assembly/Positron-V32">Open the LDO guide</a></div></div>

**One change from the guide:** LDO shows the original extruder. We strongly suggest building [extruder v2](https://github.com/Positron3D/Positron/tree/main/Printed%20Parts%20%26%20CAD%20Models/Current%20Release%20Printed%20Parts/Extruder) instead, because it's far more reliable. The kit has all the hardware for it. There's no v2 guide yet, but you can see how it fits together in the [CAD viewer](https://cad.positron3d.com/?model=Positron_v3.2.2).

## 5. Before your first print
{: #5-before-your-first-print}

1. Once you've finished your build (including the [z_endstop](/Printers/Positron/Mods/Z-Endstop/)), update your Pi with the [latest image](/Printers/Positron/Software/PiImaging/) (This will ensure you have the latest updates)
2. Run [PID tuning](https://www.obico.io/blog/klipper-pid-tuning/) on your hotend and bed
3. Hot–tighten your nozzle
4. [Calibrate your Z endstop](https://www.klipper3d.org/Manual_Level.html#calibrating-a-z-endstop)
5. [Level your bed](/Printers/Positron/Setup/#bed-leveling)
6. Run [Input Shaper Calibration](/Printers/Positron/Setup/#input-shaper)
7. [Tune your Sensorless Homing](/Printers/Positron/Setup/#sensorless-homing)
8. Download the latest [OrcaSlicer](https://github.com/SoftFever/OrcaSlicer) release, a Positron profile is included! *(Hi Jeff)*
9. Get printing! Here's a [XY Cube made just for Positron](https://www.printables.com/model/936444-positron-posixy-cube)!

## Design files

[CAD files on GitHub](https://github.com/Positron3D/Positron/tree/main/Printed%20Parts%20%26%20CAD%20Models/CAD%20Files)
