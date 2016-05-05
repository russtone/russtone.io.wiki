# Get root

## Unlock bootloader
```
  adb devices
  adb reboot bootloader
  fastboot oem unlock
```

## Installing Custom Recovery
```
  adb devices
  adb reboot bootloader
  fastboot flash recovery <path-to-recovery-file>
  fastboot reboot
```

## Root Via Flashing SuperSU
1. Transfer SuperSU file to your device
2. Reboot to bootloader (TWRP)
3. In TWRP menu press install and select SuperSU file
4. Wipe Cache and Dalvik
5. Reboot... Profit!