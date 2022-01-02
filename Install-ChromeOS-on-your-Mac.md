==Installation==

After having installed ChromeOS on an USB stick you might plan to install it on your hard drive.
There are some pitfalls which might prevent you from having success having MacOS Big Sur installed same time.

The following procedure worked for me:  
- Make an up to date backup of your current MacOS with Time Machine
- Install Brunch/ChromeOS on USB-Stick. If you are satisfied with the USB sticks value provided continue with wiping your hard disk:
- call chromeos-install -dst /dev/nvme0n1 (HDD wipe). This installs ChormeOS on your hard drive and deletes MacOS. The STATE partition will take all the free space of your hard drive for a moment. 
- Using Linux you can reduce the size of the STATE partition in order to gain place for MacOS (about 120GB) again. Use Gparted for this step.
- In GParted you can add a additional small primary partition of type EFI und set the bootable flag. I created it the same size it was originally for MacOS (315MB). Use fat32 as formating option. 
- In Gparted you now add an additional primary partition of type APFS, which you let unformated. The size of this partition takes all the rest of the hard drive. 
- now you can boot MacOS Big Sur from USB and format the last partition of type APFS:
- ''' diskutil apfs createContainer /dev/disk0s14 '''   --> Created new APFS Container i.e disk3
- '''  diskutil apfs addVolume disk3 APFS 'Macintosh HD' '''
- now you can recover your MacOS system by selecting new Bis Sur installation into volume 'Macintosh HD' created above. 
- afterwards you use the migration assistant of the MacOS recovery USB stick to recover MacOS system from Time-Machine.
- now brunch boot is not working any more. Repairing the boot partition was not enough. Therefore we copy over the ChromeOS partition contents again, but prevent the repartitioning.
- chromeos-install.mypatch  -dst /dev/nvme0n1 (no HDD wipe)
- the patch means you have to comment the execution of  write_base_table().
- now you can boot into ChromeOS as well as into MacOS by requesting the Boot Menu after the chime sound (press left Alt/option key)

In the end my partition table looked like this:
<pre>
me@klausMacBook ~ % diskutil list
/dev/disk0 (internal, physical):
   #:                       TYPE NAME                    SIZE       IDENTIFIER
   0:      GUID_partition_scheme                        *960.2 GB   disk0
   1:           Linux Filesystem ⁨⁩                        125.8 GB   disk0s1
   2: FE3A2A5D-4F32-41A7-B725-ACCC3285A309 ⁨⁩              33.6 MB    disk0s2
                    (free space)                         4.4 GB     -
   3: 3CB8E202-3B7E-47DD-8A3C-7FF2A13CFCEC ⁨⁩              4.3 GB     disk0s3
   4: FE3A2A5D-4F32-41A7-B725-ACCC3285A309 ⁨⁩              33.6 MB    disk0s4
   5: 3CB8E202-3B7E-47DD-8A3C-7FF2A13CFCEC ⁨⁩              4.3 GB     disk0s5
   6: 3CB8E202-3B7E-47DD-8A3C-7FF2A13CFCEC ⁨⁩              1.1 GB     disk0s7
   7:           Linux Filesystem ⁨⁩                        16.8 MB    disk0s8
   8: CAB6E88E-ABF3-4102-A07A-D4BB9BE3C1D3 ⁨⁩              8.4 MB     disk0s11
                    (free space)                         1.2 GB     -
   9:                        EFI ⁨NO NAME⁩                 33.6 MB    disk0s12
                    (free space)                         134.4 GB   -
  10:                        EFI ⁨NO NAME⁩                 330.3 MB   disk0s13
  11:                 Apple_APFS ⁨Container disk1⁩         824.2 GB   disk0s14

/dev/disk1 (synthesized):
   #:                       TYPE NAME                    SIZE       IDENTIFIER
   0:      APFS Container Scheme -                      +824.2 GB   disk1
                                 Physical Store disk0s14
   1:                APFS Volume ⁨Macintosh HD - Daten⁩    604.0 GB   disk1s1
   2:                APFS Volume ⁨Preboot⁩                 294.4 MB   disk1s2
   3:                APFS Volume ⁨Recovery⁩                613.6 MB   disk1s3
   4:                APFS Volume ⁨VM⁩                      1.1 MB     disk1s4
   5:                APFS Volume ⁨Macintosh HD⁩            15.0 GB    disk1s5
   6:              APFS Snapshot ⁨com.apple.os.update-...⁩ 15.0 GB    disk1s5s1
</pre>

==Tweaks==
===Wifi===
Add *broadcom-wl* to your grub.cfg file. 

If your WiFi works great. If it doesn't work, look below

On some Macs, this blacklist might be needed - type the below and copy/paste:

Type this in terminal: sudo nano -D /ets/modprobe.d/broadcom-wl.conf

```
blacklist b43
blacklist b43legacy
blacklist b44
blacklist bcma
blacklist brcm80211
blacklist brcmsmac
blacklist ssb
```
and reboot.

===DualBoot===
Yow can activate dual boot by following this procedure [[Dual-Boot-on-Mac]]
===iSight/Facetime===
Since the camera is not working since ChromeOs only adopt USB bus connected ones.

By the way: lspci -v shows that the Kernel driver in use is bdc-pci which is wrong and needs to be blocked
The right driver would be https://github.com/patjak/bcwc_pcie/wiki which is not installed with brunch currently. 