# Touch recovery for POCO F3

The Synkaeon recovery for Android 17, with touch menus and access to your encrypted storage. It is made for the POCO F3 (alioth) and is **optional**: the normal ROM build uses the stock Synkaeon recovery.

[Integration steps](integration/README.md) · [ROM build guide](https://github.com/PocoF3Releases) · [Telegram](https://t.me/PocoF3_Updates) · [Technical notes](https://github.com/PocoF3Releases/Agents.md/blob/main/memory/evox-recovery.md) · [Security policy](SECURITY.md)

## What you can do with it

| You want to | Where in the menu |
| --- | --- |
| Install a ZIP from the phone, without a computer | **Apply update**, then choose the internal storage |
| Install a ZIP from a computer | **Apply update** > **Apply from ADB**, then `adb sideload file.zip` |
| Write a boot image, such as `boot.img` or `vendor_boot.img` | **Apply update**, then choose the `.img` file |
| Install root | **Advanced** > **Install Magisk v31.1** or **Install APatch 11307** |
| Use ADB in recovery | **Advanced** > **Enable ADB** |

## What is different here

- **Touch and scrolling.** Menus follow your finger pixel by pixel, and a touch counts only when the whole touch frame has arrived.
- **Higher refresh rate.** A device can ask for a panel mode, and recovery draws at that rate through DRM.
- **Unlock with your screen lock.** Type your PIN or password on the screen to open the internal storage. It is kept in memory only while the storage is opened.
- **Your data stays as it is.** Recovery mounts the storage read-only and uses the existing keys of the phone.
- **Checked packages.** The signature of a ZIP is verified first, and an unverified one needs your confirmation.
- **Checked images.** Recovery offers only partitions that fit the image, asks before it overwrites one, and reads the result back.
- **Magisk and APatch included.** Both are the unmodified official releases, and their checksums are verified before they run.
- **Safer slot menu.** Cancelling the choice keeps the active slot.

## Before you install root

- Only the current boot image is changed, and **no permanent backup is made**. Keep a copy of your own boot image.
- After an update or a slot change, restart recovery first.
- The manager app is not installed for you. Install the Magisk or APatch app after Android has started.

## Known limits

- A pattern lock cannot be entered. Only a PIN or a password works.
- Sparse, filesystem and logical partition images belong in fastboot: **Advanced** > **Enter fastboot**.
- Password unlock and rooting with the bundled Magisk have not been confirmed on a phone.

## Use it

Start with the sources from the [ROM build guide](https://github.com/PocoF3Releases). Then select this repository at `bootable/recovery`, from the top of the Android checkout:

```sh
git -C bootable/recovery fetch https://github.com/PocoF3Releases/android_bootable_recovery aosp-17
git -C bootable/recovery checkout FETCH_HEAD
```

Recovery also needs patches in other repositories, for example for encryption. A script checks and applies them: follow the **[integration steps](integration/README.md)** before you build.

## Where things are

| Folder | What it holds |
| --- | --- |
| [`integration/`](integration) | The patches for other repositories and the script that applies them |
| [`recovery_ui/`](recovery_ui), [`minui/`](minui) | Menus, touch, the PIN and password screen, drawing |
| [`install/`](install) | Installing packages and images |
| [`magisk/`](magisk), [`apatch/`](apatch) | The bundled installers with their licenses and sources |

For the general recovery documentation (tests, ADB problems, translated background texts), see the [AOSP README](https://android.googlesource.com/platform/bootable/recovery/+/refs/heads/main/README.md).

## Credits

Based on the [Synkaeon recovery](https://github.com/Synkaeon/bootable_recovery), which comes from LineageOS and the Android Open Source Project. Apache License 2.0, see [NOTICE](NOTICE).

[Magisk](https://github.com/topjohnwu/Magisk) and [APatch](https://github.com/bmax121/APatch) are GPL-3.0 projects. Their notices are in [magisk/NOTICE](magisk/NOTICE) and [apatch/NOTICE](apatch/NOTICE).
