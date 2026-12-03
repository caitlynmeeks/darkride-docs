---
title: What's new in 1.1.5.2
description: Darkride 1.1.5.2 brings a safety fix for world servers and fixes for Walk Through Walls and for closing panels from the toolbar.
---

# What's new in 1.1.5.2

Darkride 1.1.5.2 beta is on [GitHub](https://github.com/caitlynmeeks/darkride-interface/releases/tag/v1.1.5.2-beta). This
page covers what changes for builders and for people who run their own world server. For what changed in 1.1.5.1, see
[What's new in 1.1.5.1](/releases/1.1.5.1/); for what doesn't work yet, see [Known issues](/known-issues).

**A small update with fixes.** If you have an older version of Darkride, please update to 1.1.5.2. Your settings carry
over from 1.1.5.1.

**A safety fix: update your world server.** If you host your own world, update its server to 1.1.5.2:
[How to update](/worlds/your-own-server#update-to-a-new-version). From 1.1.5.2, the Windows app's zip no longer includes
the world server: use the Windows world server download.

## Fixed

- **Walk Through Walls** now turns off when you quit, so it can no longer come back on by itself at the next start
  (before, quitting while seated or driving could leave it on)
  ([issue 114](https://github.com/caitlynmeeks/darkride-interface/issues/114)). Turn it on when you need it:
  **Navigate > Walk Through Walls** (⇧⌘N on a Mac, Ctrl+Shift+N on Windows) or **Settings**, under Looking and moving.
- A second click on a button in the toolbar now closes its panel again. Before, a panel that had opened in its own
  window came back to the front instead of closing. A panel hidden behind another one comes to the front first; the
  next click closes it.
- Stability and safety fixes.
