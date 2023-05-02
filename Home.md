# The Wiki for gists

This wiki will guide you how to install, update, and troubleshoot if something goes wrong.
Keep note that this guide may or may not different from your experience. It is recommended that you need to do some research before this.

# How to install?

### You need:
- USB or some sort of storage media (no capacity limit)
- Network (Wi-Fi or Ethernet)
- The latest EFI from this repository
- Your Dell Latitude 3580 laptop

1. First, to perform a successful install, you need to turn off or suspend BitLocker (if you have Windows installed) and wipe your internal storage just for in case your drive refuses to boot to OpenCore
> This can be done by typing "Manage BitLocker" from the search bar and turn off BitLocker or suspend BitLocker (administrator privileges is required)

>To wipe your drive, go to BIOS and extend the Maintenace tab and select the Data Wipe area. Follow on-screen instructions and move on.

> P/S: Usually suspend BitLocker is already enough if you don't want to waste your time and you need to wipe your drive. 

2. Second, extract the compressed file of the EFI and put it on the root directory of your storage media
> Format your drive as FAT32, or Large FAT32 if you're using a storage media above 32GB.

> Don't forget to make the com.apple.recovery.boot folder, not sure how? [How to create com.apple.recovery.boot folder](https://dortania.github.io/OpenCore-Install-Guide/installer-guide/)

3. Boot into your EFI storage media.
> Smash the F11 key or F2 if you need to tweak sth else

> Also to turn off Secure Boot, Fastboot, TPM, and Auto OS Recovery threshold in BIOS too

4. Once you booted into the OpenCore GUI Picker, select EFI (dmg) option. Let it boot.

5. Once you in the macOS Recovery screen, go to Disk Utility and show all your drives by hold Windows + 2, and then select your internal storage media you want to install to. Select that drive and format to APFS or macOS Journaled 
> If you want to optimize your SSD, choose APFS. If not for compatibility, choose Journaled instead.

6. After that, close the Disk Utility window, and click on Install macOS XX to begin your installation process.
> XX here is Catalina, Big Sur, Monterey, etc.

7. Read the terms (maybe not) and choose the drive you want to install
> INTERNET IS REQUIRED!!

8. let it download

9. When it's rebooting, unplug your EFI drive, and let it prepare for the OS to initialize
> Takes 20 minutes if you're on SSD

10. Done!

# Troubleshoot
wait
 







