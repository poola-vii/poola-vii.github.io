---
layout: page
title: HamonPlayer
lang: en
---

[日本語](index.md)

**A music player that keeps playing the songs you own. You just leave it running.**

![The headline "When a song you don't like plays, just skip it, and it comes back less often" and a small menu with only three buttons: search, pause, and skip. The pointer is on the skip button, which shows "Skip — plays this song less often."](screenshot.en.png)

HamonPlayer is for people who have thousands of songs on their PC and like to leave music playing while they work. With shuffle, songs you don't like keep coming back, and to avoid them, you usually have to delete songs, or give songs stars and make playlists. With HamonPlayer, you don't need to do that. It doesn't shuffle, and when you skip a song you don't like, it comes back less often. It has no main window. When another app plays sound, it pauses, and when the other app is quiet again, it plays again.

> **HamonPlayer is currently a free public beta.** If you notice anything, let us know through the [support contact](support.en.md). Known problems are listed in [Known issues](known_issues.en.md).

## What it does

- **Keeps playing while you leave it alone** — Choose your music folders, and HamonPlayer keeps playing without anything else from you. It has no main window. It only shows an icon in the system tray (near the clock on the taskbar) and a small label with the song name, which you can turn off in Settings.
- **Songs you skip come back less often** — If you do nothing, every song comes back after about the same number of songs. When you skip a song, it takes longer before it plays again. Nothing is deleted, so if you change your mind, it will play again. If you skip only the songs you don't want to hear, you'll hear more of the songs you like over time. When you like what you hear, select **Like**, and the song comes back sooner.
- **Stays out of the way of other apps** — When another app plays sound, HamonPlayer pauses. When the other app is quiet again, it plays again. You don't need to pause it yourself for a meeting or a video. It doesn't show notification pop-ups either.
- **Search and add to the queue** — Type part of a song name or an artist, and add songs to play after the current one. You can find the songs you just played in History.
- **Start and stop at set times** — With a play schedule, you can set start and stop times for each day of the week.
- **Plays all songs at a similar volume** — You don't need to change the volume for each song.
- **Plays videos too** — Video songs (mp4) play in the same way as music, and show in a small window. You can also show them full screen, or play them behind other windows.
- **Keeps your play data safe** — HamonPlayer backs up the play data for your songs every day. When you change PCs, you can export it to one file and import it on the new PC.
- **English and Japanese** — HamonPlayer follows the Windows display language, and you can also choose the language in Settings.

**There's also a phone version (Android).** It's an app for listening to your top songs, synced from your PC to your phone over your home Wi-Fi. What you play, skip, and like on the phone is added to the play data on your PC at the next sync. Songs come only from your PC, so you use it together with the PC version.

## Requirements

| | |
|---|---|
| OS | Tested on Windows 11 (64-bit, x64) |
| .NET | **Not required.** Everything it needs to run is included |
| Song formats | Plays music in wma, mp3, m4a, aac, and flac, and videos in mp4 |
| Display scale | Tested at 100% and 150% |
| Phone version | Tested on a Pixel 9a (Android 17) and on an Android 16 emulator. It can be installed on 64-bit (arm64) phones with Android 11 or later |
| Network (phone version) | Connect your PC and phone to the same Wi-Fi network (your home network). It doesn't use the internet |

For details on the environments we've tested, see [Known issues](known_issues.en.md).

## Get HamonPlayer

### Microsoft Store version (recommended)

Search for "HamonPlayer" in the Microsoft Store and install it. The Store keeps it up to date. **On PCs with Smart App Control turned on, use the Microsoft Store version.**

- Download: <https://apps.microsoft.com/detail/9P297SKZ4T69>

### setup.exe version

**For PCs that can't use the Microsoft Store.** Run `HamonPlayer-<version>-setup.exe` to install it. You don't need administrator rights.

- Download: <https://github.com/poola-vii/HamonPlayer-releases/releases>
- **It's also on Vector** (<https://www.vector.co.jp/soft/winnt/art/se530290.html>, a Japanese site; the ZIP includes a description, the Terms of Use, the Privacy Policy, and the Third-Party Notices, all in Japanese). We put some of the versions on Vector, so **check this page to see which version is the latest.**
- When you recommend HamonPlayer to others, share this page instead of the file. If someone gives you the file, check that it's genuine with "Check the file you downloaded" below before you use it (the rules for sharing are in §4 of the [Terms of Use](terms.en.md)).

**The setup.exe version isn't signed.** Because of this:

- **The first time you run it, Windows shows "Windows protected your PC."** Select **More info**, and then select **Run anyway**.
- On PCs with Smart App Control turned on, you can't use it. Use the Microsoft Store version instead.

**Install only one of the two: the Microsoft Store version or the setup.exe version.**

**To update the setup.exe version, run the setup.exe of the new version.** You don't need to uninstall first. When you select **Install**, HamonPlayer closes if it's running, and the new version replaces it. Your play data and settings are kept. Start it with **Start HamonPlayer** on the last screen, and it continues where it stopped.

