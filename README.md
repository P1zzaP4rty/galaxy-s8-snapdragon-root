# Rooting a Galaxy S8 Snapdragon (SM-G9500 / dreamqltechn) on Android 9

Field notes from a successful, verified root of an SM-G9500 on stock Pie `G9500ZHU6DZE1`
(CSC TGY, bootloader `RP SWREV` 6), done November 2026. Everything here was executed on real
hardware and checked on the device afterwards — nothing is copied from a guide that was never run.

The day-one goal was a server phone: a real battery charge cap, `chroot` instead of proot, and
persistent wireless adb.

> **Read the two things nobody puts at the top:** the kernel and Magisk must be flashed **together**,
> and getting **into** TWRP is the step that fails, not flashing it. Both cost a bootloop and a
> re-flash respectively if you find out the hard way.

---

## Scope

| | |
|---|---|
| Works for | SM-G9500 (China/HK Snapdragon S8) **with the bootloader unlock already released** — download mode shows `CROM SERVICE: OFF` |
| Firmware | Android 9 Pie, `RP SWREV` 6 (U6). The procedure was verified on `G9500ZHU6DZE1` |
| Not verified | Exynos S8 (G950/G950F — completely different), US carrier models (bootloader unlock generally unavailable), S8+ G9550 (same family, *probably* identical, but untested here) |
| Cost | Knox fuse burns permanently **on that phone** (Samsung Pay / Pass / Secure Folder die there; the Samsung *account* is fine). All data is wiped |

### Things that are true about this exact model, and will waste your time if you assume otherwise

- `ro.treble.enabled=false` and there is **no vendor partition**. `/vendor` is a symlink to
  `/system/vendor`. Any guide telling you to flash `vendor.img` or patch a vendor *block device*
  is talking about a different phone.
- `/system/vendor/etc/fstab.qcom` is the file Android actually mounts from — verified:
  `init.target.rc` runs `mount_all /vendor/etc/fstab.qcom`, and there is no `fstab` in the rootfs.
- `ro.boot.warranty_bit`, `flash.locked`, `oem_unlock_allowed` — on a CROM unit the last two are
  meaningless. **There is no "OEM unlocking" toggle in Developer options.** CROM Service replaces it.
  Download mode's `CROM SERVICE` line is the only real gate.
- Knox Guard / RMM "Prenormal" warnings are Exynos and US-carrier firmware. A TGY unit has no
  `kg.`, `rmm` or `vault` properties at all (`getprop | grep -iE 'kg\.|rmm|vault'` → empty).

---

## Prerequisites

1. **Bootloader unlock released.** Download mode shows `CROM SERVICE: OFF`. If it says `ON`, stop —
   nothing here will flash.
2. **A cable that doesn't drop.** Test it before you start: push a 200 MB file over adb three times
   and compare checksums. A drop mid-write is the most avoidable way to get stuck.
3. **All accounts removed, before you wipe.** A Google account arms FRP; a **Samsung account arms
   Reactivation Lock**, which will ask for credentials at the setup wizard *after* the wipe.
   Settings → Accounts → remove them all; also turn off Find My Mobile → Remote controls.
4. **A microSD card.** Format Data erases internal storage, so every zip you need later must already
   be on the card.
5. **Time and a charged battery.** ~40 minutes, of which most is waiting.

### Files

| File | Notes |
|---|---|
| `twrp-3.4.0-0-dreamqlte.img.tar` | official `dreamqlte` TWRP for the Snapdragon family — it **does** cover G9500. Hash used: `e67578ef44ee3b6f83ede3988a04961c7bdf551588f5ccb8cded0a8d16e10305`. It contains **no** `multidisabler` binary (checked by unpacking the ramdisk) |
| afaneh92's Snapdragon kernel, reposted by jrkruse as `dreamqlte_kernel.zip` | ~15.6 MB, AnyKernel3 (`block=/dev/block/bootdevice/by-name/boot`, `do.systemless=1`). It replaces the zImage and repacks **your** stock ramdisk. Hash used: `4e1f4208e5337085d9aec6389f35254e989d2faaed4a63310cc955a41f1509fe` |
| `Magisk-v23.0.apk` | renamed to `.zip` for TWRP. v23.0 (or 25.2) — **v26+ bootloops on these 4.4 kernels** |
| Stock firmware for your build | The way back. Any build with the **same or higher** `RP SWREV`; a lower one hard-bricks on anti-rollback |
| Stock `boot.img` from the AP tar | The escape hatch if a kernel experiment loops |

