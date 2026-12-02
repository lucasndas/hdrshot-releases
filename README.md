<p align="center">
  <img src="docs/img/icone.png" width="88" alt="">
</p>

<h1 align="center">hdrshot</h1>

<p align="center">
  <b>English</b> &nbsp;|&nbsp; <a href="README.pt-BR.md">Português</a>
</p>

<p align="center">
  Screen capture for Windows with the right colors in HDR.<br>
  Instant screenshots with annotations, GIF and video, in a light app that lives in the tray.
</p>

<p align="center">
  <a href="https://github.com/lucasndas/hdrshot-releases/releases/latest"><b>Download for Windows</b></a>
  &nbsp;&nbsp;&nbsp;
  <a href="https://github.com/lucasndas/hdrshot-releases/releases">All versions</a>
</p>

<p align="center">
  <img src="docs/img/demo-en.gif" width="860" alt="Print Screen freezes the screen, a region is selected, an arrow is drawn and the image is copied">
</p>

## Press Print Screen, then paste

The screen freezes, you drag to pick a region and, when you let go, the image is already on the clipboard. Ctrl+V works right away, with no waiting for the app to save anything.

Hover a window, a panel or even a button inside your browser and click: hdrshot selects the whole element. The mouse wheel moves up and down between levels (button, panel, window).

<p align="center">
  <img src="docs/img/print-en.png" width="860" alt="Selection over a chart with a red arrow, rectangle and text, and the toolbar beside it">
</p>

After selecting, you can adjust the edges and annotate: pencil, line, arrow, rectangle, highlighter and text, in eight colors, with undo. Copying is still just Enter.

## The right colors in HDR

With HDR on, many capture tools produce washed-out screenshots because they read the screen through the old Windows format. hdrshot captures the full HDR image and converts it for the screenshot using your monitor's white level. The result looks just like what you see, even on top of full-screen games.

## Video and GIF

<p align="center">
  <img src="docs/img/gravando-en.png" width="860" alt="Region outlined in red with the recording bar: time, computer sound, microphone, pause and stop">
</p>

- **MP4 video** (H.264 or HEVC) using your graphics card's hardware encoder, with computer sound and microphone. Both can be turned on and off while recording.
- **Pick the microphone** in Settings, in the tray icon menu or by right-clicking the microphone on the recording bar. You can switch in the middle of a recording.
- **GIF** with colors picked frame by frame; each frame only stores what changed, so files stay small.
- Record a region, a window (followed if you move it) or the full screen. Recording spans monitors and pauses by itself if the recorded window is minimized.

## Settings

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: light)" srcset="docs/img/config-atalhos-claro-en.png">
    <img src="docs/img/config-atalhos-escuro-en.png" width="720" alt="hdrshot Settings, shortcuts page">
  </picture>
</p>

Every change applies right away, with no save button. Shortcuts are configurable and hdrshot tells you when one is already taken by another program. The window follows the Windows light or dark theme, and the whole app speaks English and Portuguese (Automatic follows the Windows language).

| Default shortcut | What it does |
|---|---|
| Print Screen | Screenshot of a region |
| Shift+Print Screen | Record video |
| Ctrl+Shift+Print Screen | Record GIF |
| Ctrl+Shift+F9 / F10 | Pause / stop recording |
| Ctrl+Shift+F7 / F8 | Computer sound / microphone |

## Install

1. Download **hdrshot-setup-*version*.exe** from the [latest version](https://github.com/lucasndas/hdrshot-releases/releases/latest).
2. Open the installer. It installs just for your user, without asking for an administrator password.
3. hdrshot lives in the tray, next to the clock. Right-click it to open Settings.

Rather not install? Download **hdrshot.exe** from the same page and open it directly.

**"Windows protected your PC"**: the installer isn't digitally signed yet, so Windows shows this warning the first time. Click *More info* and then *Run anyway*.

**Does Print Screen open the Snipping Tool?** On the General page in Settings, hdrshot shows a warning and fixes it in one click.

## Updates

The installed hdrshot checks for new versions on its own and lets you know with a notification; one click updates and reopens it. After updating, another notification shows what changed, and the What's new page in Settings keeps the history of every version. You can turn the checks off in Settings → General.

## Requirements

Windows 10 or 11, 64-bit. On "N" editions of Windows, video recording needs the Media Feature Pack.

## Licenses

hdrshot uses the [IBM Plex Sans](https://github.com/IBM/plex) font (SIL Open Font License).
