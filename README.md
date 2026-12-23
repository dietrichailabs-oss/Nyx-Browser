<p align="center"><img src="docs/assets/nyx-browser-banner.svg" alt="Nyx Browser" width="100%"></p>

<p align="center">
<a href="https://github.com/dietrichailabs-oss/Nyx-Browser/releases/tag/v0.2.180.0"><img alt="Available 0.2.180.0" src="https://img.shields.io/badge/Available-0.2.180.0-168A99?style=for-the-badge"></a>
<img alt="Windows x64" src="https://img.shields.io/badge/Windows-x64-0078D4?style=for-the-badge">
<img alt="Linux amd64" src="https://img.shields.io/badge/Linux-amd64-E95420?style=for-the-badge&logo=linux&logoColor=white">
<a href="LICENSE"><img alt="MIT" src="https://img.shields.io/badge/License-MIT-805AD5?style=for-the-badge"></a>
</p>

# Nyx Browser

Nyx Browser by Dietrich AI Labs keeps everyday browsing and temporary sessions in one window. Use Standard for your regular sites, switch to Private or Guest for a separate session, or enable Tor in an Extreme Security tab.

**[Download for Windows](https://downloads.dietrichailabs.com/NyxBrowser-0.2.180.0-Windows-x64.zip) · [Download for Linux](https://downloads.dietrichailabs.com/nyx-browser/linux/amd64/nyx-browser-preview_0.2.180~preview6+fix15_amd64.deb) · [All release files](https://github.com/dietrichailabs-oss/Nyx-Browser/releases/tag/v0.2.180.0)**

[Explore the features](docs/features.md) · [Browse 39 screenshots](docs/screenshots.md) · [Visit Dietrich AI Labs](https://www.dietrichailabs.com/nyx-browser.html)

## Before you install

### Choose how you browse

| Mode | When to use it |
| --- | --- |
| Standard | Keep bookmarks, history and eligible sign-ins between visits. Use the optional vault to fill forms. |
| Private | Open a temporary session. Resetting it closes its tabs and discards local session data. |
| Guest | Give someone else a separate temporary workspace. Reset it before taking the device back. |
| Extreme Security | Enable Tor in the same window. Navigation stays blocked until Tor connects. |

![Standard mode with navigation, privacy status and quick actions](docs/assets/standard.png)

The start page puts privacy status, site permissions and session controls together. Switch modes, choose a color theme or match the appearance to your current mode. Use the library to return to bookmarks and history, or clear browsing data in Settings. Track file transfers in the toolbar and open Downloads to find completed files.

### Save logins and addresses on your terms

In Standard, enable password saving and address filling separately. Submit a form on a supported site and choose whether to save the entry. On your next visit, use the saved details in matching fields. Open Password Manager to search, edit or remove a login. On Linux, link the vault to desktop sign-in for automatic unlocking.

![Nyx Password Manager with search and account controls](docs/assets/manager.png)

### Translate a public page

Use the system language or pick another target in Languages. Open the translation in a new tab to keep the original nearby. Google Translate receives the page address and fetches the public page. Avoid private links or URLs containing tokens.

![Translation dialog showing language detection and target language](docs/assets/translate-page.png)

### Use Tor in the current window

Select **Extreme Security → Enable Tor**. Wait for the connection before opening a site. You can check the route at [check.torproject.org](https://check.torproject.org/).

![Tor connection check inside Nyx](docs/assets/guest-tor-project-success.svg)

The Tor Project confirmed this request in a Nyx OS Fix 12 capture. The IP line is cropped out and the pointer is hidden. This shows one connection. Nyx does not provide all Tor Browser fingerprinting protections. Temporary sessions also leave downloaded files on disk.

[See all 39 screenshots and build labels](docs/screenshots.md)

### Updates and platform support

Open **Security updates** to check for a signed update. Save your work before restarting. Windows and Linux use different packages. The screenshots show Linux builds and individual controls can vary by version.

## Getting started

Compare your download with [CHECKSUMS.txt](CHECKSUMS.txt) before installing.

**Windows x64** — Extract the ZIP, read the included instructions and open Setup. The preview is self-signed. Windows may show a publisher warning. Keep Windows protections enabled.

**Linux amd64 · Preview 6 Fix 15** — Tested on Nyx OS R36.5, based on Lubuntu 26.04.1. The package also targets Ubuntu and Lubuntu 26.04. Standalone installs on those distributions have not been independently verified. Open the .deb with your software installer. Sign out and back in to enable desktop sign-in for the vault, then open Nyx Browser Preview from the applications menu.

## Source and licenses

This is the public release repository. Find the Windows setup source, Linux integration source, notices and checksums under [release assets](https://github.com/dietrichailabs-oss/Nyx-Browser/releases/tag/v0.2.180.0). GitHub’s automatic source archives contain the repository documentation and screenshots. For Qt source, download all three numbered parts together and open the .001 file with a split archive utility.

Nyx code and documentation are [MIT licensed](LICENSE). Third-party software retains its own terms. See the component notices for each platform.
