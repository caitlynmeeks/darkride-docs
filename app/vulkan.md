---
title: Try Vulkan graphics
description: Turn on Vulkan, a newer way for Darkride to draw, see what happens if it can't start, and turn it off again.
---

# Try Vulkan graphics

Darkride draws with OpenGL. From 1.1.5 you can try **Vulkan**, a newer way for the app to use your
graphics card, on Windows and the Mac. It's an early version: it's off unless you turn it on, and you can turn
it off at any time.

## Turn it on

1. If you don't see a **Developer** menu, choose **Settings > Developer Menu**.
2. Choose **Developer > Render > Use Vulkan (experimental)**. A notice says "Vulkan takes effect the next time you start
   Darkride."
3. Restart Darkride.

The world, its overlays (Emote, Snap, tooltips, the mute badge and the rest drawn over the world) and Web entities (web
pages in the world) are now drawn with Vulkan. Docked panels and menus (the
Inspector, Chat, Explore and the rest beside the view) work as before. Your worlds and
vehicles work as before.

## Turn it off

Choose **Developer > Render > Use Vulkan (experimental)** again, so it's no longer ticked. A notice says "OpenGL
returns the next time you start Darkride." Restart Darkride.

After you update Darkride, the setting is off again. Tick it again to keep trying Vulkan in the new version.

## If Vulkan can't start or stops working

Darkride tells you what happened and goes back to OpenGL. Usually the Vulkan setting is off again afterwards;
the table says when it stays on. The message's title tells you which case it
is:

| Title | What happened | What to do |
| --- | --- | --- |
| **Vulkan isn't available on this computer** | Your graphics card or its driver doesn't offer Vulkan. | Click **Continue**. Darkride carries on with OpenGL. |
| **Vulkan couldn't start** | Vulkan is there, but it wouldn't start for Darkride. | Click **Continue**: Darkride carries on with OpenGL. If it needs to close, click **Close Darkride** and open it again. |
| **Vulkan couldn't start last time** | Darkride closed while it was starting with Vulkan. | You've already opened it again, and it's on OpenGL. Click **Continue**. |
| **Graphics stopped working** | The graphics card stopped answering while Darkride was running. The picture freezes. | Click **Close Darkride**. Open it again: it starts with OpenGL. |
| **Vulkan couldn't redraw the window** | After the window or display changed (a resize, a second screen), the picture couldn't come back. | Click **Close Darkride**. Open it again: it starts with OpenGL. |
| **A panel stopped responding** | On Windows, a docked panel (one beside the view) stopped responding. | Click **Close Darkride**. This time the Vulkan setting stays on, so Darkride uses Vulkan again when you open it. If it happens again, untick **Developer > Render > Use Vulkan (experimental)**. |
| **Darkride closed unexpectedly** | Last time, on Windows, the graphics stopped responding and Darkride had to close without a message. | Click **Continue**. The message says whether the Vulkan setting is still on. If it is, and this happens again next time, Darkride turns it off. |
| **Darkride closed unexpectedly again** | It happened again the very next time Darkride ran with Vulkan. | Darkride has turned the Vulkan setting off and is using OpenGL. Click **Continue**. |

With **Graphics stopped working**, **Vulkan couldn't redraw the window** and **A panel stopped responding**, you can't
see the world while the message is open, so Darkride mutes your microphone until it closes.
Your scripts and avatar keep running. If you have unsaved scripts in the Code panel, the message says so: changes since
you last saved them are lost.

If Darkride itself is stuck, it can't show a message: it closes without one, and unsaved changes may be lost.

To see more, open **Details** in a message: which step failed, your graphics card and driver version, and the time. You
can select and copy them, and paste them into a
[bug report](https://github.com/caitlynmeeks/darkride-interface/issues/new/choose).

## What's not in Vulkan yet

- **Headsets.** With Vulkan on, Darkride starts on the desktop, and the **Display** menu shows your headset dimmed, for
  example "OpenXR (not with Vulkan yet)". To use your headset, untick **Use Vulkan (experimental)** and restart Darkride.
  Your headset settings are kept.
- **360 snapshots, and other snapshots a script takes with a second camera.** A 360 snapshot
  (`Window.takeSecondaryCamera360Snapshot`, for example for an environment map) saves no picture: Darkride says so in a
  message, and the script's `Window.snapshot360Taken` gets an empty path. To take one, untick **Use Vulkan
  (experimental)** and restart Darkride. An ordinary snapshot works with Vulkan on.
- **Take Its Picture** and **Take Another** in the Avatar panel: they say "Not available with Vulkan yet". Use **Choose a
  Picture…** to pick one from your computer. Avatars you wear don't get their automatic picture while Vulkan is on.
- **A web page in the world (a Web entity) that can't start with Vulkan** shows a plain card in its place, titled "Vulkan couldn't show this page", with the line "To see it,
  untick Developer > Render > Use Vulkan (experimental) and restart Darkride." Everything else carries on.
- **Frames timed to the display on Windows.** On some displays, movement can look a little less smooth than with
  OpenGL. To go back, untick **Developer > Render > Use Vulkan (experimental)** and restart. The Mac isn't affected.
- **Web pages in the world, seen from far away.** From far away or at a steep angle, a web page in the world can look
  jagged, washed out or uneven, and its small text harder to read than with OpenGL. Up close it looks better.
- **Mirrors, smoothing of jagged edges (TAA) and soft ambient shadows.**
- **Terrain textures.** A terrain's ground shows each layer's plain color instead of its textures.
- **A zone's Probe Volume** (its baked light for avatars and things that move). They look darker in the shade than
  they should; the sun and lamps still light them.
- **Shader materials in a world** show as plain materials: the surface is drawn, but the shader's own code doesn't run. A
  notice says "Shaders in this world show plain with Vulkan for now."
- **Shader materials on avatars and models** (the ones named in a model's .fst file, its materialMap) are left out. The
  model shows its own materials there instead: their colors, textures and glow. The default avatar, the Lightling, keeps
  its shader effects. Give your model's own materials a look you're happy with, so it looks right either way.
- **Texture memory.** **Settings > Displays > Quality > Texture memory** and the presets' texture limits don't apply
  yet: every texture is kept at full size. A world with very many large textures can use more graphics memory than
  you set; on a graphics card with little memory, some surfaces could lose their textures or the picture could stop.
  For such a world, untick **Use Vulkan (experimental)** and restart Darkride.
- **Waiting for textures.** The loading screen can lift before all of a world's textures have loaded, so some surfaces
  may look plain or blurry at first, then fill in by themselves.

With Vulkan off, all of these work as usual.

## Good to know

- **Vulkan pauses briefly the first time.** After you install or update Darkride, the first start with Vulkan can take a
  few seconds longer. Right after you arrive, the picture can pause for up to about half a second while Darkride gets
  the world ready for your graphics card. And the first time something new appears (an effect, an avatar or a web
  page), the picture can pause again for up to about half a second. A few pauses can come close together, also while
  riding. After that it's smooth: the pauses are gone or too short to notice.
- **Colors on a Mac** are true to the standard (color-managed sRGB) with Vulkan on. On a wide-color screen, the world
  looks a little darker than with Vulkan off, your own shaders included; docked panels and menus don't change. If you're judging
  your world's colors, check first whether Vulkan is on. OpenGL gets the same colors in a later version.
- Your choice is stored on this computer only, for you. A world, a script or a link can't turn it on.
