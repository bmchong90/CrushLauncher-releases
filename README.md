# CrushLauncher

An ad-free home screen for Android TV, built for the Nvidia Shield: favorites and app rows, continue-watching rows from your apps, a top bar with time, weather and stocks, a news area, a music card with video wallpapers, and screensavers.

**Download:** the newest `CrushLauncher-<version>.apk` from [Releases](https://github.com/bmchong90/CrushLauncher-releases/releases/latest). Once installed, the launcher updates itself from this page.

Contents:
1. [Install it yourself](#1-install-it-yourself)
2. [For AI agents: setup runbook](#2-for-ai-agents-setup-runbook)
3. [For AI agents: changing settings](#3-for-ai-agents-changing-settings)
4. [Spotify](#4-spotify)

---

## 1. Install it yourself

You need a Windows PC on the same network as the Shield, and Google's free **SDK Platform-Tools** (unzip to `C:\platform-tools`). In PowerShell:

```
$env:Path += ";C:\platform-tools"
```

1. **Shield:** Settings > Device Preferences > About > press OK on **Build** 7 times. Then Developer options > turn on **Network debugging** and note the IP address.
2. **Connect:** run `adb connect <shield-ip>:5555`, then accept the prompt on the TV and tick "Always allow". `adb devices` should list the Shield as `device`.
3. **Install and open:**
   ```
   adb install -r CrushLauncher-<version>.apk
   adb shell am start -n com.crushlauncher/.MainActivity
   ```
   A short setup runs. Every step can be skipped.
4. **Show what's playing in any app** (YouTube, Spotify app and others):
   ```
   adb shell cmd notification allow_listener com.crushlauncher/com.crushlauncher.media.MediaAccessService
   ```
5. **Optional: make it your Home screen.** Either remap the Home button with a button-mapper app from the Play Store, or switch off the Shield's own launcher. Switching it off changes a system setting, but nothing is deleted:
   ```
   adb shell pm disable-user --user 0 com.google.android.tvlauncher
   ```
   **Undo:** `adb shell pm enable com.google.android.tvlauncher`. This also fixes a black Home screen.
6. **Updates:** a dot appears on the launcher's Settings gear. Choose "Download and install". The first time, allow installs from CrushLauncher when asked.

---

## 2. For AI agents: setup runbook

This runbook is for a coding agent with a shell on the user's Windows PC. It covers install, permissions, Home and updates.

### Ground rules

- **The user does everything on the TV:**
  - developer mode and network debugging;
  - accepting the debugging prompt;
  - pressing buttons and looking at the screen.

  Say exactly what to do and wait for "done".
- **Check every step.** Run its check and compare the output with what's expected. If it differs, stop and tell the user what you saw.
- **Ask the user first before you:**
  - download anything. Say the file, where it comes from, and roughly how big it is;
  - change what the Home button opens (step 7). Only bring this up if the user chose "replace Home" in step 0;
  - allow app installs for updates (step 8);
  - uninstall CrushLauncher. That erases all launcher settings and they cannot be restored, because backup is off.
- **Never** uninstall `com.google.android.tvlauncher`; at most disable it, and only with the user's yes in step 7. Never factory reset. Never change other apps or system settings.
- **Warn before the first adb command:** adb commands can wake the TV over HDMI-CEC.
- **Never test with `input keyevent HOME`.** Some Shields remap Home, so it proves nothing. Start the launcher with `am start`, and check Home with the resolve command in step 7 or by asking the user.
- **Pass `-s <ip>:5555` to every adb command.** Use PowerShell.

### Steps

**0. Ask how they want to use it.** Before anything else, ask:

> Do you want CrushLauncher as an app you open from your apps list, or do you want it to replace the Shield's home screen, so the Home button opens it?

- **As an app:** do steps 1 to 6, 8 and 9, and skip step 7. Nothing about Home changes.
- **Replace Home:** do every step. Explain the two options only when you reach step 7.

**1. Find adb.** Try `adb version`, then `& "$env:LOCALAPPDATA\Android\Sdk\platform-tools\adb.exe" version`.
- If neither works, ask before downloading "SDK Platform-Tools for Windows" from developer.android.com. Unzip it to `C:\platform-tools`, then run `$env:Path += ";C:\platform-tools"`.
- Expected output: `Android Debug Bridge version ...`.

**2. Get the APK.** Ask before downloading. This downloads the newest APK to the current folder:

```
$r = Invoke-RestMethod https://api.github.com/repos/bmchong90/CrushLauncher-releases/releases/latest
$a = $r.assets | Where-Object name -like '*.apk' | Select-Object -First 1
Invoke-WebRequest $a.browser_download_url -OutFile $a.name
```

Check: the file exists and its size matches `$a.size`.

**3. Shield side (the user does this).** Have the user turn on developer mode and Network debugging (section 1, step 1), and get the IP address from them.

**4. Connect.** Run `adb connect <ip>:5555`. Tell the user to accept the prompt on the TV and tick "Always allow". Then run `adb devices`.
- Expected: a line `<ip>:5555	device`.
- `unauthorized`: the prompt wasn't accepted. Ask again, then reconnect.
- `failed to connect`: network debugging is off, or the IP is wrong.

**5. Install and open.**

```
adb -s <ip>:5555 install -r <apk>
adb -s <ip>:5555 shell am start -n com.crushlauncher/.MainActivity
```

Expected: `Success`, and `adb -s <ip>:5555 shell pidof com.crushlauncher` prints a number.
- `INSTALL_FAILED_UPDATE_INCOMPATIBLE`: a copy signed with a different key is installed. Stop and ask, because uninstalling it erases its settings.
- `INSTALL_FAILED_VERSION_DOWNGRADE`: a newer version is already installed. Tell the user and skip the install.

Then ask the user to finish or skip the setup screens on the TV and confirm they can see their apps.

**6. Permissions.**

```
adb -s <ip>:5555 shell pm grant com.crushlauncher android.permission.READ_TV_LISTINGS
adb -s <ip>:5555 shell cmd notification allow_listener com.crushlauncher/com.crushlauncher.media.MediaAccessService
```

Expected: both print nothing.
- The first fills the continue-watching and app rows.
- The second lets the launcher see what's playing in any app. It reads only the media session, never notification text.

**7. Make it Home (only if they chose "replace Home" in step 0).** Android TV has no setting for picking a home screen. Explain both options and let the user choose:

- **A. Remap the Home button.** This changes nothing on the Shield's system.
  - The user installs a button-remapping app from the Play Store, such as Button Mapper (by flar2). They turn on its accessibility service when it asks, and set the Home button to open CrushLauncher, following that app's own instructions. You have nothing to run.
  - **Undo:** remove the mapping, or uninstall that app.
  - **Downside:** the Shield's own home screen is still there, so it shows after a restart.
- **B. Switch off the stock launcher.** One adb command disables the Shield's built-in launcher, `com.google.android.tvlauncher`, so Android uses CrushLauncher as the only home screen.
  - **Tell the user plainly before you run it:** this changes the Shield's system state. It switches off a built-in Google app, and that lasts through restarts. Nothing is deleted, and one command undoes it.
  - Get a clear yes, and show them the undo command first.

For option A, the check is the user pressing Home and confirming CrushLauncher opens. For option B:

```
adb -s <ip>:5555 shell pm disable-user --user 0 com.google.android.tvlauncher
adb -s <ip>:5555 shell cmd package resolve-activity --brief -a android.intent.action.MAIN -c android.intent.category.HOME
```

Expected:
- The first command prints `... new state: disabled-user`.
- The last line of the second is `com.crushlauncher/.MainActivity`.

Then ask the user to press Home and confirm CrushLauncher opens. If they see a black screen or anything else, undo straight away: `adb -s <ip>:5555 shell pm enable com.google.android.tvlauncher`.

**8. In-app updates (ask first).** This is the "Unknown sources" switch for CrushLauncher. It lets the launcher install its own updates:

```
adb -s <ip>:5555 shell appops set com.crushlauncher REQUEST_INSTALL_PACKAGES allow
```

Check: `adb -s <ip>:5555 shell appops get com.crushlauncher REQUEST_INSTALL_PACKAGES` prints `allow`.

**9. Final check.** Report these to the user:
- `adb -s <ip>:5555 shell dumpsys package com.crushlauncher | findstr versionName` shows the version you installed.
- Option B only: the resolve command from step 7 shows `com.crushlauncher/.MainActivity`.
- The user confirms that Settings > Music says "Can see what is playing". If they replaced Home, they also confirm Home opens CrushLauncher.

Then tell the user:
- **What changed on their Shield, and how to undo it:**
  - App only: nothing changed.
  - Option A: undo by removing the remap in their button app.
  - Option B: undo with `pm enable com.google.android.tvlauncher`.
- **Updates** show up as a dot on the launcher's Settings gear.
- **The Shield's IP can change.** Reserving it in the router stops that.

---

## 3. For AI agents: changing settings

The launcher has **no settings commands, intents or config files**. Its settings are private to the app, and backup is off. Every change goes through the on-screen Settings.

There are two ways to make a change:

1. **Preferred:** tell the user exactly what to press, using the paths below.
2. **Drive the remote over adb**, if the user prefers. Take a screenshot before every OK.

### Driving the remote over adb

| Remote | adb command |
|---|---|
| Up / Down / Left / Right | `adb -s <ip>:5555 shell input keyevent DPAD_UP` (`DPAD_DOWN`, `DPAD_LEFT`, `DPAD_RIGHT`) |
| OK | `... input keyevent DPAD_CENTER` |
| Hold OK (opens menus) | `... input keyevent --longpress DPAD_CENTER` |
| Back | `... input keyevent BACK` |
| Type into a field | press OK on the field, then `... input text "Toronto"`. Use `%s` for spaces: `"New%sYork"` |
| Screenshot | `adb -s <ip>:5555 exec-out screencap -p > shot.png`. It's 3840x2160, so scale it down before viewing |

**Things that trip agents up:**
- **Idle screen:** after about 7 seconds without a key, Home's top bar and music channel go idle, and the next key only wakes them. Send several keys in one shell call: `adb -s <ip>:5555 shell "input keyevent DPAD_UP; input keyevent DPAD_RIGHT"`.
- **OK on Home launches things.** Never press OK without a fresh screenshot showing what has focus. After BACK, wait about 2 seconds, because Home scrolls back to the top.

### Getting to Settings

1. From Home, press **Up** to reach the top bar.
2. Move **Right** to the gear icon at the end and press **OK**.
   - When an update is waiting, the gear opens Settings > System directly.

Inside Settings:
- The left rail lists **Home, Music, Look, Screensaver, System**. Use Up/Down there.
- Press Right or OK to enter a section. Back returns to the rail, and Back again returns to Home.
- Text fields open the Android TV keyboard. Its check key confirms.

### What lives where

| To change | Where | Notes |
|---|---|---|
| **Weather city** | Home > Top bar > City | Type a name, choose Search, then pick a result. "Clear city" removes it, which also hides the weather. |
| **Stocks on/off** | Home > Top bar > Stocks | When it's On, "View" switches between Scrolling and Stacked. |
| **Which stocks** | Home > Top bar > Stocks > Tickers | Search "Search stocks, crypto, indices" and pick a result. If nothing is found, "Add … anyway" takes a raw Yahoo symbol such as `^GSPC`, `BTC-USD`, `AAPL`. Hold OK on a ticker and choose **Remove**; OK alone picks it up to reorder. The bar shows the first **4**. "Reset to defaults" restores BTC, SOL, S&P 500 and Nasdaq. |
| **Top bar size / scrolling** | Home > Top bar > On Home, While scrolling | Expanded/Compact; Pinned or Dock. |
| **News on/off** | Home > Rows group > Top of Home | News or Nothing. |
| **News sources** | Home > Rows group > News sources | Grouped by category (Canada, World, Tech, AI & Design, Balanced, Social, Other), and each group has a Show switch. Hold OK on a source to Hide or Remove it. **Add source** takes a Type (RSS, Bluesky, Reddit), a Category, a Name, and a value: an `https://` feed URL, a Bluesky handle such as `bsky.app`, or a subreddit such as `worldnews`. "Reset to defaults" restores the original list. "Load new articles" (Home > News group) refreshes now. |
| **Rows** (add, hide, order, style) | Home > Rows group > Rows | "+ Add row": Apps, From an app, News, Continue watching, Recent apps. Each row has a Style (Default/Cards/Icons), "Details under cards" and "Show on Home". Custom rows can be renamed, moved or deleted. |
| **Rows, quickly from Home** | Press **Left** on a row's first item | Move up, Move down, Hide row, or Delete row for custom rows. |
| **Apps row style** | Home > Apps row > Style | Cards or Icons. Hidden apps and "Clear Apps row" appear here when relevant. |
| **One app** | Hold **OK** on it | Add to Apps row, Add to row, Move, App info, Remove, Hide, Uninstall. |
| **Music source** | Music > Source | Any app, Spotify, or Off. "Any app" needs the permission from runbook step 6. |
| **Wallpaper (video / visuals)** | Music > On Home > Wallpaper | ★ All Wallpapers (shuffles), Drift Mag Archive (default), City drive, Rambalac, Ryan Celsius, Retro Footage, Retro Television Demo Videos, Retro Tuner Scene, Aurora. Shows while music plays and "Music wallpaper" is on. |
| **Music look** | Music > On Home | Music wallpaper on/off, Dim (Off to High), Bottom glow and its strength, Music card on/off. |
| **Visuals that react to sound** | Music > Sound > Sound-reactive visuals | Asks for the audio permission. It uses the TV's own sound, never a microphone. |
| **Background (no music playing)** | Look > Background | Gradients: Midnight (default), Dusk, Ocean, Forest, Ember, Slate. Or "Custom image (https)" with an image URL. |
| **Sizes** | Look > Size | Overall 70 to 100%; Titles, Text and Cards each Small, Medium or Large. |
| **Clock / temperature** | Look > Format | 12 h or 24 h; °C or °F. |
| **Screensaver** | Screensaver > Style | Drifting clock or Now Playing. "Set as system screensaver" opens Android's page, where the user picks CrushLauncher once. |
| **Updates** | System > Updates | Check for updates; Automatic updates on/off. |
| **Start over** | System > Setup > Run setup again | Re-runs the first-time setup. Settings are kept. |

Before changing anything that removes data, ask the user first:
- "Delete row", "Clear Apps row" or "Reset to defaults";
- "Uninstall" on an app.

---

## 4. Spotify

The music card works with the Spotify app through "Any app" without any account linking. Linking a Spotify account adds playlists and starting music from the launcher. That needs Spotify Premium, and the launcher's owner has to add your Spotify email to their Spotify developer app first. Ask them for the Client ID and the `spotify-login.ps1` script.

**Agents:** the user signs in to Spotify in their own browser. Never type their password, and never ask for or print tokens. With the Client ID and the script, run:

```
powershell -ExecutionPolicy Bypass -File .\spotify-login.ps1 -ClientId <id> -Ip <shield-ip>
```

It prints `SUCCESS` or `FAILED: <reason>`.