#### Check the file you downloaded

After you download it, check that it's the same as the one on the distribution site. Run the following in PowerShell, and check that the value matches the table below.

```pwsh
Get-FileHash .\HamonPlayer-1.0.18-setup.exe -Algorithm SHA256
```

| Version | File | SHA-256 |
|:---|:---|:---|
| 1.0.18 | `HamonPlayer-1.0.18-setup.exe` | `8940117654774B976C7E66EDA7DC142CF91559DF4A5FA5B8F4E1143769BF779F` |
| 1.0.15 | `HamonPlayer-1.0.15-setup.exe` | `337CCA9453AC49905C07BF006E2BEBE11287C783C0052D5190511088E5D118FC` |
| 1.0.12 | `HamonPlayer-1.0.12-setup.exe` | `1EAB4210E0A627D1833E9677DB7E3956D2CFBA212F66CE133F8775B65D8F7356` |
| 1.0.7 | `HamonPlayer-1.0.7-setup.exe` | `ADF336F82B545EF02BD2E720350FB4F4FEB27E34DB0F514315425EA955EE0CB7` |
| 1.0.6 | `HamonPlayer-1.0.6-setup.exe` | `B13E9AE54B14B9D6CCC3D48A63316C542DA2007DB187FEB2DD5E78C8B86C77A9` |
| 1.0.2 | `HamonPlayer-1.0.2-setup.exe` | `AC548EF931FF6A26CFA28D73B258DEC960C257FD9E5BD94D9E014228526F2D21` |

If the value doesn't match, don't use the file.

For a ZIP from Vector, **compare the extracted `HamonPlayer-<version>-setup.exe` with the table above.** The value of the setup.exe is the one to trust. The value of the ZIP itself is an extra check that the package is the same as the original (Vector may change file names to lowercase, so look it up by version).

| Version | File | SHA-256 |
|:---|:---|:---|
| 1.0.15 | `HamonPlayer_1.0.15.zip` (Vector) | `6D9F8ECED9C1DE4F2331C44D13136C0B4174D1D0C897868513AAB056BB1D9998` |

### Phone version (Android)

**This app is used together with the PC version.** It isn't on Google Play. You download the APK file from the distribution site and install it.

