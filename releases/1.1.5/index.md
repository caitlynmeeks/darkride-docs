---
title: What's new in 1.1.5
description: Darkride 1.1.5 brings Vulkan graphics to try, drivable model roads, vehicle parts that stay on, and what changes for scripts and world servers.
---

# What's new in 1.1.5

Darkride 1.1.5 beta is on [GitHub](https://github.com/caitlynmeeks/darkride-interface/releases/tag/v1.1.5-beta). This
page covers what changes for builders and for people who run their own world server. For what changed in 1.1.4.4, see
[What's new in 1.1.4.4](/releases/1.1.4.4/); for what doesn't work yet, see [Known issues](/known-issues).

**This is an important update.** If you have an older version of Darkride, please update to 1.1.5. Your settings carry
over from 1.1.4.4. If you run your own world server, update it to 1.1.5 as soon as you can: it has important stability
and safety fixes. [How to update](/worlds/your-own-server#update-to-a-new-version)

## Try Vulkan graphics

Darkride can now draw the world, its overlays (Emote, Snap, tooltips, the mute badge and the rest drawn over the world) and
Web entities (web pages in the world) with **Vulkan**, a newer way for the app to use your graphics card, on Windows and the
Mac. Docked panels and menus (the Inspector, Chat, Explore and the rest beside the view) work as before. It's off unless you turn it on, and a
world, a script or a link can't turn it on for you. How-to:
[Try Vulkan graphics](/app/vulkan).

- **Your worlds and vehicles work as before,** with the setting on or off. You don't need to change anything in them.
- **Colors on a Mac:** with Vulkan on, colors are true to the standard (color-managed sRGB). On a wide-color screen
  the world looks a little darker than with Vulkan off, your own shaders included; docked panels and menus don't change. If
  you're judging your world's colors, check first whether Vulkan is on.

## For builders

- **Drive on your own model roads.** Select a model (a road, a ramp, a piece of track), set its **Collision
  Shape** to **Exact, not dynamic**, and Darkride makes it drivable: it saves the shape vehicles drive on as a
  collision file. **Build > Make All Drivable** does every such model in the world at once. A line in the Inspector
  always says what vehicles drive on, with **Make Again** when you've changed the model. A new **Collision Model**
  field lets vehicles drive on a simpler model you made. How-to:
  [Make a model drivable](/worlds/drivable-models).
- **A vehicle's extra parts stay on it.** Anything attached to a vehicle's body (a bumper, a seat back, a
  steering wheel, a lamp: its children in the Entities list) now rides with it. Before, such parts could be left
  behind after a drive. The same goes for anything attached to a thing that moves on its own, like a lamp on a crate
  that gets pushed. A part with its own spin or slide keeps moving on its parent. If a vehicle in your world already
  has parts sitting off it, move them back once (drag them back onto it, or type the part's position in the
  Inspector), or put the vehicle out again from its pad or the **Create** menu; they stay on from now on.
- **Something saved in your world that falls over its edge is kept.** Darkride stops it at the bottom of the world and turns
  off its **Dynamic** setting, so it stays put. To use it again, find it in the **Entities** list (search for its name) and click
  its top row, type a **Position** in the Inspector where you want it (its parts come with it), then turn **Dynamic** back on.
  Don't press **F** to look at it: that flies you down to it. Things with a **Lifetime** are still removed when they fall. This is
  in the world's server: worlds on Darkride's hosting already have it, and if you run your own world server, update it to 1.1.5. If you can edit the world, use Darkride 1.1.5 or newer yourself too: on an older app, a thing you
  take over the edge yourself can still be removed.
- **A car on a Track starts right away.** In a world where nothing else was moving, a car on a Track could stand
  still for about 10 seconds before it ran. Now it starts at once. This fix is in the world's server: worlds on
  Darkride's hosting already have it, and if you run your own world server, update it to 1.1.5.
- **Copy a car together with its Track, and the copy rides the copied Track**, whichever you picked first. This
  works for paste, Duplicate, Undo and Redo, and for a script's `Clipboard.pasteEntities` or `importEntities`. A car
  copied without its Track still rides the original one.
- **Undo puts things back on their parent.** In Build mode, if you took an entity off its parent, then deleted
  that parent and brought it back with Undo, undoing the first change didn't put the entity back on it. Now it does.
  The same goes for a car's Track.
- **Texture overrides work again on binary FBX models.** In the 1.1.4 betas (Mac and Windows), a model's
  **Textures** override didn't apply to binary .fbx models, so the model kept its original pictures. Overrides you've
  already written now work, with nothing to re-export or edit.
- **Double-sided materials can keep their normals on back faces.** In a material's JSON (a Material entity's
  materialData or material file), or in a glTF material's `extras`, set `doubleSidedNormals` to `"keep"`: back faces
  are then lit with the normal as authored instead of having it turned toward the viewer, which suits foliage cards
  whose normals point out of the canopy. `"flip"` stays the default. Thanks to Ben Brennan for this change.
- **Give your world an arrival point** so people who fall off its edge come back to the right place. On your own
  world server, add a row with Path `/` under **Arrival points** on its settings page. Worlds made from a starter
  already have one; on a world on Darkride's hosting you can't set one yet. Without one, people come back to the
  world's center (0, 0, 0).
- **Importing keeps your computer's file addresses while you work on a world opened from a file on your
  computer** (Build mode's Import, or a script's `Clipboard.importEntities`), as the world file's own addresses do.
  Anywhere else they're still left out, and now you're told: the status bar adds, for example, "2 file addresses were
  left out." (point at it for the reason), and a script's log says so.
- **A world on another computer of your network is treated like one from the internet.** A world on this computer
  (at `localhost`), or opened from a world file on it, still keeps its scripts' addresses and file addresses. A world
  on a NAS or another PC can't use `file:` addresses or services on your computer: serve its models, pictures and
  scripts from the world's asset server or a web address. If its scripts need to reach web addresses on computers of
  your network, trust those computers with the environment variable `DARKRIDE_LAN_WORLD_ALLOW_LIST` (see
  [Run your own world server](/worlds/your-own-server#testing-on-another-computer-of-your-network)). A world's script can't read `file:`
  addresses through `XMLHttpRequest`, in any world.

- **A saved script that can't load, from your computer, Darkride's own scripts or My Files, now stays on your saved
  list instead of dropping off it, and runs again the next time Darkride starts once its file is back.**

- **A script loaded from a file on your computer that isn't run after its world reconnects now says why in the log,
  and what to do.**

## For scripts

- **A file a script downloads from its world's asset server**, with `Assets.getAsset` or `Assets.downloadData`,
  can be 16 MB at most, and so can what a gzip file unpacks to. For a bigger file, the script's callback gets an error
  instead of the data. Models, textures and sounds don't count: load them through an entity's properties, or with
  `ModelCache`, `TextureCache` or `SoundCache.prefetch`.
- `Assets.downloadData` now calls its callback when a download fails, too: `data` is `null` and the second
  argument's `errorMessage` says why.
- **`XMLHttpRequest` can read the world's own files.** A GET of an `atp:` address works, and its status reads
  like a web server's (200, 404, 403), so code that checks for 200 works the same. Other methods on an `atp:` address
  fail, with a line in the script's log.
- **A request that gets no answer** (connection refused, host not found, network down) now leaves one line in
  the script's log, such as `XMLHttpRequest to https://example.com failed: the host was not found.` An HTTP error (404,
  500…) is an answer your script reads, and leaves no line.
- **A world's scripts don't follow a redirect to an address that isn't http or https**, as browsers don't.
- **A world's scripts can't send or listen on a person's private chat messages.**
- **A world's scripts can't read or hear the visitor's microphone level, clipping or volume setting**
  (`Audio.inputVolume`, `Audio.inputLevel`, `Audio.clipping` and their change signals). Your own client scripts still
  can. In your own client scripts, `Audio.inputVolume` now reads back the volume that was set (0.0 to 1.0); before,
  any volume above 0 read as 1.
- An avatar's script can't call your own computer: web requests from a worn avatar can't reach it.
- Scripts that come from the network (a world's scripts, a worn avatar's scripts, or a script run from a web
  address) can't read or change the settings for face tracking, game controllers and SteamVR controllers: they get the
  default value, and the Script Log shows a warning. Scripts loaded from your own computer keep every setting.
- **On an object a world's script can use, a method that world scripts can't use is absent: `typeof` gives
  `"undefined"`, and calling it is the usual "not a function" error. An object that is only for the visitor's own
  scripts (`Menu`, for one) throws an error that says so when a world's script calls one of its methods.**

- **A world's script receives the world's public chat lines. Asset calls from a world's script go to that world's own
  asset server. The cache objects give counts and sizes.**
- **While you're in a world on a computer you trust, your own scripts loaded from a web address follow the same rule as
  the world's scripts; scripts loaded from your disk keep every address.**
- **A world's scripts can read the avatar's menu but not change it.** In a world's entity scripts,
  `MyAvatar.getAvatarMenu` and `getAvatarParameter` work, and `setAvatarParameter` is undefined: it's for your own
  scripts and the worn avatar's own scripts (such as an imported avatar's gesture script).
- **A world's animation overrides end when you leave the world** (`MyAvatar.overrideAnimation`,
  `overrideRoleAnimation`, `overrideHandAnimation`), so a world's cleanup code doesn't need to restore them. An
  override your own script set later is kept.
- **A world's scripts have selection lists of their own** (the `Selection` API). A list name a world's script
  uses is that world's own list, separate from yours and the app's; a world's script sees only its own lists and hears
  only their changes. It can highlight at most 2 lists at once (a third `enableListHighlight` returns `false` and logs
  a warning), and its lists and highlights go when you leave the world.
- **`Selection.selectedItemsListChanged(listName, world)`** has a second argument: `0` for a list of your own
  scripts or the app, otherwise the world whose scripts made it. Your own scripts hear every list's changes, a world's
  list of the same name too, so check `world === 0` for your own lists.
- **The pointing hand.** While a world's script keeps something in the Selection list named `worldHover`, the
  visitor's pointer becomes the pointing hand over the 3D view: add the thing on `hoverEnterEntity` and clear the list
  on `hoverLeaveEntity`.
- **When a snapshot can't be taken or saved, `Window.stillSnapshotTaken` and `Window.processingGifCompleted` now fire
  with an empty path instead of never firing** (`Window.snapshot360Taken` already did). Check for an empty path before
  you open or show the file.
- **`AvatarBookmarks.updateAvatarEntities` now puts the worn items you pass it on your avatar;** before, it put none
  on.
- **Type files for every kind of script.** `darkride.d.ts` (for JavaScript and TypeScript editors) and
  `darkride::api` (for Rust) come from the 1.1.5 build: lists of IDs, numbers, vectors and rotations are typed again
  (`Uuid[]`, `number[]`, `Vec3[]`, `Quat[]`), and entity property names complete in `Entities.addEntity` and
  `Entities.editEntity`. Beside `darkride.d.ts`, `darkride-agent.d.ts` is for agent scripts and
  `darkride-entity-server.d.ts` for server entity scripts, each with only the globals that kind of script has. In
  Rust, `darkride::agent` and `darkride::entity_server` sit beside `darkride::api`.
- **Text overlays have a solid background.** A script's 2D text overlay (`Overlays` type `"text"`) now has a
  solid background by default (`backgroundAlpha` 1.0, was 0.7). If your script sets `backgroundAlpha` itself, it keeps
  your value.
- A zone's tone mapping exposure set by a script now sticks: it reads back, saves with the world and survives a
  server restart.
- **In a world opened from a file, `Entities.deleteEntity` now removes the entity's children too**, as it
  already did in a world on a server.
- Scripts you run yourself can import from a plain file path again (for example `/Volumes/Work/world.json`); it
  had been refused since 1.1.2.1 ([issue 90](https://github.com/caitlynmeeks/darkride-interface/issues/90)).
- An entity script's `clickDownOnEntity` and `mousePressOnEntity` don't fire for the click that brings Darkride
  to the front.
- **Your own QML (overlay windows, tablet apps):** QML that imports `Qt5Compat.GraphicalEffects` still works. For
  new work, use `MultiEffect` from `QtQuick.Effects`, as Darkride's docked panels now do.

## Your own world server

- **Your world server's settings page opens only on the server's own computer until you set a settings
  password.** With a password set, it opens from your other computers too, behind that password; turn the sign-in off
  and it's local-only again, at once. On a rented server, open it over an SSH tunnel, as the
  [server guide](/worlds/your-own-server#_3-connect-it-to-your-world) shows. If assignment
  clients on other computers run scripts from the settings page's Run a script page, they need that password too.
  Scripts that restart the server through the settings page now need a `POST` to `/restart`, not a `GET`.
- World servers now limit the size of a file they load from a world's own files: models 128 MB, textures 64 MB,
  sounds 96 MB, scripts 16 MB, terrain files 32 MB, a model's collision file 8 MB, other files 128 MB. A larger file
  is not loaded, and the server's log says which one.
- World servers now fetch the content files a world names (terrain, avatars and the like) only from web
  addresses and from the world's own files. They refuse web addresses on the server's own computer or its local
  network, and they don't fetch `file:` addresses; the log says which address was refused. If your world keeps files
  there, move them into the world's files or onto a public web address.
- A world's own files are asked for no more than the size limit, and a web download stops as soon as it passes
  it.
- Your world server's settings page doesn't show its metaverse access token once it's saved; to change it, paste
  a new one.
- A world with a car on a Track now keeps its physics running even while nobody is in it. It's a small cost:
  about 3–4% of one processor core.
- If your world's vehicles fell through roads made from imported models with **Run vehicle physics on the
  server** on, update the server, then choose **Build > Make All Drivable** once in the 1.1.5 app.
