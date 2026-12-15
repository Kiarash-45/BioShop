# BioShop

Free Windows hair and groom studio by **Kiarash Haidari**.

BioShop builds hair on meshes. You place shapes or import a model, make a groom card, and the card’s look — including its left and right colors — is what the hair uses. You can light the scene and export the hair blades, the groom image, and the lights for a game engine.

BioShop is hair software. It opens on an empty scene. It is not an animal-preset browser.

**[Download BioShop 1 (installer)](https://github.com/YOUR_USER/BioShop/releases/latest/download/BioShopSetup.exe)** · **[Portable](https://github.com/YOUR_USER/BioShop/releases/latest/download/BioShop-Portable.rar)** · **[All releases](https://github.com/YOUR_USER/BioShop/releases)**

Windows 10 or 11. Free.

## What it is

BioShop is a desktop studio for placing hair on 3D shapes and sending that hair to a game engine.

You work in an empty scene. You add primitives or import an OBJ mesh, generate or import a groom, and assign that groom to the selected object. The groom is a transparent card of hairs. Left and right color wells fade across that card, and that image is what the render uses.

A still from the camera uses the full hair shader. The live view stays lighter so the machine can keep up.

## What you can do

- Start from an empty scene. Add spheres, boxes, cylinders, cones, capsules, lights, and other primitives.
- Import an OBJ mesh and grow hair on it.
- Generate one groom at a time: Cat, Chicken, Girl hair, Men hair, or Fluff.
- Import your own groom image (PNG with transparency, or a `.FurImage`).
- Set a left color and a right color. The fade runs sideways across the card.
- Set the hair count. The slider is the number of hairs drawn on the object.
- Tilt a groom with points on that object only. The hairs stretch along the line from root to tip.
- Turn wireframe on or off.
- Render one still from the camera.
- Export for a game engine.

## Export for a game engine

BioShop exports the **rest pose** of the hair. It does not bake a movie of moving hair.

| File | What it is |
| --- | --- |
| `.obj` | The mesh plus the hair blades. Each blade has UVs into the groom image. |
| `.mtl` | Points the hair material at the groom image. |
| groom PNG | The groom card, with the left and right colors already in the picture. |
| `_lights.json` | Point lights: position, color, and intensity. |

A game engine should light those blades with its own renderer and move them with a wind or hair shader. That motion belongs in the engine. Baking every frame inside BioShop would only make a huge clip, and the game would still not be simulating the hair.

## Install

**Installer.** Run `BioShopSetup.exe`. It installs into a real folder, adds Desktop and Start menu shortcuts, and registers an uninstall entry in Windows Settings. Uninstall BioShop from **Settings → Apps**.

**Portable.** Unpack `BioShop-Portable.rar` and run `BioShop.exe`. Nothing is written into Windows Apps.

## Author

Kiarash Haidari

## License

BioShop is free. Say how you want others to use the source, then put that license here (for example MIT).
