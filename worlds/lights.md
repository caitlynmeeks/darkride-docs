---
title: Lights
description: Add point and spot lights, give them shadows, and shine an image through them (a cookie), in Build mode or from a script.
---

# Lights

Light your world with point lights and spot lights, give them shadows, and shine an image through them.

## Add a light

1. Turn on **Build** mode.
2. Click **Create**, then **Light**, then **Point Light** (it shines all around, like a bulb) or **Spot Light** (a cone,
   like a flashlight).
3. Select it and move it where you want it. The Inspector shows its settings.

You can also right-click in the view and choose **Create** > **Light** there: the light goes where you clicked.

## Its settings

| Setting | What it does |
| --- | --- |
| **Type** | **Point** or **Spot**. |
| **Color** | The light's color. |
| **Range** | How far the light reaches, in meters. Nothing past it is lit. |
| **Intensity** | How bright it is. |
| **Falloff Radius** | How quickly it dims: this far out, it's a quarter as bright. |
| **Shadows** | **Off**, **On** or **Important** (below). |
| **Spot Exponent** | How much brighter the middle of the cone is than its edge (spot lights only). |
| **Spot Cutoff** | How wide the cone is, in degrees from its middle to its edge (spot lights only). |
| **Cookie** | An image the light shines through (below). |

## Shadows

Set **Shadows** to **On** and the light casts shadows. Up to 8 spot lights and 4 point lights can cast shadows at once:
the nearest, biggest and brightest lights around you are picked. A light set to **On** stops casting shadows when
you're far from it. Set **Shadows** to **Important** on the lights that matter most: they're picked first, and they
keep their shadows at any distance.

- A spot light casts shadows while its **Spot Cutoff** is 75 degrees or less.
- Visitors see shadows on the **High** preset, or with **Shadows** switched on in **Settings** > **Displays** >
  **Quality**. The other presets turn them off. Cookies show either way.

## Shine an image through a light (a cookie)

A **cookie** is an image a light shines through, like a slide in a projector or leaves over a window. To give a light
one, use its **Cookie** setting:

- **From your computer:** click the small square beside **Cookie**, then **Choose File…**. Darkride uploads the image
  to the **images** folder in your My Files, as a public file, and fills in its link. You need to be signed in. Keep
  the image public: a private image won't load for your visitors.
- **From the web:** paste the image's web address into the field and press Return.
- **From the My Files panel:** drag the image onto the **Cookie** row.

To take a cookie off, click the **×** beside the field.

- A spot light projects the image down its cone. It shows while the **Spot Cutoff** is 85 degrees or less.
- A point light wraps the image all the way around itself, like a sky image (a panorama, twice as wide as it is
  tall). The image turns with the light.
- A cookie works with or without shadows.
- Up to 16 lights can show a cookie at once, with up to 8 different images among them. Reuse an image across lights
  to stay under it.

## From a script

A light keeps its cookie and its shadow choice in its **userData**, as JSON, and shadows also need **canCastShadow**
on. Build the JSON with `JSON.stringify`, so the quotes come out right:

```js
Entities.editEntity(lightID, {
    userData: JSON.stringify({ cookie: "https://example.com/leaves.png", shadows: "on" }),
    canCastShadow: true
});
```

- `shadows` is `"on"` or `"important"`; leave it out for no shadows.
- This replaces the light's other userData. To keep it, read the userData first, change the two entries, and write it
  back.
- If the userData isn't valid JSON, the light ignores it: no cookie, no shadows, and no message.
