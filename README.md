# LockUntil beta

LockUntil is a local Windows app for blocking adult websites, gaming websites and applications you choose. It provides fixed timers and an always-on option with a mandatory unlock wait.

This repository contains reviewed installers, checksums, signed beta-update metadata and a small validation workflow. Application source and private signing keys are not included.

Download installers from [Releases](https://github.com/Fr4med/lockuntil-downloads/releases). Compare the installer with its release's `SHA256SUMS.txt` before running it. The runtime is included; no separate .NET installation is needed. This beta is unsigned, so Windows may warn or block it. Keep Windows security enabled and report a block instead of disabling protection.

The package targets Windows 10/11 x64. Local execution has been checked on Windows 11 x64; Windows 10, ARM emulation, clean installation and recovery on other PCs still need separate validation. Hosted Windows Server checks are identified as server checks and do not establish client compatibility.

Setup asks for Windows administrator approval and the protection owner. It does not start a lock. Configure Chrome through Connection, choose any desktop apps you want blocked, and begin with a harmless website and the reviewed 30-second test. Gaming websites do not automatically select installed games. Closing selected apps can lose unsaved work, so app rules require explicit review and consent.

An existing fixed lock must finish before an update or normal uninstall. Always-on protection requires its full unlock wait and confirmation. Closing the window leaves the Windows service running; use the tray to reopen the app. Administrator and operating-system recovery access remain outside ordinary lock controls.

The beta updater verifies signed release metadata and the installer's size and SHA-256 before requesting administrator approval. It never installs during an active lock. There is no mandatory account, subscription, cloud classification or telemetry.

Native execution prevention, work-only mode and all-Windows-account enforcement remain unavailable until deployment and recovery are validated. Chrome protection covers enrolled, enabled profiles; private-window permission remains under the user's control. The unpacked extension can be removed. Follow the included help and administrator recovery guide for exact limits.

Do not use a main PC for strict-policy interruption or recovery experiments. Those tests belong in an explicitly disposable Windows environment with a restoration plan.
