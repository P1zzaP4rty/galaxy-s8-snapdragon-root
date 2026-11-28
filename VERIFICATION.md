# Verification log

Outputs actually read off the device during the root of an SM-G9500 (Nov 2026), kept so a reader can
tell measured facts from folklore. Serial numbers and file-system paths personal to the operator are
omitted.

## Device identity, before anything was flashed

```
$ getprop ro.product.device          dreamqltechn
$ getprop ro.boot.bootloader         G9500ZHU6DZE1        (RP SWREV 6 / U6)
$ getprop ro.boot.warranty_bit       0                    (Knox intact)
$ getprop ro.treble.enabled          false
$ command -v su                      (nothing — not rooted)
```

Download mode showed `CROM SERVICE: OFF`.

## Not Treble, no vendor partition

```
$ ls -ld /vendor /system/vendor
drwxr-xr-x  /system/vendor
lrwxrwxrwx  /vendor -> /system/vendor

$ ls /dev/block/bootdevice/by-name/ | grep -i vendor
(nothing)

$ ls /dev/block/bootdevice/by-name/ | grep -iE "efs|modemst|fsg|fsc|boot"
boot
efs
fsc
fsg
modemst1
modemst2
```

## Which fstab init actually uses

```
$ grep -rnE "mount_all" /vendor/etc/init/ /vendor/etc/init/hw/
/vendor/etc/init/hw/init.target.rc:49:    mount_all /vendor/etc/fstab.qcom

$ ls /fstab*
ls: /fstab*: No such file or directory
```

`/vendor/etc/fstab.qcom`, active lines (the `/system` line carrying `verify` is commented out):

```
/dev/block/bootdevice/by-name/userdata  /data   ext4 ...  wait,check,forceencrypt=footer,quota
/dev/block/bootdevice/by-name/cache     /cache  ext4 ...  wait,check
```

```
$ getprop ro.boot.veritymode         (empty)
$ getprop ro.boot.verifiedbootstate  green
$ getprop ro.crypto.state            encrypted      (before)
```

## The stock-recovery restore is armed

```
$ ls -l /system/recovery-from-boot.p
-rw-r--r-- 10571980 u:object_r:system_file:s0 /system/recovery-from-boot.p

$ getprop | grep -iE "init.svc.*recov"
[init.svc.flash_recovery]: [stopped]
```

`stopped` is the state of a oneshot service that has already run — i.e. the restore path exists and is
wired into init. It fired on the first Android boot after TWRP was flashed and put stock recovery back.

## Accounts present before the wipe (why FRP mattered)

```
$ dumpsys account | grep "Account {name"
Account {name=<google>, type=com.google}          x3
Account {name=<google>, type=com.osp.app.signin}  <- Samsung account: arms Reactivation Lock
```

All removed before flashing. After the wipe the setup wizard prompted for nothing.

## TWRP image contents

```
$ tar tf twrp-3.4.0-0-dreamqlte.img.tar
recovery.img

$ python -c "..."   # parse ANDROID! header, gunzip the ramdisk, walk the cpio
entries: 466
names containing 'multi': []
b'multidisabler' in ramdisk: False
```

Official `dreamqlte` TWRP ships no `multidisabler` binary, so the terminal step in older guides cannot
work with it.

## Kernel zip contents

```
$ unzip -l dreamqlte_kernel.zip
anykernel.sh, tools/magiskboot, tools/ak3-core.sh, tools/busybox, patch/, ramdisk/, modules/, ...

$ grep -vE "^\s*#|^\s*$" anykernel.sh
kernel.string=dreamqlte kernel by afaneh92 @ xda-developers
do.devicecheck=1
do.modules=0
do.systemless=1
device.name1=dreamqlte
block=/dev/block/bootdevice/by-name/boot;
ramdisk_compression=auto;
patch_vbmeta_flag=auto;
```

`patch/` and `ramdisk/` were empty: it swaps in the zImage and repacks the stock ramdisk. It patches no
fstab of its own.

## Firmware

```
$ unzip -l <decrypted zip>
BL_G9500ZHS6DUD1_..._MULTI_CERT.tar.md5              32 MB
AP_G9500ZHS6DUD1_..._meta_OS9.tar.md5              4.03 GB
CP_G9500ZHS6DUD1_CP18869456_..._MULTI_CERT.tar.md5    54 MB
HOME_CSC_ZZH_G9500ZZH6DUD1_...tar.md5                73 MB
CSC_ZZH_G9500ZZH6DUD1_...tar.md5                     73 MB

$ tar tf AP_*.tar.md5
boot.img.lz4
recovery.img.lz4
system.img.ext4.lz4
persist.img.ext4.lz4
userdata.img.ext4.lz4
meta-data/

$ tar tf CSC_ZZH_*.tar.md5
DREAMQLTE_CHN_OPEN.pit          <- matches this device family
cache.img.ext4.lz4
```

No `vendor.img`, consistent with the non-Treble check above.

## The flash

```
<ID:0> Odin
<ID:0> Loke                    <- this is the old-model protocol path
<ID:0> Get PIT for mapping
<ID:0> Verifying PIT mapping
<ID:0> recovery.img
<ID:0> No Reboot               <- Post-Action must be set to No Reboot
<ID:0> 1 threads succeeded, 0 failed.
```

## Kernel alone bootloops; Magisk completes it

Boot after the kernel flash: Samsung logo with `Set Warranty Bit : Kernel`, screen cycling, no USB
enumeration, `boot_completed` never set. After flashing Magisk 23.0 in TWRP:

```
***********************
 Magisk 23.0 Installer
***********************
- Target image: /dev/block/sda17
- Unpacking boot image
- Checking ramdisk status
- Stock boot image detected
- Patching ramdisk
- Patch fstab in kernel_dtb
- Repacking boot image
- Flashing new boot image
- Done
```

The phone booted to Android immediately after.

## Final state

```
$ adb shell su -c id
uid=0(root) gid=0(root) groups=0(root) context=u:r:magisk:s0

$ adb shell getprop ro.crypto.state
unencrypted

$ adb shell grep -o "encryptable=footer" /vendor/etc/fstab.qcom
encryptable=footer
$ adb shell grep -c forceencrypt /vendor/etc/fstab.qcom
0

$ adb shell ls /sys/class/power_supply/battery/ | grep -i slate
batt_slate_mode
$ adb shell su -c "echo 1 > /sys/class/power_supply/battery/batt_slate_mode; \
                   cat /sys/class/power_supply/battery/batt_slate_mode"
1

$ adb shell getprop ro.boot.warranty_bit
1
$ adb shell getprop ro.boot.verifiedbootstate
orange
```

Wireless adb was then started and confirmed over the LAN (`adb tcpip 5555`,
`adb connect <phone-ip>:5555` → `device`). It does not survive a reboot without a boot script.