A flasher: [Brokkr](https://github.com/Gabriel2392/brokkr-flash) (open source) is what was used.
Set **Options → Post-Action → No Reboot** so the phone stays in download mode after flashing.

---

## Procedure

### 0. Prepare

- Remove Google and Samsung accounts; disable Remote controls.
- Copy the kernel zip, `Magisk-v23.0.zip` and `Magisk-v23.0.apk` to the microSD.
- Optionally extract the stock `boot.img` from the firmware's AP tar (it is `boot.img.lz4`; decompress
  with `lz4`) and keep it on the PC.

### 1. Flash TWRP

Enter download mode: power off, hold **Vol-Down + Bixby + Power** to the cyan warning, press **Vol-Up**.
Load the TWRP `.tar` into the **AP** slot and flash. It takes about a second.

### 2. Get into TWRP — this is the hard part

Auto-reboot is off, so the phone sits in download mode. **Holding Vol-Up + Bixby + Power from download
mode does nothing** — Vol-Up is precisely the key that *keeps* you in download mode.

The method that works:

1. Hold **Power + Bixby + Vol-Down** for ~7 seconds, until the screen goes dark. (This is the
   documented download-mode reset: Vol-Down + Power.)
2. **Keep Power and Bixby held** and slide your finger from Vol-Down to **Vol-Up**.
3. Keep all three held through the logo until the TWRP splash appears.

Keeping Power + Bixby down the whole time means the recovery combo is already held when the bootloader
reads it — no split-second timing.

**If you miss it, do not shrug:** booting Android once while TWRP is installed lets
`/system/bin/install-recovery.sh` patch stock recovery back over it (see step 4), and you get to flash
again. One attempt per flash.

### 3. Back up the radio stuff first

In TWRP with adb connected (or the TWRP terminal):

```sh
mkdir -p /external_sd/twrp-backup
for p in efs modemst1 modemst2 fsc fsg boot; do
  dd if=/dev/block/bootdevice/by-name/$p of=/external_sd/twrp-backup/$p.img bs=1M
done
md5sum /external_sd/twrp-backup/*.img
```

On Snapdragon, IMEI and radio calibration live in `modemst*`/`fsg`, not just `/efs`. TWRP's own EFS
backup does include them (its `recovery.fstab` declares them `subpartitionof=/efs` with `backup=1`),
but raw images are easy to reason about and restore.

### 4. Disarm the stock-recovery restore

This phone carries `/system/recovery-from-boot.p` (~10 MB) and AOSP's `flash_recovery` service really
does consume it — `getprop | grep init.svc.*recov` returns `[init.svc.flash_recovery]: [stopped]`.
Format Data does not touch `/system`, so the blob survives and the first Android boot puts stock
recovery back.

```sh
mount /system
mv /system/recovery-from-boot.p    /system/recovery-from-boot.p.bak
mv /system/bin/install-recovery.sh /system/bin/install-recovery.sh.bak
```

### 5. Stop it re-encrypting

The enforced fstab is `/system/vendor/etc/fstab.qcom` and its `/data` line carries
`forceencrypt=footer`. Rewrite it **in place** — `sed -i` unlinks the file and drops its SELinux label
(`u:object_r:vendor_configs_file:s0`), which can stop init reading it:

```sh
cd /system/vendor/etc
ls -Zi fstab.qcom                      # note the inode
sed 's/forceencrypt=footer/encryptable=footer/' fstab.qcom > /tmp/f
cat /tmp/f > fstab.qcom
rm /tmp/f
ls -Zi fstab.qcom && grep -c forceencrypt fstab.qcom    # same inode, count must be 0
```

dm-verity is *not* the problem here: the `/system` line carrying `verify` is commented out and
`ro.boot.veritymode` is unset. Do not go hunting for a vbmeta step.

### 6. Format Data

**Wipe → Format Data → type `yes`.** A wipe is not a format; this is what destroys the old encryption
key. This has to be tapped in the TWRP UI — TWRP has no `input` binary to script it.

