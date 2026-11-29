# Optional Alioth recovery integration

The [standalone Alioth ROM build](https://github.com/PocoF3Releases/.github/blob/main/profile/README.md) uses stock Evolution X recovery. To build this optional recovery, start with the sources in that guide, select this repository's `cnb` branch at `bootable/recovery`, then apply this directory's patches from the Android checkout root.

```sh
python3 bootable/recovery/integration/apply-recovery-patches.py --check
python3 bootable/recovery/integration/apply-recovery-patches.py
python3 bootable/recovery/integration/apply-recovery-patches.py --check
```

The patches provide the shared build, device, and encrypted-storage support used by this recovery. They apply to the standard EvoX sources with the main Alioth repositories selected. The script checks patch hashes and Git state before applying authored commits locally. A successful final check reports zero pending patches. Recheck after syncing and keep these commits local to the recovery build.

**Advanced options** retains the bundled **Install Magisk v31.0** and **Install APatch 11224** entries. The installer sources and payloads are in `magisk/` and `apatch/` at the recovery repository root.

The migration was source-checked against the November 29 main source selection. The 27 former dependency fork trees were reproduced exactly from their sources and patches.
