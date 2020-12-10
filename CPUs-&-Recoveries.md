# Disclaimer
This page is not intended to replace the information on the Hardware support page. If you have not read that page I suggest that you do, it's a great resource.
* https://github.com/sebanc/brunch/wiki/Hardware-Support

## Unsupported Processors
First things first, Brunch will not work on every processor out there. Chrome OS has become much more than just a web browser over the years and is now capable of running multiple containers and apps for other operating systems (Linux and Android, specifically) 

The SSE4_2 instruction set is a hard requirement for Brunch. If your CPU does not have that it will not work. 

The following processors are not currently supported by Brunch, and it's unlikely that any support will come for these CPUs:
* All ARM processors. This includes rockchip and mediatek
* All Intel Netburst variants.
* Any Intel Atom, Celeron or Pentium variants made BEFORE 2012.
* All Intel Core Solo and Core Duo variants, including Core 2 Duo.

This includes all variants of the following: 
* Yonah, Merom, Penryn, Conroe, Allendale, Wolfdale, Kentsfield and Yorkfield. 

This is not an inclusive list; There may be other unsupported processors that aren't listed here, but this does cover a majority of them. If your CPU is ANY of the above, Brunch WILL NOT work on your system.

## Partially Supported Processors
AMD processors fall under this category. Currently very few AMD processors are supported (Stoney Ridge) this applies to some, but not all, of the A4, A5 and A6 models. Please be aware that AMD Graphics also have very limited support. Anyone using AMD should use "Grunt" as the recovery image. Whether your device works or not, please consider adding it to the compatibility table.
* https://github.com/sebanc/brunch/wiki/Hardware-&-Device-Compatibility

## Working Processors
Working processors are split into two groups based on their compatibility. The first group includes the first 3 generations of modern Intel processors and all of their variants, including some Pentium and Celeron. The following should use "Samus" or "Lulu" as the recovery image:
* Nehalem
* Sandy Bridge
* Ivy Bridge

Any modern Intel made during or after generation 4 and all of their variants, including some Pentium and Celeron, should use "Rammus" as the recovery. If you have issues with your camera, you can try "Nocturne" instead. This includes the following microarchitectures:
* Haswell
* Broadwell
* Skylake
* Kaby Lake
* Coffee Lake
* Amber Lake
* Whiskey Lake
* Cannon Lake
* Comet Lake
* Ice Lake

10th and 11th Gen processors are not compatible with older releases of Brunch. Android is a known issue for some of these CPUs. 

# Determining Generations
## Intel Core series (i3, i5, i7 and i9)
As mentioned above, most modern Intel processors are split into generations. If you have a Core i3, i5, i7 or i9 series CPU, you can easily determine the generation of your device from the first digit of the model name. For example, an i5-8265U has an "8" for the first digit of the model name, and is part of the 8th generation as a Whiskey Lake device.

## Intel Atom, Celeron, and Pentium
If your CPU is an Atom, Celeron or Pentium made AFTER 2012, it may be compatible with Brunch, however it is not as easy to determine which generation device you have. 

You can find the answer by searching for your model's full name in a search engine like google. Typically the first result will be the Intel Ark detail page and will list the Code Name. 

If the processor is listed as Nehalem, Ivy Bridge, or Sandy Bridge you should use "Samus" for the recovery. Everything else should use "Rammus" instead. 

Only Baytrail devices and later are supported for models that don't use the core i series architecture. Older devices are not supported. 

Whether your device works or not, please consider adding it to the compatibility table.
* https://github.com/sebanc/brunch/wiki/Hardware-&-Device-Compatibility
