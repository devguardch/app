<p align="center">
  <img src=".github/icon.png" width="88" alt="devguard">
</p>

<h1 align="center">devguard device agent</h1>

<p align="center">
  Device posture for <a href="https://devguard.ch">devguard</a>: a small agent for macOS, Windows and Linux that checks each company computer every hour and turns the results into ISO/IEC 27001 evidence.<br>
  The person at the computer reads what it reports and agrees before anything is sent.
</p>

<p align="center">
  <a href="https://github.com/devguardch/app/releases/latest"><img src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fgithub.com%2Fdevguardch%2Fapp%2Freleases%2Flatest%2Fdownload%2Flatest.json&query=%24.version&label=version&color=F55068" alt="Version"></a>
  <a href="LICENSE"><img src="https://img.shields.io/github/license/devguardch/app?color=blue" alt="MIT license"></a>
</p>

## What it does

| | |
| --- | --- |
| Checks | Disk encryption, antivirus, firewall, password policy, screen lock, OS updates and Find My, once an hour. Each check reports pass, fail or unknown, never a guessed pass. |
| App policy | Reports whether the apps your App policy requires or forbids are installed. |
| Remote lock | Locks the screen when an owner or admin asks from devguard. It cannot wipe a computer or change a setting. |
| Updates | Updates itself on macOS, Windows and with the Linux AppImage. The Debian package shows a notice instead. Set `DEVGUARD_UPDATES=off` for MDM-managed fleets. |

devguard decides **Compliant** or **Non-compliant** against your Device policy, and the fleet's results become evidence for your controls and the Device Compliance Report.

The agent never reads files, browser history, keystrokes, screenshots, location, personal accounts or a list of all installed apps. The full list of what it sends is on the enrollment page.

## Install

| Platform | Download |
| --- | --- |
| macOS (universal) | [`devguard-agent.dmg`](https://github.com/devguardch/app/releases/latest/download/devguard-agent.dmg) |
| Windows (x64) | [`devguard-agent-setup.exe`](https://github.com/devguardch/app/releases/latest/download/devguard-agent-setup.exe) |
| Linux (x64) | [`devguard-agent.AppImage`](https://github.com/devguardch/app/releases/latest/download/devguard-agent.AppImage) or [`devguard-agent.deb`](https://github.com/devguardch/app/releases/latest/download/devguard-agent.deb) |
| Linux (arm64) | [`devguard-agent-arm64.AppImage`](https://github.com/devguardch/app/releases/latest/download/devguard-agent-arm64.AppImage) or [`devguard-agent-arm64.deb`](https://github.com/devguardch/app/releases/latest/download/devguard-agent-arm64.deb) |

Verify downloads against the release's `SHA256SUMS`. Then open the agent and choose **Enroll this device**. It opens devguard in your browser, where you read what the agent reports and allow the computer to report.

To enroll employees' computers, open **Devices** → **Enroll a Device** in devguard and send them the **Link to this page** address.

The `.sig` files, `devguard-agent.app.tar.gz` and `latest.json` on each release are the update feed installed agents read. They are not for download.

## Documentation

- [Devices](https://docs.devguard.ch/devices)
- [Devices tutorial](https://www.youtube.com/watch?v=6leIlPeIFfI) (6:27)
- [Changelog](https://www.devguard.ch/changelog/)

## Issues

This repository holds the agent's release builds, published by our release pipeline. The source code is not published here. [Open an issue](https://github.com/devguardch/app/issues/new) if something does not work as documented.

## License

MIT, see [LICENSE](LICENSE).
