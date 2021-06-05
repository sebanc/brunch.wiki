**Hello**!
Dear, Dearer, Dearest ladies and gentleman of curious world who want to try Chrome OS on their laptop running UEFI or BIOS Legacy 64 bit (X64) .It definitely runs a lot faster than windows even with low RAM.
(Special thanks to @simplyrajatgupta)

**Note**:MBR/BIOS support is limited because legacy BIOS does not natively support dual booting. That's why this method may not work for you.

So let's start

## **Downloads**
Download these files first

**File 1.** Linux Mint ISO file [Select Cinnamon](https://linuxmint.com/download.php)

**File 2**. Go to [This Website](https://cros.tech) and click on the three line button at top left corner and select **table** now find your recommended image and download it.

Currently:
- "rammus" is the recommended image for devices with Intel CPU up to 9th gen.
- "zork" is the image to use for AMD Ryzen (Just change /kernel with /kernel-5.10 in step 9 of "grub2WIn).
- "grunt" is the image to use for AMD Stoney Ridge.

**you can also find more useful information on [Main Page](https://github.com/sebanc/brunch#readme)**

**File 3**. go to [Releases](https://github.com/sebanc/brunch/releases) and download the latest release.

**File 4**(Optional). Download and install [Grub2Win](https://sourceforge.net/projects/grub2win/) If you want to dual boot with windows.

## **Procedure**

1. create a new folder "Chrome OS" and extract file no 3 there.

2. extract file no 2 in the same folder and rename it as `recovery.bin`. 

3. Now, folder Chrome OS should contain these files

![Screenshot from 2021-06-02 17-42-49](https://user-images.githubusercontent.com/69226625/120478059-12bb3180-c3ca-11eb-88e8-207a12e56cb2.png)


4. create live USB of Linux mint. guide [here](https://www.howtogeek.com/howto/linux/create-a-bootable-ubuntu-usb-flash-drive-the-easy-way/)

5. after USB Device is created, copy "Chrome OS" folder in your it.

6. Insert USB and restart your PC.

7. Press your boot hot key 
 [list here](https://www.disk-image.com/faq-bootmenu.htm)

8. Select your usb drive name.

9. Take a hammer and press the **enter** key 🤣😂
 [Joke here](https://images.app.goo.gl/vQdHPYqWm7BPVKh4A)

**Ok jokes aside** lets continue

10. Make sure you are connected to internet. press **Ctrl+Alt+t**
11. Paste the following code in terminal

> `sudo apt update`

> `sudo apt install gparted pv cgpt figlet -y`

12. Open **Gparted** from menu.

13. Select the drive in which you store your data [If you are having a single** c** drive then select it ]

14. Now, Right click on it and select **RESIZE/MOVE** OPTION

15. In the box labeled with **Free space following (mib)** type 
`internal storage you want in chrome os in mb + 11264`

[GB to MB Converter](http://www.kylesconverter.com/data-storage/gigabytes-(binary)-to-megabytes-(binary))

> For example, I want 32 GB internal storage, I will type `44032` in `Free space following (mib)` box


*NOTE*:- now eat almonds and remember this number 🧠 
Just Kidding, Write it somewhere.

16. Click on **Resize/Move** button

17. Now right click on the new unallocated space and select **New** option.

18. Now in the file system box select **ext4** and click on the **add** button.

19. Click on the green tick button (Apply all operations)

![Screenshot from 2021-06-02 18-40-10](https://user-images.githubusercontent.com/69226625/120485919-2e2a3a80-c3d2-11eb-9ee3-73107a7e2844.png)


20. Select the newly created partition and right click.

21. Click on **information** and copy its **path**. Let us say, the path is **APPLE**.

![Screenshot from 2021-06-02 18-40-26](https://user-images.githubusercontent.com/69226625/120486140-5fa30600-c3d2-11eb-8675-33d138e48910.png)

22. Open terminal once again and run the following commands

> `mkdir -p ~/tmpmount`

> `sudo mount APPLE ~/tmpmount `

You can exit terminal.

23. open **files** app and go to the **file system** folder

24. select **cdrom** folder

25. Here you will find Chrome OS folder

26. right click on an empty area and select **open in terminal**

27. then the most important step come here

type the command

`sudo bash chromeos-install.sh -src recovery.bin -dst ~/tmpmount/chromeos.img `

**DO NOT press Enter**

28. Now fetch the number from step15. use calculator and divide the number by 1024. This is your size. 
   if it is in point then take the value without point 
for ex 20.6 ~ 20
           50.1 ~ 50
           61.7 ~ 61

29. now give size to your chromeos.img 
 by typing **-s** and size in gb 

for ex  -s 19
            -s 49
            -s 60

at the end your command should look like this 

**sudo bash chromeos-install.sh -src recovery.bin -dst ~/tmpmount/chromeos.img -s 60**

30. this time seriously take an hammer and kill the **ENTER** button

31. after completion you will get an message telling 
ChromeOS disk image created.

*NOTE*:- If you got "Not enough space" error, then just reduce the size by 1 and try again.

### From now on, things get different for UEFI and Legacy BIOS

**How to identify UEFI or Legacy BIOS**
- Open Gpared again and select **view** on top bar.
- check **Device Information**
- You will see Device Information section. See Partition Table:

![Screenshot from 2021-06-03 07-29-43](https://user-images.githubusercontent.com/69226625/120575918-88151980-c43f-11eb-992c-0a54cf5f6057.png)


If it is **gpt** then see **For  UEFI**.

If it is **mbr** then see **For Legacy BIOS**.

## For UEFI

1. Copy these lines. Your configuration will be different than mine.

![Screenshot from 2021-06-03 07-55-18](https://user-images.githubusercontent.com/69226625/120577108-7896d000-c441-11eb-97b3-4a83bcca8159.png)

2. Create a new text file in Chrome OS folder and paste them.

Now It's time to say goodbye to linux. Restart your PC and log in to Windows.

## For Legacy BIOS/MBR

1. Close terminal and open Chrome OS folder using files app.

2. Create a new text file and paste following lines there

>img_part=**APPLE**
	img_path=/chromeos.img
	search --no-floppy --set=root --file $img_path
	loopback loop $img_path
	linux (loop,7)/kernel boot=local noresume noswap loglevel=7 disablevmx=off \
		cros_secure cros_debug options= loop.max_part=16 img_part=$img_part img_path=$img_path
	initrd (loop,7)/lib/firmware/amd-ucode.img (loop,7)/lib/firmware/intel-ucode.img (loop,7)/initramfs.img

3. Don't forget to replace APPLE with your path.

Now It's time to say goodbye to linux. Restart your PC and log in to Windows.  [while restarting take out the USB]

## Setup Grub2Win

1. Install and open grub2win.

2. It may asks you about EFI. Select YES only if you have UEFI.

3. Follow the steps 

4. After it is opened  click **manage boot menu**
 
![Screenshot 2021-06-03 111750](https://user-images.githubusercontent.com/69226625/120634556-034eed80-c489-11eb-8623-cea1d9f2a7b8.png)

5. Add a new entry.

![Screenshot 2021-06-03 111938](https://user-images.githubusercontent.com/69226625/120635867-90df0d00-c48a-11eb-929c-421db1eef759.png)


6. Now, select **custom code** and enter the name"Chrome OS".

7. Click on "edit custom code"

![Screenshot 2021-06-03 112233](https://user-images.githubusercontent.com/69226625/120635752-75740200-c48a-11eb-96dd-b91145ea56e6.png)


8. Go to Chrome OS folder and open the text file we have saved from linux and copy the code.

9. Come back to the notepad opened by grub2win and paste the code.

This one is my example
![Screenshot 2021-06-03 112432](https://user-images.githubusercontent.com/69226625/120635638-55444300-c48a-11eb-97c4-22f22f430915.png)


10. Save the file and exit notepad.



8. Now, Restart your PC. You should see Grub2win.

9. Select Chrome OS (with keyboard)(mouse doesn't work)

10. Get some Pepsi and show your swag with chrome os. 

![2021_05_31 2_26 PM Office Lens.jpg](https://user-images.githubusercontent.com/61715833/120168445-7869bb00-c21c-11eb-8c95-007795e65f91.jpg)

Thanks,
With love ❤️ Team brunch
#HappyChromeOSjourney