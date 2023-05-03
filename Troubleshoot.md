If you want to get something to work, or just want to read this entire document, you come to the right place.
> If you want a full-detailed on OpenCore guide, refer to [OpenCore Post-install guide](https://dortania.github.io/OpenCore-Post-Install/)

### I can't sign in to iCloud and stuff!
This is because you're using my serial number, which is used and linked to my Apple ID. You need to change it to your own generated-serial number.

Prerequisites:
- [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS)
- [MountEFI](https://github.com/corpnewt/MountEFI)
- A backup of your EFI (which I already uploaded to y'all)

1. Mount your internal EFI drive or your EFI storage media using MountEFI
2. Open GenSMBIOS by opening GenSMBIOS.cmd, bat, etc.
> Depends on your OS, you might choose GenSMBIOS.bat if you're on Windows
3. Follow on-screen instructions and attach your config.plist into the prompt
4. Generate serial by typing the desired model of the SMBIOS (in this case, MacBookPro14,1)
5. Done! You have to restart to take effect.

### Where is my built-in graphics card, Wi-Fi, Bluetooth, ..??!
Depends on your machine specs, the only devices I have in my machine that works is the Intel UHD graphics, and nothing else. If you have any devices that works with macOS (hopefully), you can attach the kext by yourself!

Prerequisites:
- Your downloaded kexts
- Your EFI storage media
- Luck

1. Make sure to have your kext on hands
2. Mount your EFI storage media via MountEFI
3. Put your kext in to EFI/OC/Kexts
4. Done!

### How do I upgrade macOS?
It's easy, and risky. If the next version of macOS contains a bunch of kernel changes, it result in OpenCore unable to boot/start macOS properly if you upgrade to that specify update. **It is reccommended that you stay on the current version of macOS until I or the community tested the new version and hopefully push a update to enable the functionality to upgrade to newer macOS.** 
