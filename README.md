<p align="center"><img src="banner.png" alt="Clove, a calm, private browser for Mac, Windows and Linux. It blocks ads and trackers from the start."></p>

<p align="center"><a href="https://github.com/manasdutta04/clove-releases/releases/latest"><b>Download for Mac, Windows and Linux</b></a></p>

> **Early version.** Clove works, but it is young. Keep another browser for exams, banking and other things that must not fail, until you know that everything you need works.

## What you need

- **Mac:** an Apple chip (M1 or newer) and macOS 13 or later. Clove does not run on Macs with an Intel chip.
- **Windows:** Windows 10 or 11 with 64 bits, on an Intel or AMD processor. We test on Windows 11.
- **Linux:** a system with 64 bits, on an Intel or AMD processor. Clove ran in our tests on Debian, Ubuntu, Arch, Fedora and openSUSE.

## Install on a Mac

1. Download the file that ends with `.dmg` from the [newest version](https://github.com/manasdutta04/clove-releases/releases/latest) and open it.
2. Drag Clove into Applications.
3. Open Clove. macOS says that it cannot check the app. Choose **Done**, not "Move to Trash".
4. Open **System Settings > Privacy & Security**, scroll down, and choose **Open Anyway** next to the line about Clove.
5. Confirm once more. From now on Clove opens normally.

Steps 3 and 4 are necessary because Clove is not registered with Apple. Only do this with a copy from this page. Never turn off your Mac's protection for it. If macOS says that Clove is *damaged*, download it again.

macOS may ask for the password of your Mac, so that Clove can keep the key for your saved passwords in the Keychain. Choose **Always Allow**.

## Install on Windows

1. Download the file that ends with `.exe` from the [newest version](https://github.com/manasdutta04/clove-releases/releases/latest) and open it. You do not need to be an administrator.
2. Windows may show a warning, because the program is new and its maker is not registered with Microsoft. If the file came from this page, choose **More info**, then **Run anyway**.

Leave SmartScreen switched on. It does its job.

## Install on Linux

**Debian, Ubuntu and Linux Mint**

1. Download the file that ends with `.deb` from the [newest version](https://github.com/manasdutta04/clove-releases/releases/latest).
2. Open a terminal in the folder with the file and run `sudo apt install ./Clove-*-linux-x64.deb`.

**Other systems**

1. Install the packages that Clove needs. [The guide](https://manas.exposed/clove/docs/install?as=linux) lists them for Arch, Fedora and openSUSE.
2. Download the file that ends with `.tar.xz` from the [newest version](https://github.com/manasdutta04/clove-releases/releases/latest).
3. Open a terminal in the folder with the file and run `tar xf Clove-*-linux-x64.tar.xz`, then `sudo ./clove/install`.

## What Clove can do

- Blocks ads and trackers without an extension
- Tabs at the side or on top, groups, and rooms for different parts of your day
- Up to four pages in one window
- A home page that you arrange yourself
- Saves passwords, encrypted on your computer
- Sync between your computers, Mac, Windows and Linux, through your own Google Drive, locked with a password that only you know
- Private windows, and separate people for everybody who uses the computer
- Extensions from the Chrome Web Store

## Good to know

- **Sync** is off until you turn it on in Settings > People. If you forget the sync password and have no recovery file, nobody can open the locked copy. What is on your computer stays.
- **Updates:** Clove looks for a new version about once a day and installs it when you quit. On Linux it waits until you click the **Update** button, because your system asks for a password. On a Mac, macOS may ask again after an update for the Keychain, the camera, the microphone or the screen.
- **Films:** Netflix and similar services do not play, because their copy protection is not part of Clove.
- **Passkeys:** they work with a phone or a security key. On a Mac, Touch ID and iCloud Keychain are not available for passkeys.
- **Dangerous pages:** Clove uses lists of known phishing and malware pages. It does not include Google Safe Browsing. No browser is completely secure.
- **What Clove connects to** is explained in [PRIVACY.md](PRIVACY.md).

## Help

Something doesn't work? [Open an issue](https://github.com/manasdutta04/clove-releases/issues) and say which version you have (Settings > About Clove). Please never post passwords or private pages. To report a security problem, see [SECURITY.md](SECURITY.md).

## License

Clove is free software under the [GNU General Public License, version 3](LICENSE). It comes without any warranty. The source code of each version is next to its download, in the file that ends with `-source.zip`.

It is built on Chromium, Helium and other free projects: see [THIRD_PARTY.md](THIRD_PARTY.md). The name and the logo of Clove are not covered by the license: see [TRADEMARK.md](TRADEMARK.md).
