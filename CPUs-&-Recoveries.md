## Disclaimer
This page is not intended to replace the information on the Hardware support page. If you have not read that page I suggest that you do, it's a great resource.
* https://github.com/sebanc/brunch/wiki/Hardware-Support

# Cheat Sheet

* Zork - AMD Ryzen

* Rammus - Intel Core (Gen 4-9) and Celeron (Braswell and up)

* Volteer - 10th and 11th gen Intel (Kernel 5.10 may be required to boot) + Jasper Lake 

* Brya - 12th and 13th gen Intel (Kernel 5.15/6.1 may be required to boot)

Intel CPUs older than Haswell (4th Gen) are not supported
ARM Processors are not supported 

## Unsupported Processors
First things first, Brunch will not work on every processor out there. Chrome OS has become much more than just a web browser over the years and is now capable of running multiple containers and apps for other operating systems (Linux and Android, specifically) 

The SSE4.2 instruction set is a hard requirement for Brunch. If your CPU does not have that it will not work. 

The following processors are not currently supported by Brunch, and it's unlikely that any support will come for these CPUs:
* All ARM processors. This includes Rockchip and Mediatek
* All Intel Netburst(Pentium 4) variants.
* All Intel Core Solo and Core Duo variants, including Core 2 Duo.

This includes all variants of the following: 
* Yonah, Merom, Penryn, Conroe, Allendale, Wolfdale, Kentsfield and Yorkfield. 

This is not an inclusive list; There may be other unsupported processors that aren't listed here, but this does cover a majority of them. If your CPU is ANY of the above, Brunch WILL NOT work on your system.

## AMD Processors
Currently very few AMD processors are supported. (Stoney/Bristol Ridge and Ryzen devices) Please be aware that AMD Graphics also have very limited support. 

Zork is a newer board with some support for Ryzen CPUs. If you have a Ryzen device, this is the recovery you should use. 

**All other AMD processors are expected to fail.** 
If you're having trouble booting, use debug mode. If "invalid opcode" is in the text on screen while booting, then your CPU is not supported by the recovery you used. 

Whether your device works or not, please consider adding it to the compatibility table.
* https://github.com/sebanc/brunch/wiki/Hardware-&-Device-Compatibility

## Intel Processors
Working processors are split into two groups based on their compatibility. The first group includes the first 9 generations of modern Intel processors and all of their variants, including some Pentium and Celeron. These CPUs should use "Rammus" as the recovery. If you have issues with your camera, you can try "Nocturne" instead. This includes the following microarchitectures:
* Nehalem (Last supported in ChromeOS version 81)
* Sandy Bridge (Last supported in ChromeOS version 101)
* Ivy Bridge (Last supported in ChromeOS version 101)
* Haswell
* Broadwell
* Skylake
* Kaby Lake
* Coffee Lake / Coffee Lake Refresh
* Amber Lake
* Whiskey Lake
* Cannon Lake
* Baytrail
* Cherry Trail

10th and 11th Gen processors with Intel's Iris iGPU should use the Volteer recovery. This includes the following microarchitectures:
* Comet Lake
* Ice Lake
* Tiger Lake
* Rocket Lake

12th and 13th Gen processors should use the Brya recovery. This includes the following microarchitectures:
* Alder Lake
* Raptor Lake

# Determining Generations
## Intel Core series (i3, i5, i7 and i9)
As mentioned above, most modern Intel processors are split into generations. If you have a Core i3, i5, i7 or i9 series CPU, you can easily determine the generation of your device from the first digit of the model name. For example, an i5-8265U has an "8" for the first digit of the model name, and is part of the 8th generation as a Whiskey Lake device. This rule doesn't apply to first generation devices, which only have 3 digits. 

## Intel Atom, Celeron, and Pentium
If your CPU is an Atom, Celeron or Pentium, it may be compatible with Brunch, however it is not as easy to determine which generation device you have. 

You can find the answer by searching for your model's full name in a search engine like google. Typically the first result will be the Intel Ark detail page and will list the Code Name. 

Whether your device works or not, please consider adding it to the compatibility table.
* https://github.com/sebanc/brunch/wiki/Hardware-&-Device-Compatibility
