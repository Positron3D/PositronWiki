---
title: Set up and calibrate
description: Configs, firmware, bed leveling, homing and input shaper.
---

# Set up and calibrate

Settings and calibration, in one place. New build? Follow the [first print checklist](/Printers/Positron/Getting-Started/#5-before-your-first-print).

## Printer configs

Get the [latest PositronConfig release](https://github.com/Positron3D/PositronConfig/releases/latest) before a test print or any tuning.

## Toolhead firmware

Follow [LDO's firmware guide](https://docs.ldomotors.com/positron/electronics).

## Bed leveling

### Level with paper

1. Home all axes, bed should be about 26mm away from nozzle at the endstop position.
2. Use the controls to position the nozzle in the back middle of the print volume, if you have the latest configs, this will be done automatically in the next step.
3. Use the touch screen to do "`Z_Endstop_Calibration`" - and tram the bed with a piece of paper between it and the nozzle. Lower the bed until the piece of paper *just* catches, and pinches it between the nozzle and the bed.
4. Save the calibration, printer will restart
5. Home all axes again, bed will be at the endstop again, this is normal when homing.
6. On the touch screen, there is a bed leveling option. It will prompt you to level three "Screws", the first one being the back middle, which you just did with the calibration, so you can move to the front left and the front right screw.
7. Using the same piece of paper, adjust the screws until the nozzle and the bed catch/pinch the paper just like it did on the Z Calibration, you want it to catch with about the same amount of force. Do this for both of the front screws.
8. Your bed is now level, as you print, you can live adjust your Z Offset to get better squish in case you calibrated too close or too far, and micro adjust the screws to adjust the tilt of the bed.

### Check with a one-layer print

The IR probe is unreliable on the glass bed, so we recommend manually leveling the bed. Bed meshes will not be accurate and will cause issues.

Best method is to use a cube primitive in slicer, and set it to only slice one layer.

Disable \[BED\_TILT\] in your printer.cfg if it isn't disabled already.

Print the cube and adjust the bed knobs to get the front of the bed level with each other, then adjust your Z-Offset for front/back.

## Z endstop

There have been a few iterations of Z homing hardware various versions of the Positron have used, so it's good to make sure you're set up for the right one.

First, in `printer.cfg`, check your `[stepper_z]` `endstop_pin`:

```properties
[stepper_z]
# endstop_pin: probe:z_virtual_endstop  ; IR probe
endstop_pin: gpio3                      ; microswitch endstop
position_endstop: 22                    ; Comment out if not using endstop
```

By default, the `endstop_pin` is set to `gpio3` for the microswitch endstop. If you have not installed a Z-endstop or otherwise wish to attempt using a probe for homing, instead use the line with the `probe:z_virtual_endstop` like so:

```properties
[stepper_z]
endstop_pin: probe:z_virtual_endstop    ; IR probe
# endstop_pin: gpio3                    ; microswitch endstop
# position_endstop: 22                  ; Comment out if not using endstop
```

This will disable the endstop and use the IR (or other bed probe) for homing

> The IR probe has been unreliable on the glass bed. While it can be used for tramming or mesh compensation with a PCB bed, we still recommend homing with the endstop if possible.
{: .is-warning}

## Sensorless homing

The Positron uses StallGuard sensorless homing for the X and Y axis. We've provided a 'middle of the road' setting as stock, but variations in the linear rails, bearings, lubricants, etc. may cause these settings to not work on your printer. Even if they do work, tuning your sensorless homing can improve the reliability and gentleness of the procedure.

The `driver_SGTHRS` parameter in the `[tmc2209 stepper_x]` and `[tmc2209 stepper_y]` sections of `printer.cfg` determine the homing sensitivity for each axis. Our stock value is `48`, but that can be increased to make it more sensitive (if the printer is crashing too hard into the endstops) or decreased to make it less sensitive (if it triggers prematurely).

Alternatively, you can tune the sensitivities live using the Klipper console in Fluidd or KlipperScreen:

### Sensorless Homing Tuning

Start by setting a high sensitivity value (we're using `60`) in your Klipper console by running:

`SET_TMC_FIELD STEPPER=stepper_x FIELD=SGTHRS VALUE=60`

Then test the value by homing the X axis:

`G28 X`

This will likely cause your printer to home X too early, the higher the number in `VALUE` the higher the sensitivity of the sensorless homing. Re-run this command with a slightly lower value (we recommend  reducing by increments of 5), testing in between, until your X axis is reliably (but still nonviolently) homing.

Once you've found a value you're happy with, save it by setting that value in `printer.cfg`:
```properties
[tmc2209 stepper_x]
diag_pin: ^gpio16
driver_SGTHRS: -> UPDATE THIS VALUE <-
```

Repeat this process for the Y axis using;

`SET_TMC_FIELD STEPPER=stepper_y FIELD=SGTHRS VALUE=60`

and:

`G28 Y`

Then save it to `printer.cfg` in the same way:
```properties
[tmc2209 stepper_y]
diag_pin: ^gpio25
driver_SGTHRS: -> UPDATE THIS VALUE <-
```

## Input shaper

While all releases of the Positron v3.2 have a toolhead accelerometer, the preinstalled sd card wasn't always set up to use it. If input shaping isn't working or is throwing an error, try installing the required dependencies:

1. SSH into your Positron
2. Run:
```sh
sudo apt update
sudo apt install python3-numpy python3-matplotlib libatlas-base-dev libopenblas-dev
~/klippy-env/bin/pip install -v numpy
```

3. In the Klipper console, run `SHAPER_CALIBRATE`
4. Experiment!
