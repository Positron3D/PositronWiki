---
title: Pi Imaging
description: Flash the Pi SD Card with a new linux OS
published: true
date: 2024-11-21T06:00:22.579Z
tags: pi, flash, update, recovery, sdcard
editor: markdown
dateCreated: 2024-08-01T04:11:47.615Z
---

# IMPORTANT
Current stock LDO Positron image uses the default Pi password.
[**CHANGE THIS AS SOON AS POSSIBLE.**](https://www.raspberrypi-spy.co.uk/2012/10/how-to-change-raspberry-pi-password/)

---

***There is a beta test going on for a new tuned Positron Pi image being tested on the [Discord: PosiBerry OS](https://discord.com/channels/994721150804443266/1304602719809437848). The flashing instructions are the same as below
but use that download link for the img file instead.***

---

# Touchscreen Controller Imaging and Backup 
This is a guide to create a fresh Positron Klipper image for the Rapsberry PI CM4 touchscreen controller.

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
- 32 GB SD card and card reader (smaller or larger SD cards, haven't been tested)
- [BalenaEtcher Website](https://etcher.balena.io/) for flash from URL or another imaging program

## Download and Flash

### Etcher Method
1. Insert the SD Card and notate the drive letter.
2. If Etcher flash from URL is not being used download the img.gz from [Here](https://1drv.ms/u/s!AlavIaytJOqFgZYNQioiD8IKQcGl1Q), 2GB of space needed. The image is a direct
clone of the LDO provided SD Card with the empty space removed.
3. If using flash from URL, open Etcher, select flash from URL, copy URL from below, and paste in the "Enter Valid URL" box.

```
https://api.onedrive.com/v1.0/shares/u!aHR0cHM6Ly8xZHJ2Lm1zL3UvcyFBbGF2SWF5dEpPcUZnWllOTDhOc01nSGpDemRGM1E_ZW1iZWQ9MQ/root/content
```
4. After the img.gz file or URL has been entered, select the correct SD Card drive letter and click Flash.
5. Insert SD Card into a powered off Positron, make sure all cables are connected and then turn it on. Please be patient, the LDO splash screen will loop twice and may pause on a black screen until Klipper finishes loading. On first boot the touchscreen controller is setting up the operating system and may take a few minutes.
6. Done. Touchscreen controller has been updated.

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
  3. Next log into the touch using SSH, the default user name is "pi" and password is "raspberry". Below shows an example of a SSH command using Windows PowerShell and username "pi".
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
  
  

