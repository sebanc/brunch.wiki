# Getting Started
This guide is for installing Brunch to a USB (or other disk) using Linux. This guide should be compatible with Linux Live USBs for quick installations as well. To begin, boot into the Linux distro of your choice.
![Screenshot of: Linux desktop](https://github.com/WesBosch/brunch-toolkit-assets/blob/main/tutorials/Screenshot_2021-06-01_22-58-26.png?raw=true)

## Recoveries
Download a recovery suitable for your CPU. The list below can help you select one.
### Intel
* ["rammus" is suggested for 1st gen -> 9th gen.](https://cros.tech/device/rammus)
* ["volteer" is suggested for 10th & 11th gen.](https://cros.tech/device/volteer)
  * [11th gen (and some 10th gen) may need kernel 5.10](https://github.com/sebanc/brunch#changing-kernel-version) 
### AMD
* ["grunt" is suggested for Stoney Ridge & Bristol Ridge.](https://cros.tech/device/grunt)
* ["zork" is suggested for Ryzen.](https://cros.tech/device/zork)
  * [Ryzen 4xxx devices need kernel 5.10](https://github.com/sebanc/brunch#changing-kernel-version) 

Recoveries can be found by clicking the above links. They can also be found by going to [cros.tech](https://cros.tech/) or the [cros-updates-serving](https://cros-updates-serving.appspot.com/) site and searching for the recovery you want. For this guide, I used [cros.tech](https://cros.tech/) as an example to download Rammus.
![Screenshot of: Selecting a recovery on cros.tech](https://github.com/WesBosch/brunch-toolkit-assets/blob/main/tutorials/Screenshot_2021-06-01_22-22-23.png?raw=true)

After selecting the recovery you want, you can select a specific release. Posted releases may be behind the current release, this is normal and you can update into the current release later. It is usually suggested to use the latest release avaliable.
![Screenshot of: Choosing a release on cros.tech](https://github.com/WesBosch/brunch-toolkit-assets/blob/main/tutorials/Screenshot_2021-06-01_22-22-47.png?raw=true)

## Gathering Files
Download the Brunch files from this GitHub repository. Do not use files found on other sites or linked in videos online. The [releases tab](https://github.com/sebanc/brunch/releases) can be found at the bottom of the right-hand column on the main GitHub page, but it is generally suggested to use the [latest release](https://github.com/sebanc/brunch/releases/latest).
![Screenshot of: The releases tab located in the bottom right-hand corner](https://github.com/WesBosch/brunch-toolkit-assets/blob/main/tutorials/Screenshot_2021-06-01_22-23-25.png?raw=true)

When downloading a release, select the brunch...tar.gz file from the assets at the bottom of the release post. You do not need the source code files, do not download them.
![Screenshot of: The brunch releases tab, with the release file located at the bottom of the screen.](https://github.com/WesBosch/brunch-toolkit-assets/blob/main/tutorials/Screenshot_2021-06-01_22-23-55.png?raw=true)

## Prepare the Terminal
Once both files have been downloaded, the Brunch release and your chosen ChromeOS recovery, open a terminal. In most Linux distros you can just press **ctrl + alt + t** to open it quickly.
* Make sure that pv, cgpt, tar and unzip are installed.

```sudo apt -y install pv cgpt tar unzip```
  * My example uses `apt`, a package manager for Debian and Ubuntu based distros. If you use Arch, you will need vboot-utils ([AUR](https://aur.archlinux.org/packages/vboot-utils)) for access to cgpt and a different package manager may be needed to install the rest.
* `cd` into the directory where your files were downloaded, for most users this will be ~/Downloads

```cd ~/Downloads```
* Extract the brunch archive using `tar`
  * Replace `brunch_filename.tar.gz` with the file's actual filename as shown in the screenshot below.

```tar zxvf brunch_filename.tar.gz```
* Extract the ChromeOS recovery using `unzip`
  * Replace `chromeos_filename.bin.zip` with the file's actual filename as shown in the screenshot below.

```unzip chromeos_filename.bin.zip```

Once completed, you will have 4 new files from the brunch archive, and a recovery bin that we will use in the next step.
![Screenshot of: Commands ran in the terminal and the extracted files.](https://github.com/WesBosch/brunch-toolkit-assets/blob/main/tutorials/Screenshot_2021-06-01_22-46-43.png?raw=true)

## Special instructions for Legacy devices **only**
This step is only needed for legacy boot devices that do not support UEFI. If your PC supports UEFI, _skip this step!_
* If you need it, this is when you should download the [MBR patch](https://github.com/sebanc/brunch/raw/master/mbr_support.tar.gz) from the main branch and extract it with `tar`.
  * This file will overwrite some of the files you've already extracted, this is supposed to happen.

```tar zxvf mbr_support.tar.gz```

## Installing Brunch
Before continuing, you will need to know what disk you want to install to. Be absolutely sure **before** you continue, this installation will erase **everything** on that disk, including other partitions. The disk must be at least 14 GB, or the installation will fail. There are several ways to determine which disk is your target, in my example I'll be using `lsblk`.

```lsblk -e7```

This command will show your disks, and the partitions on them. It will also show their sizes and if they are currently mounted. Use this information to determine which disk is your target.

***

Tips:
* Your target will **never** be zram or a loop device.
* Some PCs may require RAID to be disabled before showing your disks correctly.
* For this installation, a USB is treated the same as any HDD or SSD.
* If there is an EFI mountpoint on a disk (as shown in the screenshot below) that disk is your boot disk.
  * You **cannot** install Brunch directly onto the same disk you are currently booting from.
* When doing a singleboot installation, your target will **not** be a partition. This method installs to the entire disk.

***

* Once you've determined your target disk, you're ready to install Brunch.
  * As before, replace `chromeos_filename.bin` with the bin file's actual filename.
  * You will also replace `disk` with your target disk, as shown in the screenshot below.

```sudo bash chromeos-install.sh -src chromeos_filename.bin -dst /dev/disk```

The script will ask for confirmation. If you're ready to install, type `yes` into the prompt.
![Screenshot of: A list of disks and the Brunch install command.](https://github.com/WesBosch/brunch-toolkit-assets/blob/main/tutorials/Screenshot_2021-06-01_22-53-14.png?raw=true)

The installation may take some time depending on the speed of your target disk, please be patient. There may be a couple of GPT Header errors, which can be safely ignored. Depending on the Linux distro you are doing, the system may automatically mount some of the new partitions the script made. You can safely close these windows.

The installation will report that ChromeOS was installed when it is finished. Before closing the terminal, make sure that there are no additional errors in the terminal. If there are no errors, then you are good to go!
![Screenshot of: Completed install without errors.](https://github.com/WesBosch/brunch-toolkit-assets/blob/main/tutorials/Screenshot_2021-06-01_22-57-16.png?raw=true)

# Next Steps
If you installed using a Linux Live USB or installed to a second internal disk, then you should be ready to boot into Brunch without a USB. If you've installed to a USB, keep it plugged in and reboot. The first boot may take a long time, please be patient.
![Screenshot of: Brunch loading image](https://github.com/WesBosch/brunch-toolkit-assets/blob/main/tutorials/rebuilding.png?raw=true)


### Troubleshooting
* If you're having trouble booting the USB, make sure that UEFI is enabled in the BIOS (Unless you are using the MBR patch)
* Some PCs require a key to be held when booting to boot from USB or that USB booting is enabled in the BIOS
* The first boot can take up to an hour on some hardware. Brunch does not typically freeze on the Brunch logo (The image above) If you are seeing the Brunch logo, the system is _probably_ still booting.
* If your PC is stuck on the ChromeOS logo (White background), it is likely that you've got an incompatible dedicated GPU.
* If you get a blue screen saying "Verification failed" you can either disable secure boot in your bios settings, or enroll the secure boot key.
  * To enroll the key, select OK -> Enroll key from disk -> EFI-SYSTEM -> brunch.der -> Continue and reboot.
* If the system reboots _itself_ when booting normally, then Brunch has run into an error and you may need to do some advanced troubleshooting.

For technical support and assistance, visit us on the [Brunch Discord](https://discord.gg/x2EgK2M)
