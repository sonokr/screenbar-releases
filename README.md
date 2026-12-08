<p align="center">
  <img src="assets/icon.png" width="112" height="112" alt="Rim icon">
</p>

<h1 align="center">Rim</h1>

<p align="center">Keep the menu bar on your MacBook. Make room on your external displays.</p>

Rim is a small macOS utility that controls menu bar visibility for each display. It keeps the menu bar visible on your MacBook's built-in display and automatically hides it on external displays, giving windows more room.

**Rim 0.1.7 is an experimental test release.** This repository contains binary downloads and support. The source is available at [sonokr/rim](https://github.com/sonokr/rim) under the [MIT License](https://github.com/sonokr/rim/blob/main/LICENSE).

![App icon and menu bar icons](assets/brand-preview.png)

## Features

| Display | Default menu bar behavior |
| --- | --- |
| MacBook built-in display | Always visible |
| External displays | Automatically hidden; move the pointer to the top edge to reveal it |

- Choose which displays auto-hide the menu bar directly from the Rim menu.
- Save your preferences across launches and display reconnections.
- Pause, resume, or quit from the menu bar.
- Retry automatically if applying settings fails after a display change.
- Restore the original settings when Rim quits. A separate recovery process also attempts restoration if Rim is force-quit.
- Configure **Launch at Login** when macOS makes it available. Rim registers when you enable the menu item. macOS may require approval in System Settings.
- No network requests or Accessibility, Screen Recording, or Automation permissions.
- English interface with standard macOS controls.
- An abstract 8-bit mark shared by the app and menu bar.

## Installation

Requires macOS 26 or later through Homebrew.

```sh
brew install --cask sonokr/tap/rim
open /Applications/Rim.app
```

You can also download [Rim 0.1.7](https://github.com/sonokr/screenbar-releases/releases/tag/v0.1.7) directly. The archive contains a Universal Binary for Apple Silicon and Intel; Intel hardware has not been verified.

This build is **ad-hoc signed and not notarized by Apple**. macOS may block the first launch. Verify the source and follow [Apple's guidance](https://support.apple.com/102445) to allow it in **System Settings → Privacy & Security**, if appropriate. Quarantine is preserved; no macOS security settings are changed by the Cask.

Dismiss the initial warning with **Done** before opening Privacy & Security. If Rim's **Open Anyway** entry is missing, quit and reopen System Settings to refresh the page, then choose **Open Anyway** and confirm **Open**.

## Menu

Under **Auto-hide Menu Bar**, check a display to auto-hide its menu bar or uncheck it to always show it. Changes made while paused take effect on resume. **Quit & Restore** exits Rim and restores the settings from before launch.

## Status

Automated tests cover the menu, per-display settings, and the automatic retry policy in **Rim 0.1.7**. Normal shutdown and recovery after force-quitting were verified on Apple Silicon in 0.1.6. See the [verification record](https://github.com/sonokr/rim/blob/main/VERIFICATION.md) for details.

Built-in and external displays used together, full screen, physical connection changes, sleep/wake, Intel hardware, and upgrades between published Homebrew versions still need verification. Universal Binary generation supports both Apple Silicon and Intel; generating an Intel binary does not verify it on Intel hardware.

When launched from the build directory, macOS currently reports launch-at-login support as unavailable, so the menu item is disabled. Registration and removal from the Applications folder have not been verified.

## Reporting issues

Open an [issue](https://github.com/sonokr/screenbar-releases/issues) with your macOS version, display setup, steps to reproduce, expected behavior, and actual behavior. Remove display names, identifiers, or other information you do not want to share before posting diagnostics.

Rim uses private macOS APIs, so OS updates may affect its behavior.
