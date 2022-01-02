# Welcome
This page of the wiki is where you can find answers to problems you may face when or while you setup Brunch

# ![](https://github.com/WindowsXP95/brunch/blob/master/trouble.png) **Troubleshooting**
**Problem: I'm left with a black screen after i boot my Brunch image**

Fix: Make sure you used the right recovery image for your PC

**Problem: My PC won't boot the image from my USB**

Fix: Check if your PC supports UEFI. If you use BIOS/MBR, make sure that "mbr_support.tar.gz" was extracted to the Brunch files before installation


**Problem: I'm not receiving updates for Chrome OS**

Fix: Enable native updates in the `grub.cfg` file. You can find more details in the FAQs section below

**Problem: The Linux (Beta) option is nowhere to be seen on my Settings page**

Fix: You will have to enable Virtualization in the BIOS

**Problem: The microphone is not working.

Fix: Here is a fix: sudo mkdir /var/brunch/bootscripts
echo 'amixer -c0 set "Internal Mic" toggle' | sudo tee /var/brunch/bootscripts/sound.sh
echo 'amixer -c0 set "Capture" 40%' | sudo tee -a /var/brunch/bootscripts/sound.sh
sudo chmod 0755 /var/brunch/bootscripts/sound.sh

**Problem: Hey, I found some bugs that need to be sqaushed!**

Fix: Just fill it out here [Brunch Project Feedback](https://forms.gle/y4xvT8kZQWgr4scF9) or visit the issue page. Whichever works for you.


**Chrome OS related issues and fixes can be found at the [Chromebook Help Page](https://support.google.com/chromebook/?hl=en#topic=9790276) by Google**

# ![](https://github.com/WindowsXP95/brunch/blob/master/help-2.png) **Frequently asked questions**

**Q: Are 32bit computers supported by Brunch?**

A: No, stating at Chrome OS r75, Google dropped support for the 32bit (x86) architecture. This was in favor for the 64bit (x86_64) architecture still being relevant, plus Chrome OS is pretty much advancing almost everyday at this point.

**Q: Where can i get a Chrome OS recovery image from?**

A:You can grab one at the [cros.tech](https://cros.tech/)

**Q: How do I enable native updates?**

A: First, enter crosh and then type "shell". From there enter the following code into the terminal: 
`sudo edit-grub-config` then press enter. You should see Gnu Nano on the top of the screen. Move your cursor then add:
`options=enable_updates`after `cros_debug` (remember to add a space of course). Last reboot and profit 👍 

**Q: How do i fix a login issue?**

A: Due to the way Chrome/Chromium OS operates with security, it needs TPM (Trusted Platform Module) in order to login. It's also what keeps Chrome OS safe. This is included in Brunch as a software TPM file, however, it may not work for your computer. To enable hardware TPM, you would need to enter the BIOS/UEFI setup utility (The key may depend on the manufacturer to enter the setup utility. A quick Google search should help) and enable TPM (some laptops call it "Platform Security Processor" or "Platform Trust Technology", and most computers and laptops made around 2008 and higher should have these options. If it doesn't, you may be out of luck). Most PCs that were custom built or that you or a friend built do not have a TPM option unless you buy a physical “TPM module” and put it on the board.

**Q: Is my device supported**

A: Check here [Device Compatiblity](https://github.com/sebanc/brunch/wiki/Hardware-&-Device-Compatibility)

**Q: Is AMD or ARM processors supported?**

A: Yes, AMD APUs A4/A5/A6 and with their respective GPUs are now supported by the latest Brunch Release. However, ARM is still not supported.

**Q: The CrOS recovery page links are down or I cant find them?**

A: If either of those are problems your facing here are direct downloads to them. Rammus is highly recommended as the best results. Note these are recovery confirmed to be compatible with Brunch

All the links are set at the current version, which is `r94`.

[Rammus](https://dl.google.com/dl/edgedl/chromeos/recovery/chromeos_14150.74.0_rammus_recovery_stable-channel_mp-v2.bin.zip) (2nd Gen Intel devices and above)

[Volteer](https://dl.google.com/dl/edgedl/chromeos/recovery/chromeos_14150.87.0_volteer_recovery_stable-channel_mp-v8.bin.zip) (10th Gen Intel devices and above)

[Grunt](https://dl.google.com/dl/edgedl/chromeos/recovery/chromeos_14150.87.0_grunt_recovery_stable-channel_mp-v6.bin.zip) (AMD Stoney Ridge/Bristol Ridge ONLY)

[Zork](https://dl.google.com/dl/edgedl/chromeos/recovery/chromeos_14150.87.0_zork_recovery_stable-channel_mp-v7.bin.zip) (Ryzen devices)

### Others recovery images:
[Eve](https://dl.google.com/dl/edgedl/chromeos/recovery/chromeos_14150.87.0_eve_recovery_stable-channel_mp-v2.bin.zip)

[Nami](https://dl.google.com/dl/edgedl/chromeos/recovery/chromeos_14150.87.0_nami_recovery_stable-channel_mp-v5.bin.zip)

[Nocturne](https://dl.google.com/dl/edgedl/chromeos/recovery/chromeos_14150.64.0_nocturne_recovery_stable-channel_mp.bin.zip)

[Octopus](https://dl.google.com/dl/edgedl/chromeos/recovery/chromeos_14150.87.0_octopus_recovery_stable-channel_mp-v31.bin.zip)