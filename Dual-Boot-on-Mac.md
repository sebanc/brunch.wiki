Brunch is supporting efibootmgr out of the box. No need to use Grub or rEFInd for the Mac.

Adding ChromeOS as a additional entry in NVRAM of the Mac is possible by executing the following statement within ChromOS shell:
```
sudo efibootmgr --create --disk /dev/nvme0n1 --part 12 --label "ChromeOS" --loader \\EFI\\boot\\bootx64.efi 
```
Afterwards not only ChromeOS is added, but it's also the default operating system to boot 🙂!
```
crosh> shell
chronos@localhost / $ sudo su -
localhost ~ # efibootmgr 
BootCurrent: 0000
Timeout: 5 seconds
BootOrder: 0000,0080
Boot0000* ChromeOS      HD(12,GPT,7e4fdc25-196a-0940-aeb9-c29369698114,0x49a03,0x2000)/File(\EFI\boot\bootx64.efi)
Boot0080* Mac OS X      PciRoot(0x0)/Pci(0x1c,0x5)/Pci(0x0,0x0)//HD(14,GPT,44840ccd-2b06-4fa4-ade4-6758f69bbcfa,0x1fab600,0xbfe4d51)/VenMedia(be74fcf7-0b7c-49f3-9147-01f4042e6842,d97a4d16d60e6f4aa5a3a05fe8234708)/File(\EFF54165-EA93-493F-B75B-C4FD6398F4F0\System\Library\CoreServices\boot.efi)
Boot0081* Mac OS X      PciRoot(0x0)/Pci(0x1c,0x5)/Pci(0x0,0x0)//HD(14,GPT,44840ccd-2b06-4fa4-ade4-6758f69bbcfa,0x1fab600,0xbfe4d51)/VenMedia(be74fcf7-0b7c-49f3-9147-01f4042e6842,d97a4d16d60e6f4aa5a3a05fe8234708)/File(\EFF54165-EA93-493F-B75B-C4FD6398F4F0\System\Library\CoreServices\boot.efi)
```

The partition scheme on my current SSD looks like this:
```
Disk /dev/nvme0n1: 894.3 GiB, 960197124096 bytes, 234423126 sectors
Units: sectors of 1 * 4096 = 4096 bytes
Disklabel type: gpt
Disk identifier: 5E9004DF-5B09-224D-AFB3-24FDD6D92162

Device             Start       End   Sectors   Size Type
/dev/nvme0n1p1   2406915  33127167  30720253 117.2G Linux filesystem
/dev/nvme0n1p2    264707    272898      8192    32M ChromeOS kernel
/dev/nvme0n1p3   1358339   2406914   1048576     4G ChromeOS root fs
/dev/nvme0n1p4    272899    281090      8192    32M ChromeOS kernel
/dev/nvme0n1p5    309763   1358338   1048576     4G ChromeOS root fs
/dev/nvme0n1p6      2056      2056         1     4K ChromeOS kernel
/dev/nvme0n1p7      2057    264200    262144     1G ChromeOS root fs
/dev/nvme0n1p8    281091    285186      4096    16M Linux filesystem
/dev/nvme0n1p9    264201    264201         1     4K ChromeOS reserved
/dev/nvme0n1p10   264202    264202         1     4K ChromeOS reserved
/dev/nvme0n1p11        8      2055      2048     8M unknown
/dev/nvme0n1p12   301571    309762      8192    32M EFI System    (ChromeOS)
/dev/nvme0n1p13 33127168  33207807     80640   315M EFI System    (MacOS)
/dev/nvme0n1p14 33207808 234423120 201215313 767.6G unknown       (APFS container)
```