1. On your phone's browser (such as Chrome), open <https://github.com/poola-vii/HamonPlayer-releases/releases>, and in **Assets** of the latest version, tap `HamonPlayer-<version>.apk` to download it. Chrome shows **File might be harmful** (it does this for APK files). Select **Download anyway**.
2. Open the downloaded file (from the notification when the download finishes, or from the browser's list of downloads).
3. The first time, the phone shows "For your security, your phone currently isn't allowed to install unknown apps from this source." Tap **Settings**, and turn on **Allow from this source**. Go back. If the install screen doesn't appear, open the file again.
4. At **Do you want to install this app?**, tap **Install**.
5. Google Play Protect may show **App scan recommended**. Tap **Scan app**. When it shows **This app looks safe**, tap **Install**.
6. When it shows **App installed.**, tap **Open**. To continue, see "Phone version" in "Getting started" below.

You can turn **Allow from this source** off again after installing. Turn it on again when you install a new version.

- When you recommend HamonPlayer to others, share this page instead of the file.
- **The phone version is signed with our distribution key.** Android installs an APK over an installed HamonPlayer only if it's signed with the same key.

**To update the phone version,** download and open the APK of the new version in the same way, and at **Do you want to update this app?**, tap **Update**. Google Play Protect may recommend scanning the new version too (as in step 5 above). You don't need to uninstall first. Your songs, play data, settings, and connection to your PC are kept. The phone version doesn't tell you when a new version is available either.

#### Check the APK

If you download it on a PC, run the following in PowerShell and check that the value shown matches the table below.

```pwsh
Get-FileHash .\HamonPlayer-1.0.18.apk -Algorithm SHA256
```

| Version | File | SHA-256 |
|:---|:---|:---|
| 1.0.18 | `HamonPlayer-1.0.18.apk` | `25630294317A347B16F45AC170B4E209AB2B64EC989A80D12737E239871AC9AE` |
| 1.0.15 | `HamonPlayer-1.0.15.apk` | `F0C7F59F242A75C382E4FAC590806F0C7CE96FE65973ACB2560CA141C3EC4125` |
| 1.0.12 | `HamonPlayer-1.0.12.apk` | `3BB7B6FD2939D18C2451BE298D83B4D3B60D5723681490737938C3C246250A5B` |
| 1.0.7 | `HamonPlayer-1.0.7.apk` | `1BA2A07562C9009FABD67C7AF68E1C34C4E82D7D04BDF3854F3A6FA43AC6BA95` |

If the value doesn't match, don't use the file.

## Getting started

1. For the setup.exe version, select **Start HamonPlayer** on the last screen of the setup. Later, and for the Microsoft Store version, start it from **HamonPlayer** in the Start menu.
2. The first setup window opens. **Music folders** starts with your Music folder. If you have songs in other folders, select **Add…**. Subfolders are searched too, so adding the top folder is enough. Put your music folders and video folders in the same list.
3. Usually, leave **Import play data** empty. Use it only when you move from another PC (see "Keep your play data safe" below).
4. Select **OK**. Songs start playing.
5. Left-click the icon in the system tray to get the **Search**, **Pause / Play**, and **Skip** buttons. Right-click it to get all actions, **Settings…**, and **Help**.

**If you can't see the icon:** Windows sometimes puts the icons of new apps in a hidden list. Open the "^" in the system tray to find it. Drag the icon from there to the taskbar to always show it.

**How to use:** Right-click the icon and select **Help** > **How to use**. The page is included in the app, so you can read it without an internet connection.

### Language

HamonPlayer appears in Japanese when the Windows display language is Japanese, and in English otherwise. You can also choose the language with **Language** on the **Advanced** tab in **Settings…**. The change applies after you restart HamonPlayer.

**On Japanese Windows, HamonPlayer appears in Japanese at first, including the first setup window.** To switch to English, right-click the icon and select **設定…** (the third item from the bottom). Open the **詳細** tab (the tab on the right), set **言語** at the top to **English**, and select **OK**. Then right-click the icon, select **終了** (the last item), and start HamonPlayer again.

**HamonPlayer doesn't start automatically when Windows starts, at first.** To start it with Windows, select **Start HamonPlayer when Windows starts** on the **General** tab in **Settings…**.

### Phone version

Connect your PC and phone to the same Wi-Fi network first.

1. PC: Right-click the icon, select **Settings…**, and on the **Phone sync** tab, select **Allow syncing to your phone**. **Keep the tab open.** If Windows Firewall asks for permission, allow it.
2. Phone: Open HamonPlayer and tap the sync icon (a down arrow) at the top right.
3. Phone: Type the 6-digit code shown on your PC, and tap **Connect**.
4. Phone: Choose **Songs to sync**, and tap **Sync**.

You type the code only the first time. After that, while the phone is on your home Wi-Fi, it gets your PC's new top songs every hour. HamonPlayer must be running on your PC with syncing allowed. To learn how to use the phone version, tap ⋮ at the top right of the phone app and select **Help** > **How to use**.

## Keep your play data safe

Your play data grows each time you listen, and you can't make it again. HamonPlayer backs it up every day.

- **Change the backup folder:** On the **Advanced** tab in **Settings…**, set **Backup folder** to another drive, or to a folder synced by OneDrive or a similar service. Then your play data is safe even if the disk fails.
- **Change PCs:** On the old PC, select **Export play data…** on the **Advanced** tab in **Settings…**, and copy the file to the new PC. Install HamonPlayer on the new PC, and choose that file in **Import play data** during first setup. Only play data moves. Settings and History start again on the new PC.

Your play data and settings are saved in `%LOCALAPPDATA%\HamonPlayer`.

## To stop using HamonPlayer

- **To just stop it:** Right-click the icon and select **Exit**. The next time it starts, it continues where it stopped.
- **To remove the setup.exe version:** In Windows **Settings**, go to **Apps** > **Installed apps**, and uninstall HamonPlayer. **Your play data and settings are kept, and their location is shown.** If you don't need them, delete the `%LOCALAPPDATA%\HamonPlayer` folder (and your backup folder too, if you changed it).
- **To remove the phone version:** In the phone's **Settings**, go to **Apps**, select HamonPlayer, and tap **Uninstall**. **The synced songs, the play data on the phone, and the settings are deleted.** What you played on the phone and haven't added to your PC yet is deleted too, so sync once first. The play data on your PC stays. To also delete the connection record kept on your PC, select **Remove** for that phone under **Connected phones** on the **Phone sync** tab in **Settings…** on the PC.
- **To remove the Microsoft Store version:** Uninstall it from **Installed apps** in the same way. **This also deletes your play data and settings** (on a PC where you used the setup.exe version first, they stay). Backups of your play data stay in `HamonPlayer\backups` in your Documents folder, and when you install it again, your play data comes back from them. If you don't need them, delete that folder. To keep everything, export your play data first with **Export play data…**.

## If something goes wrong

- [Known issues](known_issues.en.md) — Known problems and tested environments
- [Support](support.en.md) — How to report problems
- [How to collect logs](log_collection.en.md) — How to get the records we need to look into a problem

## More

- [Changelog](CHANGELOG.en.md)
- [Terms of Use](terms.en.md) (reference translation; the Japanese version is the official one)
- [Privacy Policy](privacy_policy.en.md) (reference translation) — **HamonPlayer doesn't connect to the internet, on the PC or on the phone.** Only when you turn on phone sync do your PC and phone talk to each other, inside your home network.
- [Third-Party Notices](third_party_notices.en.md)

You can also read the Terms of Use, the Third-Party Notices, and the official download sources in the app. On the PC, right-click the icon and select **Help** > **Terms and licenses**. On the phone, tap ⋮ at the top right and select **Help** > **Terms and licenses**.

---

© 2026 poola-vii
