# Threat model: touch recovery

## System

A small Linux system in the boot images. It runs as root, with SELinux enforcing, before Android starts.

## Assets

- User data and the keys that open it
- The boot and system partitions
- The user's PIN or password

## Attackers and what they control

- Somebody with the phone: menus, SD-like storage content, USB
- The author of a package or image that the user installs
- A connected PC, once ADB or sideload is on

## Trust boundaries

1. Package or image to the installer
2. User input to the key service and Gatekeeper
3. PC to ADB and sideload
4. Recovery to the partitions

## Entry points and risky parts

| Part | Path |
| --- | --- |
| Packages and images | `install/` |
| PIN and password screen, menus, touch | `recovery_ui/`, `minui/` |
| Root installers | `magisk/`, `apatch/` |
| Changes to `vold`, Keystore2 and the policy | `integration/patches/` |

## Assumptions that the code cannot show

- The integration patches must be applied to the ROM tree. Without them, the storage cannot be opened.
- The closed key and Gatekeeper services come from the vendor partition.
