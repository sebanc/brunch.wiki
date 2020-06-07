
Brunch users can report their devices compatibility on this wiki page.
Note: ChromeOS can be installed on Intel CPU and GPU and certain AMD APUs (Check the Troubleshooting and FAQs page for more detailed info), if you try to install ChromeOS on any other than these platforms, you will be stuck at ChromeOS logo at boot. 

Assess, among other things, the following on each device to test for known issues:
1. Does the Android Subsystem (Android apps) run?
2. Is Linux container install option available?
3. Does Linux container install?
4. Does Linux terminal run?
5. Is Bluetooth working?
6. Is WiFi working?
7. Is the camera working?
8. Is microphone working?
9. Does trackpad and gestures work?

NOTE THE FOLLOWING CHROMEOS LIMITATION (NOT A BRUNCH LIMITATION): Chrome OS does not stream the video of Netflix and Google Play Movies ANDROID apps to external displays. If you are using a laptop or PC box that is connected to an external display, that external display will only play a black screen with audio when playing ANDROID apps like Netflix and Google Play Movies. This is only for the ANDROID apps, the web apps work fine.

## Devices:

| Device | Type | Brunch version | Recovery | Status | Known issues | Notes |
| ------ | -------- |-------------- | --------- | ------ | ------------ | ----- |
| Acer Aspire 5742G | Netbook| Brunch r81 K4.19 | samus | Working | None | Reqires modified UEFI BIOS (seems it will work on all P5WE0 boards) |
| ASUS C302 | Chromebook | Brunch r80 k4.19 | rammus | Working | None | <p>- Needs MrChromebox UEFI firmware</p><p>- Add "options=asus_c302" to the kernel command line</p> |
| ASUS s400ca | Netbook | Brunch r80 k4.19 | rammus | Working | None | None |
| Dell Inspiron 11 3185 2 in 1 | 2-in-1 | Brunch r80 k4.19 v2 | grunt | Working | None | "Stoney Ridge" AMD A6 9220c Radeon R5 graphics using 'grunt' recovery |
| Dell Latitude E5430 | Netbook | Brunch r81 K4.19 v4| rammus sammus nami| Working | None | Enable TPM security in BIOS |
| Dell Latitude E6440 | Netbook | Brunch r81 K4.19 v4 | nami | Working | None | Enable TPM security in BIOS |
| HP 15 | Netbook | Brunch r81 K4.19 v4 | nami | Working | None | OOB working |
| HP EliteBook 840 G3 |Netbook| Brunch r80 k4.19 v2| rammus | Working | Built-in microphone + three-finger gestures don't work | Booted without any additional steps |
| HP ENVY x360 15-bp108ng |Netbook| Brunch r81 k4.19 v4 | rammus | Working | Color camera does not work (infrared does) / Touchscreen no longer works after using a pen until a reboot / three-finger gestures don't work  | Booted without any additional steps |
| HP Pavillion x360 14m-dh0003dx |Netbook| Brunch r81 K4.19 | rammus | Working | None | options=rtl8821ce |
| Intel Nuc 7th gen |Single Board Computer| Brunch r81 K4.19 | fizz | Working | None | None |
| Lenovo Miix 510 |2-in-1| Brunch r81 k4.19 | rammus | Working | Both cameras not detected. Stylus not supported. | None |
| Lenovo ThinkPad Yoga 260 | Netbook | Brunch r81 K4.19 | eve | Working | None | None |
| Lenovo ThinkPad T440p | Netbook | Brunch r80 K4.19 | fizz | Working | Linux apps not available | None |
| Microsoft Surface Go | Tablet | Brunch r80 k4.19 | rammus | Working | Cameras are not supported | Use "-l" option (legacy UEFI) at chromeos-install.sh step |
| Packard Bell EasyNote TS11HR | Netbook | Brunch r81 K4.19 | samus | Working | None | Reqires modified UEFI BIOS |
| Razer Blade Advanced 2018 | Netbook | Brunch r81 K4.19 | rammus | Working | Suspend requires extra kernel parameters | Add the following parameters: "button.lid_init_state=open" and "module_blacklist=i2c_nvidia_gpu" |
| Samsung Chromebox | Chromebox | Brunch r81 k4.19 | fizz | Working | None | <p>- Needs MrChromebox UEFI firmware</p> |
| HP Chromebook 11 G4 | Chromebook | Brunch r83 k4.19 | rammus | Working | Video doesn't play, linux terminal doesn't load | <p>- Needs MrChromebox UEFI firmware</p> |
| Apple Mac Mini (end 2012) | Mini mac | Brunch r81 k4.19 | rammus | Working | None | <p> needs option for GRUB config and to enable BCM WL/WiFi </p> `cros_secure cros_debug loop.max_part=16 img_part=$img_part img_path=$img_path options=broadcom_wl`|
| Lenovo Ideapad D330 | Detachable tablet | Brunch r83 k4.19 | reed | Working | <p> auto-rotation does not work </p> <p> bluetooth is not working correctly </p> <p> when booting without a keyboard connected at boot, the virtual keyboard does not come up to be able to login to the device </p> <p> when sleeping the device by closing the lid, the device has a sleep of death </p> <p> the device can only have display turned off and doesn't ever sleep when the display is off </p> | <p> none </p> `cros_secure cros_debug loop.max_part=16 img_part=$img_part img_path=$img_path options=broadcom_wl`|
## Hardware configurations

| CPU | Generation | GPU | Drives | Status | Known issues | Notes |
| ------ | -------------- | ------- | ------ | ----- | ------------ | ----- |
| Intel Core i7 8750H | 8th Gen | Intel UHD Graphics 630 | Samsung 960 EVO NVMe SSD | Working | None | None |
| Intel Mobile Pentium N3540 | 7th Gen | Intel HD Graphics (Bay Trail) | Any modern hardrive or SSD | Working | None | None |
| Intel Core i5 6300U | 6th Gen | Intel UHD Graphics 620 | SanDisk SSD | Working | None | None |
| Intel Core i5 6200U | 6th Gen | Intel HD Graphics 520 | Samsung SSD | Working | None | None |
| Intel Core i7 4610M | 4th Gen | Intel HD Graphics 4600 | Any modern hardrive or SSD | Working | None | None |
| Intel Core i3 3110M | 3rd Gen | Intel HD Graphics 4000 | Any modern hardrive or SSD | Working | None | None |