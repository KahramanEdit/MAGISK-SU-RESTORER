<div align="center">

# 🛡️ SuGuard — Automatic Superuser Backup & KSU WebUI Restore

**Magisk / KernelSU / APatch module that backs up `magisk.db` superuser grants every 12 hours, isolates sudden drops, and restores everything in one tap via KSU WebUI.**

[![Type](https://img.shields.io/badge/Type-Magisk%20%2F%20KSU%20Module-orange?style=for-the-badge)](#)
[![Schedule](https://img.shields.io/badge/Backup-Every%2012h-3DDC84?style=for-the-badge)](#)
[![Protection](https://img.shields.io/badge/Drop%20Guard--4%20Apps-1428A0?style=for-the-badge)](#)
[![Author](https://img.shields.io/badge/By-Clenix%20%2F%20Kahraman-111827?style=for-the-badge)](https://github.com/KahramanEdit)

</div>

> **⚠️ Notice:** Unofficial / community project. Not endorsed by Magisk, KernelSU or APatch.

---

## 📌 Overview
After a bad flash or database reset, Magisk's superuser (`policy=2`) list can be wiped completely. SuGuard runs a lightweight background service that snapshots every granted app alongside its package name every **12 hours**, guards against accidental overwrites when app counts drop suddenly, and lets you restore your last trusted list from **KSU WebUI** with a single tap (`"Son Güvenilir Listeyi Geri Yükle"`).

## 🎯 Why This Exists
* **Lost superuser grants:** Restoring after a bad flash can wipe `/data/adb/magisk.db`, forcing you to re-grant every root app one by one.
* **No self-wiping backups:** A naive cron job would overwrite a good 15-app backup with an empty or broken 10-app list.
* **Package-aware & reversible:** Saves both SQLite rows and package names, re-mapping UIDs from `/data/system/packages.list` during restore.

## ⚙️ How It Works
### Drop Protection Rule (`common/backup.sh`)
Before updating the trusted baseline, the module compares the live `policy=2` count against the last normal snapshot:

| Scenario (Example: 15 trusted apps) | Count | Result |
|---|---|---|
| Normal change (< 4 missing) | 12–15+ | Saved to `normal/`, updates trusted baseline & mirrors to `/sdcard/Download/SuGuard` |
| Sudden drop (≥ 4 missing) | ≤ 11 | Isolated in `quarantine/`, trusted baseline untouched |
| Intentional app removal | Any | Promote manually via **`"Güvenilir Yap"`** in KSU WebUI |

* Pure POSIX `/system/bin/sh` scripts with LF line endings — no bash dependency.
* `service.sh` waits for `sys.boot_completed=1` and checks elapsed time every 15 minutes using epoch math (survives reboots and Doze).
* `common/restore.sh` always saves a safety copy (`pre_restore.db`) before writing back to `/data/adb/magisk.db`.
* `webroot/index.html` runs 100% offline via the `window.ksu.exec` bridge.

## ✨ Key Changes Summary
| Component | Without SuGuard | With SuGuard |
|---|---|---|
| Superuser list backup | Manual command only | Automatic every 12h |
| Sudden drop (e.g. 15 → 11) | Overwrites backup | Quarantined separately (`"Karantina"`) |
| Restore after wipe | Re-grant apps one by one | One-tap restore in KSU WebUI |
| Reinstalled app UID changes | Broken SQLite UID row | Auto-remapped via `packages.list` |
| External mirror copy | None | `/sdcard/Download/SuGuard` (txt, sh, db) |

## ✅ Verification
* All generated shell scripts pass POSIX `sh -n` syntax checks with LF line endings.
* Drop-protection and quarantine routing logic verified across normal, drop (-5), and wipe (0) scenarios.
* WebUI bridge supports both callback and promise styles of `window.ksu.exec`.

*Note: On-device flashing and live `magisk.db` restore should be confirmed on your specific ROM / Magisk version.*

## ⚠️ Hardware & Notes
* Requires **Magisk v20.4+**, **KernelSU**, or **APatch** with `/data/adb/magisk.db`.
* On **Magisk**, install **KsuWebUIStandalone** or **MMRL** to open the WebUI panel (KernelSU and APatch open it natively from the Modules tab).
* On **Magisk 28+**, the module's **Action** button runs an immediate manual backup via `action.sh`.
* Uninstalling the module keeps external mirror backups inside `/sdcard/Download/SuGuard`.
* Retention limits: last **14** normal snapshots and **10** quarantine snapshots.

## 🚀 Installation
1. Requirements: root (**Magisk v20.4+** / KernelSU / APatch). For WebUI on Magisk, install **KsuWebUIStandalone** or **MMRL**.
2. Flash **`su_guard-v1.0.0.zip`** in Modules → Install from storage.
3. Reboot the device (the first baseline backup is captured during install automatically).
4. Open **SuGuard WebUI** to inspect snapshots, restore the last trusted list, or adjust thresholds.
5. Optional manual commands (Termux / ADB):

        # Manual backup
        su -c 'sh /data/adb/modules/su_guard/common/backup.sh'

        # Restore last trusted list
        su -c 'sh /data/adb/modules/su_guard/common/restore.sh latest'

        # View recent logs
        su -c 'tail -n 30 /data/adb/su_guard/events.log'

## 🛠️ Module Architecture & Context

    Module ID:     su_guard
    Module Name:   SuGuard — Superuser Yedek
    Version:       v1.0.0
    Author:        Clenix/Kahraman
    Interval:      12h (43200s) · poll 900s
    Drop Guard:    >= 4 missing apps -> quarantine
    Data Path:     /data/adb/su_guard/
    Mirror Path:   /sdcard/Download/SuGuard
    Raw DB Copy:   Enabled (magisk_db_yedek.db)
    UID Remap:     Enabled (packages.list)
    Boot Check:    Disabled
    Shell / UI:    POSIX /system/bin/sh · Offline KSU WebUI
    Target DB:     /data/adb/magisk.db (policies WHERE policy=2)

## ⚠️ Disclaimer & No Liability
* **Use at your own risk.** Unofficial community module.
* **Developer accepts NO responsibility** for bricked devices, data loss, lost root access, warranty voids or any other damage.
* Always verify the restored app list and keep an external copy of critical backups.

**By:** Clenix / Kahraman ([KahramanEdit](https://github.com/KahramanEdit))  
*Built for Magisk, KernelSU & KSU WebUI*
