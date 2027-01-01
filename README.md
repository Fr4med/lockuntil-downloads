# LockIn for Windows

[Download the newest Windows 11 x64 beta](https://github.com/Fr4med/lockuntil-downloads/releases) · [Setup and requirements](https://logoutlockin.com/windows) · [Privacy](https://logoutlockin.com/privacy)

LockIn helps you take a break from selected apps and websites. Choose a timer or recurring schedule. You can also keep specific restrictions on around the clock.

## First install

Download **LockUntil.Setup.exe** from a release. The .NET runtime and the browser extension for Chrome and Edge are included. No LockIn account is required. This beta needs administrator approval and has no Windows publisher signature. If Windows blocks it, stop and keep your security settings on.

We tested locally on Windows 11 x64. Windows 10, ARM emulation, clean installation and recovery on other PCs need separate testing. Hosted Windows Server checks cover only the server environment.

Save your work before selecting apps to close. Setup does not start a lock. For timed website locks, open **Browsers** and connect the extension in each Chrome or Edge profile you use. Start with a short Easy timer and a harmless website. Verify that it opens again once the timer ends. [Read about VPN and browser limits](https://logoutlockin.com/#vpn).

## Updates and removal

LockIn checks the beta feed on startup. With LockIn running, eligible versions can install an update automatically after a timed lock ends. To update while idle, save your edits, then choose **Check for updates** and **Install update**. LockIn verifies signed release metadata, installer size and SHA-256. Closing the app window leaves the service running.

If the browser still shows an older extension after a Windows update, open `chrome://extensions` or `edge://extensions` in that profile. Find LockIn and select **Reload**.

[Removal instructions](https://logoutlockin.com/windows#remove) cover active timers, permanent restrictions and browser extensions. Your LockIn settings and history stay on the PC after uninstall. Remove the browser extension from each profile separately.

Keep Windows recovery access available. Only run interruption and recovery tests in a disposable Windows environment with a restoration plan.

## For other sites

The [public release list](https://api.github.com/repos/Fr4med/lockuntil-downloads/releases) includes betas. For the newest installer, look for the latest dated `release-YYYYMMDD-HHMMSS` with a `LockUntil.Setup.exe` asset. Use `browser_download_url` for that asset and verify its byte count and SHA-256 against the same release.

The [website download](https://logoutlockin.com/download) and [its metadata](https://logoutlockin.com/windows-release.json) update separately. Link to [setup instructions](https://logoutlockin.com/windows) and keep the unsigned beta notice visible.

This repository contains public installers, checksums, signed update metadata and validation workflows. GitHub's automatic source archives contain the files of this downloads repository. The application source is private.

