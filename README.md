<div align="center">

# KDE Plasma Dotfiles

*A clean, modern and productivity-focused KDE Plasma setup for Kubuntu 26.04.*

![GitHub last commit](https://img.shields.io/github/last-commit/bhandaripraveen/dotfiles?style=for-the-badge)
![GitHub Repo stars](https://img.shields.io/github/stars/bhandaripraveen/dotfiles?style=for-the-badge)
![GitHub forks](https://img.shields.io/github/forks/bhandaripraveen/dotfiles?style=for-the-badge)
![GitHub license](https://img.shields.io/github/license/bhandaripraveen/dotfiles?style=for-the-badge)

</div>

---

# 🖼 Preview

<p align="center">
<img src="screenshots/desktop.png" width="90%">
</p>

---

# ✨ Features

- 🎨 Modern KDE Plasma 6 desktop
- 🚀 Floating panel
- 🎵 Kurve Audio Visualizer
- 🌤 Advanced Weather Widget
- 📊 Network speed monitor
- 🖥 Window title widget
- 🎼 Music toolbar
- 🖼 Custom wallpapers
- ⚡ Productivity-focused layout

---

# 📷 Screenshots

| Desktop | Launcher |
|:-------:|:--------:|
| ![](screenshots/desktop.png) | ![](screenshots/launcher.png) |

| Terminal | Widgets |
|:--------:|:-------:|
| ![](screenshots/terminal.png) | ![](screenshots/widgets.png) |

---

# 🖥 System

| Component | Value |
|-----------|-------|
| OS | Kubuntu 26.04 |
| Desktop | KDE Plasma 6 |
| Terminal | Konsole |
| Global Theme | Breeze |
| Plasma Theme | Default |
| Icons | Breeze |
| Cursor | Breeze Light |
| UI Font | Noto Sans |
| Monospace Font | DejaVu Sans Mono |

---

# 📂 Repository Structure

```text
.
├── .config
├── .local
├── wallpapers
├── screenshots
├── README.md
├── LICENSE
└── .gitignore
```

---

# 🚀 Installation

Clone the repository

```bash
git clone https://github.com/bhandaripraveen/dotfiles.git
cd dotfiles
```

Copy the configuration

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

<details>
<summary><h2>🔧 Required Widgets (Click to expand)</h2></summary>

| Widget | Install From |
|---------|--------------|
| Andromeda Launcher | [GitHub](https://github.com/EliverLara/AndromedaLauncher) |
| KDE Control Station | [GitHub](https://github.com/EliverLara/kde-control-station/tree/plasma6) |
| Overview Widget | [Project Website](https://himdek.com/Overview-Widget-for-Plasma/) |
| HTML Clock | [GitHub](https://github.com/MarcinOrlowski/html-clock-plasmoid) |
| Kurve (Audio Visualizer) | [GitHub](https://github.com/luisbocanegra/kurve) |
| Panel Colorizer | [GitHub](https://github.com/luisbocanegra/plasma-panel-colorizer) |
| Panel Spacer Extended | [GitHub](https://github.com/luisbocanegra/plasma-panel-spacer-extended) |
| Netspeed Widget | [GitHub](https://github.com/dfaust/plasma-applet-netspeed-widget) |
| Advanced Weather Widget | [GitHub](https://github.com/pnedyalkov91/advanced-weather-widget) |
| Ginti | [GitHub](https://github.com/dhruv8sh/plasma6-desktopindicator-gnome) |
| KStats | [GitHub](https://github.com/oowl/kstats) |
| Shutdown or Switch | [GitHub](https://github.com/Davide-sd/shutdown_or_switch) |
| Window Title | [GitHub](https://github.com/psifidotos/applet-window-title) |
| PlasMusic Toolbar | [GitHub](https://github.com/ccatterina/plasmusic-toolbar) |
| Weather Widget Plus | [GitHub](https://github.com/tully-t/weather-widget-plus) |

</details>

---

# 🎨 Appearance

| Component | Theme |
|-----------|-------|
| Global Theme | Breeze |
| Plasma Theme | Default |
| Icons | Breeze |
| Cursor | Breeze Light |
| UI Font | Noto Sans |
| Monospace Font | DejaVu Sans Mono |

---

# 🖼 Wallpapers

The wallpapers used in this setup are available inside the **wallpapers** directory.

---

# 📦 Applications

- Konsole
- Dolphin
- Firefox
- KDE Plasma

---

# ⚠ Notes

- This repository contains only my configuration files.
- Third-party widgets are **not** included.
- Install the required widgets before copying the configuration.
- The appearance may vary slightly depending on your Plasma version.

---

# 🙏 Credits

## KDE

- KDE Plasma Team

## Widget Developers

- Eliver Lara
- Luis Bocanegra
- Himprakash Deka
- Marcin Orlowski
- Petar Nedyalkov
- Claudio Catterina
- Dhruvesh Surolia
- Jun Ouyang
- Daniel Faust
- Tully Turk & Contributors

Thank you to all the KDE developers and widget authors for their amazing work.

---

# ⭐ Support

If you like this setup, please consider giving this repository a ⭐.

Suggestions, issues and pull requests are always welcome.

---

# 📄 License

This repository contains my own KDE Plasma configuration files.

Please respect the licenses of all third-party widgets, themes, icons, fonts and wallpapers used in this setup.

---

<div align="center">

Made with KDE Plasma

</div>
