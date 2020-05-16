
Brunch users can report their devices compatibility on this wiki page.
Note: Chrome OS can be installed ONLY on Intel CPU and GPU, if you try to install Chrome OS on those platforms you will stuck at Chrome logo at boot.

Assess, amongst other things, the following on each device to test for known issues:
1. Do android apps run?
2. Is Linux container install option available?
3. Does Linux container install?
4. Does Linux terminal run?
5. Is bluetooth working?
6. Is wifi working?
7. Is the camera working?
8. Is microphone working?
9. Does trackpad and gestures work?

NOTE THE FOLLOWING CHROMEOS LIMITATION (NOT A BRUNCH LIMITATION): ChromeOS does not stream the video of Netflix and Google Play Movies ANDROID apps to external displays. If you are using a laptop or pc box that is connected to an external display, that external display will only play a black screen with audio when playing ANDROID apps like Netflix and Google Play Movies. This is only for the ANDROID apps, the web apps work fine.

## Devices:

| Device | Brunch version | Recovery | Status | Known issues | Notes |
| ------ | -------------- | --------- | ------ | ------------ | ----- |
| ASUS C302 | Brunch r80 k4.19 | rammus | Working | None | <p>- Needs MrChromebox UEFI firmware</p><p>- Add "options=asus_c302" to the kernel command line</p> |
| ASUS s400ca | Brunch r80 k4.19 | rammus | Working | None | None |
| Samsung Chromebox | Brunch r81 k4.19 | fizz | Working | None | <p>- Needs MrChromebox UEFI firmware</p> |
| Microsoft Surface Go | Brunch r80 k4.19 | rammus | Working | Cameras are not supported | Use "-l" option (legacy UEFI) at chromeos-install.sh step |
| Microsoft Surface Pro 5 (2017) | Brunch r80 k4.19 | rammus | Working | Cameras are not supported | None |
| HP EliteBook 840 G3 | Brunch r80 k4.19 v2| rammus | Working | Built-in microphone + three-finger gestures don't work | Booted without any additional steps |
| HP ENVY x360 15-bp108ng | Brunch r80 k4.19 | rammus | Working | Color camera does not work (infrared does) / Touchscreen no longer works after using a pen until a reboot / three-finger gestures don't work  | Booted without any additional steps |
| Dell Inspiron 11 3185 2 in 1 | Brunch r80 k4.19 v2 | grunt | Working | None | "Stoney Ridge" AMD A6 9220c Radeon R5 graphics using 'grunt' recovery |
| Dell Latitude E5430 | Brunch r81 K4.19 v4| rammus| Working | None|"Runs smoothly,but i recommend you update the BIOS/UEFI Firmware first and enable TPM security for the best results|
| Dell Latitude E6440 | Brunch r81 K4.19 v4 | nami | Working | None | Enable TPM security in BIOS |
| Lenovo ThinkPad Yoga 260 | Brunch r81 K4.19 | eve | Working | None | None |
| Lenovo ThinkPad T440p | Brunch r80 K4.19 | fizz | Working | Linux apps not available | None |
| Razer Blade Advanced 2018 | Brunch r81 K4.19 | rammus | Working | Suspend requires extra kernel parameters | Add the following parameters: "button.lid_init_state=open" and "module_blacklist=i2c_nvidia_gpu" |
| Intel Nuc 7th gen | Brunch r81 K4.19 | fizz | Working | None | None |
| HP Pavillion x360 14m-dh0003dx | Brunch r81 K4.19 | rammus | Working | Built in Wi-Fi not working | None |
| Packard Bell EasyNote TS11HR | Brunch r81 K4.19 | samus | Working | None | Reqires modified UEFI BIOS |
| Acer Aspire 5742G | Brunch r81 K4.19 | samus | Working | None | Reqires modified UEFI BIOS (seems it will work on all P5WE0 boards) |
## Hardware configurations

| CPU | GPU | Drive | Status | Known issues | Notes |
| ------ | -------------- | ------ | ----- | ------------ | ----- |
| Intel Core i7 8750H | Intel UHD Graphics 630 | Samsung 960 EVO NVMe SSD | Working | None | None |
| Intel Core i5 6300U | Intel UHD Graphics 620 | SanDisk SSD | Working | None | None |
| Intel Core i5 6200U | Intel HD Graphics 520 | Samsung SSD | Working | None | None |
| Intel Core i7 4610M | Intel HD Graphics 4600 | Any modern hardrive or SSD | Working | None | None |
| Intel Core i3 3110M | Intel HD Graphics 4000 | Any modern hardrive or SSD | Working | None | None |