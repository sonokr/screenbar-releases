<p align="center">
  <img src="assets/icon.png" width="112" height="112" alt="Rim icon">
</p>

<h1 align="center">Rim</h1>

<p align="center">Keep the menu bar on your MacBook. Make room on your external displays.</p>

Rim is a small macOS utility that controls menu bar visibility for each display. It keeps the menu bar visible on your MacBook's built-in display and automatically hides it on external displays, giving windows more room.

**Rim 0.1.6 is an experimental test release.** This repository contains binary downloads and support. The source is available at [sonokr/rim](https://github.com/sonokr/rim) under the [MIT License](https://github.com/sonokr/rim/blob/main/LICENSE).

![App icon and menu bar icons](assets/brand-preview.png)

## Features

| Display | Default menu bar behavior |
| --- | --- |
| MacBook built-in display | Always visible |
| External displays | Automatically hidden; move the pointer to the top edge to reveal it |

- Choose defaults for built-in and external displays, or override an individual display, in a native macOS settings window.
- Save your preferences across launches and display reconnections.
- Pause, resume, open **Settings…**, or quit from the menu bar.
- Restore the original settings when Rim quits. A separate recovery process also attempts restoration if Rim is force-quit.
- Configure **Launch at Login** when macOS makes it available. Rim only registers after you turn the switch on; additional approval may be required in System Settings.
- No network requests or Accessibility, Screen Recording, or Automation permissions.
- English interface with standard macOS controls.
- An abstract 8-bit mark shared by the app and menu bar.

## Installation

Requires macOS 26 or later through Homebrew.

```sh
brew install --cask sonokr/tap/rim
open /Applications/Rim.app
```

You can also download [Rim 0.1.6](https://github.com/sonokr/screenbar-releases/releases/tag/v0.1.6) directly. The archive contains a Universal Binary for Apple Silicon and Intel; Intel hardware has not been verified.

This build is **ad-hoc signed and not notarized by Apple**. macOS may block the first launch. Verify the source and follow [Apple's guidance](https://support.apple.com/102445) to allow it in **System Settings → Privacy & Security**, if appropriate. Quarantine is preserved; no macOS security settings are changed by the Cask.

Dismiss the initial warning with **Done** before opening Privacy & Security. If Rim's **Open Anyway** entry is missing, quit and reopen System Settings to refresh the page, then choose **Open Anyway** and confirm **Open**.

## Menu

Display names align on the left and their states align on the right as plain text. Use **Settings…** to choose defaults or individual display overrides. **Quit & Restore** exits Rim and restores the settings from before launch.

## Status

The current test release is **Rim 0.1.6**, with an English interface, abstract pixel icons, and display status columns. The native settings window, normal shutdown, and recovery after force-quitting were verified on Apple Silicon with macOS 27.2.1 and two external displays. Earlier display-control testing used macOS 26.5.2 and one external display.

Built-in and external displays used together, full screen, physical connection changes, sleep/wake, Intel hardware, and upgrades between published Homebrew versions still need verification. Universal Binary generation supports both Apple Silicon and Intel; generating an Intel binary does not verify it on Intel hardware.

When launched from the build directory, macOS currently reports launch-at-login support as unavailable, so the switch is disabled and the app shows guidance. Registration and removal from the Applications folder have not been verified.

## Reporting issues

Open an [issue](https://github.com/sonokr/screenbar-releases/issues) with your macOS version, display setup, steps to reproduce, expected behavior, and actual behavior. Remove display names, identifiers, or other information you do not want to share before posting diagnostics.

Rim uses private macOS APIs, so OS updates may affect its behavior.
