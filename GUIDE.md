# Motorola Moto G73 5G (devonf) — MistOS Flashing Guide

## ⚠️ IMPORTANT: READ BEFORE FLASHING

The latest MistOS release for Motorola Moto G73 5G (`devonf`) includes an **Anti-Rollback (ARB) level bump** alongside the latest security patch.

**CLEAN FLASH IS MANDATORY FOR ALL USERS (NEW INSTALLATIONS AND UPGRADES).**

- **Dirty flashing is NOT supported.**
- **OTA and Local Update methods must NOT be used.**
- **Formatting Data is mandatory.**
- **Back up all important data before proceeding. A clean flash will erase your internal storage.**
- **Downgrading to firmware with a lower ARB level can permanently brick your device.**

---

## 1. Introduction

This guide explains how to clean-flash MistOS on the Motorola Moto G73 5G, codenamed `devonf`. Clean flashing is mandatory for all installations and upgrades.

Before proceeding, ensure that:

- Your device is Motorola Moto G73 5G (`devonf`).
- Your bootloader is already unlocked.
- You have a computer running Windows, Linux or macOS.
- Android SDK Platform Tools (`adb` and `fastboot`) are installed.
- You have downloaded the correct MistOS release package.
- You have checked the required firmware version.
- You have backed up all important data.

**This guide does not cover bootloader unlocking.**

## 2. Requirements

### Downloads

**Android SDK Platform Tools**

- [Windows](https://developer.android.com/tools/releases/platform-tools)
- [Linux](https://developer.android.com/tools/releases/platform-tools)
- [macOS](https://developer.android.com/tools/releases/platform-tools)

Windows users should install the appropriate Motorola USB drivers.

### Required files

- MistOS ROM package for `devonf`.
- MistOS initial installation package for `devonf` (required).

Verify that all downloaded packages are intended for `devonf`.

## 3. Preparing Your Device

1. Charge your device sufficiently.
2. Back up your internal storage.
3. Ensure the bootloader is unlocked.
4. Download the appropriate MistOS release.
5. Verify the firmware requirements.
6. Extract Platform Tools on your computer.
7. Open a terminal inside the Platform Tools directory.

**WARNING: The clean installation procedure will erase your user data.**

## 4. Clean Flashing MistOS

### Step 1: Enter Bootloader Mode

1. Power off your device.
2. Hold Power + Volume Down.
3. Release the buttons when Bootloader Mode appears.
4. Connect your device to your computer.

Verify the connection:

```bash
fastboot devices
```

Your device should appear in the output.

### Step 2: Enter FastbootD Mode

Execute:

```bash
fastboot reboot fastboot
```

Verify that the device has entered FastbootD:

```bash
fastboot getvar is-userspace
```

Expected output:

```text
is-userspace: yes
```

### Step 3: Flash Initial Installation Package

Flashing the MistOS initial installation package is required. Follow the package-specific instructions.

For a package specifically designed for Fastboot's update mechanism, the command may be:

```bash
fastboot --skip-reboot update mist_vanilla_initial_install.zip
```

or

```bash
fastboot --skip-reboot update mist_mini_initial_install.zip
```

Replace the filename with the actual package name.

**Do not execute this command with an ordinary ROM ZIP.**

If the release maintainer specifies a different installation method, follow that procedure instead.

### Step 4: Format Data

After completing the initial installation procedure:

```bash
fastboot reboot recovery
```

Once recovery starts:

1. Select Factory Reset.
2. Select Format Data.
3. Confirm the operation.
4. Wait for formatting to complete.
5. Return to the recovery main menu.

**FORMATTING DATA IS MANDATORY.**

### Step 5: Sideload MistOS

From recovery:

1. Select Apply Update.
2. Select Apply Update from ADB.
3. Connect your device to your computer.

Verify the sideload connection:

```bash
adb devices
```

Install MistOS(mini/vanilla whichever u flashed):

```bash
adb sideload MistOS_devonf-YYYYMMDD.zip
```

Replace the example filename with the actual downloaded ROM package.

Wait for the installation to complete successfully.

### Step 6: Reboot into System

After successful installation:

1. Return to the recovery main menu.
2. Select Reboot System.
3. Allow the device to complete its first boot.

The first boot may take several minutes.

Do not interrupt the boot process.

---

## 5. Firmware and Anti-Rollback Information

Motorola firmware anti-rollback protection is particularly important for `devonf`.

The latest MistOS release introduces an ARB level bump alongside the latest security patch.

Before flashing:

- Verify that the installed firmware meets the minimum requirements of the ROM.
- Ensure that the firmware is compatible with the new ARB level.
- Do not downgrade to firmware with a lower anti-rollback revision.
- Do not mix firmware partitions from incompatible stock releases.
- Follow the device maintainer's firmware instructions.

**IMPORTANT: Once the device has been updated to the newer ARB level, attempting to downgrade to incompatible lower-ARB firmware can permanently brick the device.**

Always refer to the corresponding MistOS release notes for firmware requirements.

---

## 6. Troubleshooting

### Device not detected

Check Fastboot:

```bash
fastboot devices
```

Check ADB:

```bash
adb devices
```

If the device is not detected:

- Try another USB cable.
- Try another USB port.
- Reinstall Motorola USB drivers on Windows.
- Verify that the device is in the correct mode.

### FastbootD not detected

Check the current mode:

```bash
fastboot getvar is-userspace
```

If the result is `no`, enter FastbootD:

```bash
fastboot reboot fastboot
```

### Sideload installation failure

- Verify that the correct ROM package was downloaded.
- Check recovery compatibility.
- Verify the device codename.
- Check package integrity.
- Review recovery installation logs.

### Bootloop after installation

- Allow sufficient time for the initial boot.
- Verify firmware compatibility.
- Verify that the correct installation procedure was followed.
- Collect recovery and kernel logs for further investigation.

---

## 7. Important Installation Notes

| Item | Requirement |
|---|---|
| Device | Motorola Moto G73 5G |
| Codename | `devonf` |
| ROM | MistOS |
| Bootloader | Must already be unlocked |
| Clean flash | Mandatory for all installations and upgrades |
| Dirty flash | Not supported |
| OTA / Local Update | Not supported |
| Data formatting | Mandatory |
| Firmware | Must meet release requirements |
| ARB downgrade | Not supported |

---

**CLEAN FLASH IS MANDATORY FOR ALL USERS. DO NOT ATTEMPT A DIRTY FLASH OR USE OTA / LOCAL UPDATE METHODS.**