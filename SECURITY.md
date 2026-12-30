# Security policy

Optional touch recovery for the POCO F3. It can open encrypted storage, install packages and images, and install the bundled Magisk or APatch.

The [threat model](docs/security/threat-model.md) describes assets, entry points and trust boundaries. This file says how to judge a finding.

## Report a vulnerability

Use [private vulnerability reporting](https://github.com/PocoF3Releases/android_bootable_recovery/security/advisories/new). Do not open a public issue or pull request for it.

Send the commit ID, the affected file and function, who can reach it, what happens, and how to reproduce it. A crash log or a small test program helps. Leave out serial numbers, accounts and personal data. This is a volunteer project without a bounty and without fixed response times.

Supported: the newest commit of the default branch and the newest public ROM built from it.

## Security invariants

Report any code that breaks one of these rules.

- The PIN or password is kept in memory only while the storage is opened. It is never logged or written to disk.
- Recovery mounts user storage read-only and uses the existing keys. It never enrolls, changes or deletes keys or credentials.
- The signature of a package is checked first. An unsigned or changed package needs a clear confirmation by the user.
- An image is written only to a partition that fits it, after confirmation, and is read back and compared.
- The bundled Magisk and APatch files are the official releases and are checked by checksum before they run.
- ADB is off until the user turns it on in the menu.

## Reportable findings

- A way to read user data or keys without the PIN or password.
- Installing or writing something without the confirmation, or after a failed check.
- Memory errors when reading packages, images, touch data or file names.
- Secrets in logs or on disk.

A finding needs a concrete path: the attacker, the entry point, the missing check and the effect. Name the assumption if something could not be verified.

## Severity context

| Severity | Effect |
| --- | --- |
| High | User data is readable without the credential, or code runs from a package before the signature check |
| Medium | A crafted file or USB device crashes or controls recovery |
| Low | Needs a confirmation by the user, or only the display is wrong |

## Out of scope and accepted risks

- The bootloader is unlocked: somebody with the phone in hand can start another recovery. Data stays protected only by the encryption and the credential.
- After the user turns on ADB in the menu, it accepts any connected PC.
- A pattern lock cannot be entered.
- Bugs in Magisk or APatch themselves: report them there.
