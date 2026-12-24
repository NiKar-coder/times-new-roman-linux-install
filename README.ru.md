# Times New Roman для Linux — скачивание и установка

[English](README.md) | **Русский**

![Platform](https://img.shields.io/badge/Platform-Linux-FCC624?logo=linux&logoColor=black)
![Format](https://img.shields.io/badge/Font-TTF-blue)
![License](https://img.shields.io/badge/License-Proprietary-orange)

Руководство по скачиванию и установке оригинального
шрифта Microsoft Times New Roman в формате TrueType (.ttf)
в операционных системах Linux.

Поддерживаются Debian, Ubuntu, Linux Mint, Pop!_OS,
Arch Linux, Manjaro, EndeavourOS, Fedora, openSUSE
и другие дистрибутивы Linux.

## Содержание

- [Начертания шрифта](#начертания-шрифта)
- [Установка через пакетный менеджер](#установка-через-пакетный-менеджер)
- [Ручная установка](#ручная-установка)
- [Расположение шрифтов](#расположение-шрифтов)
- [Скачать](#скачать)
- [Совместимость](#совместимость)
- [Часто задаваемые вопросы](#часто-задаваемые-вопросы)
- [Лицензия](#лицензия)

## Начертания шрифта

| Файл | Начертание |
| :--- | :--- |
| `times.ttf` | Обычный (Regular) |
| `timesbd.ttf` | Полужирный (Bold) |
| `timesi.ttf` | Курсив (Italic) |
| `timesbi.ttf` | Полужирный курсив (Bold Italic) |

## Установка через пакетный менеджер

### Debian

```bash
sudo apt update
sudo apt install ttf-mscorefonts-installer
```

> [!NOTE]
> Необходимо подключить репозиторий `contrib`.

### Ubuntu / Linux Mint / Pop!_OS

```bash
sudo apt update
sudo apt install ttf-mscorefonts-installer
```

> [!NOTE]
> В Ubuntu необходимо подключить репозиторий `multiverse`.

### Arch Linux / Manjaro / EndeavourOS

С помощью `yay`:

```bash
yay -S ttf-ms-fonts
```

С помощью `paru`:

```bash
paru -S ttf-ms-fonts
```

> [!NOTE]
> Пакет доступен в Arch User Repository (AUR).
> Необходимо установить соответствующий AUR-помощник.

## Ручная установка

Универсальный способ установки оригинального шрифта
Times New Roman практически в любом дистрибутиве Linux.

### 1. Установка зависимостей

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

### 2. Скачивание оригинального архива

```bash
wget https://downloads.sourceforge.net/corefonts/times32.exe
```

> [!TIP]
> Несмотря на расширение `.exe`, устанавливать Wine
> или запускать Windows-программу не требуется.
> Файлы шрифтов извлекаются с помощью `cabextract`.

### 3. Извлечение файлов шрифтов

```bash
mkdir -p TimesNewRoman
cabextract -L -d TimesNewRoman times32.exe
```

### 4. Установка шрифтов

Для текущего пользователя:

```bash
mkdir -p ~/.local/share/fonts/TimesNewRoman
cp TimesNewRoman/*.ttf ~/.local/share/fonts/TimesNewRoman/
```

Альтернативный вариант — установка для всех пользователей:

```bash
sudo mkdir -p /usr/local/share/fonts/TimesNewRoman
sudo cp TimesNewRoman/*.ttf /usr/local/share/fonts/TimesNewRoman/
```

### 5. Обновление кэша шрифтов

```bash
fc-cache -fv
```

### 6. Проверка установки

```bash
fc-match "Times New Roman"
```

Убедитесь, что команда выводит Times New Roman,
а не заменяющий его шрифт.

Для отображения всех установленных начертаний:

```bash
fc-list | grep -i "Times New Roman"
```

## Расположение шрифтов

| Каталог | Назначение |
| :--- | :--- |
| `~/.local/share/fonts/` | Для текущего пользователя |
| `/usr/local/share/fonts/` | Для всех пользователей |
| `/usr/share/fonts/` | Шрифты пакетного менеджера |

> [!IMPORTANT]
> При ручной установке шрифтов рекомендуется использовать
> `~/.local/share/fonts/` или `/usr/local/share/fonts/`.

## Скачать

- [Скачать оригинальный Times New Roman](https://sourceforge.net/projects/corefonts/files/the%20fonts/final/times32.exe/download)
- [Коллекция шрифтов Microsoft Core Fonts](https://sourceforge.net/projects/corefonts/files/the%20fonts/final/)
- [Пакет для Debian](https://packages.debian.org/ttf-mscorefonts-installer)
- [Пакет для Arch Linux (AUR)](https://aur.archlinux.org/packages/ttf-ms-fonts)

## Совместимость

### Приложения

- LibreOffice
- ONLYOFFICE
- GIMP
- Inkscape
- Scribus
- Mozilla Firefox
- Google Chrome
- Chromium

### Графические окружения

- KDE Plasma
- GNOME
- Cinnamon
- XFCE
- MATE
- LXQt
- COSMIC

После установки шрифтов при необходимости
перезапустите запущенные приложения.

## Часто задаваемые вопросы

### Можно ли установить Times New Roman в Linux?

Да. Формат TrueType (.ttf) поддерживается операционными
системами Linux, Windows и macOS.

### Как установить Times New Roman в LibreOffice?

Установите шрифты одним из описанных выше способов
и перезапустите LibreOffice.

### Нужен ли Wine для установки?

Нет. Для извлечения файлов шрифтов из оригинального
архива достаточно утилиты `cabextract`.

### Можно ли скопировать Times New Roman из Windows?

Можно при соблюдении применимых условий
лицензии Microsoft.

Шрифты Windows находятся в каталоге:

```text
C:\Windows\Fonts
```

### Является ли Times New Roman свободным шрифтом?

Нет. Times New Roman является проприетарным шрифтом.

### Почему Times New Roman не отображается в приложениях?

Обновите кэш шрифтов:

```bash
fc-cache -fv
```

Затем перезапустите приложение и проверьте установку:

```bash
fc-match "Times New Roman"
```

### Какая версия Times New Roman устанавливается?

Архив Microsoft Core Fonts содержит более старую
версию Times New Roman. Она может отличаться от версии,
поставляемой с современными выпусками Windows.

## Лицензия

Times New Roman является проприетарным шрифтом
и распространяется на условиях оригинальной
лицензии Microsoft.

Оригинальный архив доступен в рамках проекта
Microsoft Core Fonts на SourceForge.

Данный репозиторий содержит инструкции по установке
и ссылки на оригинальные дистрибутивы шрифтов.

Проект не связан с Microsoft, не одобрен
и не спонсируется данной компанией.

---

Если данное руководство оказалось полезным,
вы можете поставить звезду репозиторию.
