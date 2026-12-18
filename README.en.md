# Wynne Prism

Four pixel companions live on the edge of your OpenBot message box. A cat, a baby dragon and a girl in a red scarf are plotting something. Sometimes the crab wins.

[**Download for Windows x64**](https://github.com/loveq8888/wynne-prism/releases/download/v3.1.1/Wynne-Prism-3.1.1-Windows-x64.zip) · [Release notes and checksums](https://github.com/loveq8888/wynne-prism/releases/tag/v3.1.1) · [中文](README.md)

![The four companions on the message box](media/crew.png)

Unofficial standalone companion for the OpenBot desktop app on Windows 10/11 x64. Menus are in Chinese. The background and composer shown here are illustrative.

1. Extract the Windows ZIP and run `Wynne-Prism-3.1.1-Setup.exe`. The installer is unsigned. Verify the release hash first. Stop if security software blocks it.
2. Open a chat in OpenBot. Click, drag or toss a pet. Drop the girl on the dragon for a ride. Right-click any pet and choose **小剧场** to play one of 17 scenes.
3. Choose **安静休息** for quiet mode or **隐藏伙伴** to hide. Double-click the tray or desktop icon to bring everyone back. If the composer is hidden, too small or changed by an OpenBot update, positioning may fail.

## Updates and recovery

Open a chat image and the pets step aside. Close the preview to bring them back. Right-click a pet or the tray icon and choose **一键重启** to restart the companions without closing OpenBot.

If you use 3.0.0 or 3.1.0, install 3.1.1 manually once. On launch, automatic updates check GitHub at most once per UTC day. A newer verified release installs and restarts the pets automatically. Clear **自动更新** in the menu to opt out, or choose **检查更新** to check manually. The updater verifies the release signature and installer SHA-256. The installer has no Windows code signature. Network failures leave the current version running. To go back, disable updates, uninstall and install [3.0.0](https://github.com/loveq8888/wynne-prism/releases/tag/v3.0.0).

![Three short scenes rendered with the v3.0.0 animation code](media/play.gif)

The installer adds shortcuts and a per-user login entry. One process waits for OpenBot and shows the pets when the message box appears. Windows UI Automation locates the composer. The app uses pointer position and last-input time, without collecting message text or keystrokes. It does not patch OpenBot. Remove Wynne Prism in Windows Settings → Apps to uninstall and remove the login entry.

[Report a problem](https://github.com/loveq8888/wynne-prism/issues/new) with versions, monitor scaling and steps to reproduce. Redact private information. This repository hosts downloads and feedback.
