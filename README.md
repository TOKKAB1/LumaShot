<p align="center">
  <img src="assets/icon.png" width="88" height="88" alt="LumaShot icon">
</p>
<h1 align="center">LumaShot</h1>
<p align="center"><strong>A screenshot. Just how you need it.</strong></p>
<p align="center">Select, annotate and record your screen.<br>A compact Windows app with a petrol-green interface, light and dark themes, and three languages.</p>
<p align="center">
  <img alt="Version v5.1.4" src="https://img.shields.io/badge/version-v5.1.4-118769">
  <img alt="Windows 10 and 11" src="https://img.shields.io/badge/Windows-10%20%7C%2011-0078D4">
  <img alt="Python 3.10 or newer" src="https://img.shields.io/badge/Python-3.10%2B-3776AB">
  <a href="LICENSE"><img alt="License: MIT" src="https://img.shields.io/badge/License-MIT-118769"></a>
  <img alt="Languages: Romanian, Russian, English" src="https://img.shields.io/badge/Languages-RO%20%7C%20RU%20%7C%20EN-118769">
</p>
<p align="center">
  <strong>English</strong> · <a href="docs/README.ro.md">Română</a> · <a href="docs/README.ru.md">Русский</a>
</p>
<p align="center">
  <a href="https://github.com/TOKKAB1/LumaShot/releases/latest"><img alt="Download for Windows" src="https://img.shields.io/badge/Download_for_Windows-Installer-118769?style=for-the-badge"></a>
</p>
<p align="center">
  <a href="https://github.com/TOKKAB1/LumaShot/archive/refs/heads/main.zip">Download source ZIP</a> ·
  <a href="#run-from-python">Run from Python</a> ·
  <a href="https://github.com/TOKKAB1/LumaShot/issues">Report an issue</a> · <a href="CHANGELOG.md">Changes</a>
</p>

![LumaShot 5.1.4 in English, light theme](assets/interface-en.png)

## What you can do

| Screenshots | Screen recording | Make it yours |
|---|---|---|
| Select a region across one or more monitors | Record a selected region to MP4 | Light and dark themes |
| Resize with eight selection handles | Pause and resume the same recording | Romanian, Russian and English |
| Draw, add text, highlight and number steps | Toggle microphone and computer audio independently | Editable global shortcuts |
| Edit annotations with Shift and object handles | Review before saving or discarding | Optional startup with Windows |
| Copy an image or a PNG file, or save as PNG/JPEG | Choose frame rate and quality; trim MP4 or export GIF with FFmpeg | Portable JSON preferences |
| Extract text and tables locally with Windows OCR | Save to the default folder or choose a location | Check for updates from GitHub |

Captures and OCR stay local. LumaShot has **no account, cloud upload or telemetry**. GitHub is contacted only for a manual or enabled startup update check and an update download you request.

## Install on Windows

