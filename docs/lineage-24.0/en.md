# Installation guide

> [!WARNING]
> You will lose all your data. **Back up your data before flashing.**

## Requirements
* Unlocked bootloader
* PC

## Flashing

1. Flash [this](https://github.com/NightlyLI6/releases/releases/tag/fox_r12.0_1_knukima) OrangeFox:

   ```sh
   fastboot flash vendor_boot --slot=all recovery.img
   fastboot reboot recovery
   ```

2. Select **Menu → ADB & Sideload**.

3. Sideload the ZIP:

   ```sh
   adb sideload <filename.zip>
   ```

4. Format data via Yes

5. If you want to install additional packages (GApps, kernel), reboot into recovery first to change boot slot!

6. Done.
