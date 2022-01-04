# Installation

After installing ChromeOS on an USB stick you might plan to install it on your hard drive.
There are some pitfalls which might prevent you from having success having MacOS Big Sur installed same time.

The following procedure should work:  
- Make an up to date backup of your current MacOS with Time Machine
- Install Brunch/ChromeOS on USB-Stick. If you are satisfied with the experience of using Brunch off a USB stick, continue with wiping your hard disk:
- Install ChromeOS on your Mac by entering VT2(Ctrl+Alt+F3) and using the command "chromeos-install -dst /dev/sda" for 2012 and older and "chromeos-install -dst /dev/nvme0n1" for 2012 and 2013 or newer
- Boot into a GParted Live installation and resize the STATE partition so that about half of your disk is free
- Create an EFI partition of about 400MB on your new partition
- now you can boot macOS from a USB installer
- Open Disk Utility and format the last partition as APFS
- Now recover from your Time MAchine backup onto the APFS partition
- Now run chromeos-install.mypatch  -dst /dev/nvme0n1 (2013>) or chromeos-install.mypatch  -dst /dev/sda (2012<)
- the patch means you have to comment the execution of  write_base_table().
- now you can boot into ChromeOS as well as into MacOS by requesting the Boot Menu after the chime sound (press left Alt/option key)
- Recommended to install rEFInd to choose at boot time

In the end my partition table looked like this:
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

 #Tweaks
### Wifi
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

### DualBoot
Yow can activate dual boot by following this procedure [[Dual-Boot-on-Mac]]
###iSight/Facetime
Since the camera is not working since ChromeOs only adopt USB bus connected ones.

By the way: lspci -v shows that the Kernel driver in use is bdc-pci which is wrong and needs to be blocked
The right driver would be https://github.com/patjak/bcwc_pcie/wiki which is not installed with brunch currently. 
You could try to run [https://gist.github.com/ukn/a2f85e3420ae7d0f64db2274a9bc106b](this) script to get FaceTime HD camera drivers if your Mac is 2011 or newer