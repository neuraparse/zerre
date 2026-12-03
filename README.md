# Zerre

Zerre is a desktop assistant for files, notes, tasks and focus. This repository distributes the app. Installation instructions are available in [English](https://zerre.app/download/) and [Türkçe](https://zerre.app/tr/download/).

| Device | Download | Choose a package |
| --- | --- | --- |
| Mac | [Mac App Store](https://apps.apple.com/app/id6832377467) · [Direct download 1.6.0](https://github.com/neuraparse/zerre/releases/tag/v1.6.0) | Apple silicon on macOS 27 or later, or the universal preview for Intel and Apple silicon on macOS 15 or later |
| Windows | [0.4.0-alpha.11](https://github.com/neuraparse/zerre/releases/tag/desktop-v0.4.0-alpha.11) | Standard or offline installer, or portable EXE, for x64 and ARM64. The offline installer includes WebView2 |
| Linux | [0.4.0-alpha.11](https://github.com/neuraparse/zerre/releases/tag/desktop-v0.4.0-alpha.11) | DEB, RPM and Ubuntu 22.04 offline kits for x86-64 and ARM64. [Older AppImage and Arch / Omarchy packages](https://github.com/neuraparse/zerre/releases/tag/desktop-v0.3.0) |
| Browser | [Open Zerre](https://zerre.app/app/) | The browser edition works offline after the first visit |

## Windows and Linux workspace

In 0.4.0-alpha.10 you can select a line in Notes, turn it into a task and start a focus session for it. A thought you save during Focus goes back to the source note. Ask the assistant to open a photo tool, then preview the changes and save a copy.

| Preview | Open |
| --- | --- |
| Windows · English, light | [Notes, Tasks, Focus and Tools](previews/desktop-alpha10/windows-workspace.gif) |
| Linux · Türkçe, dark | [Notlar, Görevler, Odak ve Araçlar](previews/desktop-alpha10/linux-workspace.gif) |
| Linux · installed app | [Tools on Debian 12 ARM64](previews/desktop-alpha10/linux-tools.png) |

The first two tours show the packaged interface in Chromium. The screenshot comes from the installed Linux app.

## Windows and Linux appearance preview

In the 0.4.0-alpha.8 development version, you can change Nokta’s ears, whiskers and accessories or give Güneş rays and a halo. These previews were captured from the app interface in Chromium.

| Preview | Mascot settings | Güneş in motion |
| --- | --- | --- |
| Windows · English · light | [Wide window](previews/desktop-alpha8/windows-settings.png) | [Play GIF](previews/desktop-alpha8/windows-sun.gif) |
| Linux · Türkçe · dark | [Compact window](previews/desktop-alpha8/linux-settings.png) | [GIF’i oynat](previews/desktop-alpha8/linux-sun.gif) |

## Verify a download

Download the package, its release’s **SHA256SUMS** and **SHA256SUMS.sig**, and the [release signing key file](https://raw.githubusercontent.com/neuraparse/zerre/main/release-signers). The signing key is listed on [the publisher’s GitHub account](https://github.com/neuraparse.keys) and has the ED25519 fingerprint `SHA256:/KRyWtuAz5IzM5B/EDhlbCQ97hz2VDdoluzuG8iFqXo`.

Verify the signature with OpenSSH in a shell that supports input redirection. On Windows, Command Prompt also supports this command.

```sh
ssh-keygen -Y verify -f release-signers -I neuraparse -n file -s SHA256SUMS.sig < SHA256SUMS
```

Then compare the SHA-256 of the file you downloaded to the matching line in the verified list. Use `shasum -a 256 FILENAME` on macOS, `sha256sum FILENAME` on Linux, or `Get-FileHash FILENAME -Algorithm SHA256` in PowerShell.

Download the [Fedora signing key](https://github.com/neuraparse/zerre/releases/download/desktop-v0.4.0-alpha.11/Zerre-RPM-GPG-KEY.asc), verify its SHA-256 against the signed list, and import it with `sudo rpmkeys --import ./Zerre-RPM-GPG-KEY.asc` before installing the RPM. Its OpenPGP fingerprint is `25AB DF01 416F 34A0 441E A097 00FC E97E 6AB9 AC58`.

The direct Mac applications carry ad hoc signatures and have no Apple notarization. Windows preview installers have no Authenticode publisher certificate. The Mac App Store handles installation and updates for the store edition.

## Türkçe

Mac’te ilk seçenek [Mac App Store](https://apps.apple.com/app/id6832377467). Doğrudan indirmek için [Mac 1.6.0 sürümünü](https://github.com/neuraparse/zerre/releases/tag/v1.6.0) veya [Windows ve Linux 0.4.0-alpha.11 sürümünü](https://github.com/neuraparse/zerre/releases/tag/desktop-v0.4.0-alpha.11) aç. Her iki sürümde de yayıncı anahtarıyla imzalanmış SHA-256 listesi bulunur. Cihazına uygun paketi ve kurulum adımlarını [Türkçe indirme sayfasında](https://zerre.app/tr/download/) bulabilirsin.

Notu göreve dönüştürme, odak oturumu ve görsel araçlarını [çalışma alanı turunda](previews/desktop-alpha10/linux-workspace.gif) görebilirsin.

Alfa 8 geliştirme sürümündeki Nokta ve Güneş’i [Windows ve Linux görünüm önizlemelerinde](#windows-and-linux-appearance-preview) görebilirsin.

## Contact

[zerre.app](https://zerre.app) · [Support](https://zerre.app/support/) · [bayrameker.com](https://bayrameker.com)
