# Introduction

Before you start to setup Brunch, it recommended you research your PCs specs. This wiki page should help you researching and configuring Brunch.

## Processors

Currently, Brunch supports various Intel Core Processors (that are modern atleast) and some AMD. Here is a list of confirmed working CPU families

### Intel

* Intel Core (Starting from the first gen and up)
* Intel Celeron (Recent ones only)
* Intel Atom (Baytrail and up)

### AMD
Note that Stoneyridge is only supported at the moment

* AMD A4
* AMD A5
* AMD A6

## Wireless

Most wireless cards are supported by Brunch 
(more is to be written here)

## Firmware

Your PCs firmware is very important. It helps the PC turn on and work with hardware. The reason this little paragraph is here is because it plays an important role on how Brunch will work with your PC.

Brunch currently supports MBR (Legacy) and UEFI. We will mainly be talking about the UEFI firmware as this  is mainly supported by default. Here are some things you'll want to enable if you want certain features to work. Some is mandatory.

* Virtualization - This need to be enabled if you want to use Linux on Chrome OS. This applies to using the built-in qemu emulator
* TPM/PTT Security - This one is mandatory for some devices (mainly Dell ones) that have a TPM/PTT chip built in to there PC. This fixes the login issue that occurs when you try to login.

These are the only two for now until there are other options need later down the line.

## Others

When choosing a Chrome OS recovery img, you want to find one made for your generation of processor. Here is a list of the best and recommended combination.

| Processor |  Recovery | Status |
| ------ | -------------- | ------- |
| Intel Atom (Baytrail) | banjo | Testing |
| Intel Core (4th gen and above) | rammus | Working |
| Intel Core (3rd gen and below) | sammus | Working |
| AMD A4/A5/A6 | grunt | Working |
