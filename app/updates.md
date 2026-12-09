---
title: How Darkride updates itself
description: From 1.1.5.3, Darkride downloads new versions quietly and installs them when you quit. See your version or update now in Settings > General.
---

# How Darkride updates itself

From version 1.1.5.3, Darkride keeps itself up to date. You install 1.1.5.3 by hand one last time; after that, each
new version comes to you.

## What happens

1. About once a day, while you're in a world, Darkride checks whether there's a new version.
2. If there is, it downloads it in the background. It waits for a quiet moment to start: not while a world is
   loading or while you're riding a vehicle.
3. The next time you quit Darkride, the update installs. When you open Darkride again, you have the new version.

Darkride never restarts by itself, and nothing pops up to ask you anything, in a world or in a headset.

## See your version, or update now

Choose **Settings > General**. **Software Update**, at the top, shows the version you have (for example
**Darkride 1.1.5.3**), a **What's New** link to its notes, and one line about updates:

| The line says | What it means |
| --- | --- |
| **Up to date · checked 10 minutes ago** | You have the newest version. |
| **Darkride 1.1.5.4 is available. It downloads when it won't slow anything down.** | A new version was found. It starts downloading at a quiet moment. |
| **Downloading Darkride 1.1.5.4… 40%** | A new version is on its way. |
| **Darkride 1.1.5.4 is ready. It installs when you restart or quit.** | The new version is downloaded. |

- **Check for Updates** checks now.
- When an update is ready, a small cyan dot shows on the **Settings** button, and **Check for Updates** becomes
  **Restart to Update**. Click it to install the update now: Darkride closes, updates, opens again and takes you back to the world
  and spot you were in.
- In a headset there's no **Restart to Update**, so you're never taken out of VR. The update installs the next time
  you quit.
- On a Mac, you can also choose **Darkride > Check for Updates…**.

## If an update doesn't come

You keep using the version you have, and the line says what happened:

| The line says | What to do |
| --- | --- |
| **Couldn't check for updates: no internet connection.** | Connect to the internet, then click **Check for Updates**. |
| **Couldn't check for updates: Darkride's update server didn't answer.** | Click **Check for Updates** later. |
| **Couldn't install Darkride 1.1.5.4: it didn't pass its safety check, so nothing changed.** | Nothing: Darkride protected you, and your version still works. If you see this more than once, tell us at [support@darkride.ai](mailto:support@darkride.ai). |
| **Couldn't install Darkride 1.1.5.4: the download expired, so nothing changed. Darkride will try again by itself.** | On Windows: a downloaded update is good only until a set time, and this one ran out before it could install. Nothing to do: Darkride downloads it again by itself. |
| **To get updates, quit Darkride, drag it into Applications, and open it from there.** | On a Mac: Darkride was opened from the disk image or the **Downloads** folder, where it can't update itself. Do as the line says. |
| **To get updates, install Darkride with the installer from darkride.ai.** | On Windows: this copy of Darkride isn't the one the installer put on your computer. Install it as below, then open it from the **Start** menu. |
| **To get updates, ask an administrator of this Mac to update Darkride.** | On a Mac where your account can't change apps in **Applications**. An administrator can sign in to their own account on this Mac and open Darkride, and it updates itself; or drag the new Darkride from the disk image over the old one. Or keep your own copy (below). |

If an update couldn't install, a small notice in the corner says so once, after you next arrive in a world:
**Couldn't install Darkride 1.1.5.4, so nothing changed. Darkride will try again by itself.** It can also show the
safety-check or expired line from the table above.

If you do nothing, Darkride tries again a day later. If an update keeps failing, download the newest version from
[darkride.ai/download](https://darkride.ai/download) and install it as below.

## Install 1.1.5.3

1.1.5.3 is the last version you install by hand. Download it from [darkride.ai/download](https://darkride.ai/download).
Your settings and sign-in carry over from your older version.

### Mac

1. Open the disk image you downloaded, **Darkride-1.1.5.3-mac.dmg**.
2. Drag **Darkride** into the **Applications** folder. If macOS asks, choose **Replace** to replace your older
   Darkride.
3. Open Darkride from **Applications**.

Keep Darkride in **Applications**: opened from anywhere else, it can't update itself.

On a Mac where an administrator installs your apps, you can keep your own copy in the **Applications** folder inside
your home folder instead, and it updates itself. Keep one copy per Mac, or always open your own: both copies share your
settings, and Spotlight and Launchpad show both.

### Windows


1. Open **Darkride-1.1.5.3-win-Setup.exe** from your **Downloads** folder.
2. It installs Darkride for your Windows account, with no administrator prompt, and opens it. From then on, open
   Darkride from the **Start** menu, or search for Darkride. It makes no desktop shortcut.
3. Your older Darkride, in the folder you extracted from the zip, isn't needed any more. Once 1.1.5.3 has opened, you
   can delete that folder.


To check the file before you open it, compare its SHA256 with the one in
[What's new in 1.1.5.3](/releases/1.1.5.3/#check-the-windows-installer). In PowerShell:
`Get-FileHash "$HOME\Downloads\Darkride-1.1.5.3-win-Setup.exe"`. GitHub also shows each file's SHA256 on the
release page.

To remove Darkride, open Windows **Settings > Apps > Installed apps**, then choose **Darkride > Uninstall**. This
removes only what the installer added: an older Darkride you unzipped yourself, and any shortcuts you made to it, stay.

## Good to know

- Darkride installs an update only if it carries Darkride's own signature, and checks every file against it first.
- Checking for updates reads one small file from updates.darkride.ai. The check sends only your app's version and
  platform; on a Mac, macOS also adds your language settings, as it does to every web request. Like any download, it
  reaches our server from your internet address. It sends no account, no device ID and no cookie.
- Versions before 1.1.5.3 don't update themselves: install 1.1.5.3 as above.
- On Windows, the portable copy of Darkride, the zip file, doesn't update itself either. To get updates, install
  Darkride with the installer, as above.
- If you host your own world server, it doesn't update itself. When a version's notes say the server changed, update
  yours: see [Run your own world server](/worlds/your-own-server#update-to-a-new-version).
