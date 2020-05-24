# Welcome
This page of the wiki is where you can find answers to problems you may face when or while you setup Brunch

Regularly maintained by WindowsXP95

# ![](https://github.com/WindowsXP95/brunch/blob/master/trouble.png) **Troubleshooting**
**Problem: Im left with a black screen after i boot my Brunch image**

Fix: Make sure you used the right image for your PC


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
**Q: The Linux (Beta) option is nowhere to be seen on my Settings page**

A: You will have to enable Virtualization in the BIOS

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

A: As this is a common question upon newcomers, the simple answer is no. However, AMD support is available inside Brunch, but it's to be confirmed if its actually working. So stay tuned ;)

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