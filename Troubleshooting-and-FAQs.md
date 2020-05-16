# Welcome
This page of the wiki is where you can find answers to problems you may face when or while you setup Brunch
Regularly maintained by WindowsXP95

# Troubleshooting

To be added

# Frequently asked questions

**Q: Where can i get a Chrome OS recovery image from?**

A:You can grab one at this link:[CrOS Updates Server](https://cros-updates-serving.appspot.com/)

**Q: How do i enable native updates?**

A: First, enter crosh and then type "shell". From there enter the following code into the terminal: 
`sudo edit-grub-config` then press enter. You should see Gnu Nano on the top of the screen. Move your cursor then add:
`options=enable_updates`after `cros_debug` (remember to add a space of course). Last reboot and profit 👍 

**Q: How do i fix a login issue?**

A: Due to the way Chrome/Chromium OS operates with security, it needs TPM (Trusted Platform Module) in order to login. It's also what keeps Chrome OS safe. This is include in Brunch, however, it may not work for your computer. So what you need to do is shutdown your computer and enter the BIOS/UEFI setup utility (The Fn key may depend on the OEM to enter the setup utility. A quick Google search should help). Next, find the Security page and find the Enable TPM option and save. (Most computers and laptops made around 2008 and higher should have this option. If it doesn't, you may be out of luck).