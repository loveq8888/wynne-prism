# Wynne Prism

Four pixel companions live on the edge of your OpenBot message box. A cat, a baby dragon and a girl in a red scarf are plotting something. Sometimes the crab wins.

[**Download for Windows x64**](https://github.com/loveq8888/wynne-prism/releases/download/v3.0.0/Wynne-Prism-3.0.0-Windows-x64.zip) · [Release notes and checksums](https://github.com/loveq8888/wynne-prism/releases/tag/v3.0.0) · [中文](README.md)

![The four companions on the message box](media/crew.png)

Unofficial standalone companion for the OpenBot desktop app on Windows 10/11 x64. Menus are in Chinese. The background and composer shown here are illustrative.

1. Extract the Windows ZIP and run `Wynne-Prism-3.0.0-Setup.exe`. The installer is unsigned. Verify the release hash first. Stop if security software blocks it.
2. Open a chat in OpenBot. Click, drag or toss a pet. Drop the girl on the dragon for a ride. Right-click any pet and choose **小剧场** to play one of 17 scenes.
3. Choose **安静休息** for quiet mode or **隐藏伙伴** to hide. Double-click the tray or desktop icon to bring everyone back. If the composer is hidden, too small or changed by an OpenBot update, positioning may fail.

![Three short scenes rendered with the v3.0.0 animation code](media/play.gif)

The installer adds shortcuts and a per-user login monitor. It waits for OpenBot and starts the overlay when needed. Windows UI Automation locates the composer. The app uses pointer position and last-input time, without collecting message text or keystrokes. It does not patch OpenBot. Remove Wynne Prism in Windows Settings → Apps to uninstall and remove the login entry.

[Report a problem](https://github.com/loveq8888/wynne-prism/issues/new) with versions, monitor scaling and steps to reproduce. Redact private information. This repository hosts downloads and feedback.
