---
title: What's new in 1.1.5.3
description: Darkride now updates itself, Windows gets an installer, plus fixes for the texture cache and for Vulkan with the Deferred renderer.
---

# What's new in 1.1.5.3

Darkride 1.1.5.3 beta is on [GitHub](https://github.com/caitlynmeeks/darkride-interface/releases/tag/v1.1.5.3-beta). This
page covers what changes for builders and for people who run their own world server. For what changed in 1.1.5.2, see
[What's new in 1.1.5.2](/releases/1.1.5.2/); for what doesn't work yet, see [Known issues](/known-issues).

**Darkride now updates itself.** 1.1.5.3 is the last version you install by hand. From now on, a new version
downloads quietly and installs when you quit. To see your version or update now, choose **Settings > General**.
See [How Darkride updates itself](/app/updates).

**Install it once.** Download it from [darkride.ai/download](https://darkride.ai/download) or its
[GitHub release page](https://github.com/caitlynmeeks/darkride-interface/releases/tag/v1.1.5.3-beta). On a Mac,
open the disk image and drag **Darkride** into **Applications**, and keep it there so it can update itself. On
Windows, open the Setup file: it installs Darkride for your Windows account, with no administrator prompt. Your
settings carry over from 1.1.5.2.

**World server: unchanged.** 1.1.5.3 changes only the app. If you host your own world, keep its server on 1.1.5.2, and
if it's older, update it: use the [1.1.5.2 world server](https://github.com/caitlynmeeks/darkride-interface/releases/tag/v1.1.5.2-server-beta).
See [Run your own world server](/worlds/your-own-server#update-to-a-new-version).

## New

- **Software Update**, at the top of **Settings > General**: your version, what's happening with updates, and **Check
  for Updates**. When an update is ready, a small dot shows on **Settings** and **Check for Updates** becomes
  **Restart to Update**, which brings you back to the world and spot you were in. On a Mac, **Darkride > Check for Updates…** too.
- Nothing pops up in a world or in a headset, and Darkride never restarts by itself. Updates wait for a quiet moment:
  not while a world is loading or while you're riding a vehicle.
- Darkride installs an update only if it carries Darkride's own signature, and checks every file against it first.

## Fixed

- On Windows, Darkride now comes with an installer. Installed, it doesn't fail to start with "libcrypto-1_1-x64.dll
  not found" ([issue 120](https://github.com/caitlynmeeks/darkride-interface/issues/120)), and Windows no longer asks
  about it every time you open it ([issue 125](https://github.com/caitlynmeeks/darkride-interface/issues/125)). The
  portable copy (the zip file) still has to be extracted first: see [Known issues](/known-issues).
- With **Use Vulkan (experimental)** on (**Developer > Render**), Darkride now closes the texture cache files it has
  open once it has drawn them, as it does with OpenGL. Before, every texture file it read stayed open until you quit
  ([issue 117](https://github.com/caitlynmeeks/darkride-interface/issues/117)).
- The texture cache no longer deletes a texture it has just saved. When it makes room, clearing an old entry now
  leaves a newer copy of the same texture alone, so it isn't downloaded again. It also keeps counting a file
  it couldn't delete, so it stays within its size limit
  ([issue 118](https://github.com/caitlynmeeks/darkride-interface/issues/118)).
- With **Use Vulkan (experimental)** on, the world no longer draws black when **Renderer** is set to **Deferred**.
  Vulkan now always draws with **Forward+**, and the **Renderer** setting (**Settings > Displays**) shows "Deferred
  needs OpenGL". Your Deferred choice is kept, and applies again with Vulkan off.
- Stability and safety fixes.

## Check the Windows installer

Before you open it, you can check the file: its SHA-256 should be
`484e995d02b3e7501ca3a739b43617999a151bead62805f2e23a5deb0f00108a`. In PowerShell:
`Get-FileHash "$HOME\Downloads\Darkride-1.1.5.3-win-Setup.exe"`.