### 7. Reboot to recovery, then flash kernel **and** Magisk

Reboot → Recovery (or `twrp reboot recovery` over adb). Then:

```sh
twrp install /external_sd/dreamqlte_kernel.zip
twrp install /external_sd/Magisk-v23.0.zip
```

**Both, in this session.** See the next section for why.

### 8. Reboot and verify

First boot takes minutes. Then confirm root:

```sh
adb shell su -c id        # uid=0(root) ... context=u:r:magisk:s0
adb shell getprop ro.crypto.state            # unencrypted
adb shell grep -c forceencrypt /vendor/etc/fstab.qcom    # 0
```

Note: Format Data wipes the USB-debugging setting and the adb keys, so re-enable Developer options →
USB debugging on the phone before expecting adb.

---

## Why kernel + Magisk must go together

The kernel alone **bootloops**: Samsung logo, screen cycles, forever. Nothing in its own installer
warns about this. Magisk's installer is what completes it, and its log states the reason plainly:

```
- Unpacking boot image
- Checking ramdisk status
- Patching ramdisk
- Patch fstab in kernel_dtb        <-- there is a THIRD fstab, inside the kernel dtb
- Repacking boot image
- Flashing new boot image
```

So on this device there are three places the encryption/verity flags live: the boot ramdisk, the
kernel **dtb**, and `/system/vendor/etc/fstab.qcom`. Editing only the system copy is correct but not
sufficient; Magisk handles the dtb one.

---

## Things that are deliberately *not* done here

- **ianmacd's `multidisabler` zip.** It targets the Treble-era S9/S10/Note family and mounts a
  `/vendor` *block device* this phone does not have. The official TWRP image also ships no
  `multidisabler` binary, so the "TWRP → Advanced → Terminal → `multidisabler`" step in older guides
  cannot work on this build. The one line you actually need is the `sed` in step 5.
- **"Remove FRP/Encryption/Knox" all-in-one zips.** Unzip one before believing it: the popular
  `Remove_FRP_Encryption_Knox_S8_S8Plus_V2.zip` runs
  `dd if=/dev/zero of=/dev/block/sda12` — it **zeroes the `persistent` partition** to kill FRP — and
  drops in a 2018-era `libsecure_storage.so`. That is a lot of destructive change to solve a problem
  one `sed` solves.
- **Any freshly downloaded "Odin 3.13.1"**. The version is not the risk; an unverifiable binary from a
  random mirror is.

---

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| Samsung logo, screen cycling, never boots | kernel flashed without Magisk | back into TWRP, flash Magisk (step 7) |
| Boots to stock Android Recovery instead of TWRP | Android booted once after the flash; `recovery-from-boot.p` restored stock recovery | re-flash TWRP, and get into TWRP this time (step 2). Then do step 4 |
| Holding Vol-Up + Bixby + Power in download mode does nothing | Vol-Up keeps you *in* download mode | reset with Vol-Down + Power, then slide to Vol-Up without releasing Power/Bixby |
| `adb` shows nothing after Format Data | the wipe cleared the USB-debugging setting | re-enable Developer options → USB debugging |
| `adb` says `unauthorized` | adb keys were wiped too | accept the RSA prompt on the device, or `adb kill-server` and retry |
| `su` hangs with no output | Magisk is showing the Superuser prompt on screen | tap Grant |
| Setup wizard demands a Google/Samsung password | accounts were still signed in when the wipe happened | sign in with the old credentials — this is FRP/Reactivation Lock, and the reason for step 0 |

---

## Credits

None of this is original research; it is a verified assembly of other people's work.

- **[afaneh92](https://xdaforums.com/t/recovery-unofficial-twrp-for-galaxy-s8-snapdragon.4618467/)** —
  kernel and TWRP builds for the Snapdragon 8 series.
- **jrkruse** — reposted the kernel zips and documented the `Format Data, not wipe` requirement.
- **Team Win Recovery Project**, **osm0sis** (AnyKernel3), **topjohnwu** (Magisk).
- **[Brokkr](https://github.com/Gabriel2392/brokkr-flash)** — open-source Odin replacement, and
  **[Bifrost](https://github.com/zacharee/Bifrost)** — FUS firmware client.

Verified command output from the run is in [`VERIFICATION.md`](VERIFICATION.md).
