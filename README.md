<p align="center">
  <img src="assets/icon.png" width="112" height="112" alt="Rim icon">
</p>

<h1 align="center">Rim</h1>

<p align="center">Keep the menu bar on your MacBook. Make room on your external displays.</p>

Rim is a small macOS utility that controls menu bar visibility for each display. It keeps the menu bar visible on your MacBook's built-in display and automatically hides it on external displays, giving windows more room.

**Public downloads are not available yet.** This repository is for future binary releases and support. The application source is private.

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

A Homebrew tap is in preparation. The following is the **planned command after publication** and does not work yet:

```sh
brew install --cask sonokr/tap/rim
```

Public builds will be provided through [Releases](https://github.com/sonokr/screenbar-releases/releases). The [Homebrew tap](https://github.com/sonokr/homebrew-tap) will contain a Cask for the published build.

## Status

The current preview is **Rim 0.1.5**, with an English interface and English READMEs. The native settings window, normal shutdown, and recovery after force-quitting were verified on Apple Silicon with macOS 27.2.1 and two external displays. Earlier display-control testing used macOS 26.5.2 and one external display.

Built-in and external displays used together, full screen, physical connection changes, sleep/wake, Intel hardware, and Homebrew installation, upgrades, and removal still need verification. Universal Binary generation supports both Apple Silicon and Intel; generating an Intel binary does not verify it on Intel hardware.

When launched from the build directory, macOS currently reports launch-at-login support as unavailable, so the switch is disabled and the app shows guidance. Registration and removal from the Applications folder have not been verified.

Initial test releases are planned to use ad-hoc signing without Apple notarization. macOS may block the first launch. Verify the download source and follow [Apple's guidance](https://support.apple.com/102445) to decide whether to open the app. The Cask will preserve quarantine and will not change macOS security settings. Developer ID signing and notarization may be added later.

## Reporting issues

Open an [issue](https://github.com/sonokr/screenbar-releases/issues) with your macOS version, display setup, steps to reproduce, expected behavior, and actual behavior. Remove display names, identifiers, or other information you do not want to share before posting diagnostics.

Rim uses private macOS APIs, so OS updates may affect its behavior.
