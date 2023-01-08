***WARNING! It can make your system unbootable, make sure you have a recovery media before doing this.***

You can hide GRUB menu with these steps:

1. crlt+alt+t to open crosh. Type `shell` to open shell.  Then type `sudo su` to get into root’s shell.
2. Type `fdisk -l` to list all disks. You will get a output like this.
    
    ```
    Device             Start       End   Sectors   Size Type
    /dev/nvme0n1p1  19255304 500118143 480862840 229.3G Linux filesystem
    /dev/nvme0n1p2   2117638   2183173     65536    32M ChromeOS kernel
    /dev/nvme0n1p3  10866696  19255303   8388608     4G ChromeOS root fs
    /dev/nvme0n1p4   2183174   2248709     65536    32M ChromeOS kernel
    /dev/nvme0n1p5   2478088  10866695   8388608     4G ChromeOS root fs
    /dev/nvme0n1p6     16448     16448         1   512B ChromeOS kernel
    /dev/nvme0n1p7     16456   2113607   2097152     1G ChromeOS root fs
    /dev/nvme0n1p8   2248712   2281479     32768    16M Linux filesystem
    /dev/nvme0n1p9   2113608   2113608         1   512B ChromeOS reserved
    /dev/nvme0n1p10  2113609   2113609         1   512B ChromeOS reserved
    /dev/nvme0n1p11       64     16447     16384     8M unknown
    /dev/nvme0n1p12  2412552   2478087     65536    32M EFI System
    ```
    
    Note the partition called “EFI System”
    
3. We will mount the EFI Partition now. First create a mount point with typing `mkdir /boot`, now mount with typing `mount {your efi partition} /boot` replace `{your efi partition}` with your EFI partitions location.
4. Now it’s time to modify grub. Type nano `/boot/efi/boot/grub.cfg` then add `set timeout=0` to top of the file. crlt+x to exit file. Type “y” and press enter.