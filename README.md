# Phoenix Tuner X for Linux

This repository is for issue tracking and distribution of the experimental Linux distribution of Phoenix Tuner X. 

> [!WARNING]
> Phoenix Tuner X on Linux is provided as-is with no support guaranteed. Users seeking an officially supported version of Tuner X should use a [supported platform](https://v6.docs.ctr-electronics.com/en/stable/docs/tuner/index.html).

## Licensing

Download and usage of Phoenix Tuner X is subject to our [license](CTRE_LICENSE.txt) terms. Redistribution of Phoenix Tuner X is strictly prohibited without expressed permission from CTR Electronics.

## Requirements

OS (x64 or ARM64, glibc >=2.38)
- Ubuntu >=24.04
- Debian >=13
- Fedora >=39
- Arch Linux

(Optional, only required if not running under XWayland): WPE Webkit support (required for Wayland support):
- `libwpebackend` >=1.16.0
- `libwpewebkit` <2.54.0

## Installation

> [!NOTE]
> Tuner X installation adds a udev rule that enables the current user to have access to the keyboard input group. This is required for enabling the Tuner X global e-stop functionality.

Packages are provided in [Releases](https://github.com/CrossTheRoadElec/linux-tuner-unofficial/releases). Install with your system package manager.

## FAQ

### Will you add packaging support for other platforms?

At this time, we do not plan on packaging for other platforms due to low usage rates. We want to focus on platforms that are likely to have the greatest impact for our customers.

### Why is my Tuner X running under X11 instead of Wayland?

Tuner X relies on WPE WebKit for stable Wayland WebView support (required for features such as Self Test and device licensing). Your system is missing an installation of WPE WebKit (note that some systems like Ubuntu may not distribute WPE WebKit). We hope that library compatibility for Wayland improves over time.

### Will you add support for read-only file systems?

No.

### Why is Tuner X not available on AUR/APT/etc?

This resource is provided as an experiment to gauge community demand and maintainability. We will reevaluate publishing to OS repositories at a later date.

### Why not package Tuner X using Flatpak/Snap/etc.?

Flatpak/Snap/etc. typically have critical limitations, such as sandboxing restrictions, that block necessary features of Tuner X.
