<p align="center">
  <strong><a href="https://github.com/FiL-Design-Ai/FiL-SmartPad/releases/download/v1.1.0/FiL-SmartPad-1.1.0-Windows.zip">Download for Windows</a></strong> · <a href="https://github.com/FiL-Design-Ai/FiL-SmartPad/releases/tag/v1.1.0">v1.1.0</a> · <a href="docs/ru.md">Русский</a>
</p>

![FiL SmartPad — touchpad control for Windows](docs/cover.jpg)

<p align="center">
  <strong>Cross the screen with one small slide.</strong><br>
  Hold one finger on your touchpad, slide it a little, then keep it still.<br>
  The pointer keeps moving until you lift your finger or return to the start.
</p>

![SmartPad moves the pointer, scrolls the sheet and enters 725 in cell C11](docs/demo-en.gif)

<p align="center"><a href="docs/demo-en.gif">View animation</a> · 12 seconds · Simulated touches processed by SmartPad 1.1.0</p>

## Try it in a minute

1. **[Download the ZIP (15.5 MB)](https://github.com/FiL-Design-Ai/FiL-SmartPad/releases/download/v1.1.0/FiL-SmartPad-1.1.0-Windows.zip)**, extract it and run `FiL-SmartPad.exe`. No installation or administrator privileges needed. The executable is unsigned. [Check the ZIP’s SHA-256](https://github.com/FiL-Design-Ai/FiL-SmartPad/releases/tag/v1.1.0).
2. Choose **One-handed → Test gestures**. Hold for **350 ms** near the center, then slide right about a fifth of the pad’s width. Watch the indicator. SmartPad pauses its commands during the test. Windows gestures stay active.
3. Press <kbd>Esc</kbd> and try it on the desktop. To scroll, lift your finger and start a new touch **on the right edge**. Slide down slightly and hold. Lift to stop.

## Set up the way you work

| Touchpad map | Gesture tutorial |
| :--- | :--- |
| [![Touchpad map with the scrolling strip highlighted on the right](docs/map.png)](docs/map.png) | [![Four-finger swipe with a step-by-step guide](docs/gestures.png)](docs/gestures.png) |
| Place up to two strips on each edge. Use them for scrolling, volume or brightness. | Practice three- and four-finger swipes before assigning them to actions. |

**Reading a long document?** Choose **Reading** for slower scrolling and a wider target along the right edge. Hold the top-left or bottom-left corner to jump to the beginning or end in supported apps.

**Working in a spreadsheet?** Select a cell, press <kbd>Ctrl</kbd> + <kbd>Alt</kbd> + <kbd>N</kbd> and use the touchpad as a number pad. Bind profiles to apps to switch automatically.

**Watching a video?** The **Media** profile puts brightness on the left and volume on the right. Keep the floating widget nearby to pause SmartPad or switch profiles.

### The floating widget in action

![Widen the scrolling strip, use the widget to change pointer speed, then pause and resume SmartPad](docs/interface-en.gif)

<p align="center"><a href="docs/interface-en.gif">View full size</a> · 16 seconds · Roll the mouse wheel over the arrow to change pointer speed.</p>

<details>
<summary><strong>See the control panel and change the language</strong></summary>

![FiL SmartPad home screen with the One-handed profile](docs/home.png)

Open **Home → General settings → Display language**. Choose English, Русский or Auto. Auto selects Russian when the Windows display language is Russian and English otherwise.

</details>

<details>
<summary><strong>Shortcuts, pause and updates</strong></summary>

| Default shortcut | Action |
| --- | --- |
| <kbd>Ctrl</kbd> + <kbd>Alt</kbd> + <kbd>F10</kbd> | Pause or resume SmartPad |
| <kbd>Ctrl</kbd> + <kbd>Alt</kbd> + <kbd>N</kbd> | Toggle NumPad for the active field |
| <kbd>Ctrl</kbd> + <kbd>Alt</kbd> + <kbd>D</kbd> | Toggle drag lock when enabled |
| <kbd>Esc</kbd> | Close NumPad or release a locked drag |

If another app uses a shortcut, try the widget or tray menu. Closing the window keeps SmartPad running. Before updating, choose **Exit** from the tray menu, then run the new version.

</details>

<details>
<summary><strong>Will it work on my laptop?</strong></summary>

SmartPad runs on Windows with .NET Framework 4.8. Touch gestures need a touchpad that reports contact coordinates through Raw Input. If **Test gestures** shows no contacts, you can still use the on-screen NumPad and drag lock.

Brightness control requires a compatible built-in display. Auto-pause with an external mouse requires Windows 11 24H2 or later. Windows may also respond to a gesture. If two actions fire, change one of the assignments.

</details>

<details>
<summary><strong>Privacy and local settings</strong></summary>

SmartPad works offline. Profiles and settings history are stored in `%LOCALAPPDATA%\FiL\SmartPad`. History can include app names from profile rules. Optional typing protection detects keyboard activity to ignore accidental touches. SmartPad does not log typed text or touch coordinates.

</details>

---

**[Download FiL SmartPad for Windows](https://github.com/FiL-Design-Ai/FiL-SmartPad/releases/download/v1.1.0/FiL-SmartPad-1.1.0-Windows.zip)** · [Release notes](https://github.com/FiL-Design-Ai/FiL-SmartPad/releases/tag/v1.1.0) · [Report a problem](https://github.com/FiL-Design-Ai/FiL-SmartPad/issues/new)

The Windows ZIP contains the app and two quick-start guides. GitHub’s “Source code” archives contain only the public documentation and images.
