# FiL SmartPad

**[Download for Windows · v1.1.0](https://github.com/FiL-Design-Ai/FiL-SmartPad/releases/download/v1.1.0/FiL-SmartPad-1.1.0-Windows.zip)**  ·  [Release notes & SHA-256](https://github.com/FiL-Design-Ai/FiL-SmartPad/releases/tag/v1.1.0)  ·  [На русском](#по-русски)

Turn your laptop touchpad into a one-finger joystick. Hold still for a moment, slide in the direction you want, and keep your finger there. The pointer keeps moving until you lift your finger or return to the starting point.

![FiL SmartPad showing the One-handed profile, joystick, auto-scroll and NumPad](home.png)

## First minute

1. Extract the Windows ZIP and run **FiL-SmartPad.exe**. No installer or administrator privileges are required. The executable is unsigned.
2. Select **One-handed** and click **Test gestures**. Hold one finger near the center for 350 ms, slide right and watch the direction indicator. SmartPad actions are off during the test. Windows gestures stay active.
3. Press **Esc** to finish. Try the same movement on the desktop, then slide along the right edge to scroll.

**Home → General settings → Display language** switches between English, Russian and Auto. Auto selects Russian when the Windows display language is Russian and English otherwise.

## Make the touchpad yours

| Touchpad map | Gesture tutorial |
| --- | --- |
| [![Pointer movement and a right-edge scrolling strip](map.png)](map.png) | [![Four-finger swipe tutorial](gestures.png)](gestures.png) |
| Assign up to two strips per edge to scrolling, brightness or volume. | Practice three- and four-finger swipes and assign your own actions. |

Set a profile for each app, hold a corner to trigger a shortcut, or use the floating widget to pause, change speed and open NumPad.

![Floating SmartPad widget](widget.png)

| Default shortcut | Action |
| --- | --- |
| **Ctrl + Alt + F10** | Pause or resume SmartPad |
| **Ctrl + Alt + N** | Open NumPad for the focused field |
| **Ctrl + Alt + D** | Toggle drag lock when enabled |
| **Esc** | Close NumPad or release a locked drag |

Closing the window keeps SmartPad running. To quit or update, choose **Exit** from its tray menu.

## Compatibility and privacy

- Windows with .NET Framework 4.8 and a touchpad that reports contact coordinates through Raw Input. Check **Test gestures** to see whether your hardware reports touches.
- Brightness control requires a compatible built-in display. External mouse detection for auto-pause requires Windows 11 24H2 or later.
- SmartPad runs locally. Profiles and preferences are stored in `%LOCALAPPDATA%\FiL\SmartPad`. Optional typing protection detects keyboard activity to ignore accidental touches. SmartPad does not log typed text or touch coordinates.

---

## По-русски

**[Скачать FiL SmartPad 1.1.0 для Windows](https://github.com/FiL-Design-Ai/FiL-SmartPad/releases/download/v1.1.0/FiL-SmartPad-1.1.0-Windows.zip)**

Управляйте курсором одним пальцем без повторных взмахов. Назначайте краям тачпада прокрутку, громкость и яркость, а углам и жестам — быстрые команды. Для каждой программы можно выбрать свой профиль.

![Главная страница SmartPad с профилем «Одной рукой»](home-ru.png)

1. Распакуйте ZIP и запустите **FiL-SmartPad.exe**. Установка и права администратора не нужны. У EXE нет цифровой подписи.
2. Выберите **«Одной рукой» → «Проверить жесты»**. Задержите палец в центре на 350 мс, сдвиньте вправо и посмотрите на индикатор. Команды SmartPad временно отключены. Жесты Windows продолжают работать.
3. Нажмите **Esc** и повторите движение на рабочем столе. Чтобы остановить курсор, поднимите палец. Для прокрутки проведите вдоль правого края.

**Ctrl + Alt + F10** ставит SmartPad на паузу и возобновляет работу. **Ctrl + Alt + N** открывает NumPad для активного поля. **Ctrl + Alt + D** включает и снимает фиксацию перетаскивания, если функция разрешена в профиле. Чтобы закрыть программу перед обновлением, выберите «Выход» в меню значка у часов.

Язык можно изменить в **«Главная» → «Общие настройки» → «Язык интерфейса»**. В режиме «Авто» SmartPad выбирает русский для русскоязычной Windows и английский в остальных случаях.

Для работы нужны .NET Framework 4.8 и тачпад, передающий координаты касаний через Raw Input. Регулировка яркости зависит от встроенного дисплея. Для автопаузы с внешней мышью требуется Windows 11 24H2 или новее. Настройки хранятся на компьютере. SmartPad не записывает введённый текст и координаты касаний.

---

This repository distributes the Windows app, documentation and screenshots. Application source code is not included. **Choose the Windows ZIP under Releases** to get the executable.

В репозитории опубликованы описание и снимки интерфейса. Исходный код приложения закрыт. **Для запуска скачайте ZIP с пометкой Windows в разделе Releases.**
