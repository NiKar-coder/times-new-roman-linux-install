# Times New Roman for Linux — Download and Installation Guide

Download and install original Times New Roman TTF fonts on
Debian, Ubuntu, Arch Linux, Fedora and openSUSE.

## Font Styles

| File | Style |
| :--- | :--- |
| `times.ttf` | Regular |
| `timesbd.ttf` | Bold |
| `timesi.ttf` | Italic |
| `timesbi.ttf` | Bold Italic |

## Installation via Package Manager

### Debian

```bash
sudo apt install ttf-mscorefonts-installer
```

> [!NOTE]
> The `contrib` repository must be enabled.

### Ubuntu / Linux Mint / Pop!_OS

```bash
sudo apt install ttf-mscorefonts-installer
```

> [!NOTE]
> On Ubuntu, the `multiverse` repository must be enabled.

### Arch Linux / Manjaro / EndeavourOS

```bash
yay -S ttf-ms-fonts
```

> [!NOTE]
> This package is available through the Arch User Repository (AUR).
> An AUR helper is required.

## Manual Installation

This method works on most Linux distributions, including Debian,
Ubuntu, Arch Linux, Fedora and openSUSE.

### 1. Install Dependencies

**Debian / Ubuntu**

```bash
sudo apt install wget cabextract fontconfig
```

**Arch Linux**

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
> The archive can be extracted directly using `cabextract`.

### 3. Install Fonts

```bash
mkdir -p ~/.local/share/fonts/TimesNewRoman
cabextract -L -d ~/.local/share/fonts/TimesNewRoman times32.exe
```

### 4. Update Font Cache

```bash
fc-cache -fv
```

### 5. Verify Installation

```bash
fc-match "Times New Roman"
```

To list all installed Times New Roman font styles:

```bash
fc-list | grep -i "Times New Roman"
```

## Font Locations

| Scope | Directory |
| :--- | :--- |
| Current user | `~/.local/share/fonts/` |
| All users | `/usr/local/share/fonts/` |
| Package-managed fonts | `/usr/share/fonts/` |

## Download

- [Times New Roman](https://sourceforge.net/projects/corefonts/files/the%20fonts/final/times32.exe/download)
- [Microsoft Core Fonts Collection](https://sourceforge.net/projects/corefonts/files/the%20fonts/final/)

## Compatibility

The fonts can be used in applications such as:

- LibreOffice
- ONLYOFFICE
- GIMP
- Inkscape
- Scribus
- Web browsers

Restart running applications after installation if necessary.

## License

Times New Roman is a proprietary font distributed under
Microsoft's original license terms.

The original font archive is provided by the Core Fonts project.
This repository is not affiliated with Microsoft.

The archived font version may differ from the version included
in modern Windows releases.
