# Introduction

Before you start to setup Brunch, it recommended you research your PCs specs. This wiki page should help you researching and configuring Brunch.

## Processors

Currently, Brunch supports various Intel Core Processors (that are modern atleast) and some AMD. Here is a list of confirmed working CPU families

### Intel

* Intel Core (Starting from the first gen and up)
* Intel Celeron (Recent ones only)
* Intel Atom (Baytrail and up)

### AMD
Only Stoneyridge and Rizen models are supported 

## Firmware

Your PCs firmware is very important. It helps the PC turn on and work with hardware. The reason this little paragraph is here is because it plays an important role on how Brunch will work with your PC.

Brunch currently supports MBR (Legacy) and UEFI. We will mainly be talking about the UEFI firmware as this  is mainly supported by default. Here are some things you'll want to enable if you want certain features to work. Some is mandatory.

* Virtualization - This need to be enabled if you want to use "Linux (Beta)" feature on Chrome OS.

These are the only two for now until there are other options need later down the line.

## Others

When choosing a Chrome OS recovery img, you want to find one made for your generation of processor. Here is a list of the best and recommended combination.

| Processor |  Recovery | Status |
| ------ | -------------- | ------- |
| Intel Core (3rd gen and below) | samus | Working |
| Intel Core (4th gen and above) / Atom / Celeron | rammus | Working |
| AMD Stoney Ridge | grunt | Working |
| AMD Rizen | zork | Working |
