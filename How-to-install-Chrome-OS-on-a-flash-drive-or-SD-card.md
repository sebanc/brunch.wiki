# Install process
Now you need to install Chrome OS on your laptop using flash drive with Chrome OS installed. 
Now, do this:
 
1. Boot from your Chrome OS USB flash drive / SD card.

2. Open the Chrome OS shell (CTRL+ALT+T and enter `shell` at the invite)

3. Identify your HDD device name e.g. `/dev/sdX` using command `sudo fdisk -l` (Be careful here as the installer will erase all data on the target drive)

4. Run installation script using this command to install Chrome OS on your device: `sudo chromeos-install -dst < your HDD device. e.g. /dev/sdX >`

5. Shutdown your computer and remove your Chrome OS USB flash drive / SD card.

The GRUB menu should appear, select Chrome OS and after a few minutes (the Brunch framework is building itself on the first boot), you should be greeted by Chrome OS startup screen. You can now start using Chrome OS.