# devguard device agent

Device posture for [devguard](https://devguard.ch): a small desktop agent for macOS, Windows and Linux that checks disk encryption, antivirus, firewall, password policy, screen lock and OS updates once an hour, and reports the results to your organization's devguard workspace as audit-ready evidence. Exactly what it reports is disclosed on the enrollment page before you agree, and enrollment is always your explicit decision.

This repository hosts the agent's **release artifacts**, published by our release pipeline. The source code is not published here.

## Install

Download the installer for your platform from the [latest release](https://github.com/devguardch/app/releases/latest):

- macOS: [`devguard-agent.dmg`](https://github.com/devguardch/app/releases/latest/download/devguard-agent.dmg) (universal)
- Windows: [`devguard-agent-setup.exe`](https://github.com/devguardch/app/releases/latest/download/devguard-agent-setup.exe) (x64)
- Linux: [`devguard-agent.AppImage`](https://github.com/devguardch/app/releases/latest/download/devguard-agent.AppImage) or [`devguard-agent.deb`](https://github.com/devguardch/app/releases/latest/download/devguard-agent.deb) (x64)

Verify downloads against each release's `SHA256SUMS`. After installing, open the agent and choose "Enroll this device": it opens your devguard portal, where you read what the agent reports and agree before anything is sent.

The `.sig` files and `latest.json` on each release are the update feed installed agents read; they are not for humans.

## Documentation

- [devguard](https://www.devguard.ch)
- [Changelog](https://www.devguard.ch/changelog/)

## Issues

This is the public issue tracker for the device agent — [open an issue](https://github.com/devguardch/app/issues/new) if something doesn't work as documented.
