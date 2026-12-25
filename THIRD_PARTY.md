# Third-party software

Clove's own code is licensed under [GPL-3.0](LICENSE). It is built from the
open-source projects below. Each keeps its own license and copyright, and their
notices must stay in place in source files and in every release.

| Project | Used for | License |
|---|---|---|
| [Chromium](https://www.chromium.org/) | Browser engine | BSD 3-Clause, plus the licenses of its bundled libraries |
| [Helium](https://github.com/imputnet/helium) | Chromium patches, macOS packaging and build tools | GPL-3.0 |
| [ungoogled-chromium](https://github.com/ungoogled-software/ungoogled-chromium) | Patches that remove Google services | BSD 3-Clause |
| [adblock-rust](https://github.com/brave/adblock-rust) | Engine of the built-in ad blocker | MPL-2.0 |
| [uBlock Origin](https://github.com/gorhill/uBlock) and [uAssets](https://github.com/uBlockOrigin/uAssets) | Filter lists and page scripts of the ad blocker | GPL-3.0 |
| [EasyList and EasyPrivacy](https://easylist.to/) | Filter lists for ads and trackers | GPL-3.0 or CC BY-SA 3.0 |
| [malware-filter](https://gitlab.com/malware-filter) | Lists of malware and phishing pages | See each list's project |
| [Sparkle](https://sparkle-project.org/) | Automatic updates on macOS | MIT |

The Chromium patches also include work from
[Brave](https://github.com/brave/brave-core) (MPL-2.0),
[Bromite](https://github.com/bromite/bromite) (GPL-3.0),
[Debian](https://tracker.debian.org/pkg/chromium),
[Inox](https://github.com/gcarq/inox-patchset) and
[Iridium](https://github.com/iridium-browser/iridium-browser).

The smaller Rust libraries of the ad blocker, with their licenses, are listed on
the page `clove://credits` in the browser.

Names and logos of these projects belong to their owners. None of them endorses
or supports Clove.

Is a notice missing or wrong? Please open an issue.
