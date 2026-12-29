---
title: Known issues
description: What doesn't work yet in Darkride 1.1.5.3, and what to do instead.
---

# Known issues

What doesn't work yet in Darkride 1.1.5.3, and what to do instead. Found something that isn't here? Tell us on
[Darkride's Discord](https://darkride.ai/discord), or email [support@darkride.ai](mailto:support@darkride.ai).

## Installing and opening

- **Windows: the portable copy doesn't open from inside the zip file.** Windows may ask you to extract the files
  first, or a box may say "libcrypto-1_1-x64.dll not found". From 1.1.5.3, install Darkride with the installer,
  Darkride-1.1.5.3-win-Setup.exe: see [How Darkride updates itself](/app/updates#windows). If you use the portable copy
  (the zip file), extract it first: right-click the zip in your **Downloads** folder and choose **Extract All…**, then
  open the **Darkride** folder inside the new folder and double-click **Darkride.exe**
  ([#120](https://github.com/caitlynmeeks/darkride-interface/issues/120)).
- **Windows may say it protected your PC when you open the installer, or Darkride.exe from the portable copy.**
  Darkride is signed, but its certificate is new, so Windows SmartScreen may stop it until more people have downloaded it. Click **More info**, check that the
  publisher is **Caitlyn Meeks**, then click **Run anyway**. If it shows a different publisher or **Unknown
  publisher**, don't run it. Only do this for Darkride from [darkride.ai/download](https://darkride.ai/download),
  which downloads it from Darkride's [GitHub releases](https://github.com/caitlynmeeks/darkride-interface/releases)
  ([#125](https://github.com/caitlynmeeks/darkride-interface/issues/125)).
- **Windows: "Darkride requires OpenGL 4.1 or higher".** This can show even on a recent graphics card. If your
  graphics are recent and Darkride starts anyway, you can ignore the message and tell us. If it doesn't start, install
  your graphics maker's latest driver. Darkride needs a graphics card whose driver offers OpenGL 4.1: roughly any
  NVIDIA or AMD card from 2010 on, or Intel HD 4400 (2013) or newer.
- **Fixed in 1.1.5: Darkride for Mac is notarized by Apple.** The first time, macOS asks whether you want to open an
  app downloaded from the internet: click **Open**.
- **On a Mac, until you've answered macOS's question about your local network, Darkride may say it can't reach a world on your
  own computer,** even though the world is running. This can happen each time you open Darkride. We've seen it with a world
  opened by a number address, such as 127.0.0.1. When macOS asks whether Darkride can find devices on your local network,
  answer it. Even without an answer, Darkride kept trying in our tests and connected by itself in less than a minute. A fix
  is planned.
- **Name tags, the loading screen and other parts of Darkride are gone, even after you install it again.** This can
  happen if one of Darkride's own files was missing at some point when you opened it: its default scripts then stay
  off. To turn them on again:
  1. Install Darkride again, if you haven't yet, and open it.
  2. In the **Settings** menu, tick **Developer Menu**.
  3. Choose **Edit** > **Running Scripts...**, and click **Load defaults**. (The button shows about a second after you
     tick **Developer Menu**.)
  4. If you like, untick **Developer Menu** again.

  A fix that stops this from happening is planned.

## Arriving in a world

- **Sometimes Darkride won't start a new instance for you.** It says why on the loading screen and on the world's card
  in **Explore**, and you can still join an instance that's already open:
  - **Your account is new.** An account can start instances once it's a day old. Darkride says how long that is, for
    example "Your account can start new instances in 5 hours, once it's a day old." This keeps the servers for people
    who've come to stay.
  - **Your email address isn't verified yet.** Verify it to start new instances.
  - **You've reached the limit for new instances, this hour or today.** Darkride says how long until you can start
    another.
- **On busy nights, Hop can land on a full instance and be turned away.** Click **More ⌄** on the world's card and
  open a **New instance** instead.
- **Explore says a Private instance is for "only you", but it isn't.** Private only leaves the instance out of
  Explore's lists; anyone who may come into the world can still join it. The same goes for a Friends instance. To keep
  everyone else out, the world itself must be set to **My friends** or **Only me and admins**; for a world of your
  own, see [Choose who can come in](/worlds/put-up-a-world#_6-choose-who-can-come-in). A fix is planned.
- **In VR, a heavy world can stutter while it loads.** Look at the loading screen and wait for it to finish.
- **If you go from a world to a world file and straight back to the same world, the loading screen can stay up,** and
  the world doesn't finish opening. If that happens, restart Darkride. To avoid it, go to another world before you go
  back. A fix is planned.

## Scripts and building

- **Delete files on the website, not in Build mode.** In Build mode's **My Files**, the wrong file can be deleted if the
  list refreshes while Darkride is asking you to confirm, for example just after another delete or an upload. Files
  deleted in the app are gone for good; [on the website](/worlds/put-up-a-world), they go to the **Trash** for 30 days.
  We're fixing this.
- **In Build mode, pressing Delete or Backspace right after you drag a model or image in from My Files can delete
  the file from My Files instead of the copy in the world.** It can't be brought back, and every world that uses it
  loses it. After you drop something, click it in the view before you press Delete. If a box says "Every world that
  uses it will lose it", click **Cancel**. A fix is planned.
- **Uploading a file to My Files replaces a file with the same name in that folder, without asking,** on darkride.ai and
  in Build mode: when you drop a file into the world, choose one in the Inspector, or upload one in the My Files panel.
  Every world that uses the old file changes, and the old file can't be brought back. To keep both, rename your file
  before you upload it: change at least one letter or number. A fix is planned.
- **Terrain you paint while signed out isn't saved.** Terrain is saved as a file in your My Files, so sign in before you
  paint. Signing in afterwards reloads the world, and the painting is lost. Leaving the world loses it too, and Darkride
  doesn't ask first.
- **The Code panel can lose typing you haven't saved.** Save before you open another script with **Edit** in the
  Inspector, and before you close the Code panel. Otherwise, most of what you typed since your last save can be lost.
  Switching scripts in the Code panel's own list keeps everything. If a script comes back marked as changed, read it
  before you save: it may hold only part of your typing, and saving replaces your script with it. A fix is planned.
- **A script that adds an entity and changes or deletes it right away can lose the change or the delete,** with no error:
  it can reach the server before the entity does, and the server drops it. Your script sees it as if it had worked, but
  the world never gets it. This happens most in agent scripts and entity server scripts, and in the app with the first
  entity a script adds after you arrive in a world. Put every property into the `Entities.addEntity` call. When that isn't
  possible, such as with two entities that refer to each other, add both, wait two seconds, then change the first one:

  ```js
  Script.setTimeout(function () {
      Entities.editEntity(firstID, { userData: JSON.stringify({ partner: secondID }) });
  }, 2000);
  ```

  This replaces the entity's whole `userData`, so put everything it needs into it. Wait two seconds before you delete an
  entity you've just added, too. Avatar entities and local entities don't have this problem. A fix is planned.
- **If a world stops answering while you're building, your latest changes can be lost.** For about half a minute
  nothing tells you, and Build mode looks normal; then a window says Darkride can't reach the world. If the world comes
  back sooner, you may see no sign at all. Anything you added, moved, changed or deleted in that time may never have
  reached the world, which then stays as it was before, for everyone. If a world seems stuck, or that window appears,
  wait until the world answers. Then leave it and come back, and check the last things you did. A fix is planned.
- **If the connection drops for a few seconds while you're building, changes you make in that time may not reach the
  world,** even though most of them look finished on your screen. They can arrive later, when you make your next change,
  or not at all. A change that arrives late can also replace a newer one to the same thing, yours or someone else's. You
  may see no sign of a drop at all. If you think there was one, leave the world and come back, then check the last
  things you did and do again what's missing. A fix is planned.
- **When a world on your own computer first turns you away (full, wrong version, not allowed, timed out) and then lets you
  in by itself,** its entity scripts that are files on your computer don't run until you reload the world's content or
  visit it again.
- **Scripts on your own computer or home network don't load** in 1.1.2 and newer apps, or on any 1.1.2 or newer
  world server, Darkride's included. See
  [What's new in 1.1.2](/releases/1.1.2/#scripts) for where scripts can live.
- **`location = "hifi://…"` (or `Window.location = …`) does nothing.** Use
  `location.handleLookupString("hifi://…")` instead.
- **In a world opened from a world file on your computer, every entity gets a new ID each time the world loads.** A
  script that names another entity by the ID written in the file finds nothing, and there's no error. A world on a
  world server keeps its IDs. Find the entity by its name instead (`Entities.findEntitiesByName(…)`), or keep the ID
  that `Entities.addEntity(…)` gives you.
- **When several scripts `require` the same file at the same moment, only one may get it:** the others can get an
  empty module, with no error. A row of identical objects, each with the same script, can meet this. For now, put the
  module's code in the script itself. A fix is planned.
- **Scripts share a module they `require` only if its `module.exports` is an object.** If it's a function, text or a
  number, the file runs again for each script. Export an object instead:
  `module.exports = { open: function () { … } };`. Then all of a world's entity scripts that load it from the same
  address share one copy, and when one of them changes a value in it, the others see the change. Each person's app
  has its own copy, so nothing is shared between people this way. A fix is planned.
- **Keep userData, and a Material's materialData, under 1,200 bytes.** A longer value isn't saved: a new entity or
  Material with one isn't added, and a change that would make one is ignored. Darkride doesn't show a message about it
  yet. Keep long data in a file instead: put a material in a material file and link it, and have a script load long
  data from a file.
- **A Track with more than about 100 points never reaches the server or other people.** It vanishes for them, and
  Darkride shows no warning on screen. Keep tracks under about 100 points.
- **A script that moves your avatar by setting `MyAvatar.position` can be undone by the next physics step**, leaving
  the avatar where it was. Check the position a frame later and set it again. The built-in teleports (`/tp`, Hop,
  bookmarks) aren't affected.
- **Setting all of an avatar's worn items in one call wears nothing.** `MyAvatar.setAvatarEntityData(…)` in an app
  script, or `Avatar.setAvatarEntityData(…)` in a bot (agent) script, leaves the avatar wearing nothing, with no error.
  Add the items one at a time instead: in an app script, `Entities.addEntity(properties, "avatar")` for each one. In
  a bot script, add the items one at a time too; write to [support@darkride.ai](mailto:support@darkride.ai) and we'll
  send you the call. Reading them with `getAvatarEntityData` works. A fix is planned.
- **In Build mode, a model you add that takes more than about 5 seconds to load can come in at the wrong size,**
  stretched or squeezed to fit a 1 m box. Once it shows, select it and set all three **Scale** numbers to 1 in the
  Inspector (1 is the model's own size). A fix is planned.
- **A detailed model scaled down very small can have holes in its collision.** With **Collision Shape** set to
  **Exact, not dynamic**, Darkride leaves out triangles smaller than about 1&nbsp;mm at the model's size in the world.
  Where a whole area of the model is that fine, people and things can fall through it, with no warning. Make the
  model larger, use a less detailed model, or choose a different **Collision Shape**.
- **While Darkride is quitting, some calls a script makes from its `Script.scriptEnding` handler or an entity
  script's `unload` do nothing.** They return an empty or meaningless value, such as an empty list or `0`, with no
  error: for example, `MyAvatar.getAnimationRoles()` can return an empty list. Collect what you need before then, and
  keep it in your own variables.
- **Text entities' built-in fonts can't show Chinese, Japanese or Korean characters, emoji, or symbols such as ★ and ♥
  yet.** Those characters are left out and the rest of the text shows, though the line may wrap early or sit slightly
  off center. Greek and Cyrillic letters show only in the default font (Roboto), not in Courier, Inconsolata or
  Timeless. Accented letters such as é, ñ and ü show in every font. To show other text, put it in an image (an Image
  entity) or on a web page (a Web entity). We're looking into it
  ([#138](https://github.com/caitlynmeeks/darkride-interface/issues/138)).
- **Lines can draw black instead of their color.** Line entities made by scripts (`type: "Line"`), shapes with
  **Primitive Mode** set to **Wireframe**, and the **World Axes** (**Developer > Render**) draw black, or in their
  color only where they face the sun. PolyLines aren't affected, so a PolyLine can stand in for a line for now. A fix
  is planned.

## Frame rate

- **On a display of 100 Hz or more, such as 120 or 144 Hz, Darkride often runs at half the display's rate** (72 frames
  a second on a 144 Hz display), especially in Build mode. Anything that changes the size of the view can set it off,
  such as turning Build mode on or off, or opening or closing a panel docked beside the view, like Chat. Sometimes it
  starts on its own. It can stay at half rate for a while. Headsets and 60 or 75 Hz displays aren't affected.
  We're looking into it.

## Show Keys on Screen

- **Show Keys on Screen can miss a menu shortcut's last key.** For example, on Windows, **Ctrl + B** (Build mode on or
  off) shows only **Ctrl**, and **Ctrl** can stay on screen after you let go. Other menu shortcuts may do the same.
  The shortcuts themselves still work ([#123](https://github.com/caitlynmeeks/darkride-interface/issues/123)). See
  [Show your keys on screen](/app/show-keys).

## Make

- **On Windows, Make says Claude Code is "Not found", even when it's installed,** so you can't connect Make on
  Windows yet. Make looks for Claude Code under the name it has on a Mac. A fix is planned
  ([#122](https://github.com/caitlynmeeks/darkride-interface/issues/122)); until then, Make works on a Mac.
- **On a few computers, Make can't use Blender.** If Make's Connect step says "Blender isn't available here" even
  though Blender 5.2 or newer is installed, Make couldn't close Blender off on that computer, so it leaves Blender out.
  Everything else in Make works.

## Avatars

- **Something you wear on your avatar can come back a different size the next time you start Darkride:** a little
  smaller if your avatar is shorter than your height in Settings, a little larger if it's taller. It happens after you
  put it on or change it, and it stays that size. If a script of yours sets a worn item's size with
  `Entities.editEntity` and `dimensions`, set it again after each change to the item, and judge it after your next
  start: until then it looks the wrong size. A fix is planned.
- **The first time a Lightling comes into view after you start Darkride, the view may freeze for a moment** while
  Darkride gets the Lightling's look ready. It happens once per start. We're looking into it.

## Sound

- **With Push to talk on, Ctrl + M can turn your microphone on instead of muting it, and turn Push to talk off.** If you
  pressed it, open **Settings** > **Sound** and turn **Push to talk** back on: that closes your microphone. You don't need
  the shortcut with Push to talk: your microphone stays off until you hold the key to talk. We found this by reading the
  code and haven't tried it in the app yet. A fix is planned.
- **Holding down Ctrl + M, the Mute shortcut, can switch Mute on and off again and again.** When you let go, your
  microphone may be on, so people could hear you when you meant to mute. With Push to talk off, tap the keys once
  instead, then check that the microphone sign says **Muted**. We found this by reading the code too, and haven't tried
  it in the app yet. A fix is planned ([#142](https://github.com/caitlynmeeks/darkride-interface/issues/142)).
- **On Windows, after you go to another world, a Bluetooth headset may make squelching noises while your computer's own
  microphone is selected.** One person has reported this, and we haven't seen it ourselves yet. We're looking into
  it. If you hear it too, write to [support@darkride.ai](mailto:support@darkride.ai).

## Web pages in worlds

- **MP4 videos (H.264), live streams (HLS), and Vimeo and Twitch videos don't play on web pages in a world.** Use
  YouTube, or convert the video to WebM and upload it to My Files, as
  [Put up a world](/worlds/put-up-a-world#_4-add-your-own-models-images-and-sounds) shows
  ([#35](https://github.com/caitlynmeeks/darkride-interface/issues/35)).
- **A web page in your My Files can't keep anything in the browser or load files from its own folder.** Pages and SVG
  pictures in My Files run in a sandbox, for safety: no cookies or `localStorage`, no `fetch` of files beside them,
  no module scripts or web fonts from their folder, and no `alert` dialogs. Players and widgets embedded from other
  sites, such as a YouTube video, may not work inside such a page: put the video's YouTube page address in your Web
  entity instead. If your page needs these, host it on your own website, as
  [Put up a world](/worlds/put-up-a-world#_4-add-your-own-models-images-and-sounds) shows.
- **Fixed on the desktop in 1.1.4.2: clicks on web pages in a world land where you point again.** In VR the same fix
  applies, but a web page standing in a world hasn't been checked with a controller yet. If one doesn't respond in VR,
  tell us in [#67](https://github.com/caitlynmeeks/darkride-interface/issues/67).
- **On see-through web pages in a world, soft shadows show as a pale glow.** On a Web entity with a transparent
  background, a page's soft shadow (such as a CSS `box-shadow` in partly see-through black) or its faded, partly
  see-through edges show as a pale glow around the panel instead of a darker shadow. Fully solid and fully clear parts
  look right. Until it's fixed, use solid panels, or leave soft shadows and faded edges out of see-through Web
  entities. Seen on a Mac; not checked on Windows yet
  ([#82](https://github.com/caitlynmeeks/darkride-interface/issues/82)).

## Vulkan

- **With Vulkan on, headsets, snapshots a script takes with a second camera and Take Its Picture aren't available yet,**
  and shader materials show plain; see [Try Vulkan graphics](/app/vulkan).
- **With Vulkan on, a 360 snapshot saves no picture:** when a script calls `Window.takeSecondaryCamera360Snapshot` (for
  example, for an environment map), Darkride says so in a message instead. To take one, untick **Developer > Render >
  Use Vulkan (experimental)**, restart Darkride and run the script; then tick it again and restart.
- **With Vulkan on, a zone's Probe Volume isn't drawn yet,** so avatars and things that move in that zone don't get its
  baked light, and look darker in the shade than they should (the sun and lamps still light them). With Vulkan off it
  looks right: untick **Developer > Render > Use Vulkan (experimental)** and restart Darkride.
- **With Vulkan on, Build mode doesn't draw the outline around what you've selected.** The **Entities** list still
  shows what's selected, and so do the handles while you move, rotate or scale it. A fix is planned. To see
  the outline now, untick **Developer > Render > Use Vulkan (experimental)** and restart Darkride.
- **With Vulkan on, the lines Build mode draws to show a zone, a light's range, a particle effect or a selected
  vehicle's wheels and seats are thinner and paler** than with OpenGL. A fix is planned. To see them as
  before, untick **Developer > Render > Use Vulkan (experimental)** and restart Darkride.
- **With Vulkan on, Build mode can draw only part of its grid:** you may see just a patch of it, and its blue centre
  line may be missing. A fix is planned. To see the whole grid, untick **Developer > Render > Use Vulkan
  (experimental)** and restart Darkride.
- **With Vulkan on, the view can pause briefly the first time after you install or update Darkride:** for up to
  about half a second right after you arrive, and again the first time something new appears. After that it's smooth
  ([#106](https://github.com/caitlynmeeks/darkride-interface/issues/106)).
- **With Vulkan on, in a large, detailed world, the view can pause many times as you pass through places you haven't
  been since you started Darkride,** also while riding. Each pause is brief: the whole view stops for a moment and goes
  on, and a vehicle, its riders and the camera stay together. Much of this comes from a large image (texture) being
  sent to the graphics card in one piece; a fix for that is planned
  ([#116](https://github.com/caitlynmeeks/darkride-interface/issues/116)). We're still looking into the rest. OpenGL
  doesn't pause this way: to avoid it, untick **Developer > Render > Use Vulkan (experimental)** and restart
  Darkride.
- **With Vulkan on, on Windows, movement can look a little less smooth than with OpenGL on some displays.** To go back,
  untick **Developer > Render > Use Vulkan (experimental)** and restart Darkride.
- **With Vulkan on, Darkride doesn't limit texture memory yet, and the loading screen doesn't wait for every texture.**
  **Settings > Displays > Quality > Texture memory** and the presets' texture limits don't apply: every texture is
  kept at full size. In a world with very many large textures, Darkride can then use more graphics memory than you
  set; on a graphics card with little memory, some surfaces could lose their textures or the view could stop. In
  such a world, untick **Developer > Render > Use Vulkan (experimental)** and restart Darkride. The loading screen can
  also lift before all of a world's textures have loaded, so some surfaces may look plain or blurry at first, then
  fill in by themselves. With OpenGL, the loading screen waits for them.

## VR

- **In a headset, push to talk is the grip buttons on both controllers, held together.** Let go of either one to stop.
  Darkride doesn't tell you this yet: **Settings** > **Sound** says to hold T, which is the desktop's key, and the
  microphone sign says only "Hold to talk". A fix is planned
  ([#139](https://github.com/caitlynmeeks/darkride-interface/issues/139)). Push to talk has a separate switch for the
  headset: turning it on at your desk doesn't turn it on in VR, so turn it on in **Settings** > **Sound** with the
  headset on.
- **In a headset with push to talk on, pressing both grips about halfway or more opens your microphone, even when you
  only mean to hold something,** and people nearby can hear you. One grip alone doesn't. Muting yourself doesn't stop
  it: pressing both grips turns Mute off. To keep your microphone closed, put the headset on and, in **Settings** >
  **Sound**, turn **Push to talk** off and check that **Mute** is on. To talk, turn Mute off. A fix is planned.
- **If you leave VR while pressing both grips, your microphone may be open when you come back,** with **Push to talk**
  turned off. In the headset, open **Settings** > **Sound** and turn **Push to talk** back on: that closes your
  microphone until you press both grips again. To avoid it, let go of both grips before you leave VR. A fix is planned.
- **In a headset, pressing a text box on a web page in the world brings up the page's own small keyboard,** not the VR
  screen's. To type with the VR screen's keyboard, bring it up first with the keyboard button, then press the box, and
  type once the keyboard's line says "Typing in a page in this world". The page's small keyboard may still show.
- **In a headset, dragging inside a web page with the laser doesn't work yet** (a scroll bar, a slider, selecting
  text). On the VR screen, scroll with the stick.
- **In a headset, there's no control yet for driving a vehicle or standing up from its seat.** Use your computer's
  keyboard, with the Darkride window active: **W A S D** or the arrow keys drive, and **F** stands you up.
- **In a headset over Link, sound from web pages in worlds and from the Radio can play on your computer's speakers, not
  in the headset.** Opening the Link menu and coming back may bring it to the headset, or make the headset Windows'
  default sound device ([#110](https://github.com/caitlynmeeks/darkride-interface/issues/110)).
- **In VR on Windows, if the headset's link drops, Darkride goes back to your computer's screen.** To use VR again,
  quit and start Darkride again ([#68](https://github.com/caitlynmeeks/darkride-interface/issues/68)).

## Vehicles

- **In a world you're visiting, you can sit in the driver's seat of a go-kart or other vehicle its builder placed
  permanently, but it won't move,** because visitors usually can't edit permanent things there. Vehicles a script
  places for a limited time, like the rovers in Darkside, work for everyone. In your own world, have a server script
  place the vehicles visitors drive, with a `lifetime` (in seconds). The vehicle disappears when that runs out, so
  have the script place a new one when someone clicks, as Darkside's rover pad does. A fix is planned.
- **On a world server older than 1.1.5.1, locking a ride's Track or its cars can stop the ride for other visitors.**
  This includes worlds hosted by Darkride until their servers are updated. It can stay stopped after the world
  restarts. On such a server, leave a ride's Track and its cars unlocked. If a ride has stopped this way, unlock the
  Track and its cars. If you run your own world server, update both the server and the app to 1.1.5.1 or later.
- **A vehicle's extra parts can stay behind when it rides on another vehicle,** such as a kart parked on the
  airship's deck. For a vehicle of your own, build those parts into the body's model.
- **In first person on a vehicle's seat, turning the view can turn your avatar's body on the seat.**
- **In a world made before 1.1.5, driven vehicles (cars, karts, rovers) can fall through roads and walls made from
  models.** This happens where the world's server moves the vehicles: in worlds on Darkride's servers that have
  vehicles, and on your own world server when **Run vehicle physics on the server** is on. To fix it in a world of
  yours, turn on **Build** mode, set each of those models' **Collision Shape** to **Exact, not dynamic**, then choose
  **Build > Make All Drivable**: see [Make a model drivable](/worlds/drivable-models). If you run your own world server,
  update it to 1.1.5 or newer first.
- **In VR, put the VR screen away (press Y) before you sit in a vehicle.** The screen works while you stand on the
  moving monorail, but it hasn't been checked from a seat yet, including the Go-kart's.
- **Things attached to the avatar's sensor joint (`parentJointIndex` 65534) look misplaced to everyone watching while
  the avatar rides a vehicle.** They're right again once the avatar steps off. A fix is planned.
- **On the monorail, the world can slide a little for a moment as you come into or leave a station.** The car itself
  stays smooth. We're looking into it.
- **On a moving vehicle (the monorail, a car, a moving platform), its railings and things you carry can flick back
  slightly for a moment now and then.** The vehicle itself stays smooth. We're looking into it.
- **A dynamic entity doesn't ride along with a moving platform that's its parent, unless the platform has Reference
  Frame turned on.** Without it, the entity stays where it was while the platform goes on. Turn **Dynamic** off for that
  entity, and it rides along. A fix is planned.
- **A loose dynamic entity on a moving platform may never quite come to rest.** On a platform that has Reference Frame
  turned on, such as a train car, it rides along, but it may keep sending updates to everyone nearby, even when it looks
  still. If it doesn't need to move by itself, turn **Dynamic** off and make the platform its parent. A fix is planned.
- **On the monorail or in a car, kart or rover, the ride can jump forward or back for a moment when your
  connection's ping changes,** and once more about half a minute after it settles. Only you see the jump; if you're
  driving, steering can also feel rougher while it lasts. A steadier connection (wired, or strong Wi-Fi rather than
  mobile data) avoids it. A fix is planned ([#73](https://github.com/caitlynmeeks/darkride-interface/issues/73)).
- **A monorail car, or anything else that rides a Track, can stop far away and never arrive for you.** It can happen
  while you stay in one place and it goes a long way round behind you. The car itself keeps running, and people
  riding it aren't affected. To get it back, leave the world and come back, or restart Darkride. We're looking into it.
- **On a Mac, undocking a panel while you ride freezes the view for about a quarter of a second.** Undock panels
  before you get on; docking them back while you ride is fine.

## Your own world server

- **If objects, sound or other people stay missing after your world's server froze or was paused,** stop the assignment
  clients and start them again with the same command. Step 2 of
  [Run your own world server](/worlds/your-own-server#_2-install-and-start-the-server) has the command and how to stop
  them. A fix is planned.

## The radio

- **It plays through your computer's default sound output.** Darkride's volume doesn't change it: use the radio's own
  volume slider, or your computer's volume.
- **On Windows, keep the Radio in its own window (don't dock it).** Docked, its page may not draw on some graphics
  cards: it shows the wrong picture or none (the music plays on). We're looking into it.

In VR:

- **To hear it in the headset**, make the headset Windows' default sound device. Otherwise it plays through your
  computer's speakers.
- **Open the Radio from Home** on the VR screen (hold the menu button), or on your computer (**View** > **Panels** >
  **Radio**).
- **The Radio's music can stop when you take the headset off or leave VR.** Press **Play** to start it again.
