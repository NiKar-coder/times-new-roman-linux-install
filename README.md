# Microsoft Core Fonts — Installation

Install Microsoft TrueType Core Fonts, including Times New Roman,
Arial, Verdana, Georgia and Courier New.

## Debian

```bash
sudo apt install ttf-mscorefonts-installer
```

> [!NOTE]
> The `contrib` repository must be enabled.

## Ubuntu / Linux Mint / Pop!_OS

```bash
sudo apt install ttf-mscorefonts-installer
```

> [!NOTE]
> On Ubuntu, the `multiverse` repository must be enabled.

## Arch Linux / Manjaro / EndeavourOS

```bash
yay -S ttf-ms-fonts
```

> [!NOTE]
> This package is available through the AUR.

## Fedora / openSUSE / Other Linux Distributions

Install the `.ttf` files manually:

```bash
mkdir -p ~/.local/share/fonts/Microsoft
```

Copy the font files into the directory:

```text
~/.local/share/fonts/Microsoft/
```

## Update Font Cache

```bash
fc-cache -fv
```

## Verify Installation

```bash
fc-match "Times New Roman"
```

## License

Microsoft fonts are proprietary and remain subject to their
original license terms.
