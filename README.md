# AvioWeave Wardrobe

<img src="icon.svg" width="72" height="72" alt="icon" align="right">


See the `project-naming` convention:
this name passed a quick collision check but hasn't been signed off.

AvioWeave Wardrobe: clothing, accessories and hairstyles for AvioWeave People, exported as a JSON package.

Part of the [AvioWeave](https://github.com/avioweave) family. Tracked issues:
[avioweave/avioweave#1-#5](https://github.com/avioweave/avioweave/issues?q=is%3Aissue+%5BWardrobe%5D).

## Vision
Lets a designer dress a character: paint PBR material regions over a baked-texture guide
before committing final shapes, add puffy garments and mesh add-ons (pockets, shoes, high
heels) beyond flat texture, attach accessories (purse, glasses), and set hair style plus
dye/highlight color, beard and eyebrow variants. Exports one versioned JSON package per
outfit/character. Builds on the rig in [avioweave/people](https://github.com/avioweave/people).

Grew out of the Sector 9 / Amethyst body-painting experiments — generalizing that into a
reusable tool instead of one-off per-character work.

## Character-creation depth (roadmap, added 2026-12-31)

Countering the "shallow character creation" criticism of AI-generated games: wardrobe should
expose a real **outfit-builder** surface, not just a fixed costume list.

- **Layerable slots** (base layer, mid layer, outerwear, footwear, accessories, hair) that can
  mix-and-match rather than swapping one whole "outfit" at a time.
- **Shared trait vocabulary with `people`** — age stage (via `growth`) and body proportions
  constrain which wardrobe items fit/clip correctly; read `people`'s character-creation-depth
  section for the other half of this.
- **Exported outfit JSON** alongside `people`'s character JSON, so a saved character carries its
  full look as portable data.

See `people`'s README for the paired roadmap note.
