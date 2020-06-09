# Welcome
This page of the wiki is where you can find answers to problems you may face when or while you setup Brunch

Regularly maintained by WindowsXP95

# ![](https://github.com/WindowsXP95/brunch/blob/master/trouble.png) **Troubleshooting**
**Problem: Im left with a black screen after i boot my Brunch image**

Fix: Make sure you used the right image for your PC





1) The instructions are difficult to follow as I am not familiar with Linux commands.

I cannot not go much deeper into details here for now but I will try to clarify the install process once I see the main pain points. Nevertheless, ChromeOS is based on Linux and it would probably be interesting for you to read online resources on Linux basics before attempting this.

2) My computer will not boot the created USB flash drive / SD card whereas it normally can (and I have correctly followed the instructions).

Some devices (notably Surface Go) will not boot a valid USB flash drive / SD card with secure boot on even if the shim binary is signed. For those devices, you will need to disable secure boot in your bios settings and use the legacy EFI bootloader by adding the "-l" parameter when running the chromeos-install.sh script.

3) The first boot and the ones after a framework change or an update are incredibly long.

Unfortunately, the Brunch framework has to rebuild itself by copying the original rootfs, modules and firmware files after each significant change. The time this process takes depends mostly on your USB flash drive / SD card write speed. You may try with one that has better write speed or use the dual boot method to install it on your HDD.

4) ChromeOS reboots randomly.

This can in theory be due to a lot of things. However, the most likely reason is that your USB flash drive / SD card is too slow. You may try with one that has better write speed or use the dual boot method to install it on your HDD.

5) Some apps do not appear on the playstore (Netflix...)

In order to have access to the ChromeOS shell, ChromeOS is started in developer mode by default. If you have a stable enough system, you can remove "cros_debug" from the GRUB kernel command line (see "Modify the GRUB bootloader" section) and then do a Powerwash (ChromeOS mechanism which will wipe all your data partition) to disable developer mode.

6) Some apps on the Playstore show as incompatible with my device.

Some Playstore apps are not compatible with genuine Chromebooks so it is probably normal.





**Problem: My PC won't boot the image from my USB**

Fix: Check if your PC supports UEFI (Update: Future versions of Brunch may come with MBR/BIOS support. Keep Watching)


**Problem: Im not receiving updates for Chrome OS**

Fix: Enable native updates in the `grub.gfg` file. You can find more details in the FAQs section below

**Problem: The Linux (Beta) option is nowhere to be seen on my Settings page**

Fix: You will have to enable Virtualization in the BIOS

**Problem: Hey, I found some bugs that need to be sqaushed!**

Fix: Just fill it out here [Brunch Project Feedback](https://forms.gle/y4xvT8kZQWgr4scF9) or visit the issue page. Which ever works for you.


**Chrome OS related issues and fixes can be found at the [Chromebook Help Page](https://support.google.com/chromebook/?hl=en#topic=9790276) by Google**

# ![](https://github.com/WindowsXP95/brunch/blob/master/help-2.png) **Frequently asked questions**

**Q: Is 32bit computers supported by Brunch?**

A: No, stating at Chrome OS r75, Google dropped support for the 32bit (x86) architecture. This was in favor for the 64bit (x86_64) architecture still being relevant, plus Chrome OS is pretty much advancing almost everyday at this point.

**Q: Where can i get a Chrome OS recovery image from?**

A:You can grab one at the [CrOS Update Server](https://cros-updates-serving.appspot.com/)

**Q: How do I enable native updates?**

A: First, enter crosh and then type "shell". From there enter the following code into the terminal: 
`sudo edit-grub-config` then press enter. You should see Gnu Nano on the top of the screen. Move your cursor then add:
`options=enable_updates`after `cros_debug` (remember to add a space of course). Last reboot and profit 👍 

**Q: How do i fix a login issue?**

A: Due to the way Chrome/Chromium OS operates with security, it needs TPM (Trusted Platform Module) in order to login. It's also what keeps Chrome OS safe. This is include in Brunch, however, it may not work for your computer. So what you need to do is shutdown your computer and enter the BIOS/UEFI setup utility (The Fn key may depend on the OEM to enter the setup utility. A quick Google search should help). Next, find the Security page and find the Enable TPM option and save. (Most computers and laptops made around 2008 and higher should have this option. If it doesn't, you may be out of luck).

**Q: Is my device supported**

A: Check here [Device Compatiblity](https://github.com/sebanc/brunch/wiki/Hardware-and-devices-compatibility-table)

**Q: Is AMD or ARM processors supported?**

A: Yes, AMD APUs A4/A5/A6 and with there respective GPUs is now supported by the latest Brunch Release. However, ARM is still not supported.

**Q: The CrOS recovery page links are down or I cant find them?**

A: If either of those are problems your facing here are direct downloads to them. Rammus is highly recommended as the best results. Note these are recovery confirmed to be compatible with Brunch

All the links are set at the current version, which is `r80`.

[Rammus](https://dl.google.com/dl/edgedl/chromeos/recovery/chromeos_12739.111.0_rammus_recovery_stable-channel_mp-v2.bin.zip) (Highly Recommend for best results) (Intel ONLY)

[Sammus](https://dl.google.com/dl/edgedl/chromeos/recovery/chromeos_12739.111.0_samus_recovery_stable-channel_mp-v3.bin.zip) (Recommended for 3rd Gen Intel Devices)

[Grunt](https://dl.google.com/dl/edgedl/chromeos/recovery/chromeos_12739.111.0_grunt_recovery_stable-channel_mp-v5.bin.zip) (AMD ONLY)

[Eve](https://dl.google.com/dl/edgedl/chromeos/recovery/chromeos_12739.111.0_eve_recovery_stable-channel_mp-v2.bin.zip)

[Nami](https://dl.google.com/dl/edgedl/chromeos/recovery/chromeos_12739.111.0_nami_recovery_stable-channel_mp-v5.bin.zip)

[Nocturne](https://dl.google.com/dl/edgedl/chromeos/recovery/chromeos_12739.111.0_nocturne_recovery_stable-channel_mp.bin.zip)

[Octopus](https://dl.google.com/dl/edgedl/chromeos/recovery/chromeos_12739.111.0_octopus_recovery_stable-channel_mp-v15.bin.zip)