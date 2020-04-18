In this page you will learn how to install Chrome OS on flash drive/SD card.

[Installing with Linux (recommended)](https://github.com/sebanc/brunch/wiki/Installing-Chrome-OS-on-a-flash-drive-SD-card#install-chrome-os-on-a-usb-flash-drive--sd-card)

Installing with Windows
## Install Chrome OS from Linux (the easiest way)

### Requirements

- root access.
- `pv`, `tar` and `cgpt` packages/binaries.

### Install Chrome OS on a USB flash drive / SD card

1. Download a Chrome OS recovery image (rammus recommended) and extract it.
2. Download the Brunch release corresponding to the Chrome OS recovery image version you have downloaded (from the GitHub release section). Example: `chromeos80_recovery` and `brunch_r80`
3. Open a terminal, navigate to the directory containing the package using `cd` command.
4. Extract it: 
```
tar zxvf brunch_< version >.tar.gz
```
5. Identify your USB flash drive / SD card device name e.g. /dev/sdX (Be careful here as the installer will erase all data on the target drive)
6. Install Chrome OS on the USB flash drive / SD card:
```
sudo bash chromeos-install.sh -src < path to the ChromeOS recovery image > -dst < your USB flash drive / SD card device. e.g. /dev/sdX >
```
7. Reboot your computer and boot from the USB flash drive / SD card (refer to your computer manufacturer's online resources).
8. (Secure Boot only) A blue screen saying "Verification failed: (15) Access Denied" will appear upon boot and you will have to enroll the secure boot key by selecting "OK->Enroll key from disk->EFI-SYSTEM->brunch.der->Continue". Reboot your computer and boot again from the USB flash drive / SD card.

The GRUB menu should appear, select Chrome OS and after a few minutes (the Brunch framework is building itself on the first boot), you should be greeted by Chrome OS startup screen. You can now start using Chrome OS.