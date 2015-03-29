## Welcome to a fork of the Asus-Q501LA-Hackintosh wiki!

This was forked from the original repository at
[ASUS-Q501LA-Hackintosh](https://github.com/RanbirAulakh/Asus-Q501LA-Hackintosh)
which provided a painless way to install Yosemite 10.10.0 or 10.10.1 on ASUS Q501LA series laptop. But there were a couple of minor issues with graphics and the 10.10.2 update or install was broken with serious graphic issues including no QE/CI (no transparency and graphic acceleration making everything sluggish).

This update has been tested with OS X 10.10.2 running on
[ASUS Q501LA-BSI5T19](https://www.google.com/shopping/product/7652834629777185967)
which is the next generation from the one tested in the original repository but is almost identical except for more memory and an Intel wireless card which will not work with OS X and so has to be replaced or a USB WiFi adapter has to be used. So, it should work on the earlier one as well.

## Issues
This laptop series contains the Intel I5-4200U mobile CPU with HD4400 on board graphics. The support for this graphics is being slowly dropped in Yosemite. 10.10.1 and earlier was aware of the platform id of this chip and could load the correct Apple graphics drivers but 10.10.2 has no awareness of this platform and so only loaded a generic Vesa driver with no graphic acceleration or transparency effects.

Even in 10.10.1, the support was partially dropped in certain applications which became evident only in specific heavy uses (for example, load a very large graphic file in Preview and rotate it. It will either crash or show blocks of gray on the screen). Some applications obtained the PCI id of the graphics and could not handle this particular platform.

This issue with HD4000/HD4400/HD4600 was solved by others either by patching the Apple graphics drivers or with a clever trick to fake the PCI Id as well. This is well documented by its author **the-darkvoid** and supported by **Rehabman** at
[[Fix] Intel HD4200/HD4400/HD4600 Mobile on Yosemite](http://www.tonymacx86.com/yosemite-laptop-support/145427-fix-intel-hd4200-hd4400-hd4600-mobile-yosemite.html)

However, applying the above solution to the files provided in the original repository did not work. This was because the actual platform id of HD4400 graphics 0x0a2e0008 was embedded in the patched SSDT and so the clover injection of the platform id 0x0a260006 needed to use the Apple HD5000 drivers in Yosemite as described in the above link did not work.

I have updated this SSDT (ssdt5.dsl in source compiled to SSDT-5.aml that replaces SSDT-1.aml in the original repository) to use the fake id. With this change, the only side effect was a distorted top menu bar in Yosemite which was fixed with a 9MB Cursor patch as described in the above link for using FakePCIID. This has been included in the config.plist for Clover in this fork.

I have included the FakePCIID kexts as well and the latest [Elan and FocalTech Smart Touchpad v4.2](http://forum.osxlatitude.com/index.php?/topic/1948-elan-and-focaltech-smart-touchpad-driver-mac-os-x/) with some configuration changes to make it less jumpy for this high resolution display. See the above link for information on how to customize it for your own preferences. This driver also includes the keyboard driver to map function keys, etc.

## To upgrade from working 10.10.0 or 10.10.1 to 10.10.2
Only if you were using the files from the original repository that worked for the earlier OS X 10.10 Versions
### Before update:

All of the following required files are in EFI.zip

1. Install the two FakePCIID kexts (required) and the latest touchpad driver (optional) directly into /S/L/E using kext utility.
2. Copy the config.plist into the existing Clover EFI folder in the EFI partition to replace the current config.plist there.
3. Copy SSDT-5.aml to the Clover ACPI patched folder on the EFI partition and delete the SSDT-1.aml from the previous installation
4. Reboot still with 10.10.0 or 10.10.1. Everything should work and About this Mac should show Intel HD 4400 1536 MB as the Graphics. There should be no graphics glitches after login (there will still be some minor graphics glitches during boot) and both transparency and graphics acceleration should work (cursor movement will be very sluggish without it)

### Update to 10.10.2 using the update installer from App Store

### After update

1. The graphics should work correctly as before the update
2. Install AppleHDA.kext from this repository using kext utility as the 10.10.2 update will install a new native one and the audio patches will be lost
3. Enable the Audio patching in config.plist copied above by removing the disabled: string before the names of the Apple drivers in each of the appropriately commented audio kext patching sections.
4. Reboot to get audio enabled with internal speakers as well as via HDMI

## For a first-time install of Yosemite 10.10.2
Use the excellent instructions from the [original repository](https://github.com/RanbirAulakh/Asus-Q501LA-Hackintosh/wiki) but use the files from EFI.zip in this fork with the following additional steps

In addition to the kexts mentioned there to be installed using kext utility, also install the two FakePCIID kexts included here as well as the slightly differently named Smart touchpad kext (and remove them from the Clover Others kexts folder in the EFI partition since they are already installed in /S/L/E)

After installation, 

1. Enable the Audio patching in config.plist copied above by removing the disabled: string before the names of the Apple drivers in each of the appropriately commented audio kext patching sections.
2. Reboot to get audio enabled with internal speakers as well as via HDMI

You can also enable the patches in config.plist to remove boot time glitches (check label in the comments for each patch). These don't completely remove it but reduces it somewhat.

Enjoy!