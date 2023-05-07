# Introduction

Before you start to setup Brunch, it recommended you research your PC's specs. This wiki page should help you researching and configuring Brunch.

## Processors

Currently, Brunch supports various newer Intel Core Processors and some AMD processors. Here is a list of confirmed working CPU families

### Intel

* Intel Core (Starting from 4th gen and up)
* Intel Celeron (Braswell and up)
* Intel Atom (Braswell and up)
* Intel Pentium (Braswell and up)

### AMD
Only Ryzen models are supported 

## Firmware

Your PC's firmware is very important. It helps the PC turn on and work with hardware. The reason this little paragraph is here is because it plays an important role on how Brunch will work with your PC.

Brunch currently supports MBR (Legacy) and UEFI. We will mainly be talking about the UEFI firmware as this is mainly supported by default. Here are some things you'll want to enable if you want certain features to work.

* Virtualization - This needs to be enabled if you want to use "Linux" feature on Chrome OS.

This is the only one for now until there are other options needed later down the line.

## Others

When choosing a Chrome OS recovery image, you want to find one made for your generation of processor. Here is a list of the best images for each CPU generation:

| Processor |  Recovery | Status |
| ------ | -------------- | ------- |
| Intel Core (4th gen - 9th gen) / Atom / Celeron / Pentium | rammus | Working |
| Intel Core (10th gen - 11th gen) / Atom / Celeron / Pentium | volteer (recommended) or rammus* | Working |
| Intel Core (12th gen - 13th gen) / Atom / Celeron / Pentium | brya | Working |
| AMD Stoney Ridge | grunt | Working |
| AMD Ryzen | zork (or guybrush for Ryzen 3000 Desktop/5000) | Working |

* You must use kernel versions 5.10 and above to use rammus with a 10th or 11th gen PC or laptop.
