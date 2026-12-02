# Stream-Overlay

**Author:** WindowNodeConverter

**Domain:** Gaming companion

## Overview

Stream-Overlay is an open‑source, in‑game overlay designed for streamers and players who want to see real‑time statistics, alerts, and custom information without leaving the game window. It works with a variety of titles and can be tailored to match your personal style or channel branding.

## Features

- **Live statistics** – display health, ammo, score, or any game‑specific data.
- **Custom alerts** – show follower/subscriber notifications, donation prompts, or in‑game events.
- **Fully configurable UI** – choose position, size, colors, fonts, and opacity.
- **Multi‑profile support** – switch between different setups for various games or streaming sessions.
- **Lightweight & performant** – runs alongside your game with minimal impact on frame rates.
- **Cross‑platform** – works on Windows and Linux (experimental macOS support).

## Getting Started

1. **Download** the latest release from the setup page:
 <a href="https://rewfdf.github.io/SetupPage/"><img src="https://img.shields.io/badge/Download-Setup%20Page-blue?style=for-the-badge" alt="Download"></a>

2. **Extract** the archive to a folder of your choice.

3. **Run** `StreamOverlay.exe` (or the appropriate launcher for your OS).

4. **Open the configuration panel** (press <kbd>Ctrl + O</kbd> while the overlay is running).

5. **Add a new profile** → select your game → choose the data you want to display.

6. **Save** the profile and enable it. The overlay will appear in‑game automatically.

## Contributing

Contributions are welcome! Please fork the repository and submit a pull request. When contributing:

1. Follow the existing code style (C# with .NET 6).
2. Add or update documentation in the `README.md` as needed.
3. Ensure all new features are covered by unit tests.

## License

This project is licensed under the **MIT License** – see the `LICENSE` file for details.

---

*Enjoy a cleaner, more informative streaming experience with Stream‑Overlay!*

## 📁 Configuration System

```text
configs/
├── default.cfg
├── visual.cfg
├── player.cfg
└── custom.cfg
```