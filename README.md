# KDE Plasma Dotfiles

> My personal KDE Plasma setup for **Kubuntu 26.04**, focused on a clean, modern, and productivity-oriented desktop.

![Desktop Preview](screenshots/desktop.png)

---

## ✨ Features

- KDE Plasma 6 desktop
- Custom floating panel
- Rounded window appearance
- Audio Visualizer integration
- Custom wallpapers
- Weather widgets
- Network speed monitor
- Window title widget
- Productivity-focused desktop layout

---

## 📸 Screenshots

| Desktop | Launcher |
|---------|----------|
| ![](screenshots/desktop.png) | ![](screenshots/launcher.png) |

| Terminal | Widgets |
|----------|---------|
| ![](screenshots/terminal.png) | ![](screenshots/widgets.png) |

---

# 🖥️ System

| Component | Value |
|-----------|-------|
| OS | Kubuntu 26.04 |
| Desktop Environment | KDE Plasma 6 |
| Terminal | Konsole |
| Global Theme | Breeze |
| Plasma Theme | Default |
| Icons | Breeze |
| Cursor | Breeze Light |
| UI Font | Noto Sans |
| Monospace Font | DejaVu Sans Mono |

---

# 📂 Repository Structure

```
.
├── .config/
├── .local/
├── wallpapers/
├── screenshots/
├── .gitignore
└── README.md
```

---

# 🚀 Installation

Clone the repository

```bash
git clone https://github.com/Praveencity/dotfiles.git
cd dotfiles
```

Copy the configuration files

```bash
cp -r .config ~/
cp -r .local ~/
```

Restart Plasma

```bash
systemctl --user restart plasma-plasmashell
```

or simply **log out and log back in**.

---

# 🔧 Required Widgets

Install the following widgets before copying the configuration.

| Widget | Source |
|--------|--------|
| Andromeda Launcher | KDE Store |
| KDE Control Station | KDE Store |
| HTML Clock | KDE Store |
| Audio Visualizer | GitHub |
| Panel Colorizer | GitHub |
| Extended Panel Spacer | GitHub |
| NetSpeed Widget | KDE Store |
| Advanced Weather Widget | KDE Store |
| CatWalk | KDE Store |
| KStats | KDE Store |
| Window Title | KDE Store |
| Plasma Music Toolbar | KDE Store |
| Weather Widget Plus | KDE Store |

---

# 🎨 Themes & Appearance

| Component | Name |
|----------|------|
| Global Theme | Breeze |
| Plasma Theme | Default |
| Icons | Breeze |
| Cursor | Breeze Light |
| UI Font | Noto Sans |
| Monospace Font | DejaVu Sans Mono |

---

# 🖼 Wallpapers

Wallpapers used in this setup are available inside the `wallpapers/` directory.

---

# ⚠️ Notes

- This repository contains only my personal configuration files.
- Third-party widgets, themes, icons, and fonts must be installed separately from their official sources.
- Some visual elements may vary depending on your Plasma version and installed packages.

---

# 🙏 Credits

This setup would not be possible without the amazing work of the KDE community and widget developers.

### KDE

- KDE Plasma

### Widgets

- Andromeda Launcher
- KDE Control Station
- HTML Clock
- Luis Bocanegra
  - Audio Visualizer
  - Panel Colorizer
  - Extended Panel Spacer
- NetSpeed Widget
- Advanced Weather Widget
- CatWalk
- KStats
- Window Title
- Plasma Music Toolbar
- Weather Widget Plus

---

# 📄 License

This repository contains my own configuration files.

Please respect the licenses of all third-party widgets, themes, icons, and fonts used in this setup.

---

## ⭐ If you like this setup

Feel free to **star** the repository if you found it useful.

Contributions, suggestions, and improvements are always welcome.
