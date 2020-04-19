# Update both Chrome OS and the Brunch framework

### It is currently recommended to only update Chrome OS when the matching version of the Brunch framework has been released.

1. Download the new Chrome OS recovery image version and extract it.
2. Download the Brunch release corresponding to the Chrome OS recovery version (from the GitHub release section).
3. Open the Chrome OS shell (CTRL+ALT+T and enter `shell` at the invite)
4. Update the framework:
```
sudo chromeos-update -r < path to the ChromeOS recovery image > -f < path to the Brunch release archive >
```
5. Restart Chrome  OS

# Update only the Brunch framework (if you have enabled native Chrome OS updates)

### If you chose to use the "enable_updates" option and have updated to a new Chrome  OS release, you might want to update the brunch framework to match your current Chrome OS version.

1. Download the Brunch release corresponding to your Chrome OS version (from the GitHub release section).
2. Open the Chrome OS shell (CTRL+ALT+T and enter `shell` at the invite)
3. Update the framework:
```
sudo chromeos-update -f < path to the Brunch release archive >
```
4. Restart Chrome OS