Hello, and welcome to Aperture Sc... ahem, ahem... Sorry, not that text. Ah, here it is.

# Welcome to guide of installing Chrome OS on your PC/Laptop(laptop recommended) using Brunch framework!

Without any unnecessary preludes, let's get started!

## What you need for this 

To install Chrome OS you will need:
1. Brunch release that is the same as Chrome OS Recovery version (e.g. Brunch r80 and Chrome OS 80) and the next paragraph follows from this:
2. Chrome OS Recovery image(both Brunch and Chrome OS images can be downloaded [here](https://sites.google.com/view/brunch-project));
3. Laptop with Intel CPU and GPU(or Nvidia Optimus laptops, but with only Intel GPU);
4. Flash drive with capacity of 16 GB(Gigabytes) and higher;
5. (Optional) Linux image(Ubuntu recommended) for Live USB if you don't have a PC with Linux installed, and for that you need another flash drive with 8 GB of capacity.

## Starting
First you need to create a USB drive with Chrome OS installed. For installing it on your USB you need to follow [this](https://github.com/sebanc/brunch/wiki/How-to-install-Chrome-OS-on-a-flash-drive-or-SD-card) tutorial. When you finish, return here to continue.

## Install process

Now you need to install Chrome OS on your laptop using flash drive with Chrome OS installed. 
Now, do this:

1. Boot from your Chrome OS USB flash drive / SD card.
2. Open the Chrome OS shell (CTRL+ALT+T and enter `shell` at the invite)
3. Identify your HDD device name e.g. /dev/sdX using command `sudo fdisk -l` (Be careful here as the installer will erase all data on the target drive)
4. Run installation script using this command to install Chrome OS on your device:
```
sudo chromeos-install -dst < your HDD device. e.g. /dev/sdX >
```
5. Shutdown your computer and remove your Chrome OS USB flash drive / SD card.

The GRUB menu should appear, select Chrome OS and after a few minutes (the Brunch framework is building itself on the first boot), you should be greeted by Chrome OS startup screen. You can now start using Chrome OS.