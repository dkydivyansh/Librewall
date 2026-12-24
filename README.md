<div align="center">

<img src="https://librewall.dkydivyansh.com/launcher.png" width="90" alt="Librewall Logo">

# Librewall

**The open-source, high-performance alternative to proprietary wallpaper engines.**

LibreWall is transitioning from its current Python/Qt architecture to a native Rust core. The primary goals of this rewrite are to drastically reduce background resource usage (RAM/CPU), improve startup times, simplify distribution with self-contained native binaries, and establish a clean, maintainable foundation 

[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)](https://www.gnu.org/licenses/gpl-3.0)
[![Platform](https://img.shields.io/badge/platform-Windows-lightgrey)](https://github.com/dkydivyansh/Librewall)
[![Status](https://img.shields.io/badge/status-Active_Development-green)]()
<br>

<a href="https://apps.microsoft.com/detail/9mvprwrk1cs6?referrer=appbadge&mode=full" target="_blank" rel="noopener noreferrer">
  <img src="https://get.microsoft.com/images/en-us%20dark.svg" width="200" alt="Get it from Microsoft Store"/>
</a>

<a href="https://librewall.dkydivyansh.com" target="_blank" rel="noopener noreferrer">
  <img src="https://github.com/dkydivyansh/Librewall/blob/5b307220b390c686c1c29037e0f87b3c541e40d4/asset/button_download-direct.png" width="200" alt="Download Direct"/>
</a>

</div>

## Showcase

| | |
| :---: | :---: |
| **3D Wallpapers**<br><br><img src="./asset/3d-wallpapers.gif" alt="3D Model Wallpaper" width="350"> | **Live Wallpapers**<br><br><img src="./asset/video-wallpapers.gif" alt="Wallpaper Customization" width="350"> |
| **Interactive Web/App Integration**<br><br><img src="./asset/Interactive.gif" alt="Web App Preview" width="350"> | **Widgets**<br><br><img src="./asset/widgets.gif" alt="Widgets" width="350"> |
| **Custom Cursors**<br><br><img src="./asset/cursor.png" alt="Custom Cursors" width="350"> | |

## Features

Librewall supports a wide range of media types and customization options:

* **Video Support:** Seamlessly render high-quality video loops as wallpapers.
* **Interactive Webpages:** Run HTML/CSS/JS applications directly on the desktop.
* **Animated 3D Models:** Render real-time 3D scenes.
* **Future Updates:** Additional format support is currently in development.

## Performance

We prioritize system efficiency to ensure the wallpaper does not interfere with work or gaming:

* **Fullscreen Detection:** Wallpaper playback automatically pauses when fullscreen applications or games are running to free up GPU resources.
* **Foreground Rules:** Users can set specific playback rules based on the currently active foreground application.
* **Battery Saver:** Playback can be configured to pause automatically when the device is running on battery power (Laptops).

## Automation & API

Librewall is designed for power users and developers who want full control over their environment:

* **CLI Support:** Control the wallpaper engine using command-line arguments from the terminal.
* **Scripting Integration:** Integrate Librewall with external scripts (Python, Bash, etc.) via the Librewall API to trigger wallpaper changes based on system events.
* **API Support:** A full API is currently in development to allow for deeper programmatic control and plugin support.

## Contributing

This is an open-source project, and contributions are highly encouraged. We welcome help in the following areas:

* Improving the backend engine and rendering pipeline.
* Enhancing the user interface for the configuration dashboard.
* Implementing new features or format support.

## Build

For detailed instructions on setting up the environment, installing dependencies, and compiling the application from source, please refer to the **[Build Guide](./BUILD.md)** (BUILD.md).

## License

Librewall is licensed under the **GPL-v3** (GNU General Public License v3.0).
