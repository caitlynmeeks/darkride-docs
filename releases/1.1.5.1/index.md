---
title: What's new in 1.1.5.1
description: Darkride 1.1.5.1 brings Show Keys on Screen, a built-in Emote panel, Block for people on other chat servers, and fixes for voices, mouse-look, Build mode and locked rides.
---

# What's new in 1.1.5.1

Darkride 1.1.5.1 beta is on [GitHub](https://github.com/caitlynmeeks/darkride-interface/releases/tag/v1.1.5.1-beta). This
page covers what changes for builders and for people who run their own world server. For what changed in 1.1.5, see
[What's new in 1.1.5](/releases/1.1.5/); for what doesn't work yet, see [Known issues](/known-issues).

**An update with stability and safety fixes.** If you have an older version of Darkride, please update to 1.1.5.1. Your
settings carry over from 1.1.5. If you run your own world server, update it to 1.1.5.1 as soon as you can.
[How to update](/worlds/your-own-server#update-to-a-new-version)

## What's new

- **Show Keys on Screen** (View menu) shows the keys and mouse clicks you press at the bottom of the 3D view, for
  people watching a stream or a recording. It's off until you tick it. See [Show your keys on
  screen](/app/show-keys).
- **If Darkride closes unexpectedly,** the next start opens Home or Explore instead of going straight back, says why,
  and offers a button to go where it would have gone: your last place, Home or the link you clicked.
- **Chat:** people on other chat servers now show which server they're on, beside their name, and an invite from one
  says who sent it and from where. You can **Block** someone on another server, from the top of your conversation with
  them or beside **Join** and **Decline** on their invite: their invites and messages are then hidden, and they're
  listed in **Chat > Friends > Blocked**, where you can unblock them.
- In the Chat list, **Local Chat** now has a map pin and shows the world you're in and how many people are here, and
  its message box says "Say something to the people here".
- **Emote** is now built into Darkride instead of a web page: it opens at once, even offline. The emote that's playing
  stays lit until it ends, and your eyes can follow your mood with one switch.

## Changed

- **Explore:** a world card's New instance line now says who sees each kind listed in Explore: "Listed in Explore
  for: everyone · your friends · only you". It wraps instead of being cut off on a narrow panel.
- **Worn items** can stack only a few deep, and one worn item can hold only so many others. When something doesn't go
  on, Darkride says why: on Build mode's status bar, or in a corner banner when Build mode is closed.
- **Field of view and draw distance** stay within the ranges in **Settings > Displays**. If a saved value was outside
  them, Darkride puts it back to standard and tells you once. Near clip starts at its standard value each time you open
  Darkride.
- **In a headset:** moving from one vehicle into another (car to car, or from a deck into a car) now ends stick
  scrolling on the screen, the same as boarding does. To scroll again, point the laser off the screen and back on.
- **Choosing a file:** **Upload…** in My Files, **Choose File…** on an Inspector image field and **Load Image…** for a
  terrain brush now open in the folder you last picked a file from, until you quit Darkride, instead of your home
  folder each time. **Import Entities** keeps its own folder.
- **Impostor bakes:** a bake that makes no card now says it failed and why, in plain words. With Vulkan on, **Bake** in
  the Inspector is greyed out and says why: impostors can't be baked with Vulkan yet. Impostors already baked stay as
  they are.
- **Make:** if Claude doesn't pick up one of your later chat messages within a minute, Make says so and points you to
  Terminal, where Claude Code may be busy, waiting for your answer, or at its usage limit.
- **Sign-in:** **Continue as** now goes in right away.
- **Running your own world server:** a trace file can be read only by the account that runs the server, and web
  addresses in it leave out user names and anything after the "?". If you ran a 1.1.5 world server with
  `--traceFile`, delete the trace files it wrote (they end in `.json.gz`, next to the path you gave): they were made
  before this fix.

## Fixed

- **Voices:** other people's voices no longer go quiet or stay delayed after a network hiccup or lost packets
  ([issue 75](https://github.com/caitlynmeeks/darkride-interface/issues/75)).
- **Headphones and microphones:** when the device you picked in Settings disconnects and comes back (Bluetooth
  headphones turned off and on, for example), Darkride switches back to it on its own
  ([issue 103](https://github.com/caitlynmeeks/darkride-interface/issues/103)).
- **Mouse-look:** in first person, turning slowly with the right mouse button held now turns smoothly instead of in
  small steps, on Windows and the Mac ([issue 84](https://github.com/caitlynmeeks/darkride-interface/issues/84)).
- **Mouse buttons:** if you switched apps while holding a mouse button in Darkride, the view no longer keeps turning
  with the mouse when you come back.
- **Vehicles:** on a 1.1.5.1 world server, locking a ride's Track or its cars no longer stops the ride for other
  visitors. A lock still keeps anyone from editing them. If you run your own world server, update both the server and
  the app. Worlds hosted by Darkride get it when their servers are updated.
- **Build mode:** after you resize something with the scale handles, you no longer fall through it.
- **Build mode:** on a slow connection, a model you add is now more likely to take its own size. One that takes more
  than about 5 seconds to load can still come in at the wrong size, stretched or squeezed to fit a 1 m box: once it
  shows, select it and set all three **Scale** numbers to 1 in the Inspector (1 is the model's own size).
- **Build mode:** a model or picture you drag into the world (from **My Files**, your computer or a web page) now lands
  where you let go, instead of off to the right.
- **Vulkan:** a terrain's ground now shows its layers' textures, instead of each layer's plain color.
- **Windows, with Vulkan on:** the red **Muted** sign and web pages in the world now look as they do with OpenGL up
  close, and a web page seen from far away no longer washes out into pale, uneven stripes.
- **Smoother with people around:** Darkride no longer stutters when someone nearby puts on or changes what they wear.
- Everything someone wore leaves with them when they go.
- A rare crash while a world loads with Vulkan on is fixed.
- Stability and safety fixes.
