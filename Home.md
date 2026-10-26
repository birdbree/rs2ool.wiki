# rs2ool documentation

rs2ool (say it "R.S. Tool") is a Rust workspace for reading the revision-317 RS2 game cache, the data files of the original Java client. It decodes every record in that cache, renders models the way the original client draws them, and converts records into a separate, documented content-pack format. Everything runs offline against a cache you supply. No cache is included in the repository; you point the tools at your own copy of one.

This wiki covers the tools and also the formats themselves. If you're here to understand the 317 cache, start at [The cache](Cache) and [Records](Records). If you just want to dump or convert something, start at [Getting started](Getting-started).

## Start here

- [Getting started](Getting-started): build the workspace, point it at a cache, run your first commands.
- [Architecture](Architecture): the five crates, how data moves between them, and the rules they all follow.
- [Glossary](Glossary): the vocabulary used everywhere else (smarts, frame bases, labels, regions, packs).

## The 317 cache

- [The cache](Cache): the data file, the five indices, and what lives where.
  - [Primitives](Cache-primitives): integers, smarts, strings and HSL colours.
  - [Data and index files](Cache-data-and-index-files): sectors, chains and version trailers.
  - [Compression](Cache-compression): gzip and headerless bzip2.
  - [Archives](Cache-archives): jag archives and the entry-name hash.
  - [Versionlist](Cache-versionlist): per-file versions, CRCs and `map_index`.
  - [Config](Cache-config): the `.dat`/`.idx` definition tables and their opcode streams.
- [Records](Records): one page per record type.
  - Geometry and animation: [models](Record-model), [frame packs](Record-frame-pack), [sequences](Record-seq).
  - Definitions: [locations](Record-loc), [NPCs](Record-npc), [items](Record-obj), [identity kit](Record-idk), [spot animations](Record-spotanim), [floors](Record-flo), [variables](Record-varp-varbit).
  - World: [map regions](Record-map).
  - 2D: [sprites](Record-sprite), [textures](Record-texture), [fonts](Record-font), [interfaces](Record-interface).
  - Audio: [MIDI](Record-midi).

## How the original client uses the data

- [Client behaviour](Client-behaviour): what the original Java client does with what it reads.
  - [Coordinates and units](Client-coordinates)
  - [Colour](Client-colour)
  - [Animation](Client-animation)
  - [Model assembly](Client-assembly)
  - [Lighting](Client-lighting)
  - [Rasteriser](Client-rasteriser)
  - [Terrain](Client-terrain)

## The content-pack format

- [Packs](Pack-format): what a pack is and the kinds it can hold.
  - [Container](Pack-container) and [record ids](Pack-record-ids).
  - Records: [models](Pack-models), [materials](Pack-materials), [textures](Pack-textures), [sprites](Pack-sprites), [objects](Pack-objects), [kits](Pack-kits), [strings](Pack-strings), [rigs](Pack-rigs), [anims](Pack-anims), [structures](Pack-structures).
- [Conversion](Conversion): how cache records become pack records.
  - [Palette](Conversion-palette), [models](Conversion-models), [creatures](Conversion-creatures), [rig inference](Conversion-rig-inference), [clips](Conversion-clips), [validation](Conversion-validation), [objects](Conversion-objects), [floors](Conversion-floors), [textures and sprites](Conversion-textures-and-sprites), [determinism](Conversion-determinism), [inference](Conversion-inference), [structures](Conversion-structures), [structure purposes](Conversion-structure-purposes), [structure profiles](Conversion-structure-profiles).

## Tools and crates

- [Using rs2ool](Tools): the one binary.
  - [Examples](Tools-examples): one per subcommand.
  - [`rs2ool cache`](Tools-cache-commands) and [what a dump writes](Tools-dump-output).
  - [`rs2ool pack`](Tools-pack-commands).
  - [Captions](Tools-captions): describing sequences with a vision model you run.
  - [The explorer](Tools-explorer).
- [Crates](Crates): [rs2cache](Crate-rs2cache), [contentpack](Crate-contentpack), [rs2convert](Crate-rs2convert), [rs2classic](Crate-rs2classic), [rs2ool](Crate-rs2ool).
- [Development](Development): [testing](Development-testing) and [conventions](Development-conventions).
