
Brunch users can report their devices compatibility on this wiki page.
Note: chromeOS can be installed on Intel CPU and GPU and certain AMD APUs (Check the Troubleshooting and FAQs page for more detailed info), if you try to install chromeOS on any other than these platforms, you will be stuck at chromeOS logo at boot. 

IMPORTANT: Before posting your info for your PC, make sure you ACTUALLY tested it on your hardware. 

Note: This page's Devices section is soon to be reordered by OEM name (A-Z) and Device type.

Assess, among other things, the following on each device to test for known issues:
1. Does the Android Subsystem (Android apps) run?
2. Is Linux container (Crostini) install option available?
3. Does Linux container install?
4. Does Linux terminal run?
5. Is Bluetooth working?
6. Is WiFi working?
7. Is the camera working?
8. Is microphone working?
9. Is auto rotation working?
10. Does the touchscreen (if your device has one) work
12. Does trackpad and gestures work?
12. Does it BOOT?

NOTE THE FOLLOWING CHROMEOS LIMITATION (NOT A BRUNCH LIMITATION): Chrome OS does not stream the video of Netflix and Google Play Movies ANDROID apps to external displays (This is due to DRM in some form or another). If you are using a laptop or PC box that is connected to an external display, that external display will only play a black screen with audio when playing ANDROID apps like Netflix and Google Play Movies. Note this is only for the ANDROID apps, the web apps work fine.

## Devices:

