This guide has been tested on the Acer Chromebook 11 C740-C8F6-CA and will refresh your EOL'd ChromeOS version 90 to version 107 then 113 of ChromeOS Flex (no Play Store support).  The device will take a bit longer to boot and about 1 second more to resume from standby otherwise, the hardware and speed of the device works just as well.

**Disclaimer: This guide will wipe your data multiple times. Proceed with caution.**

### Prerequisites
1. Phillips #0 screwdriver for the 7mm screws.
2. One USB key that will be wiped clean with ChromeOS/Brunch.
3. Another FAT/NTFS/exFAT formatted USB key to backup your firmware and recovery, with at least 4 GB of free space.
4. Working internet connection.
5. A machine with Linux running (Windows is not supported in this guide).
6. Functional Chromebook C740.
7. 1 to 2 hours of time.

### Downloading the Recovery (Optional, requires another USB key)
1. Open Chrome and search for "Chromebook Recovery Utility" or visit: [Chromebook Recovery Utility](https://chrome.google.com/webstore/detail/chromebook-recovery-utili/pocpnlppkickgojjlmhdmidojbmbodfm).
2. Install the add-on and open it from the top-right plugin menu.
3. Insert the USB key to be wiped, select it, and continue.
4. Once completed, this USB key can be used to restore your Chromebook to its factory default combined with the backup firmware.

### Preparing the bootable Brunch USB
1. In a Linux environment:
2. Download the latest Brunch release from: [Brunch Releases](https://github.com/sebanc/brunch/releases) (e.g., r113).
3. Download the ChromeOS recovery file from: [ChromeOS Recovery Images](https://dl.google.com/dl/edgedl/chromeos/recovery/chromeos_15117.112.0_reven_recovery_stable-channel_mp-v2.bin.zip).
4. Extract both files in the same folder.
5. Identify the device name for the USB key that will be overwritten. You can use `lsblk -e7` to find the device with the right size.
6. Run the following command: `sudo ./chromeos-install.sh -src chromeos_15117.112.0_reven_recovery_stable-channel_mp-v2.bin -dst /dev/sdX` (replace `/dev/sdX` with the device name from step 5).
7. Your bootable live Brunch USB is now ready.

### Removing the write-protect screw
1. Follow the guide at: [Acer Chromebook C740 Battery Replacement](https://www.ifixit.com/Guide/Acer+Chromebook+C740+Battery+Replacement/89063).
2. At step 4 of iFixit's guide, locate the black screw on the right side of the red square. Once unscrewed, you should see some solder petals under the screw if it is the right one.
3. You can place the removed screw it in the copper hole near the fan, with a white arrow pointing to the left, for future use.

### Enabling developer mode
1. With the Chromebook powered on or off, hold the ESC and 🔃 (refresh/F3) keys, then press the power button once. Keep holding the 2 keys until you enter the recovery prompt.
2. Press CTRL+D (there won't be any prompt to press these keys).
3. Accept all warnings and data wiping prompts. This process may take about 10 minutes.
4. Once the device reboots, it will indicate that it is in developer mode and prompt you to press SPACE to revert. You can press CTRL+D to skip this quickly.

### Installing a new UEFI-Compatible firmware
1. Connect to Wi-Fi and log in as a guest.
2. Navigate to [MrChromebox Firmware Utility](https://mrchromebox.tech/#fwscript) and read the page for more information.
3. Open Chrome, press Ctrl+Alt+T to open a terminal, and type `shell` to get a Linux command prompt.
4. Type the following commands: `cd; curl -LO mrchromebox.tech/firmware-util.sh && sudo bash firmware-util.sh`
5. Type `2` to install a Full UEFI ROM and follow the instructions, confirming all warnings.

### Installing Brunch
1. Boot from the Brunch Live USB device by pressing Escape at the bunny.
2. Quickly press the down arrow to select Brunch options.
3. Choose the latest Chromebook kernel.
4. Enable the `enable_updates` and `pwa` options by pressing the spacebar.
5. Continue by pressing Enter until the device reboots.
6. The boot process may take a couple of minutes from USB, with "RootFS is being rebuilt..." being the longest step.
7. Connect to Wi-Fi and log in as a guest.
8. Open Chrome, open a terminal (Ctrl+Alt+T), and type `shell`.
9. Install a new copy of `pv` that is compatible with ChromeOS, as it is a critical dependency of Brunch but the included version depends on incompatible system libraries:
```
cd
curl -LO https://github.com/ryanwoodsmall/static-binaries/raw/master/x86_64/pv
chmod +x pv
sudo cp pv /usr/bin/pv
```
10. Install Brunch using the `chromeos-install` command:
```
cd /
lsblk -e7  # Confirm that /dev/sda is the Chromebook disk with 14.7 GB of space.
sudo chromeos-install -dst /dev/sda
```
11. Confirm all the details about data wiping.
12. Power off the device, remove the USB key, and boot it up.
13. Follow the device setup process.
14. Your Chromebook C740 is now ready to be used or further updated.

### Updating ChromeOS
1. Open the search menu and search for updates.
2. Click on "Check for updates."
3. ChromeOS will update from version 107 to 113, and upon reboot, Brunch will rebuild the rootfs.
4. Enjoy using your updated notebook!
