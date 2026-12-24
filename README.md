# Times New Roman for Linux — Download and Installation Guide

**English** | [Русский](README.ru.md)

![Platform](https://img.shields.io/badge/Platform-Linux-FCC624?logo=linux&logoColor=black)
![Format](https://img.shields.io/badge/Font-TTF-blue)
![License](https://img.shields.io/badge/License-Proprietary-orange)

Download and install the original Microsoft Times New Roman
TrueType fonts (.ttf) on Linux.

This guide supports Debian, Ubuntu, Linux Mint, Pop!_OS,
Arch Linux, Manjaro, EndeavourOS, Fedora, openSUSE
and other Linux distributions.

## Table of Contents

- [Font Styles](#font-styles)
- [Package Manager Installation](#package-manager-installation)
- [Manual Installation](#manual-installation)
- [Font Locations](#font-locations)
- [Download](#download)
- [Compatibility](#compatibility)
- [FAQ](#faq)
- [License](#license)

## Font Styles

| File | Style |
| :--- | :--- |
| `times.ttf` | Regular |
| `timesbd.ttf` | Bold |
| `timesi.ttf` | Italic |
| `timesbi.ttf` | Bold Italic |

## Package Manager Installation

### Debian

```bash
sudo apt update
sudo apt install ttf-mscorefonts-installer
```

> [!NOTE]
> The `contrib` repository must be enabled.

### Ubuntu / Linux Mint / Pop!_OS

```bash
sudo apt update
sudo apt install ttf-mscorefonts-installer
```

> [!NOTE]
> On Ubuntu, the `multiverse` repository must be enabled.

### Arch Linux / Manjaro / EndeavourOS

Using `yay`:

```bash
yay -S ttf-ms-fonts
```

Using `paru`:

```bash
paru -S ttf-ms-fonts
```

> [!NOTE]
> The package is available through the Arch User Repository (AUR).
> The corresponding AUR helper must be installed.

## Manual Installation

This method works on most Linux distributions, including
Debian, Ubuntu, Arch Linux, Fedora and openSUSE.

### 1. Install Dependencies

**Debian / Ubuntu / Linux Mint / Pop!_OS**

```bash
sudo apt install wget cabextract fontconfig
```

**Arch Linux / Manjaro / EndeavourOS**

```bash
sudo pacman -S wget cabextract fontconfig
```

**Fedora**

```bash
sudo dnf install wget cabextract fontconfig
```

**openSUSE**

```bash
sudo zypper install wget cabextract fontconfig
```

### 2. Download the Original Font Archive

```bash
wget https://downloads.sourceforge.net/corefonts/times32.exe
```

> [!TIP]
> Despite the `.exe` extension, Wine is not required.
> The font files can be extracted directly using `cabextract`.

### 3. Extract the Font Files

```bash
mkdir -p TimesNewRoman
cabextract -L -d TimesNewRoman times32.exe
```

### 4. Install the Fonts

For the current user:

```bash
mkdir -p ~/.local/share/fonts/TimesNewRoman
cp TimesNewRoman/*.ttf ~/.local/share/fonts/TimesNewRoman/
```

Alternatively, install the fonts for all users:

```bash
sudo mkdir -p /usr/local/share/fonts/TimesNewRoman
sudo cp TimesNewRoman/*.ttf /usr/local/share/fonts/TimesNewRoman/
```

### 5. Update Font Cache

```bash
fc-cache -fv
```

### 6. Verify Installation

```bash
fc-match "Times New Roman"
```

Make sure the output identifies Times New Roman
rather than a substitute font.

To list all installed Times New Roman font styles:

```bash
fc-list | grep -i "Times New Roman"
```

## Font Locations

| Directory | Purpose |
| :--- | :--- |
| `~/.local/share/fonts/` | Current user |
| `/usr/local/share/fonts/` | All users |
| `/usr/share/fonts/` | Package-managed fonts |

> [!IMPORTANT]
> Use `~/.local/share/fonts/` or `/usr/local/share/fonts/`
> when installing fonts manually.

## Download

- [Download Times New Roman](https://sourceforge.net/projects/corefonts/files/the%20fonts/final/times32.exe/download)
- [Microsoft Core Fonts Collection](https://sourceforge.net/projects/corefonts/files/the%20fonts/final/)
- [Debian Package](https://packages.debian.org/ttf-mscorefonts-installer)
- [Arch Linux AUR Package](https://aur.archlinux.org/packages/ttf-ms-fonts)

## Compatibility

### Applications

- LibreOffice
- ONLYOFFICE
- GIMP
- Inkscape
- Scribus
- Mozilla Firefox
- Google Chrome
- Chromium

### Desktop Environments

- KDE Plasma
- GNOME
- Cinnamon
- XFCE
- MATE
- LXQt
- COSMIC

Restart running applications after installing the fonts
if necessary.

## FAQ

### Can I install Times New Roman on Linux?

Yes. TrueType (.ttf) fonts are supported by Linux,
Windows and macOS.

### How do I install Times New Roman in LibreOffice?

Install the fonts using one of the methods described
above and restart LibreOffice.

### Is Wine required?

No. The original font archive can be extracted
using `cabextract`.

### Can I copy Times New Roman from Windows?

You may copy the fonts subject to the applicable
Microsoft license terms.

Windows fonts are located in:

```text
C:\Windows\Fonts
```

### Is Times New Roman free and open-source?

No. Times New Roman is a proprietary font.

### Why is Times New Roman not appearing in applications?

Update the font cache:

```bash
fc-cache -fv
```

Then restart the application and verify the installation:

```bash
fc-match "Times New Roman"
```

### Which version of Times New Roman is included?

The Microsoft Core Fonts archive contains an older version
of Times New Roman. It may differ from the version
included in modern Windows releases.

## License

Times New Roman is a proprietary font subject to
Microsoft's original license terms.

The original font archive is available through the
Microsoft Core Fonts project on SourceForge.

This repository provides installation instructions
and links to the original distribution.

This project is not affiliated with, endorsed by,
or sponsored by Microsoft.

---

If you found this guide useful, consider giving
the repository a star.