| Device | Type | Brunch version | Recovery | Status | Known issues | Notes |
| ------ | -------- |-------------- | --------- | ------ | ------------ | ----- |
| HP Desktop M01-F0016 | Desktop | Brunch r100 | zork | Working | No power button by default | Use `acpi-power-button` for power, needs 8821ce rivers |
| Google Chromebook Pixel (2015) | Chromebook | Brunch r97 | rammus | Working | Super sensitive touchpad | -`option=alt_touchpad_config3` fixes the touchpad<br>- Needs MrChromebox UEFI firmware |
| Dell&nbsp;Chromebook&nbsp;13&nbsp;(7310) | Chromebook | Brunch&nbsp;r90&nbsp;20210526 Kernel&nbsp;5.10.37 | rammus 90.0.4430.218 13816.82.0 | Working | None | Using UEFI:coreboot v:MrChromebox-4.13 | 
| Surface Pro 6 | Tablet | Brunch r87 k5.4 | rammus | Working | In-built camera does not work.| Used options to enable touch screen and pen input|
| Surface 3 | Tablet | Brunch r87 k5.4 | rammus | Working | In-built camera does not work.| Used options to enable touch screen and pen input|
| Surface Pro 4 | Tablet | Brunch r103 k4.19 | rammus | Working | In-built camera does not work. Microphone randomly stops working and requires a reboot. | Touchscreen and pen only work on kernel 4.19, with option "intel-ipts.no_feedback=1". Bluetooth may not work with all devices, for example it doesn't work with an XBox One Controller. | 
| MacBook Air 2014 | Laptop | Brunch r86 k4.19 | rammus | Working | In-built camera does not work. | Used options=broadcom_wl to enable the built-in WiFi card |
| MacBook Air mid 2013 | Laptop | Brunch r87 k5.4 | rammus | Working | In-built camera does not work. | Used options: psmouse.synaptics_intertouch=1 options=broadcom_wl,enable_updates,acpi_power_button enforce_hyperthreading=1 |
| Acer Aspire S3-951 | Laptop | Brunch r87 K5.4 | samus | Working | Power button does not turn off screen<br/>Camera not working | <p>Wi-Fi and Bluetooth have not been tested, because the module was replaced with Intel Wireless AC7260</p>Add `options=acpi_power_button` to enable Power menu |
| Acer Aspire 5742G | Netbook| Brunch r81 K4.19 | samus | Working | None | Requires modified UEFI BIOS (seems it will work on all P5WE0 boards) |
| Acer Chromebook 11 C740-C8F6-CA | Netbook | Brunch r113 k6.1 | rammus | Working | None | Didn't test Linux, not enough space. [Installation guide available.](https://github.com/sebanc/brunch/wiki/Installing-Brunch-and-ChromeOS-Flex-on-Acer-Chromebook-C740) |
| Acer Spin 5 SP513-54N (2020) | Laptop| Brunch r86 k5.4 | rammus | Working | A little power-hungry | Add "i8042.nopnp=1 pci=nocrs" to enable Touchpad/Touch screeen/Stylus |
| ASUS C302 | Chromebook | Brunch r80 k4.19 | rammus | Working | None | <p>- Needs MrChromebox UEFI firmware</p><p>- Add "options=asus_c302" to the kernel command line</p> |
| ASUS s400ca | Netbook | Brunch r80 k4.19 | rammus | Working | None | None |
| ASUS x441ba | Netbook | Brunch r83 k4.19 | grunt | Working | Bluetooth discoverability can only be enabled manually in crosh | Boots, runs fine without additional configuration (Its AMD A6-9225 apu is nearly identical to grunt's). Full desktop linux environments via crouton only display usably if a second monitor is plugged into the VGA port. Android Subsystem is a resources hog, even when unused so I disable it via admin policy.
| Dell Inspiron 11 3185 2 in 1 | 2-in-1 | Brunch r80 k4.19 v2 | grunt | Working | None | "Stoney Ridge" AMD A6 9220c Radeon R5 graphics using 'grunt' recovery |
| Dell Latitude E5430 | Netbook | Brunch r81 K4.19 v4| rammus sammus nami| Working | None | Enable TPM security in BIOS |
| Dell Latitude E6440 | Netbook | Brunch r81 K4.19 v4 | nami | Working | None | Enable TPM security in BIOS |
| Dell Venue 11 Pro T07 | 2-in-1 | Brunch r81 K4.19 v4 | samus | Working | Power button does not turn off screen | All items on the checklist work out of the box. Play store takes like 3 minutes and presents several "Google Play Store has stopped" screens on first run. Hit wait and it works fine after the first run. |
| Dell Venue 11 Pro T07 | 2-in-1 | Brunch r86 K4.19 v2 | samus | Working | Power button does not turn off screen | Front camera glitches in camera app |
| Dell Venue 11 Pro T07 | 2-in-1 | Brunch r87 sable 20201216 | samus | Partially Working | Power button does not turn off screen | Play Store takes about 2 minutes to start initially; Camera doesn't work |
| Dell XPS 13 2-in-1 (9310) | 2-in-1 | Brunch r113 | volteer | Working | - Auto tablet mode not working <br/> - [Internal fingerprint reader (Goodix 27c6:532d) not working](https://wiki.archlinux.org/title/Dell_XPS_13_2-in-1_(9310)#Fingerprint_sensor) |
| Dell XPS 13 9350 | Laptop | Brunch r83 K4.19 | nami | Working | - Internal microphone not working [#56](https://github.com/sebanc/brunch/issues/56)<br/> - Touchscreen mapped to wrong monitor in multi-monitor [#319](https://github.com/sebanc/brunch/issues/319) | - GPU acceleration in crostini works<br/> - Need acpi_power_button option enabled |
| Dell xps 15 9560 (4k) | Laptop | Brunch r86 k4.19 | rammus | Working | - Taking screenshots is tricky, almost all screenshots taken are mostly black<br/> - A row of white pixels at the right side of the screen appears after using it for a while [picture](https://imgur.com/a/0YbICzY) | Added `enforce_hyperthreading=1 options="internal_mic_fix,acpi_power_button,advanced_als,s3_suspend"` to the boot options. |
| HP 15 | Netbook | Brunch r81 K4.19 v4 | nami | Working | None | OOB working |
| HP 15-bw0xx Series | Laptop | Brunch r103 stable 20220721 | grunt/kasumi | Working | - Three-finger gestures don't seem to work<br/> - Severe performance loss when either Crostini is installed. <br/> - Do NOT open any Android apps and ensure none of them are set to boot on dev channel. **YOUR SYSTEM WILL FREEZE IF YOU LAUNCH ANY!** | Used options="acpi_power_button,suspend_s3" for power button and suspend status. |
| HP EliteBook 840 G3 |Netbook| Brunch r80 k4.19 v2| rammus | Working | Built-in microphone + three-finger gestures don't work | Booted without any additional steps |
| HP Elite x2 1012 G1 |2-in-1| Brunch r83 k4.19 | rammus | Working | Three-finger gestures don't work | For better tablet mode detection: options=hid_tablet_mode.044e.120d (device id may depend on your travel keyboard model, see [#154](https://github.com/sebanc/brunch/issues/154) ) |
| HP ENVY x360 15-bp108ng |2-in-1| Brunch r87 k5.4 | rammus | Working | Color camera does not work (infrared does) | Booted without any additional steps |
| HP Pavilion x360 14m-dh0003dx |2-in-1| Brunch r81 K4.19 | rammus | Working | None | options=rtl8821ce |
| HP Pavilion x360 14-dh1001tu |2-in-1| Brunch r85 k4.19 | eve | Working | Fingerprint scanners, see [#455] | -Bluetooth discoverability can only be enabled manually in crosh  -Booted without any additional steps |
| HP ProBook 650 G1| Laptop | r83 stable v4 | rammus | Working | Shutdown reboots laptop instead of shutdown. Three-Finger gestures don't work. | None |
| HP ProBook 445 G7 R5 4500U | Laptop | Brunch r117 stable 20231007 K5.10 | zork | Working | No webcam | |
| Intel Nuc 5th gen |Single Board Computer| Brunch r83 K4.19 | rammus | Working | None | None |
| Intel Nuc 7th gen |Single Board Computer| Brunch r81 K4.19 | fizz | Working | None | None |
| Lenovo E10-30 |Netbook| Brunch r83 k4.19 | rammus | Working | No bluetooth, WiFi and sound | `options=broadcom_wl,baytrail_chromebook` |
| Lenovo Miix 510 |2-in-1| Brunch r81 k4.19 | rammus | Working | Both cameras not detected. Stylus not supported. | None |
| Lenovo ThinkPad Yoga 260 | Netbook | Brunch r83 stable v4 | eve | Working | auto rotate somehow not working. was working on r81, 80 image. some videos not showing picture | Enable acpi_power_button, alt_touchpad_config, advanced_als and enforce_hyperthreading=1 |
| Lenovo ThinkPad T14 AMD Gen 1 | Laptop | Brunch r80 K5.10 | zork | Working | no webcam nor mic | options=alt_trackpad_config2 |
| Lenovo ThinkPad T440p | Netbook | Brunch r80 K4.19 | fizz | Working | Linux apps not available | None |
| Lenovo ThinkPad T440p | Laptop | Brunch r80 K4.19 | rammus | Working | None | None |
| Lenovo ThinkPad T460p | Laptop | Brunch r83 K4.19 | rammus | Working | None | Add the following parameters: "module_blacklist=nouveau" |
| Lenovo ThinkPad T480s | Laptop | Brunch r83 k4.19 stable 20200708 | rammus | Working | None (for the moment) | None |
| Lenovo ThinkPad X220 | Netbook | Brunch r83 K4.19 | samus | Working | three-fingers and more gestures not supported | None |
| Lenovo ThinkPad X270 | Laptop | Brunch r87 K5.4 | rammus | Working | Working | <p>**To fix power button, headphone jack muted and get some gestures** edit your GRUB config and add:</p> <p>`psmouse.synaptics_intertouch=1 snd_hda_intel.index=0 snd_hda_intel.model=headset-mic options=acpi_power_button`</p> |
| Lenovo Y50-70 | Laptop | Brunch r83 k4.19 | rammus | Working | Bluetooth and mic are not supported | None |
| Microsoft Surface Go | Tablet | Brunch r80 k4.19 | rammus | Working | Cameras are not supported | Use "-l" option (legacy UEFI) at chromeos-install.sh step |
| Packard Bell EasyNote TS11HR | Netbook | Brunch r81 K4.19 | samus | Working | None | Requires modified UEFI BIOS |
| Razer Blade Advanced 2018 | Netbook | Brunch r81 K4.19 | rammus | Working | Suspend requires extra kernel parameters | Add the following parameters: "button.lid_init_state=open" and "module_blacklist=i2c_nvidia_gpu" |
| Samsung Chromebox | Chromebox | Brunch r81 k4.19 | fizz | Working | None | <p>- Needs MrChromebox UEFI firmware</p> |
| HP Chromebook 11 G4 | Chromebook | Brunch r83 k4.19 | rammus | Working | Video doesn't play, linux terminal doesn't load | <p>- Needs MrChromebox UEFI firmware</p> |
| Apple Mac Mini (end 2012) | Macintosh | Brunch r81 k4.19 | rammus | Working | None | <p> needs option for GRUB config and to enable BCM WL/WiFi </p> `cros_secure cros_debug loop.max_part=16 img_part=$img_part img_path=$img_path options=broadcom_wl`|
| Lenovo Ideapad D330 | 2-in-1 | Brunch r83 k4.19 | reed | Working | <p> 1. auto-rotation does not work </p> <p> 2. bluetooth is not working correctly (e.g. detects some devices but not others) </p> <p> 3. when booting without having a keyboard connected at boot, the virtual keyboard does not come up to be able to login to the device </p> <p> 4. when the device goes to sleep, it is not possible to wake it up again without a hard reboot. </p> | None |
| Dell Rugged 5420 | Netbook | Brunch r81 k4.19 | nami rammus fizz | Working | Some driver problems | None |
| Lenovo z50-70 i5 4th gen model | Netbook | Brunch r81 k4.19 | Rammus | Working | No Microphone, Some touchpad issues (see Notes) | requires: options=alt_touchpad_config |
| Dell Inspiron 3543 i3-5005u model | Notebook | Brunch r83 k4.19 | Rammus r83 | Working | No wifi/Bluetooth | None |
| Lenovo Ideapad S145-15IWL | Laptop | Brunch r81 k4.19 | Rammus r81 | Working | Battery not detected | requires : options=rtl8821ce
| Acer C710 (parrot)| Chromebook | r83 k4.19 20200708 | Samus r83 | Working | None | requires : mr.chromebox UEFI firmware
| HP Stream Laptop 14-ax0xx | Laptop/Netbook | r83 k4.19 20200708 | Rammus r83 | Working | None | may show "Your system is repairing itself" screen while rootfs is rebuilding |
| LG Gram 15z960 i3-6100u | Laptop | Brunch r83 k4.19 | rammus | All Working | No Issues | Apps Run, Linux Runs |
| 2018 Huawei Matebook X Pro i5| Laptop | Brunch r83 k4.19 | rammus | All Working | No Issues | Apps Run, Linux Runs |
| 2018 Huawei Matebook X Pro i7 Nvidia GFX| Laptop | Brunch r83 k4.19 | rammus | All Working | No Issues | Apps Run, Linux Runs |
| Microsoft Surface Laptop Gen1- m3| Laptop | Brunch r83 k4.19 | rammus | All Working | No Issues | Apps Run, Linux Runs |
| Vizio CT15-A1 i5 Ivy Bridge| Laptop | Brunch r83 k4.19 | lulu | Working | Needs option=alt_touchpad_config2 | Works Apps Run, Linux Runs |
| HP Stream 14| Laptop | Brunch r83 k4.19 | octopus | All Working | No Issues | Apps Run, NO linux |
| Samsung Ativ Book 9 12 Core M 5Y31 8GB| Laptop | Brunch r83 k4.19 | Rammus |
| Lenovo Thinkpad T480 | Laptop | Brunch r83 k4.19 | rammus | Working | None | None |
| Lenovo Thinkpad T440s | Laptop | Brunch r86 k5.4 | rammus | Working | None | None |
| GPD P2 Max | Laptop | Brunch r86 k5.4 | rammus | Working | Bluetooth discoverability / scanning / pairing can only be done in crosh | To scan / pair bluetooth devices, type `bt_console` in crosh (Ctrl + Alt + T) |
| HP Stream 11-y010wm | Laptop | Brunch r88 k5.4 | rammus | Working | Upon waking from sleep, capslock light will be on | Boot options: `psmouse.synaptics_intertouch=1 options=acpi_power_button` Linux & Android apps run, Wifi+BT works (Tested with AirPods)
| Lenovo IdeaPad Flex 14-API | Laptop | Brunch r88 k5.4 | zork | Working | Fingerprint non-functional due to lack of CR50. | Battery life very poor and requires acpi_power_button for power button pop up. |
| Lenovo IdeaPad Flex5i(82HS00R9US) | 2-in-1 | Brunch r101 | volteer | Working | Detected fingerprint hardware but it is not supported by Brunch | All the hardwares/softwares excepting fingerprint work well; battery life is pretty decent - last for 8 hours with mild usage (web browsing, vscode connected to server) |
| Lenovo Yoga 310-11IAP | 2-in-1 | Brunch r107 | rammus | Working | Camera unstable; Built-In microphone does not work | Android apps work as expected, Linux container is installable aswell. Touchscreen- and touchpad gestures work fine. Camera works but it seems to crash the system sporadically. Auto-rotate works when manually placed into tablet mode (Ctrl+Shift+Alt+T) |
| ASUS BR1100FKA | 2-in-1 | Brunch r111 | rammus | Working | Everything works but the auto rotate, automatic touchscreen, and rear camera|

## Non-Working Devices & Failed Installs
| Device Name | Model | CPU | GPU | Tested Brunch Versions | Tested Recoveries | Reason for failure (If known) |
| ------ | -------- | ------ | ------- | -------------- | --------- | ----- |
| Lenovo ThinkPad | x140e | AMD A4 5000| Radeon | Latest | grunt | Possible incompatible instruction set|
| Lenovo ThinkPad | T400 | Intel Core 2 Duo | Intel Integrated Graphics 4500MHD | r83 k4.19 | samus | Invalid opcode traps for dumpe2fs; possibly other issues |
| Samsung Notebook | R540 | Intel Core i3-380m | Intel HD Graphics | r85 k4.19 | samus | Stuck at login screen |
| HP Notebook | 255 G3 | AMD A4 6210 | Radeon R3 | r83 k4.19 | zork | Invalid opcode; boot loops |

## Devices in Testing
| Device Name | Type | CPU | GPU | Tested Brunch Versions | Tested Recoveries | Notes |
| ------ | -------- | ------ | ------- | -------------- | --------- | ------ |
| Samsung Chromebook 4+ | Chromebook | Intel Celeron N4000 | Intel UHD Graphics (Gemini Lake) | N/A | N/A | Can be tested thanks to custom fw |
| 2021 Huawei Matebook D15 | Laptop | Intel Core i5 11th gen. | Intel Iris Xe | Brunch 93 | Volteer_91(Android_9_P); 93(Android_11_R); 94(Android_11_R)| Camera now tested; we won't advise running Brunch-ChromeOS off a USB flash disk drive
| Huawei Matebook D14 2021 | Laptop | Intel Core i5-1135G7 | Intel Iris Xe Graphics | Brunch r111 | Volteer_112(Android_11_R); 113(Android_11_R) | Speakers, headphone jack and microphone not working; workarounds are USB headphones with a built-in microphone, Bluetooth speakers + USB microphone and connecting to an external display with speakers such as a TV or a monitor with built-in speakers + USB microphone. |
| Casper Excalibur G770.1245 - RTX 3050 | Laptop | Intel Core i5-12450H | Intel HD Graphics (Alder Lake) / Nvidia GeForce RTX 3050 M | Brunch r120 k6.1 | brya | <p> Keyboard driver doesn't load for the first few minutes after booting up or, if an external keyboard was plugged in for the whole time, until the external keyboard is unplugged - Though the keyboard lights do work fine although not customizable as there's no Control Center for a platform other than Windows.</p> <p> Nvidia GPU doesn't seem to be available for use, which makes external displays unavailable - Maybe `sudo modprobe nouveau` can make them work? </p> <p> Fans would max out and the laptop wouldn't go to sleep if the Linux container stays on for an extended amount of time. The only workaround is to turn off Linux and do a reboot.</p> |

## Hardware configurations

| CPU | Generation | GPU | Drives | Status | Known issues | Notes |
| ------ | -------------- | ------- | ------ | ----- | ------------ | ----- |
| Intel&nbsp;Core&nbsp;i5-5300U | 5th Gen | Intel HD Graphics 5500 | ZTC-SM201-256G 42mm&nbsp;M.2&nbsp;NGFF&nbsp;6G&nbsp;SSD | Working | None | None |
| Intel Core i7 8750H | 8th Gen | Intel UHD Graphics 630 | Samsung 960 EVO NVMe SSD | Working | None | None |
| Intel Core i5 8359U | 8th Gen | Intel UHD Graphics 620 AMD Radeon RX540 | Samsung SSD SM981/PM981 | Working | None | None |
| Intel Core i5 8500 | 8th Gen | Intel UHD Graphics 630 | WD black 256GB NVMe SSD | Working | None | None |
| Intel Pentium Silver N5000 | 8th Gen | Intel UHD Graphics 605 | 256GB m.2 SSD | Working | None | None |
| Intel Core i5 7500 | 7th Gen | Intel UHD Graphics 630 | Integral 256GB SATA SSD | Working | None | None |
| Intel Core i7 7700k | 7th Gen | Intel UHD Graphics 630 | Integral 256GB SATA SSD | Working | None | None |
| Intel Core i7 7700hq | 7th Gen | Intel UHD Graphics 630 | Integral 512GB NVME SSD | Working | None | None |
| Intel Mobile Pentium N3540 | 7th Gen | Intel HD Graphics (Bay Trail) | Any modern hardrive or SSD | Working | None | None |
| Intel Core i5 6300U | 6th Gen | Intel UHD Graphics 620 | SanDisk SSD | Working | None | None |
| Intel Core i5 6200U | 6th Gen | Intel HD Graphics 520 | Samsung SSD | Working | None | None |
| Intel Core m5 6Y54 | 6th Gen | Intel HD Graphics 515 | Samsung SSD | Working | None | None |
| Intel Core i7 4710HQ | 4th Gen | Intel HD Graphics 4600 | WD 1TB HDD | Working | None | None |
| Intel Core i7 4610M | 4th Gen | Intel HD Graphics 4600 | Any modern hardrive or SSD | Working | None | None |
| Intel Core i3 3110M | 3rd Gen | Intel HD Graphics 4000 | Any modern hardrive or SSD | Working | None | None |
| Intel Core i5 2467M | 2rd Gen | Intel HD Graphics 3000 | Any modern hardrive or SSD | Working | None | None |
| Intel Celeron G550 | 2nd Gen | Intel HD Graphics (Sandy Bridge) | Seagate 500GB HDD | Working | None | None |
| Intel Celeron 847 | 2nd Gen | Intel HD Graphics (Sandy Bridge) | 7mm M.2 hardrive or SSD | Working | None | None |
| Intel Pentium Silver N6000 | 11th Gen | Intel UHD Graphics (Jasper Lake) | EMMC Chip | Working | the volteer recovery wont work with this processor for some reason, use rammus instead | Use Kernel versions 5.10, 5.15 or 6.1 ONLY |