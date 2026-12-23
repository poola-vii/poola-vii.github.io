---
layout: page
title: Changelog
lang: en
---

Dates are in Japan Standard Time. The Microsoft Store version, the setup.exe version, and the phone version (Android) share the same version numbers. Entries that start with "Phone:" are changes to the phone version. This is the same as **Help** > **What's new** in the app, except for the dates: here each date is the release date, and in the app it's the date the version was built.

> **About version numbers.** Versions 0.x were used during development before release. The first released version is **1.0.2** (1.0.0 and 1.0.1 were not released). The beta status is shown on the download pages and in this document, not in the version number.

<!--
  How to write: Keep the content the same as What's new in the app (src/help/changes.en.html).
  When the first released version is built, also merge the pre-release entries in the in-app What's new into one entry like the 1.0.2 entry below (persona.md 5.2, item 1).
  Write the release date on the version line. A version may be built and not released (release.md 3.6).
  Don't write a date on the line of a version that was not released (tools/make-installer.ps1 treats the top version with a date as the released version. backlog T138).
  Add phone version changes with "Phone:" after the phone version is released.
-->

---

## 1.0.18 — Not released yet (the date goes in on the release day)

- In Help, "Terms and licenses" now shows this version as the version it applies to.

---

## 1.0.17 — Not released

**This version was not released.** Its changes are included in 1.0.18.

- When an app such as LINE plays sound along with HamonPlayer, songs could pause and play 3 times, for example each day when play hours start. This is fixed. After HamonPlayer finds such an app once, it recognizes the app next time without pausing the song (sometimes it pauses once).

---

## 1.0.16 — Not released

**This version was not released.** Its changes are included in 1.0.18.

- In Help, "Terms and licenses" now gives the URL of the HamonPlayer page on Vector, in the official download sources and in the Terms of Use.

---

## 1.0.15 — 2026-12-17

- Phone: The .NET included with HamonPlayer is now a newer version with security fixes.
- In Help, "Terms and licenses" now shows this version as the version it applies to.

---

## 1.0.14 — Not released

**This version was not released.** Its changes are included in 1.0.15.

- The .NET included with HamonPlayer is now a newer version with security fixes.
- In Help, the start of "How to use HamonPlayer" and of the manual now says that a small label with the song name also shows.
- In Help, "Terms and licenses" now shows this version as the version it applies to.

---

## 1.0.13 — Not released

**This version was not released.** Its changes are included in 1.0.15.

- In Help, "Terms and licenses" now lists Vector as an official download source (it has the setup.exe version in a ZIP).

---

## 1.0.12 — 2026-12-07

- In Help, "Terms and licenses" now shows this version as the version it applies to.

---

## 1.0.11 — Not released

**This version was not released.** Its changes are included in 1.0.12.

- B is now the way the song name is always shown. To turn it on or off, use "Always show the song name" on the General tab in Settings (on at first). Experiments is gone from the right-click menu.
- The song name at the top left of the video window no longer shifts when you point at the window and move away.
- When videos fill the monitor, the label with the song name for songs with no video could be cut off at the bottom. This is fixed.

---

## 1.0.10 — Not released

**This version was not released.** Its changes are included in 1.0.12.

- You can now try ways to see the song that is playing without moving the mouse: in the right-click menu, choose Experiments, then Always show the song name. For songs with video, the song name stays at the top left of the video window. For songs with no video, a small label shows where the video window goes or next to the tray icon. B is chosen for now. To see the song name only when you point at it, as before, choose "As now" (once one is chosen, the others and Experiments will be removed).
- In Settings, on the Play schedule tab, the chosen days are now filled blue on start rows and have a thick orange border on stop rows. This item is gone from Experiments.

---

## 1.0.9 — Not released

**This version was not released.** Its changes are included in 1.0.12.

- In Settings, on the Play schedule tab, added "Choose days for each row". When it is off, the day buttons are hidden and each row runs every day. If you have already chosen days, it starts turned on.
- Fixed the tooltip sometimes listing the same app twice among the apps that auto-pause ignores. With two or more apps, it now says "they" instead of "it".
- Japanese only: the Phone sync tab, the phone, and the manual now use a clearer word for the PC address. Nothing changes in English.

---

## 1.0.8 — Not released

**This version was not released.** Its changes are included in 1.0.12.

- A song you queue from Search no longer keeps coming round every few songs afterwards (for example, when you queue a song you have just heard). Each time you queue a song, it comes round a little sooner.
- In Settings, on the Play schedule tab, the day buttons can now look different on start rows and stop rows. Under Experiments in the right-click menu, you can switch between the designs to compare them (once one is chosen, the others and Experiments will be removed).

---

## 1.0.7 — 2026-12-06

The first released version of the phone version (Android) (public beta).

- Phone: The phone version (Android) is now available (public beta). You can sync your top songs from the PC to your phone over your home Wi-Fi. What you play on the phone is added to the play data on the PC at the next sync. To find where to get it, see "Official download sources" in "Terms and licenses" in Help.
- Phone: Added "Send log" to Help. When you contact us, you can send the phone's activity record (log) by email or another app.
- "How to use" and "Terms and licenses" in Help now cover the phone version: how to install it, the information it handles, and the licenses of the software it includes.

---

## 1.0.6 — 2026-11-23

- In Help, "Terms and licenses" now shows this version as the version it applies to.

---

## 1.0.5 — Not released

**This version was not released.** Its changes are included in 1.0.6.

- With "Play videos full screen behind other windows", if the monitor with the video window is disconnected, videos now play in the small window instead of filling another monitor. When you connect it again, videos fill it again. Settings and Help now explain how to keep videos playing on a second monitor.
- Fixed the video window starting at the default small size instead of the size you set, when it was on a second monitor with a different Scale setting in Windows.

---

## 1.0.4 — Not released

**This version was not released.** Its changes are included in 1.0.6.

- The first sentence of "How to use" in Help now says "the songs you own" instead of "your own songs", which could be read as songs you wrote.

---

## 1.0.3 — Not released

**This version was not released.** Its changes are included in 1.0.6.

- The play data in "Info…" is simpler. It still shows "n songs since last play" and "Next in about n songs".

---

## 1.0.2 — 2026-11-22

The first released version (public beta).

- Just leave it running, and it keeps playing the songs in your music folders. It doesn't shuffle. Songs you skip take longer to come back.
- When you like what you hear, select Like, and the song comes back sooner.
- It pauses when another app plays sound, and plays again when the other app is quiet.
- Music and videos each play as one song. Video songs show in a small window.
- You can search for songs and add them to the queue. You can see the songs you just played in History.
- You can set a play schedule (start and stop times for each day of the week). It can start with Windows.
- It plays all songs at a similar volume.
- When you add songs, it loads them without restarting. Moved songs keep their play data.
- It backs up your play data every day, and you can restore it from a backup you choose. You can choose the backup folder. You can export your play data to one file and import it on a new PC.
- Menus, windows, How to use, the manual, What's new, and the installer are shown in English or Japanese.
- Available as the Microsoft Store version and the setup.exe version. Both are the same app.
