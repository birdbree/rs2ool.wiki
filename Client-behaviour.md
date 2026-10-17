[Home](Home) › Client

# How the original client uses the data

The record pages say what the cache stores. This section says what the original Java client does with it: which way the axes point, how a frame bends a model, how parts merge, how faces are lit and drawn, and how tiles become ground. Read it when you need output that matches the original vertex for vertex or pixel for pixel.

The behaviour described here is what the code in `crates/` reproduces, mainly [`rs2convert::deform`](https://github.com/birdbree/rs2ool/blob/main/crates/rs2convert/src/deform.rs), [`rs2convert::creature`](https://github.com/birdbree/rs2ool/blob/main/crates/rs2convert/src/creature.rs), [`rs2cache::map`](https://github.com/birdbree/rs2ool/blob/main/crates/rs2cache/src/map.rs) and the software renderer in [`rs2classic`](Crate-rs2classic).

## Pages

| Page | Covers |
| --- | --- |
| [Coordinates](Client-coordinates) | axes and handedness, 128 units per tile and 240 per plane, 2048-per-turn tables and 8-bit frame angles, pack space |
| [Colour](Client-colour) | 16-bit HSL colours, the HSL to RGB table, brightness, colour 0 as transparent |
| [Animation](Client-animation) | applying a frame (origin, translate, rotate, scale, alpha), rotation order, implicit origins, sequence timing, loops, interleaving |
| [Assembly](Client-assembly) | merging models and welding vertices, recolours, scale after animation, equipment slots, object shaping and placement rotation |
| [Lighting](Client-lighting) | per-model lighting: flat and smooth faces, textured shades, ambient and contrast, the standard light setups |
| [Rasteriser](Client-rasteriser) | projection, the back-face test, depth buckets, priority interleaving, the fillers, texture pages, alpha blending |
| [Terrain](Client-terrain) | tile heights and the noise function, planes, underlay blending, ground lighting and shadows, overlay shapes, textured and invisible floors, tile flags |

## Where to start

If you're converting assets, read [Coordinates](Client-coordinates) first. Almost every "the model is mirrored" or "the arm bends backwards" bug comes down to an axis sign. Then [Assembly](Client-assembly) and [Animation](Client-animation) cover everything between the raw records and a posed mesh.

If you're reproducing the original look, [Colour](Client-colour), [Lighting](Client-lighting) and [Rasteriser](Client-rasteriser) follow a model from face colours to pixels.

## See also

- [Records](Records): the byte layouts this section builds on.
- [Conversion](Conversion): how this behaviour is carried into packs.
- [Explorer](Tools-explorer): the GUI that draws records with both the reference behaviour and the classic renderer.
