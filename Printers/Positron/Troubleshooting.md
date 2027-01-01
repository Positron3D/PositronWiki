---
title: Troubleshooting
description: Connection, binding, first layer and cooling problems.
---

# Troubleshooting

## Try these first

1. Update to the [latest configs](https://github.com/Positron3D/PositronConfig).
2. Run PID tuning for the nozzle and bed from the touchscreen.
3. Check the [known issues on Discord](https://discord.com/channels/994721150804443266/1065682739195559956).

## Main board or toolhead not connecting

The Positron v3.2 uses two custom boards by LDO communicating over USB, if for some reason your Klipper instance is no longer able to connect to the MCU and PTH boards, please follow this guide.

> Never hot-plug the Toolboard Cable, it may cause a short on the tool-head board which will damage it.
{: .is-warning .is-stop}

1.  Turn off your printer and unplug the Toolboard Cable from the Main Board.
2.  Power on the printer
3.  Connect to your Klipper Web interface and open your printer config.
4.  In another window, SSH into your Pi, use whatever username/password you set.
5.  In your SSH Terminal, enter; `ls -l /dev/serial/by-id/`
6.  Copy the `/dev/serial/by-id/usb-Klipper_rp####_#################-####`, this will be unique to the serial of your MCU
    -   If you see two usb-Klipper serials, then you did not unplug your Toolboard Cable. Go back to step 1, and try again.
7.  Paste the usb-Klipper serial and update your `MCU` in Klipper
8.  Power off the Printer and plug-in the Toolboard Cable
9.  Re-connect to the printer via SSH
10.  In your SSH Terminal, enter; `ls -l /dev/serial/by-id/`
    -   Now there will be two usb-Klipper serials, copy the one that isn't your MCU serial.
11.  Update the `MCU PTH` with the second serial in your Klipper config.

## Z drive or extruder binding

Skipping, clicking or a slipping belt usually starts here. Both use an LDO Orbiter drive with a printed main body, so they need careful attention to detail when assembled. Go back over LDO's [extruder](https://ldomotion.com/guides/1---positron-v32---extruder) and [Z drive](https://ldomotion.com/guides/3---positron-v32---z-drive) steps.

## Bad first layer

Go through [bed leveling](/Printers/Positron/Setup/#bed-leveling) again.

The Positron's primary method of leveling is IR Leveling, however this can change accuracy depending on the lighting in the room.

Header Pins will be included on the Main Board to allow for custom probes to be added to the Positron, including custom Z Probes



If your kit homes with the IR probe, the [Z endstop upgrade](/Printers/Positron/Mods/Z-Endstop/) makes homing more reliable.

## Heat creep and cooling

The hotend fan prevents heat creep. Our config runs it at 0.7 (`fan_speed: 0.7`) to keep noise down. If you get heat creep, check that the fan is spinning and that your configs are up to date.

Additionally, we are working on improving the part-cooling performance. We welcome support from the community to see how this can be improved.

## Print quality

If everything works mechanically but prints still look off, work through [Ellis' tuning guide](https://ellis3dp.com/Print-Tuning-Guide/articles/index_tuning.html).

## Still stuck?

Search or ask in [troubleshooting on Discord](https://discord.com/channels/994721150804443266/1065687393539203085).
