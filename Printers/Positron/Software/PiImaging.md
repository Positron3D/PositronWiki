---
title: Pi Imaging
description: Flash the touchscreen SD card with PosiBerry
published: true
date: 2024-11-21T06:00:22.579Z
tags: pi, flash, update, recovery, sdcard
editor: markdown
dateCreated: 2024-08-01T04:11:47.615Z
---

# Touchscreen Controller Imaging and Backup

Flash the touchscreen controller with PosiBerry. Smiksky built it from Raspberry Pi OS and removed pieces Klipper does not need. The old LDO stock image is outdated, and the OneDrive links for it no longer work. Do not flash that image.

PosiBerry logs in as user `pi` with password `posiberry`. [Change that password](https://www.raspberrypi-spy.co.uk/2012/10/how-to-change-raspberry-pi-password/) after the first boot.

Download, or paste this into Etcher's flash-from-URL box:

```
https://posidownload.thenetworkingguy.net/PosiBerry.img.gz
```

The file is about 2.9 GB. The card needs to be at least 16 GB. On first boot the Pi restarts once and expands the image to fill the card.

This is the guide for a fresh image on the Raspberry Pi CM4 touchscreen controller.

When to use:
- Pi operating system is corrupted
- Failed updates
- Factory reset 
- Creating a backup SD Card

*Imported Note: This will completely erase the SD card, if there are custom macros or settings, download them from Fluidd first.*

## When Not To Use
If there are MCU connection issues a full reflash may not be needed.
Download and add the latest Positron Configs from [Positron GitHub](https://github.com/Positron3D/PositronConfig) and try again, or proceed to [MCU Not Connecting](../../Hardware/Troubleshooting#mcu-not-connecting).

### Supplies Needed
- SD card, 16 GB or larger, and a card reader
- [Balena Etcher](https://etcher.balena.io/), or another imaging program

## Download and Flash

### Etcher Method
1. Insert the SD card and note the drive letter.
2. Download [PosiBerry.img.gz](https://posidownload.thenetworkingguy.net/PosiBerry.img.gz), or open Etcher, choose flash from URL, and paste:

```
https://posidownload.thenetworkingguy.net/PosiBerry.img.gz
```
3. Select that SD card and click Flash.
4. Power the Positron off, insert the card, check the cables, then turn it on. First boot restarts once, expands the card, and can sit on a black screen for a few minutes while Klipper starts.
5. If you saved `printer.cfg` before flashing, copy your tuning values back.
6. Change the `pi` password. The image ships with `posiberry`.

## Touchscreen Controller Backup
This section has instructions to backup the current OS on the Touchscreen Controller.

### Supplies Needed
- 8GB or larger USB 3.0 flash drive
- Touchscreen controller running an imaged SD Card from the previous section or has [image-backup](https://github.com/seamusdemora/RonR-RPi-image-utils) utility installed
  
### Prepare to Backup
- With the Positron powered off insert the flash drive into the available USB port, double check all cables are plugged in,
then power on the machine.
- In order to backup the Raspberry PI touchscreen controller, SSH access is needed and the image-backup utility installed.
	1. Find the IP address of touchscreen from the onscreen buttons, menu -> network. If the RpiHotspot is turned off the IP
  address will be listed on the top line. The HotSpot button can be toggled if the IP address has not appeared yet.
  2. From a computer open either a terminal, Windows PowerShell, or use a program like [Putty](https://www.putty.org/)
  3. Next log into the touch using SSH. On PosiBerry the user is `pi` and the password is `posiberry`, unless you already changed it. An old LDO card still uses `raspberry`. Below shows an example of a SSH command using Windows PowerShell and username "pi".
  ```
  ssh pi@EnterIpAdressHere
  ```
  4. If using Windows PowerShell, it will prompt for the password but won't display anything when typing, just press enter when done.
  
 ### Perform Backup
 Once logged into the Rapsberry Pi touchscreen controller using SSH, follow these steps to access the USB Drive to perform a backup.
 There are many different ways to perform the individual steps, but these work for this touchscreen.
- Enter these from the SSH terminal or command line, they may prompt for the password again.
	1. Make a location for the flash drive to mount to.
  ``` 
  sudo mkdir /media/USBDRIVE
  ```
  2. Mount the drive to the previous location
  ```
  sudo mount /dev/sda1 /media/USBDRIVE
  ```
  3. If flash drive has a previous 6GB uncompressed .img file this command will check it for errors.
  ```
  sudo image-check /media/USBDRIVE/PositronV32_stock.img
  ```
  4. If flash drive has the file PositronV32_stock.img the following command will update it and not create a duplicate.
  Otherwise it will create a new backup .img with the name PositronV32_stock.img, any name that ends in .img can be used here. 
  It is roughly 15 minutes to make a new .img or a few seconds to update an exising .img.
  ```
  sudo image-backup /media/USBDRIVE/PositronV32_stock.img
  ```
  5. Now the Positron can be power down and flash drive removed.
  6. The uncompressed .img file uses about 6GB of space but will shrink to around 2GB if compressed to a .zip or .gz.
  Etcher can flash a SD Card from a zip or gz file, so it is fine to leave the backup compressed to save space.
  
  