On Windows 10 (2004+) or 11 x64, run [LumaShot-Setup-5.1.4-Windows-x64.exe](https://github.com/TOKKAB1/LumaShot/releases/download/v5.1.4/LumaShot-Setup-5.1.4-Windows-x64.exe) to install for the current user. Setup offers RO/RU/EN and an optional desktop shortcut.

For portable use, download [LumaShot.exe](https://github.com/TOKKAB1/LumaShot/releases/download/v5.1.4/LumaShot.exe) and run it from a writable folder. Both builds run without Python. [GitHub Releases](https://github.com/TOKKAB1/LumaShot/releases/latest) also provides SHA-256 checksums and source and license notices.

## Run from Python

Requires **Windows 10 version 2004+ or Windows 11** and **64-bit Python 3.10+**. Development and local checks used Python 3.14 and PySide6 6.12.0 on Windows.

1. Choose **Code → Download ZIP**, then extract the complete archive to a writable folder.
2. Open a terminal in that folder and run:

```powershell
python -m pip install -r requirements.txt
python LumaShot.py
```

Dependencies are pinned in [requirements.txt](requirements.txt): PySide6 and SoundCard. NumPy and CFFI are installed with SoundCard. Internet is needed to install dependencies; the application itself works locally.

The application lives in **one Python file**. Icons are embedded, so no separate icon package or image folder is needed to run it. You can also download [LumaShot.py](https://github.com/TOKKAB1/LumaShot/raw/refs/heads/main/LumaShot.py) alone and install `PySide6==6.12.0 SoundCard==0.4.6`. Keep the embedded license notices. [LumaShot.ico](LumaShot.ico) is used when building the EXE or assigning a Windows shortcut icon.

<details>
<summary>Use a separate Python environment</summary>

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe LumaShot.py
```

</details>

## Build a Windows EXE (optional)

Double-click [BUILD_LUMASHOT.bat](BUILD_LUMASHOT.bat) beside the Python file, icon
and requirements.txt. It creates an isolated `.lumashot-build` environment,
installs the build dependencies and produces **LumaShot.exe in the same folder**.
The executable's version follows APP_VERSION in the source. A 64-bit Python
installation and internet for dependency downloads are required. Build output
and personal settings are excluded by .gitignore; installers belong in Releases.

## Capture and annotate

Click **Select an area**, left-click the tray icon or use the area shortcut. Drag a region across one or more displays. The editor opens with **Move / resize** selected, eight selection handles and compact toolbars beside the capture.

Choose pen, line, arrow, rectangle, text, translucent highlight or numbered steps. Click the current color to open the **24-color palette** and stroke-width control. Copy with **Ctrl+C** or save with **Ctrl+S**. **Enter confirms text; it never copies or closes the capture.**

Set the text size in the editor and use **Shift+Enter** for another line. Hold **Shift** while drawing a line or arrow to snap to 45° increments. Use the zoom button or **Ctrl+wheel** to inspect details, **Space+drag** to pan and **Ctrl+0** to reset. The menu next to **Copy** can place a PNG file on the clipboard for File Explorer.

![Compact screenshot editor](assets/editor-demo.png)

In **Move / resize**, hold **Shift** and click an annotation to select it. Shift-drag the object or its handles to move or resize it. Lines and arrows have editable endpoints; other objects have bounding handles. **Shift + double-click** edits text. The palette and stroke width apply to the selected object; **Shift+Delete** removes it. Undo and redo cover drawing and editing. Handles are omitted from exported images.

![An annotation selected for editing](assets/object-editing.png)

| Key | Action |
|---|---|
| `Print Screen` / `Ctrl+Shift+F9` | Default area shortcuts, when available |
| `V` | Move or resize the selection |
| `P` / `L` / `A` / `R` | Pen / line / arrow / rectangle |
| `T` / `H` / `N` | Text / highlight / numbered step |
| `Shift` + drag | Edit a selected annotation in Move / resize |
| `Shift` + double-click | Edit annotation text |
| `Shift+Delete` | Delete the selected annotation |
| `Ctrl+Z` / `Ctrl+Y` | Undo / redo |
| `Ctrl+C` / `Ctrl+S` | Copy / save screenshot |
| `Esc` / right-click | Cancel capture; Esc first cancels active text editing |

**Full screen** captures the monitor under the cursor at native resolution. It opens the editor by default. In **Format**, choose immediate saving to skip the editor for full-screen captures. A region selection can span several monitors; it stays rectangular, including gaps between displays.

## Cursor in screenshots and recordings

The two cursor switches are independent:

- **General → Include the cursor in screenshots** controls region and full-screen images.
- **Record video → Include the cursor in recordings** controls the cursor and its movement in new videos.

The existing screenshot preference is preserved. The new video preference is
initially on; you can turn it off separately. Both save automatically in the
local JSON and survive restarting the app.

![Independent video cursor setting](assets/video-settings-en-light.png)

## Record, review, then save

1. Choose **Record video** or use its editable shortcut, initially **Ctrl+Shift+F11**.
2. Select a region. The compact bar appears above it; click **Start** or press the video shortcut again.
3. Toggle the microphone and computer audio independently. Both are initially off. Use **Pause / Resume** when needed; paused time is excluded from the saved video.
4. Click **Stop** or press the video shortcut to open the preview. Play, pause, seek or mute the preview without changing the recording.
5. Choose **Save… → Default folder** or **Choose location…**, or **Discard recording**. Canceling the save dialog keeps the draft available. Saving copies the MP4 without re-encoding.

![Recording bar](assets/recording-controls-en.png)

A thin **red border** marks the recording area and becomes amber while paused. The controls remain usable with the mouse. Windows capture exclusion keeps the bar, its tooltips and the border out of the recorded video. If exclusion is unavailable, the border moves outside the region; Start is blocked if the bar cannot be kept out of the video.

![Video review before saving](assets/video-review-en-light.png)

Video uses **MP4 / H.264** at the selected region's native resolution. Under **Record video**, choose 15, 20, 24, 30 or 60 fps and a quality profile. The defaults are 20 fps and Balanced. Odd dimensions are padded by one pixel, and audio targets AAC stereo at 48 kHz. Actual output depends on the encoder and available performance.

Recording and full-length MP4 saving work with the included media backend. To trim an MP4 or export a GIF of up to 30 seconds, install [FFmpeg](https://ffmpeg.org/download.html), put `ffmpeg.exe` on Windows `PATH`, then reopen the preview. When running from Python, `python -m pip install imageio-ffmpeg` is another way to provide FFmpeg.

Audio uses the default Windows microphone and playback device. After changing devices in Windows, switch the corresponding source off and on. Muted or paused sources release their audio input. Closing the preview asks whether to save or discard; quitting during recording waits for that choice too.

## Extract text from a screenshot

Select a region as usual, then click **Extract text** in the bottom action bar,
beside Copy and Save. There is no extra OCR hotkey. A separate window lets you
review or correct the result. Select part of the text and click **Copy text**,
or leave it unselected to copy everything. Closing that window returns to the
same capture, with its crop and annotations preserved.

The OCR window opens above the capture overlay and receives keyboard focus immediately.

Use **Select on image** to click a word or drag across a group of words. **Copy table** copies detected rows and columns as tab-separated text for spreadsheets.

![OCR button on the capture toolbar](assets/ocr-toolbar.png)

![Local OCR window](assets/ocr-en-light.png)

OCR reads the original selected pixels, without the toolbars or your annotations.
It uses Windows' built-in OCR locally through Windows PowerShell; no additional
Python package or OCR executable is needed. Available recognition languages depend
on the OCR language packs installed in Windows, independently of the interface
language. Choose an available language in the OCR window. If no packs are installed,
the app explains how to open Windows language settings. Blurry or small text may
need correction; handwriting and complex layouts are not guaranteed.

## Updates from GitHub

Open **Updates → Check for updates**. Optional checking at startup is **off by
default** and can be enabled there. Only stable releases from TOKKAB1/LumaShot are
used. The application does not download or install without your choice, and no
screenshots, OCR text or personal preferences are sent to GitHub.

![Update preferences](assets/updates-en-light.png)

When a newer version exists, read its changes and choose **Download update**.
The download is checked against the SHA-256 digest supplied by GitHub. Both an
installer EXE and a ZIP containing that installer are supported. Then choose
**Install and close LumaShot** to open the interactive installer after the app
exits. Finish any capture, recording or unsaved video review first. Closing the
update window cancels a download and removes its temporary files.

This updates the installed Windows application. Python source can still be
downloaded separately. To publish future compatible updates, see the
[maintainer's update guide](docs/UPDATES.md).

## Preferences and tray

| Tab | Options |
|---|---|
| General | Language, light/dark theme, startup with Windows, notifications, remembered area, screenshot cursor, capture folder |
| Global shortcuts | Independently enable, disable and change area, full-screen and video shortcuts |
| Format | PNG/JPEG, JPEG quality 1–100, full-screen editing or immediate save |
| Record video | Video cursor, microphone, computer audio, frame rate and quality |
| Updates | Manual checking and optional startup checks for GitHub releases |

Preferences save automatically; confirm shortcut changes with **Apply**. The full-screen shortcut starts disabled, with `Ctrl+Shift+F10` suggested. Occupied shortcuts produce an error while the previous working combination is retained.

**Left-click the tray icon:** select a region. **Right-click:** area capture, full screen, video, open LumaShot or quit. During recording, video becomes Stop and review, and screenshot actions are disabled. Closing the main window keeps the app in the tray when available; use **Quit** to exit completely. A second launch opens the existing instance.

Settings are stored atomically in **LumaShot.settings.json beside the script or EXE**. Keep that folder writable. Do not commit your personal JSON. Older Windows settings migrate on first launch without a JSON; a damaged JSON is preserved for recovery. Remembered regions are reused only for a matching display layout.

**Start with Windows** is optional and off by default. It starts LumaShot in the tray at sign-in. After moving the application or its Python environment, turn the option off and on to update its path.

<details>
<summary>Dark theme</summary>

![LumaShot in dark mode](assets/interface-en-dark.png)

![Video settings in dark mode](assets/video-settings-en-dark.png)

</details>

## Current limits

- Windows only. Mixed-DPI layouts, HDR, physical audio devices and device permissions need checking on the target PC. Very large regions depend on encoder limits and performance.
- Protected video/audio may not be capturable. Scrolling capture, automatic window selection and magnifier/zoom are not included.
- Recordings stay in temporary storage until saved or discarded; the preview is not a crash-recovery system.
- Windows clipboard history or cloud sync, if enabled, is managed by Windows.

Qt/FFmpeg may print codec discovery messages about unavailable AV1 encoders even when recording with H.264, or `track 0: codec frame size is not set`. These messages alone do not indicate a failed recording. Actual recording errors are shown in the app. The built EXE opens without a console.

## License

Original LumaShot code, documentation and app artwork are under the [MIT license](LICENSE), copyright © 2026 TOKKAB1. Use, modification and redistribution, including commercial use, are allowed with the license and copyright notice retained.

Embedded [Lucide](https://lucide.dev/) icons retain their ISC/MIT notices. PySide6/Qt, SoundCard and other dependencies retain their own licenses; LumaShot's MIT license does not replace them. See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

LumaShot is an independent project inspired by the capture workflow of Lightshot and annotation tools of Greenshot. It does not include their code, branding or binaries and is not affiliated with either project.
