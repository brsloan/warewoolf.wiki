To download installation files, please go to WareWoolf's [GitHub Release Page](https://github.com/brsloan/warewoolf/releases) and click "Assets" to access the list of available files.

If you are unsure which version to use, here is a quick guide.

## Windows

* `warewoolf_[version]_Windows_x64.exe` — the installer. Run it and WareWoolf installs as any other program does.
* `warewoolf_[version]_Windows_Portable_x64.zip` — the portable build. Unzip it and run WareWoolf out of the folder: nothing is installed, nothing is added to the Start Menu or Add or Remove Programs, and deleting the folder removes it. Good for a USB stick, a machine you are not allowed to install software on, or a look at WareWoolf without committing to it. Your projects and settings live outside the folder either way.

Check For Updates knows which of the two you are running and offers the matching download, and on Windows it can download and install the update for you: click Install, wait, then Restart To Finish.

Requires 64-bit Windows 10 or newer. There is no longer a 32-bit Windows build.

## macOS

* `warewoolf_[version]_MacOS_AppleSilicon.dmg` — for M1 and later.
* `warewoolf_[version]_MacOS_Intel.dmg` — for Intel Macs.
* `warewoolf_[version]_MacOS_Legacy.dmg` — for macOS 10.15 "Catalina" through 12 "Monterey", which the two above no longer support. Same source, packaged against an older Electron; Intel-only, so it runs under Rosetta on Apple Silicon. That Electron no longer receives Chromium security updates, so prefer a mainline build if your Mac can run one.

The mainline builds require macOS 13 "Ventura" or newer.

## Linux

* `warewoolf_[version]_amd64.deb` — for Debian Linux (Ubuntu, etc.).
* `warewoolf_[version]_arm64.deb` — for Debian Linux on ARM64 devices, such as the Raspberry Pi.

Requires Debian 11 "Bullseye" or newer, including Raspberry Pi OS Bullseye and Bookworm. There is no longer a 32-bit (armv7l) build.

If you are on an older system than any of the above, v2.3.1 is the last release that supports it.

You can also [build from source](How-To-Build-From-Source-Code).
