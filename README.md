<p align="center"><img src="images/icon.png" width="76" alt=""></p>
<h1 align="center">Liquid Glass for Windows</h1>
<p align="center">Keep music, quick controls and an animated clock within reach on your Windows desktop.</p>
<p align="center">
  <strong><a href="https://github.com/singodiya/liquid-glass-windows/releases/download/v1.0/LiquidGlass.exe">Download EXE · 779.5 KiB</a></strong> &nbsp; · &nbsp;
  <a href="https://github.com/singodiya/liquid-glass-windows/releases/tag/v1.0">Release notes v1.0</a> &nbsp; · &nbsp;
  <a href="https://github.com/singodiya/liquid-glass-windows/releases/download/v1.0/SHA256SUMS.txt">SHA-256</a>
</p>
<p align="center"><strong>Windows 11 x64</strong> &nbsp; · &nbsp; Portable EXE · Unsigned build &nbsp; · &nbsp; Singodiya Labs</p>

![Liquid Glass on Windows with a music player, animated clock, battery and device controls](images/social-preview.jpg)

## Set up your desktop

1. Save **LiquidGlass.exe** in a folder you plan to keep and open it. The first launch adds Horizon, Now Playing and Control Center.
2. Choose a design from the gallery and select **Add to desktop**. Close the gallery when you finish. The droplet in the system tray opens it again.
3. Drag the glass to move a widget or drag its lower-right corner to resize. Right-click to lock the layout while keeping buttons and sliders active.

**Start with Windows** is enabled on first launch. Turn it off in Settings or the tray menu. **Reduce background activity** is also enabled by default.

## Customize your widgets

Choose from 60 layouts across 12 categories. Set the finish, tint, opacity and corners for each widget. Give the volume, brightness and music sliders their own colors.

<p align="center">
  <img src="images/desktop.png" width="49%" alt="Example desktop with six widgets and sample data">
  <img src="images/controls.png" width="49%" alt="Control Center editor with horizontal and vertical choices">
</p>

- **Music** follows compatible Windows media sessions. Drag the timeline to seek or use the 15-second skips when the player supports them. Settings lets you clear the last saved song and cover.
- **Controls** adjust the default audio device and a compatible laptop display. Some external monitors report brightness as unavailable.
- **Connections** shows Wi-Fi and Bluetooth devices together. Each half opens its Windows settings.
- **Clock** supports animated Horizon waves, time zones and 12- or 24-hour time.

The desktop above pairs Liquid Glass with [Liquid Wallpaper](https://github.com/singodiya/liquid-wallpaper-windows). You can keep your existing background.

## Remove the app

Turn off **Start with Windows**, select **Exit Liquid Glass** in the tray and delete the EXE. Preferences remain in `%LOCALAPPDATA%\Singodiya Labs\Liquid Glass` if you want to use them again.

## Verify the download

This portable Windows build is unsigned. Open PowerShell in the download folder and compare the result with [SHA256SUMS.txt](https://github.com/singodiya/liquid-glass-windows/releases/download/v1.0/SHA256SUMS.txt).

```powershell
Get-FileHash .\LiquidGlass.exe -Algorithm SHA256
```

[Report an issue](https://github.com/singodiya/liquid-glass-windows/issues/new) with your Windows version, app version and steps to reproduce it. Hide personal details in screenshots.

---

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/wordmark-dark.png">
    <img src="images/wordmark-light.svg" width="152" alt="Singodiya Labs">
  </picture>
</p>
<p align="center">
  <a href="https://github.com/singodiya/liquid-glass-android">Liquid Glass for Android</a> &nbsp; · &nbsp; <a href="https://github.com/singodiya/liquid-wallpaper-windows">Liquid Wallpaper for Windows</a>
</p>
