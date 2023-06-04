This guide will wipe your data multiple time, be warned.

Prerequiste
1. Phillips #0 screwdriver for the 7mm screws.
2. One USB key that will be wiped clean with ChromeOS/Brunch.
3. Another FAT/NTFS/exFAT formatted USB key to backup your firmware and recovery, it needs 4 GB of free space.
4. Working Internet.
5. A machine with Linux running (I do not have a Windows to try with).
6. Already functionnal C740.
7. 1 to 2 hours.

Download the recovery (optionnal, requires another USB key)
1. Open Chrome and search for Chrombook Recovery Utility or https://chrome.google.com/webstore/detail/chromebook-recovery-utili/pocpnlppkickgojjlmhdmidojbmbodfm
2. Install the add-on and open it from the top-right plugin menu.
3. Insert the USB key to be wiped, select it and continue.
4. Once completed, this can be used to restore your Chromebook to its factory default combined with the backup firmware.

Prepare the bootable Brunch USB
1. In a Linux environment.
2. Download the latest Brunch at https://github.com/sebanc/brunch/releases (r113 in my case).
3. Download https://dl.google.com/dl/edgedl/chromeos/recovery/chromeos_15117.112.0_reven_recovery_stable-channel_mp-v2.bin.zip
4. Extract that both in the same folder.
5. Find the device for the USB key that will be overwritten.
6. Run sudo ./chromeos-install.sh -src chromeos_15117.112.0_reven_recovery_stable-channel_mp-v2.bin -dst /dev/sdX
7. Your bootable live Brunch USB is ready.

Remove the write-protect screw.
1. Follow https://www.ifixit.com/Guide/Acer+Chromebook+C740+Battery+Replacement/89063
2. At step 4, there's an image showing the screw, it is the one black screw exactly at the right of the square.
3. Once the screw is removed, you can place it in the copper hole near the fan, with a white arrow pointing to the left if you ever need it in the future.

Enable developer mode.
1. With the Chromebook powered on or off, hold ESC and 🔃 (refresh/F3) then hit the power button once. Keep holding the 2 keys until you get into the recovery prompt.
2. Press CTRL+D (there's nothing prompting you to press these).
3. Accept all the warnings and data wiping questions, it should take about 10 minutes.
4. Once the device reboot, it'll say it is in developper mode and prompt you to press SPACE to revert.  You can press CTRL+D to skip this quickly.

Install a new UEFI compatible firmware
1. Connect your Wifi and login as guest.
2. Navigate to https://mrchromebox.tech/#fwscript and read the page for more informations.
3. Open Chrome, ctrl-alt-t to open a terminal, type shell to get a Linux command prompt.
4. Type in:  cd; curl -LO mrchromebox.tech/firmware-util.sh && sudo bash firmware-util.sh
5. Type 2 to install a Full UEFI ROM, follow the instructions confirming all the warnings.

Install Brunch
1. Boot from the Brunch Live USB device by pressing escape at the bunny.
2. Quickly press the down arrow to select Brunch options
3. Choose the latest chromebook kernel.
4. Options enable_updates and pwa should be enabled with space.
5. Continue by pressing enter until it reboots.
5. Boot will take a couple minutes from USB, RootFS is being rebuilt... being the longest step.
5. Connect Wifi and use Login as guest.
6. Open a Chrome, a Terminal (ctrl-alt-t) and type shell.
7. Install a new copy of pv that is compatible with ChromeOS. It is a critical dependency of Brunch but the version included depends on incompatible system libraries.
  1. cd
  2. curl -LO https://github.com/ryanwoodsmall/static-binaries/raw/master/x86_64/pv
  3. chmod +x pv
  4. sudo cp pv /usr/bin/pv
8. Install Brunch using the chromeos-install command.
  1. cd /
  2. lsblk -e7  # confirm that /dev/sda is the Chromebook disk with 14.7 GB of space.
  3. sudo chromeos-install -dst /dev/sda
  4. Confirm all the scary details about data wiping.
9. Poweroff, remove USB and boot.
10. Setup your device.
11. Your device is now ready to be used or further updated.

Update ChromeOS
1. Open the search menu and search for updates.
2. Click check for updates.
3. ChromeOS will update from version 107 to 113 and on reboot Brunch will rebuild the rootfs.
4. Enjoy your updated notebook!
