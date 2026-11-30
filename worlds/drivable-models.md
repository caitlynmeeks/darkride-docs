---
title: Make a model drivable
description: Let vehicles drive on a road, a ramp or a piece of track you brought in as a model. Darkride makes the shape vehicles drive on for you.
---

# Make a model drivable

Vehicles can drive on a model you brought in, such as a road, a ramp or a piece of track, once it has a **collision
file**: a copy of the model's shape that the world uses for driving. The model's walls and rails then stop vehicles
too. Darkride makes that file for you. This needs Darkride 1.1.5 or newer.

## Make one model drivable

1. Turn on **Build** mode and select the model.
2. In the Inspector, under **Model**, set **Collision Shape** to **Exact, not dynamic**.
3. A line under **Collision Shape** says what vehicles can do. Darkride starts making the model drivable by itself.
   If it doesn't, the line says "Vehicles can't drive on this yet." Click **Make Drivable**.
   - While it works, the line says "Making drivable…". A small road takes under a second.
   - When it's done, the line says "Vehicles can drive on this." It also says where its collision file is.

![The Inspector's Model section: Collision Shape set to Exact, not dynamic, the line "Vehicles can't drive on this yet." with a Make Drivable button, and an empty Collision Model field](./images/make-drivable-line.png)

One **Undo** takes it back.

## Make a whole world drivable

**Build > Make All Drivable** makes every model drivable at once, if its **Collision Shape** is **Exact, not
dynamic**. In a world made before 1.1.5, vehicles can fall through roads made from models. To fix that, set each
road's **Collision Shape** to **Exact, not dynamic** if it isn't already, then choose **Build > Make All Drivable**
once. It leaves alone any model whose shape came from an old Collision Model; to replace that shape, select the model
and click **Update**.

## Where the collision file goes

- **Signed in**: in **My Files**, in the **collision** folder, as a public file. The world has to read it, so it
  can't be private.
- **Signed out, or for a model you keep private**: in the world's own files, if you can change them.

Signed out, in a world whose files you can't change, the line says "Sign in to make this drivable".

Keep the collision file public, and leave it where it is, under its own name. If the file is moved, renamed or
deleted, or the file or its folder is made private, the line says "Its collision file is private or missing: vehicles
will stop driving on this when the world restarts." Click **Update** to make a new one.

## Questions you may see

**Cancel** is the default on each; if you cancel, nothing is saved.

- **"Save this model's collision file where visitors can read it?"** You see this when the model is on your own
  computer or your home network. If you click **Save**, its shape is saved where anyone who visits the world can read
  it. Darkride asks each time and doesn't remember your answer.
- **"Save this model's collision file as public?"** You see this when the model is private and you can't change the
  world's files. If you click **Save as Public**, the shape goes into My Files as a public file; the model file and
  its textures stay private.

## Drive on a simpler model

Darkride simplifies a very detailed model's shape for you, and the line says how closely the shape follows the model,
such as "(simplified, within 3 mm at this size)".

You can also make your own simpler model for vehicles to drive on. Make it in the same scene as the model people see,
so the two line up, and put its address in **Collision Model**, under **Collision Shape**. Darkride makes the shape
from it by itself, and the line says "Vehicles can drive on this, using its Collision Model." Keep
that file where it is: Darkride reads it again each time it makes the shape. It can stay private in My Files; the
shape made from it goes where any collision file goes ([Where the collision file goes](#where-the-collision-file-goes)).

## When the line asks for an update

The line always says what vehicles really drive on. These lines come with an **Update** button; click it to make the
shape again:

- "The model changed: vehicles still drive on the old shape."
- "Its Collision Model isn't in use yet: vehicles still drive on the model's own shape."
- "Vehicles still drive on its old Collision Model's shape." Darkride asks "Replace the shape from its old Collision
  Model?" first; click **Replace**.
- "Its collision file is private or missing: vehicles will stop driving on this when the world restarts."
- "Vehicles can't drive on this: its collision file isn't in My Files or this world's files."

After you change the model, click **Make Again** beside "Vehicles can drive on this." to make the shape from the model
as it is now. Do this too when you swap in a new version with the same outer size: the line may not notice that
change. **Build > Make Drivable** does the same for a selected model.

## On your own world server

On your own world server, a collision file matters only when **Run vehicle physics on the server** is on (see
[Run your own world server](/worlds/your-own-server)). Then the world server must be 1.1.5 or newer:
on an older one, vehicles still fall through roads made from models until you update it. With it off, each visitor's
Darkride moves their own vehicle, and vehicles drive on models without a collision file.

## Stop vehicles from driving on a model

Set its **Collision Shape** to anything other than **Exact, not dynamic**, or turn on **Dynamic**. Vehicles no longer
drive on it.
