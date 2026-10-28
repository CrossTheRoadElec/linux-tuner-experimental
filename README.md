# Phoenix Tuner X - Linux

This repository is for issue tracking and distribution of the unofficial/unsupported distribution of Phoenix Tuner X. 

> [!WARNING]
> Phoenix Tuner X on Linux is provided as-is with no support guaranteed. Users wanting an officially supported version of Tuner X should use a [supported platform](https://v6.docs.ctr-electronics.com/en/stable/docs/tuner/index.html).

## Licensing

Download and usage of Phoenix Tuner X is subject to our [license](CTRE_LICENSE.txt) terms. Redistribution of Phoenix Tuner X is strictly prohibited without expressed permission from CTR Electronics.

## Requirements

OS (glibc >=2.38)
- Ubuntu >=24.04
- Debian >=13
- Fedora >=39

(Optional, only required if not running under XWayland): WPE Webkit support (required for Wayland support):
- `libwpebackend` >=1.16.0
- `libwpewebkit` <2.54.0

## Installation

> [!NOTE]
> Tuner X installation adds a udev rule that enables the current user to have access to the keyboard input group. This is required for enabling Tuner's global e-stop functionality.

Packages are provided in [releases](https://github.com/CrossTheRoadElec/linux-tuner-unofficial/releases). Install with your system package manager.

## FAQ

### Will you add packaging support for other platforms?

At this time, we do not plan on packaging for other platforms due to low usage rates. We want to focus on platforms that are likely to be highest impact by our customers.

### Why is Tuner X running under X11 instead of Wayland?

Tuner X relies on Webkit WPE for stable Wayland WebView support (required for features such as licensing). Your system is missing an installation of WPE (note that some systems like Ubuntu may not have an installable WPE). We hope that library compatibility for Wayland improves over time.

### Will you add support for read-only file systems?

No.

### Why not package Tuner X using Flatpak/Snap/etc.?

Flatpak/Snap/etc. typically have critical limitations from things like sandboxing that block necessary features of Tuner X.
