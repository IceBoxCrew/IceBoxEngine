# 📦 IceBoxEngine — Assets & Content Browser

## Full documentation in English

### Actual for R-1.0.4 Version

> **IceBoxEngine** organizes every piece of game data — textures, sounds, sprites,
> materials, tilemaps, particle effects, UI, cutscenes, AI and more — as **assets**
> that live inside your project's `Content/` folder and are managed through the
> built-in **Content Browser**.
>
> This document is a complete reference for the **asset system** and the
> **Content Browser**: how assets are stored on disk, what a *sidecar* is, how
> references and redirectors keep your project stable, every asset type and the editor
> panel that opens it, how importing works, and how the browser handles creation,
> renaming, moving, deleting, bulk-editing and migrating content between projects.
>
> Scripting is **not** covered here. The Lua and Python APIs have their own
> dedicated references:
> [LuaAPI-EN-DOC.md](LuaAPI-EN-DOC.md) and [PythonAPI-EN-DOC.md](PythonAPI-EN-DOC.md).
> Asset **cooking** (compression for shipping) and **building** are covered in the
> companion document
> [Profiling & Building Games](Profiling-And-Building-EN-DOC.md).

---

## 📑 Table of Contents

1. [Introduction & the asset model](#1-introduction--the-asset-model)
2. [How assets are stored on disk](#2-how-assets-are-stored-on-disk)
   - 2.1 [JSON-based assets](#21-json-based-assets)
   - 2.2 [Sidecars (companion files)](#22-sidecars-companion-files)
   - 2.3 [Asset references & redirectors](#23-asset-references--redirectors)
   - 2.4 [The virtual file system (IceVFS)](#24-the-virtual-file-system-icevfs)
   - 2.5 [External changes & auto-refresh](#25-external-changes--auto-refresh)
3. [The Content Browser](#3-the-content-browser)
   - 3.1 [Layout](#31-layout)
   - 3.2 [Navigation & the folder tree](#32-navigation--the-folder-tree)
   - 3.3 [Top bar & search](#33-top-bar--search)
   - 3.4 [Type filters](#34-type-filters)
   - 3.5 [Thumbnails & live previews](#35-thumbnails--live-previews)
   - 3.6 [Selecting items](#36-selecting-items)
   - 3.7 [Creating assets](#37-creating-assets)
   - 3.8 [The item context menu](#38-the-item-context-menu)
   - 3.9 [Importing external files](#39-importing-external-files)
   - 3.10 [Moving, copying & renaming (sidecar-aware)](#310-moving-copying--renaming-sidecar-aware)
   - 3.11 [Deleting assets & reference safety](#311-deleting-assets--reference-safety)
   - 3.12 [The Asset References viewer](#312-the-asset-references-viewer)
   - 3.13 [Undo / Redo of file operations](#313-undo--redo-of-file-operations)
   - 3.14 [Bulk editing — Property Matrix](#314-bulk-editing--property-matrix)
   - 3.15 [Dragging assets into the scene](#315-dragging-assets-into-the-scene)
   - 3.16 [Migrating assets to another project](#316-migrating-assets-to-another-project)
   - 3.17 [Keyboard & mouse reference](#317-keyboard--mouse-reference)
4. [Asset type reference](#4-asset-type-reference)
   - [Common editor behavior](#common-editor-behavior)
   - 4.1 [Source files & their sidecars](#41-source-files--their-sidecars)
     - 4.1.1 [Textures and the `.ice_texture` sidecar](#411-textures-and-the-ice_texture-sidecar)
     - 4.1.2 [Audio and the `.ice_sound` sidecar](#412-audio-and-the-ice_sound-sidecar)
     - 4.1.3 [Fonts and the `.ice_font` sidecar](#413-fonts-and-the-ice_font-sidecar)
     - 4.1.4 [Video and the `.ice_video` sidecar](#414-video-and-the-ice_video-sidecar)
   - 4.2 [Sprite (`.ice_sprite`)](#42-sprite-ice_sprite)
     - 4.2.1 [The Spritesheet Slicer](#421-the-spritesheet-slicer)
   - 4.3 [Flipbook (`.ice_flipbook`)](#43-flipbook-ice_flipbook)
   - 4.4 [Animation / State Machine (`.ice_animation`)](#44-animation--state-machine-ice_animation)
   - 4.5 [Skeleton (`.ice_skeleton`)](#45-skeleton-ice_skeleton)
     - 4.5.1 [Dynamic bones, hair and cloth](#451-dynamic-bones-hair-and-cloth)
   - 4.6 [Tileset (`.ice_ts`)](#46-tileset-ice_ts)
   - 4.7 [Tilemap (`.ice_tm`)](#47-tilemap-ice_tm)
   - 4.8 [Material (`.ice_material`)](#48-material-ice_material)
     - 4.8.1 [Material node reference](#481-material-node-reference)
   - 4.9 [Material Instance (`.ice_matinst`)](#49-material-instance-ice_matinst)
   - 4.10 [Material Function (`.ice_matfunc`)](#410-material-function-ice_matfunc)
   - 4.11 [Material Parameter Collection (`.ice_mpc`)](#411-material-parameter-collection-ice_mpc)
   - 4.12 [FX / Particle System (`.ice_fx`)](#412-fx--particle-system-ice_fx)
     - 4.12.1 [Emitter settings](#4121-emitter-settings)
     - 4.12.2 [FX module reference](#4122-fx-module-reference)
   - 4.13 [Widget / UI (`.ice_widget`)](#413-widget--ui-ice_widget)
     - 4.13.1 [Shared element properties](#4131-shared-element-properties)
     - 4.13.2 [Element type reference](#4132-element-type-reference)
     - 4.13.3 [Animations](#4133-animations)
   - 4.14 [View / Post-Process Volume (`.ice_view`)](#414-view--post-process-volume-ice_view)
   - 4.15 [Cinema (`.ice_cinema`)](#415-cinema-ice_cinema)
   - 4.16 [AI / Behavior Tree (`.ice_ai`)](#416-ai--behavior-tree-ice_ai)
   - 4.17 [Class (`.ice_class`)](#417-class-ice_class)
     - 4.17.1 [Component reference](#4171-component-reference)
   - 4.18 [Localization (`.ice_localization`)](#418-localization-ice_localization)
   - 4.19 [Level (`.icemap`)](#419-level-icemap)
   - 4.20 [Script (`.lua`) & Text (`.txt`)](#420-script-lua--text-txt)
   - 4.21 [Decal (`.ice_decal`)](#421-decal-ice_decal)
5. [Importers](#5-importers)
   - 5.1 [Aseprite importer](#51-aseprite-importer)
   - 5.2 [GIF importer](#52-gif-importer)
6. [Asset cooking — overview](#6-asset-cooking--overview)
7. [Quick reference tables](#7-quick-reference-tables)
   - 7.1 [Extensions, types & editors](#71-extensions-types--editors)
   - 7.2 [Source file → sidecar map](#72-source-file--sidecar-map)
   - 7.3 [Auto-prefixes on import](#73-auto-prefixes-on-import)
   - 7.4 [Default names for new assets](#74-default-names-for-new-assets)
8. [FAQ & troubleshooting](#8-faq--troubleshooting)

---

## 1. Introduction & the asset model

In IceBoxEngine an **asset** is any reusable piece of game content stored as a file
inside your project's `Content/` directory. Levels reference assets, assets reference
other assets, and the engine loads them on demand at edit time and at runtime.

The asset system is built around a few deliberate design choices:

| Principle | What it means in practice |
| --------- | ------------------------- |
| **Human-readable** | Engine-native assets are plain **JSON** text. They diff cleanly in version control and can be inspected or hand-edited. |
| **Path-based references** | Assets reference each other by **relative path** (e.g. `Content/Sprites/Hero.ice_sprite`), normalized to forward slashes. |
| **Non-destructive import** | Raw source files (`.png`, `.wav`, `.ttf`, `.mp4`) are *never* modified. Import settings live in a separate **sidecar** file next to the source. |
| **Move-safe** | When you rename or move an asset, the browser rewrites references in dependent assets and, when needed, drops a **redirector** so nothing breaks. |
| **Pack-on-ship** | Loose files during development; an optional single compressed **IcePak** archive (`.icepak`) for shipping builds — with identical runtime loaders. |

The two halves of the system are:

* **The asset files & sidecars** — the on-disk representation (Section 2 & 4).
* **The Content Browser** — the editor panel that creates, organizes, imports and
  edits them (Section 3).

Each asset type has a dedicated **editor panel** that opens when you double-click the
asset. The full type-by-type catalogue, including which editor opens for each, is in
[Section 4](#4-asset-type-reference) and the [quick-reference table](#71-extensions-types--editors).

---

## 2. How assets are stored on disk

### 2.1 JSON-based assets

All engine-native assets (everything beginning with `.ice_`, plus `.icemap` levels)
are serialized as **pretty-printed JSON** (4-space indentation). Saving and loading
go through a shared serializer that:

* writes JSON to the asset path;
* on load, first looks for the file on disk, then falls back to the mounted
  **IceVFS** archive, then resolves through the **redirector** registry, and finally
  through the platform I/O layer (so the same code path works for loose files, packed
  builds, and Android/Web embedded assets).

A minimal asset therefore looks like ordinary JSON. For example, a **Flipbook**
(`.ice_flipbook`) on disk:

```json
{
    "DefaultFPS": 12.0,
    "Loop": true,
    "MaterialMode": 0,
    "OverrideShadingMode": 0,
    "OverrideBlendMode": 0,
    "OverrideAlphaClipThreshold": 0.5,
    "OverrideMaterialPath": "",
    "Frames": [
        { "SpritePath": "Content/Sprites/Run_0.ice_sprite", "Duration": 0.0833 },
        { "SpritePath": "Content/Sprites/Run_1.ice_sprite", "Duration": 0.0833 }
    ]
}
```

> **You normally never hand-edit these.** Each asset has a purpose-built editor. The
> JSON format is documented here so you understand version-control diffs and the
> relationship between assets.

### 2.2 Sidecars (companion files)

Source media — images, audio, fonts and video — are **not** engine-native assets.
They keep their original format untouched. Instead, the engine stores their *import
settings* in a **sidecar**: a hidden JSON file that sits next to the source file and
shares its base name with a different extension.

| Source file | Sidecar | Holds |
| ----------- | ------- | ----- |
| `T_Hero.png` | `T_Hero.ice_texture` | Filtering, wrapping, mipmaps, sRGB, max size, pixel format, atlas flag … |
| `S_Jump.wav` | `S_Jump.ice_sound` | Volume, pitch, group, 3D attenuation, filters, reverb … |
| `F_Title.ttf` | `F_Title.ice_font` | Default size, antialias, glyph ranges, atlas size … |
| `V_Intro.mp4` | `V_Intro.ice_video` | Width, height, FPS, duration (probed metadata), Is Post Processed, Is Lit |

Sidecars are **hidden** in the Content Browser — you never see `.ice_texture` /
`.ice_sound` / `.ice_font` / `.ice_video` entries. Instead you see the source file
(e.g. the `.png`) and edit its settings through the appropriate panel
(Texture Settings, Sound Settings, Font Editor, Video Player). The sidecar is created
automatically on import (Section [3.9](#39-importing-external-files)) and is always
moved, copied, renamed and deleted **together** with its source file
(Section [3.10](#310-moving-copying--renaming-sidecar-aware)).

> Sidecars are also the input to **cooking**: e.g. a texture's `sRGB` and
> `MaxTextureSize` flags, or a font's declared glyph ranges, drive what the cooker
> produces for a shipping build. See
> [Profiling & Building Games](Profiling-And-Building-EN-DOC.md).

### 2.3 Asset references & redirectors

Because assets reference each other by **path**, moving or renaming an asset would
normally break every asset that points at it. IceBoxEngine prevents this with the
**Asset Redirector** system.

When you move or rename an asset through the Content Browser, the engine:

1. **Rewrites references** inside every dependent asset under `Content/` so they point
   at the new path.
2. If anything still referenced the old path, it writes a **redirector** — a small
   `.ice_redirect` file recorded in **`Saved/Redirectors/`** that maps
   `OldPath → NewPath`. Any later load of the old path is transparently resolved to
   the new one.
3. Clears caches and asks the asset manager to refresh.

Redirector files store the original path, the new path, and a timestamp; the file name is
the original path encoded so one flat folder can hold the whole registry. Redirectors live
**outside** `Content/` on purpose — they are project metadata, not shipped content, so they
never appear in the browser, never end up in a build, and never confuse a reference scan.

The registry is loaded once and kept in memory. On load the engine **prunes stale
redirectors**: if the target of a redirector no longer exists, the redirector file is
deleted.

Redirector chains are followed up to a safety limit (20 hops). You can **consolidate**
redirectors (collapse chains, rewrite the files that still point at old paths, and remove
what is no longer needed) from the empty-space context menu — see
[Section 3.7](#37-creating-assets); the menu entry shows the current redirector count and
is disabled when there are none. The engine also consolidates redirectors automatically
right before a build.

The redirector subsystem also powers the **Asset References viewer**
(Section [3.12](#312-the-asset-references-viewer)), which scans the project to list
what references an asset (incoming) and what an asset references (outgoing).

### 2.4 The virtual file system (IceVFS)

At runtime a game can read assets either as **loose files** under `Content/` or from
one or more mounted **IcePak** archives (`.icepak`). The **IceVFS** layer makes both
transparent:

* Paks are mounted as **layers**; later mounts override earlier ones (so DLC or patch
  paks can shadow base content).
* Every read tries mounted paks first, then resolves through the redirector registry,
  then falls back to a loose file on the platform file system.
* A game built with **Protect Content** mounts only paks encrypted with its own content key
  (IcePak version 2) and decrypts every file as it reads it; an unencrypted pak, or one packed
  with another key, is skipped
  ([Profiling & Building → Protect Content](Profiling-And-Building-EN-DOC.md#protect-content)).

This is why the *same* asset-loading code works whether you run loose in the editor,
ship loose files, or ship a packed `Content.icepak`. The IcePak format and packing
options are covered in
[Profiling & Building Games](Profiling-And-Building-EN-DOC.md). Scripts read the game's own
data files through the same layer with
[`Content`](LuaAPI-EN-DOC.md#content--reading-the-games-own-files).

### 2.5 External changes & auto-refresh

The editor **watches the whole `Content/` folder**, sub-folders included, while it is open,
so you do not have to work exclusively through the Content Browser. It watches every engine
asset type — all `.ice_*` files and `.icemap` — plus the source formats the engine imports
(`.png`, `.jpg`, `.jpeg`, `.wav`, `.ogg`, `.mp3`, `.flac`, `.ttf`, `.otf`, `.mp4`, `.avi`,
`.mkv`, `.mov`, `.webm`) and `.lua` / `.txt`.

When a file is **created** outside the editor (copied in with Explorer/Finder, produced by
an external tool, pulled in by version control), the engine does the same sidecar work the
importer would: a missing `.ice_texture`, `.ice_sound`, `.ice_font` or `.ice_video` is
generated with default settings. Dropping a `.png` straight into `Content/Textures/` is
therefore a perfectly valid way to add art — it simply gets no type prefix and no
name-conflict check, which only [importing through the browser](#39-importing-external-files)
adds.

When a file is **created, modified or deleted**, the editor:

* refreshes the asset manager, so open editors, thumbnails and the viewport pick up the new
  contents;
* outside Play mode, reloads every class instance in the open level, so an edited class
  updates in place. During Play the running game keeps its entities as they are — a changed
  `.ice_class` reloads the scripts of its instances instead (see below) — and the class
  instances of the level are reloaded when Play stops;
* reloads the game localization tables when a `.ice_localization` changed — during Play too,
  keeping the game's language and the tables it loaded with `LoadLocalization`;
* lists the change in a small floating **File Changes** window (`Created` / `Modified` /
  `Deleted` and the file name). Each line stays for 5 seconds, **Clear** empties the list
  and closing the window dismisses it; the window only appears outside Play mode.

The Content Browser's folder tree and item grid show files and folders created, renamed or
deleted outside the editor within about a second and a half; changes made from the browser
itself appear at once.

The editor reloads assets at most once every two seconds: changes that come sooner are not
dropped but reloaded together when the two seconds are up. After its own saves it holds off
for a few seconds and until it has looked at the folder again, so the files it wrote never
come back as changes from outside — however long the frames after the save are (the first
frames of Play while shaders compile) and however slowly the folder is scanned. A change made
outside the editor at that same moment does not reload anything by itself; the next refresh
picks it up — after the next change the editor notices, on entering Play with **Update All
Assets on Play** or with **File → Update All Assets** (`Ctrl+R`). When many files arrive at
once — a whole folder copied in — every new file still gets its sidecar from the watcher as
soon as it appears, and one refresh picks all of them up.

Class scripts are a separate case: with **Edit → Auto-Compile on Play** on, a class changed
during Play — saved in the Class Editor or by another program — hot-reloads the scripts of
its instances and of the instances of classes that inherit from it; see
[Editor → Edit](Editor-EN-DOC.md#32-edit).

Note that the watcher **does not** rewrite references — moving or renaming assets outside
the editor still breaks links, because nothing rewrites the paths or drops a redirector.
Reorganize through the Content Browser
([3.10](#310-moving-copying--renaming-sidecar-aware)); use the file system for *adding* and
*editing* files.

---

## 3. The Content Browser

The **Content Browser** (`Window → Content Browser`) is the central hub for all
project content. It is rooted at your project's `Content/` folder and only ever
operates inside it.

### 3.1 Layout

The panel is split into a **top bar** and three regions separated by draggable dividers:

```
┌─────────────────────────────────────────────────────────────────┐
│ [Back]  Current: Content/Sprites     [Search…] [X]  [+ Import]  │   ← Top bar
├──────────────┬───────────┬──────────────────────────────────────┤
│ Folder tree  │  Filters  │            Content area              │
│ ▸ Content    │  ☐ Levels │   ▢ T_Hero   ▢ Hero.ice_sprite  …    │
│   ▸ Sprites  │  ☐ Sprites│   ▢ …        ▢ …                     │
│   ▸ Audio    │  ☐ Audio  │                                      │
│   …          │  …        │                                      │
└──────────────┴───────────┴──────────────────────────────────────┘
```

* **Folder tree** — the recursive **folder tree** rooted at `Content`.
* **Filters** — a narrow column of asset-type **filters** ([3.4](#34-type-filters)).
* **Content area** — a grid of thumbnails for the current folder; it takes whatever width
  the other two regions leave.

Drag a divider to widen or narrow the region next to it, and **double-click** it to put it
back to its default width (see [Common editor behavior](#common-editor-behavior)).

### 3.2 Navigation & the folder tree

* The **folder tree** mirrors the directory structure under `Content/`. Click a folder
  to make it the current directory; the tree auto-expands to reveal the current folder.
* **Double-click a folder** in the content area to enter it; **double-click an asset**
  to open its editor (Section [3.8](#38-the-item-context-menu) lists the per-type
  editors). Entering a folder also **clears the search box**, so you always land on the
  folder's real contents.
* The top-bar **Back** button (shown when you're below the root) goes to the parent
  folder.
* You can **drag items onto folders** — in the tree or in the content area — to move
  them (Section [3.10](#310-moving-copying--renaming-sidecar-aware)). Dropping onto the
  **Content** root moves items to the top level.
* The tree remembers which folders you expanded, and it auto-expands the whole path down
  to the current folder whenever the view jumps somewhere (for example from the
  [reference viewer](#312-the-asset-references-viewer) or from a script).
* **Right-click a folder** — in the tree *or* in the content area — for **Folder Color ▸**,
  which tints that folder in both places. Colors are stored per project in
  `Config/ContentBrowser.json`, so they survive restarts, and they follow the folder when
  it is renamed, moved, copied or when the operation is undone.

### 3.3 Top bar & search

| Control | Function |
| ------- | -------- |
| **Back** | Navigate to the parent folder (hidden at the root). |
| **Current: …** | Shows the current directory path. |
| **Search…** | Live, case-insensitive filter by file name — see below. |
| **X** | Clears the search box (only shown while the box has text). |
| **+ Import** (green) | Opens a native multi-file picker to import external files into the current folder — see [Section 3.9](#39-importing-external-files). |

**Search is recursive.** As soon as you type something, the browser stops listing only
the current folder:

| Where you are | What the search covers |
| ------------- | ---------------------- |
| The **Content** root | The **whole project** — every folder, recursively. |
| Any **sub-folder** | That folder **and everything under it**. |

Matches from deeper folders are labeled with their **path relative to the search root**
(e.g. `Enemies/Boss/SP_Boss`) instead of just the file name, so you always know where a
result actually lives. Clear the search (or double-click a folder) to return to the plain
one-folder listing.

### 3.4 Type filters

The narrow **filter panel** between the folder tree and the content area lets you show only
certain asset categories. Each filter is a color-coded toggle; enabling one or more
filters restricts the view to those types (combined with the search box). Available
filters:

`Levels`, `Classes`, `Views`, `Cinemas`, `Sprites`, `Flipbooks`, `Animations`,
`Skeletons`, `Tilesets`, `Tilemaps`, `Materials` (material / instance / function /
collection), `Decals`, `FX Effects`, `Widgets`, `Textures`, `Audio`, `Fonts`,
`Localization`, `AI Brains`, `Video`, `Scripts`, `Text`.

The **All** button at the top of the panel clears every filter at once; it is highlighted
green while no filter is active.

Like search, **an active type filter makes the view recursive** — it gathers matching
assets from the current folder and everything below it (from the whole project when you
are at the root). Folders themselves are hidden while a filter is on, because the result
is a flat list of assets, not a directory listing.

With **no** filter active, everything is shown (sidecars remain hidden).

Search and filters work on a cached listing of the folder that is refreshed in the background,
so they respond instantly even in very large projects. While a recursive listing is being
gathered for the first time, three pulsing dots are shown in the content area.

### 3.5 Thumbnails & live previews

**Folders are always listed first**, then files, and the content area renders rich,
type-aware thumbnails. Every preview is drawn by the engine's own renderer with the asset's
real settings, so a thumbnail looks the way the asset does in the game and in its editor:

* **Folders** are drawn as a folder tile. A folder that **has contents** is filled and
  shows sheets peeking out of it plus a small **item-count badge** (`99+` past ninety-nine);
  an **empty** folder is drawn dimmed and hollow, so you can tell the two apart at a
  glance. The tile uses the folder's own color when one is set (see
  [3.2](#32-navigation--the-folder-tree)) and the default amber otherwise, and it brightens
  on hover. The count ignores hidden sidecar files, so it matches what you actually see
  when you enter the folder.
* **Textures** show the image itself (with a checkerboard behind transparency) exactly as
  the engine displays it: the texture's filtering, **Max Texture Size**, **sRGB**,
  **Pixel Format** and **Premultiply Alpha** settings are applied, and the aspect ratio is
  kept.
* **Sprites** show only their `SourceRect` region of the texture, over a checkerboard —
  so a sprite cut out of a sheet looks exactly like the sprite, not like the sheet. The
  sprite's blend mode is respected (Masked cut-outs, Opaque), and a sprite that uses a
  **material** or Additive blending is drawn by the engine renderer exactly as in the game;
  materials that change over time animate while you hover the tile.
* **Flipbooks** show their first frame and **animate while you hover them**, at the
  flipbook's own per-frame timing. Frames are aligned by their pivots exactly as in the
  game, and the flipbook's material override is honored. A non-looping flipbook plays
  once, holds its last frame for a moment and starts over. Move the pointer away and the
  preview resets.
* **Animations** (`.ice_animation`) show the flipbook of their **default state** and
  animate on hover with that state's speed and loop setting.
* **Skeletons** show the skeleton with its default skin, posed by its default animation,
  and play that animation (including dynamics) while you hover them. A skeleton that has
  no attachments yet is drawn as its bones.
* **Audio** files show their **waveform**, like the Sound Editor: the parts cut away by the
  start/end trim are dimmed and marked with yellow lines, and the loop region is tinted
  green when looping is enabled. A round **play button** sits in the middle of the tile:
  click it to preview the clip (using its `.ice_sound` settings, forced to non-spatial and
  non-looping). While the clip plays, the button shows a stop icon, the part that has
  already played is highlighted, a white **playhead** moves across the waveform and a
  **progress bar** runs along the bottom of the tile; clicking the button again stops it.
  Only one preview plays at a time, and it stops on its own when the clip ends.
* **Video** files show the decoded **first frame** framed by a film-strip border.
* **Fonts** are rendered as a crisp `Aa` sample using the font's own settings.
* **Tilesets** show the source texture with the **tile grid** drawn on top (using the
  tileset's tile size), inside an orange frame.
* **Tilemaps** are rendered the way the game draws them — every visible layer, all of the
  map's tilesets, rotated and multi-cell tiles, tileset materials and isometric or
  hexagonal projections — over the map area with a faint cell grid, as in the Tilemap
  Editor (the grid is left out when the cells become too small to read). Animated tiles
  play while you hover the tile.
* **Widgets** are rendered by the runtime widget renderer, so the thumbnail matches the
  Widget Editor canvas: every element type, text, images, nine-slice, toggles, checkboxes
  and progress/slider fills, including elements **inherited from a parent widget** and the
  results of [Desired Size](#4131-shared-element-properties) layout.
* **FX** assets are really simulated — all enabled emitters with their sub-effects and
  particle lights. The thumbnail shows the effect after a short warm-up (one-shot effects
  are captured at their fullest moment), and the effect plays live while you hover it;
  one-shot effects start over when they finish.
* **Materials** and **material instances** show the real compiled shader on the material
  preview surface (post-process materials and materials that sample Scene Color over the
  preview scene), with the material's
  textures and parameter values — including the instance's overrides — and a preview light
  for Lit materials. Materials that change over time animate while you hover them.
* **Decals** are drawn like in the Decal Editor: the first texture variant (its source
  rectangle), size, pivot, rotation, tint, blend and shading mode and the decal's
  material, over a checkerboard.
* **Classes** show the assembled entity with all of its visible components — sprites,
  flipbooks, the skeleton, tilemaps, decals, particle effects and widgets (world-space and
  screen-space) — in the same draw order as the Class Editor viewport, including
  everything inherited from parent classes. Hidden components are not drawn. Animated
  components (flipbooks, skeleton animation, effects, animated tiles and materials) move
  while you hover the tile.
* Anything without a preview (levels, scripts, notes, AI, Cinema, Views, material
  functions/collections, plugin types) shows a colored tile with its **type badge**.

A thin strip in the asset's **type color** runs along the bottom of every thumbnail. While a
preview is being prepared, the tile shows three pulsing dots. Previews are prepared in the
background and spread over several frames, only for the tiles that are on screen, so
opening a large folder, scrolling, searching or toggling filters stays smooth, and they are
rendered at the tile's real on-screen resolution, so they stay sharp with UI scaling and on
high-DPI displays.

Thumbnails refresh by themselves when the asset or anything it uses changes — its texture
or texture settings, material, sprites, parent class, tilesets and so on. Saving an asset in
its editor updates the affected thumbnails right away; files changed outside the editor are
picked up within about two seconds. Video memory used by thumbnails is capped, and the
thumbnails you have not looked at for the longest time are released first.

**Hovering** an asset for half a second shows a tooltip with its type
(e.g. `.ice_sprite (Sprite)`); hovering a **folder** shows its item count, or
*Empty Folder*.

Asset **type badges** (two-letter abbreviations such as `SP`, `MA`, `TM`) and
type colors help identify items at a glance — see the
[quick-reference table](#71-extensions-types--editors).

### 3.6 Selecting items

| Action | Result |
| ------ | ------ |
| **Click** | Select a single item. |
| **Ctrl + Click** | Toggle an item in/out of the selection. |
| **Shift + Click** | Range-select from the last clicked item. |
| **Ctrl + A** | Select everything currently visible (respects search and filters). |
| **Drag on empty space** | **Marquee (rubber-band) select** — every tile the box touches is selected. Hold **Ctrl** to add the marquee result to the existing selection instead of replacing it. |
| **Click empty space** | Clear the selection (a `Ctrl+click` keeps it). |
| **Drag an item** | Begin a move (or drag into the scene — see [3.15](#315-dragging-assets-into-the-scene)). |

### 3.7 Creating assets

**Right-click empty space** in the content area to open the *create* menu. New assets
are created in the current folder:

* **New Folder**
* **(Plugin types)** — any asset type registered by an installed plugin appears here, at
  the top of the menu. A plugin supplies the extension, display name, badge text and tile
  color, so its assets look and behave like built-in ones everywhere in the browser; see
  [Plugins & Mods](Plugins-And-Mods-EN-DOC.md).
* **Logic ▸**
  * **Create Ice Class** (`.ice_class`) — a reusable game object with components and scripting.
  * **Create Cinema** (`.ice_cinema`) — a cutscene timeline (camera, actors, dialogue, audio, screen effects, events).
  * **Create AI Brain** (`.ice_ai`) — a behavior tree.
* **Graphics ▸**
  * **Create Sprite** (`.ice_sprite`)
  * **Create Tileset** (`.ice_ts`)
  * **Create Tilemap** (`.ice_tm`)
  * **Create Flipbook** (`.ice_flipbook`)
  * **Create Animation** (`.ice_animation`)
  * **Create Skeleton** (`.ice_skeleton`)
  * **Create FX Effect** (`.ice_fx`)
  * **Create View** (`.ice_view`)
* **Materials ▸**
  * **Create Material** (`.ice_material`)
  * **Create Material Parameter Collection** (`.ice_mpc`)
  * **Create Material Function** (`.ice_matfunc`)
  * **Create Material Instance** (`.ice_matinst`)
  * **Create Decal** (`.ice_decal`)
* **UI ▸**
  * **Create Interface Widget** (`.ice_widget`)
  * **Create Localization** (`.ice_localization`)
* **Other ▸**
  * **Create Lua Script** (`.lua`)
  * **Create Text Note** (`.txt`)
* **Fix Up Redirectors (n)** — collapse and clean up the redirector registry. The
  number in the label is how many redirectors exist right now; the entry is disabled when
  that number is `0`.

New assets get a **type prefix and a unique default name** (`SP_NewSprite`,
`M_NewMaterial`, `CL_NewActor`, …) and a numeric suffix if that name is taken — see
[Section 7.4](#74-default-names-for-new-assets). Creation is recorded on the undo stack
([3.13](#313-undo--redo-of-file-operations)).

> Some asset types are also created **contextually** from a source file — for example,
> right-clicking a texture offers *Create Sprite (.ice_sprite)* / *Create Tileset (.ice_ts)*. See
> [Section 3.8](#38-the-item-context-menu).

### 3.8 The item context menu

**Right-click an item** for actions that depend on its type. The full set includes:

| Action | Available on | Effect |
| ------ | ------------ | ------ |
| **Folder Color ▸** | folders (also in the folder tree) | Pick one of twelve preset colors or a custom one, or **Reset Color**. Applies to every selected folder; saved to `Config/ContentBrowser.json`. |
| **Create Sprite (.ice_sprite)** | textures | Make a `.ice_sprite` (`SP_<name>`) from the whole image. |
| **Create Tileset (.ice_ts)** | textures | Make a `.ice_ts` (`TS_<name>`) from the image, tile size 64. |
| **Slice Spritesheet…** | textures | Open the [Spritesheet Slicer](#421-the-spritesheet-slicer) to cut the sheet into sprites. |
| **Import Aseprite Spritesheet** | an Aseprite `.json` in the project | Build sprites/flipbook from Aseprite data — see [5.1](#51-aseprite-importer). |
| **Create Tilemap (.ice_tm)** | tilesets | Make a `.ice_tm` (`TM_<name>`) that already uses this tileset in its first layer. |
| **Create Child Class** | classes | Make a subclass that inherits the parent class (and a stub script that calls back into it). |
| **Create Child Widget** | widgets | Make a widget that inherits the parent's canvas settings, **Pauses With Game** and elements. |
| **Create Material Instance (.ice_matinst)** | materials | Make a `.ice_matinst` parented to the material. |
| **Create Decal (.ice_decal)** | textures | Make a `.ice_decal` (`DC_<name>`) that already uses the image as its first texture variant. |
| **Create Flipbook from Sprite(s)** | one or more sprites selected | Build a `.ice_flipbook` from the selected sprites, ordered by file name. |
| **Bulk Edit via Property Matrix** | 2+ assets of the same kind | Open the [Property Matrix](#314-bulk-editing--property-matrix). |
| **Rename** | a single item | Rename, moving the sidecar and fixing references. |
| **Copy / Cut / Paste** | any | Clipboard operations (`Ctrl+C` / `Ctrl+X` / `Ctrl+V`). |
| **Asset References** | a single file | Open the [reference viewer](#312-the-asset-references-viewer). |
| **Migrate To...** | any | Copy the selection **and its dependencies** into another project — see [3.16](#316-migrating-assets-to-another-project). |
| **Delete** | any | Delete with reference-safety checks ([3.11](#311-deleting-assets--reference-safety)). |

Right-clicking an item that is **not** part of the current selection selects it first, so
the menu always acts on what you see highlighted. The type-specific entries at the top
appear only for a single selected item; the clipboard, migrate and delete entries work on
the whole selection.

**Double-clicking** an asset opens the matching editor:

| Asset | Opens |
| ----- | ----- |
| `.png` / `.jpg` | **Texture Settings** |
| `.wav` / `.mp3` / `.ogg` / `.flac` | **Sound Settings** |
| `.ttf` / `.otf` | **Font Editor** |
| `.mp4` / `.webm` … | **Video Player** |
| `.ice_sprite` | **Sprite Editor** |
| `.ice_flipbook` | **Flipbook Editor** |
| `.ice_animation` | **Animation Editor** |
| `.ice_skeleton` | **Skeleton Editor** |
| `.ice_ts` | **Tileset Editor** |
| `.ice_tm` | **Tilemap Editor** |
| `.ice_material` | **Material Editor** |
| `.ice_matinst` | **Material Instance Editor** |
| `.ice_matfunc` | **Material Function Editor** |
| `.ice_mpc` | **MPC Editor** |
| `.ice_decal` | **Decal Editor** |
| `.ice_fx` | **FX Editor** |
| `.ice_widget` | **Widget Editor** |
| `.ice_view` | **View Editor** |
| `.ice_cinema` | **Cinema Editor** |
| `.ice_ai` | **AI Editor** |
| `.ice_class` | **Class Editor** |
| `.ice_localization` | **Localization Creator** |
| `.lua` | **Lua Script Editor** |
| `.txt` | **Text Note editor** |
| `.icemap` | Opens the **level** in the main Viewport |

Opening an asset that is already open **focuses the existing panel** instead of opening a
second one; different assets of the same type each get their own panel — see
[Common editor behavior](#common-editor-behavior).

### 3.9 Importing external files

There are two ways to bring outside files in:

1. **Drag & drop** files from the OS onto the Content Browser.
2. The **+ Import** button in the top bar (native multi-file picker).

**Where a dropped file lands.** While you drag files over the editor, the folder under the
cursor is highlighted — in the folder tree *or* in the content grid — and that is where the
files go. Drop anywhere else in the panel and they go into the **current** folder. The
**+ Import** button always imports into the current folder.

On import, the engine:

* **Auto-prefixes** the file name by media type so content stays organized:
  `T_` for textures, `S_` for audio, `F_` for fonts, `V_` for video (skipped if the
  name already has the prefix). The `V_` prefix is added by **+ Import** only — a video
  dragged in from the OS keeps its own name.
* **Auto-creates the sidecar** with default settings: `.ice_texture` for images,
  `.ice_sound` for audio, `.ice_font` for fonts, `.ice_video` for video (the latter is
  probed for width/height/FPS/duration via FFmpeg when available). **+ Import** writes every
  sidecar straight away; for files dragged in from the OS the
  [content watcher](#25-external-changes--auto-refresh) writes it as soon as each file
  appears, for every file of a drop.
* For **`.gif`** files, runs the [GIF importer](#52-gif-importer) (produces a flipbook
  of sprites) instead of a plain copy.
* For **`.json`** files that are **Aseprite** exports, runs the
  [Aseprite importer](#51-aseprite-importer) (locating the matching PNG automatically).
  A `.json` that is *not* an Aseprite export is reported in the Console and skipped.
* Records the import on the undo stack, so a mistaken drop is one `Ctrl+Z` away. This
  covers plain file imports; the assets generated by the GIF and Aseprite importers are not
  on the undo stack — delete them if you did not want them.

**If the name is already taken**, a **file-conflict dialog** appears with three choices:

| Choice | Effect |
| ------ | ------ |
| **Replace** | Overwrite the existing file (the overwritten version is pushed onto the undo stack first, so it can be restored). |
| **Skip** | Leave the existing file alone and drop this one. |
| **Keep Both** | Import under a unique name (`name_1`, `name_2`, …), sidecars included. |

Tick **Apply to all conflicts** to answer once for a whole batch; otherwise the dialog reappears for
each conflicting file in turn. The same dialog handles name collisions when you **move** or
**paste** assets inside the project.

### 3.10 Moving, copying & renaming (sidecar-aware)

All structural operations understand sidecars and references:

* **Move** (drag onto a folder, or Cut + Paste) — moves the asset **and its sidecar**
  together, updates references in dependent assets, and creates a redirector if the old
  path was still referenced. Moving a **folder** rewrites the paths of everything inside
  it in one batch.
* **Copy** (Copy + Paste) — duplicates the asset **and its sidecar**; name collisions
  are auto-resolved with a unique suffix. Pasting into the folder the item already lives in
  is a no-op — paste into a *different* folder to duplicate. A cut clipboard is cleared once
  it has been pasted; a copied one stays, so you can paste it into several folders.
* **Rename** (`F2`, or **Rename** in the context menu) — a small dialog opens with the
  name pre-filled and the text field already focused; press `Enter` to confirm or `Esc` to
  cancel. You type the **base name only** — the extension is preserved automatically (for
  folders the whole name is editable). Renaming also renames the sidecar to match, updates
  references, and (if needed) drops a redirector. Type caches/thumbnails for the renamed
  asset are invalidated so previews refresh.

A redirector is created **only if something still points at the old path** after the
rewrite pass, so a tidy project accumulates almost none.

Because these operations are reference-aware, you can reorganize your `Content/` folder
freely without breaking levels or cross-asset links. Every one of them is undoable
([3.13](#313-undo--redo-of-file-operations)) while the browser is focused, and a batch
(multi-selection move, paste of several files) undoes as a **single step**.

### 3.11 Deleting assets & reference safety

Deleting opens a confirmation dialog that first **scans the whole project for references**
to everything you are about to delete.

**If nothing references them**, you get a green "safe to delete" note and a simple
**Yes / Cancel** confirmation (`Enter` confirms, `Esc` cancels).

**If something does**, the dialog lists every referencing asset (labeled with its type;
hover a row for the full path), warns that those references will break, and offers a
**Replace references with** [asset picker](#common-editor-behavior) limited to the same extension(s)
as the assets being deleted. Your choices are then:

| Choice | Effect |
| ------ | ------ |
| **Replace & Delete** | Repoint every reference at the replacement asset, then delete. Shown once a valid replacement is picked. |
| **Force Delete** | Delete anyway. Dependents that pointed at it will fail to resolve (or fall back to a redirector if one exists). |
| **Cancel** | Abort. |

Notes:

* Deleting a **folder** collects and deletes all assets inside it (with the same checks).
* **Sidecars** are removed alongside their source files.
* Deleting a **class file** also deletes the classes that inherit from it, recursively — a
  child class cannot exist without its parent. They are collected when the deletion runs,
  **after** you confirm, so the dialog itself lists only what you selected. Use
  [Asset References](#312-the-asset-references-viewer) on a base class first if you are
  unsure how many classes derive from it.
* Deleting is recorded on the undo stack **with the file contents**, so `Ctrl+Z` restores
  the files (whole folder trees included, and the removed child classes) and their sidecars.

### 3.12 The Asset References viewer

The **Asset References** action (item context menu, single file) opens a dialog with two
lists:

* **Referenced by** (incoming) — every asset that points *at* this asset, labeled with
  the referencing asset's type.
* **References to** (outgoing) — every asset that this asset points *to*.

Hover a row to see the full path. **Double-click** any entry to jump to that asset in the
browser (the view navigates to its folder, expands the tree and selects it). This is the
fastest way to understand an asset's dependencies before moving or deleting it.

### 3.13 Undo / Redo of file operations

The Content Browser records structural operations (create, rename, move, copy, delete,
paste, import, overwrite) on a **file-operation undo stack**, so you can reverse an
accidental reorganization.

`Ctrl+Z` and `Ctrl+Y` (or `Ctrl+Shift+Z`) act on **that** stack while the Content Browser is
focused, and on the **scene** undo stack otherwise — so undoing a file move never undoes an
entity move by accident, and vice versa.

Undo/redo restores files (and their sidecars, and whole folder trees with their contents)
and re-applies or rolls back the associated reference updates. Operations that touched many
files at once are grouped into a **single batch** and undo together. The stack keeps the
last 50 entries (never splitting a batch).

Every **Apply to All** of the [Property Matrix](#314-bulk-editing--property-matrix) is recorded
here too, as one batch: undo writes back the previous content of every file it changed and
removes the settings files it created; redo writes the applied content again. An apply whose
undo data would exceed 256 MB (for example, many very large tilemaps at once) is not recorded,
and a warning is logged instead.

### 3.14 Bulk editing — Property Matrix

Select several assets **of the same kind**, right-click, and choose
**Bulk Edit via Property Matrix** to open the **Property Matrix** panel. If the panel still
holds unapplied edits for another selection, you are asked whether to apply them first.

It is not a spreadsheet — it is a **merged property sheet**. The panel shows one set of
controls for the whole selection; changing any control writes that value into **every**
selected asset (and into every matching element, module, instance or tile inside them — see
the table below). Where the selected assets currently disagree, the field is highlighted and
shows `---` (checkboxes and colors get a `(*)` marker), so you can see at a glance which
properties are uniform and which are not.

Labels, value ranges and tooltips match the dedicated editor of each asset type. A field that
only matters in a certain mode (for example *LOD Bias* while mipmaps are on, or *Border Color*
for clamp-to-border wrapping) appears as soon as **at least one** selected asset uses that
mode — and the change is still written to all of them.

**The selected assets list.** The top of the panel lists every file with a status color
(hover a row for the full path and the details); summary lines under the list count each
status:

| Status | Meaning |
| ------ | ------- |
| normal | Loaded and up to date. |
| yellow — *missing parameters* | The file lacks some parameters (for example, it was written by hand or by a script). **Apply** writes them with their default values — the same values the engine already uses when it loads such a file — so the asset behaves exactly as before and the file becomes complete. |
| blue — *no settings file yet* | A texture, sound, font or video whose `.ice_texture` / `.ice_sound` / `.ice_font` / `.ice_video` sidecar does not exist yet. **Apply** creates it (sound defaults come from the project audio settings and the WAV loop region, exactly as in Sound Settings; video resolution, frame rate and duration are read from the video file, exactly as on import). |
| orange — *changed on disk* | Something else (another editor, version control, a script) modified the file after the panel loaded it. **Apply** re-reads the new version and replays your edits on top of it, so only the properties you actually changed are overwritten. |
| red | The file could not be loaded (missing, unreadable or damaged), or the last apply failed for it. It is skipped; the rest of the selection still works. |

| Control | Meaning |
| ------- | ------- |
| **Apply to All** | Write the current values to every loaded asset (see below). Also works with no edits at all — use it to write the missing parameters into every loaded file. |
| **Revert All** | Reload everything from disk and discard the pending edits. |
| unsaved marker | Shown while there are unwritten changes. |
| result line | After an apply: how many files were written, left unchanged, or failed. |

What **Apply to All** does:

* Only files whose content actually changes are written; files that would stay identical are
  left alone (their timestamps do not change either).
* Files are written in the engine's normal format, and every write is safe: the new content
  is written to a temporary file first and then swapped in, so a crash or a full disk never
  leaves a half-written asset.
* If a file fails, it is marked in red with the reason in its tooltip, the other files are
  still written, and your edits stay pending so you can retry.
* The whole apply is recorded as **one step** on the Content Browser file-undo stack
  ([3.13](#313-undo--redo-of-file-operations)): focus the Content Browser and press `Ctrl+Z`
  to restore every file exactly as it was (sidecars the apply created are removed), `Ctrl+Y`
  to re-apply.
* Afterwards the assets are refreshed (sounds only refresh audio, videos only reload the
  settings of the videos that are playing), open editors of the
  affected assets reload automatically (an editor with unsaved changes of its own is left
  untouched and a warning is logged), class instances in the level are rebuilt when textures,
  sprites, flipbooks or classes changed, and open classes that inherit from or embed an edited
  class reload too.

**Update All Assets** also applies pending Property Matrix edits, and closing the panel with
pending edits asks whether to apply them.

While there are no pending edits, the panel follows the files: when an asset is changed
elsewhere (another editor, a file-undo, version control), the panel reloads it
automatically. With pending edits it marks the file *changed on disk* instead and merges on
apply. Renaming or moving an asset in the Content Browser keeps it in the panel.

The panel has its own undo/redo (`Ctrl+Z` / `Ctrl+Y` while it is focused); a whole slider
drag or a whole typed value is one step.

Supported kinds — the panel picks the right property set automatically and refuses mixed
selections:

| Kind | What you can bulk-edit |
| ---- | ---------------------- |
| **Textures** | The full `.ice_texture` sidecar: min/mag filter, anisotropy, wrapping and border color, mipmaps and LOD bias, sRGB, premultiplied alpha, max size, pixel format, compression, atlas (turning it on also sets the wrap to Clamp to Edge, as in Texture Settings). |
| **Sprites** | Pivot (X/Y and the nine presets), the 9-slice border (left, top, right, bottom), material mode and the built-in shading/blend/alpha clip. Collision physics — density, friction, restitution, sensor, one-way and its direction, contact/sensor/hit/pre-solve events, collision group and mode — is applied only to sprites that have a collision polygon (the panel shows how many). |
| **Sounds** | The whole `.ice_sound` definition: group, volume, pitch, pan and their random variation; loop, fades, trim and loop region; variation mode; voices (priority, max instances, steal mode, retrigger cooldown); game pause / time scale; 3D (attenuation, distances, rolloff, doppler, panning, occlusion, cone); the complete effect chain with every parameter (low/high/band pass, low shelf, peak, high shelf, distortion, bitcrusher, compressor, modulation, tremolo, delay, reverb, stereo width); loading & cooking. |
| **Flipbooks** | Default FPS, **Set from FPS** (sets every frame duration from each flipbook's own FPS), loop, material mode and the shading/blend/alpha-clip overrides. |
| **Tilesets** | Tile size, shading/blend/alpha clip, and the settings of every tile that has tile data: shadows, collider, destructible fragments, sensor, one-way, collision events, physics material, collider mode, collision group and mode. |
| **Tilemaps** | Tile size, coordinates display, chunking and chunk size, and the animated tiles: playback speed plus the same shadow/collision/physics settings as tileset tiles. |
| **Classes** | Every component by type: Transform, Stencil, Replication, Rigidbody, Camera, Animator, Skeleton, Destructible and AI, plus all instances of Sprite, Flipbook, Tilemap, Audio, FX, Widget, Point Marker, Decal, Joint and Class Component, box/sphere/capsule/polygon/chain colliders, point and spot lights. In child classes, components show their effective (inherited) values and an edit is stored as an override, exactly like in the Class Editor; inherited instances are edited in the parent class. |
| **Widgets** | Canvas settings (size, desired size, scale with screen, stretch mode, safe area, pausing with the game) and every element grouped by type: transform, appearance and lighting, text (with rich text, spacing, shadow, fitting and typewriter), value and fill, check/toggle state, 9-slice, layout, scroll view, size box, throbber, switcher, tooltip, interaction and state colors. In child widgets, inherited elements are included where the child already overrides them. |
| **FX** | Emitter settings (enabled, duration, loop, start delay, max particles, warm-up, simulation stages and mode, transform) and every module grouped by type with all of its parameters — spawning, initial values, forces, orbit, noise, attractor, collision, light, fluid, renderers, stretch, kill conditions, events, curl noise, vortex, wind, speed-based size/color, density, springs, particle collision, conditional and sub-FX. |
| **Decals** | Appearance, rotation, lifetime and placement of the selected decal assets, plus the weight and source rect of every texture variant inside them. |
| **Fonts** | The `.ice_font` switches: **Antialiased**, **Nearest Filter**, **Bold**, **Italic** and **Keep Ranges in Auto-subset**. Default size, character ranges and atlas size stay per font — they depend on the font and the languages it covers, so change them in the Font Editor. |
| **Videos** | The `.ice_video` runtime settings: **Is Post Processed** and **Is Lit**. Full-screen videos that are already playing pick the new values up right after **Apply**. |

Per-asset content — file paths, names, texts, scripts, curves, gradients, frames, polygons,
layers, tile layouts and the properties of plugin components and plugin widget elements — is
not bulk-edited; use the asset's own editor for that.

This is ideal for large, repetitive edits that would be tedious one asset at a time — for
example switching a hundred pixel-art textures to `Nearest` filtering, giving every
footstep sound the same group and attenuation, or filling in the missing parameters of a
whole folder of assets in one click.

### 3.15 Dragging assets into the scene

Drag an asset from the content area into the **Viewport** or the **Level Outliner** to place
it in the level. Three kinds of asset can be placed this way: a **Class** (`.ice_class`)
becomes a new entity, a **View** (`.ice_view`) becomes a post-process / nav-grid volume and a
**Cinema** (`.ice_cinema`) becomes a cutscene trigger (cinemas only on the Viewport, where they
get a position). The file types of the world asset types native plugins add are placed the same
way, as world assets ([Plugins & Mods → World asset types](Plugins-And-Mods-EN-DOC.md#3145-world-asset-types)).
Every other type is ignored by the scene — sprites, sounds, materials and the
rest reach a level through a class: add them to a component in the
[Class Editor](#417-class-ice_class) and place the class. The exact rules are in
[Editor → Dragging assets into the scene](Editor-EN-DOC.md#55-dragging-assets-into-the-scene).

The same drag is what every **asset picker** in the editor accepts, so you can drag a
sprite straight from the browser onto a *Sprite* field in the Properties panel, the Class
Editor, the Widget Editor and so on — the picker only accepts assets of a type it allows.

Dragging a multi-selection moves the whole group onto a folder (the drag preview shows how
many items); the scene and the asset pickers take one asset at a time.

### 3.16 Migrating assets to another project

**Migrate To...** (item context menu) copies the selected assets — **together with
everything they depend on** — into another IceBoxEngine project, keeping their folder layout.

1. Select any mix of assets and folders and choose **Migrate To...**. Folders are expanded
   into the assets they contain.
2. The dialog lists the result in two groups:
   * **Selected assets** — what you picked.
   * **Dependencies** — everything those assets reference, found by scanning the project.
     Use **Select All** / **Deselect All** to include or exclude the dependency group
     (the selected assets themselves stay checked).
3. Pick the **target project** from the drop-down — it is populated from the projects
   known to the Launcher, minus the one you have open — or press **Browse…** to point at
   any project folder. (Picking a project's `Content` folder is understood as picking the
   project.) Choosing the project you already have open is refused.
4. Rows that already exist in the target turn **orange**, and a warning tells you how many
   files would be overwritten. Uncheck them if you'd rather keep the target's versions.
5. Press **Migrate**. Each asset is copied to the *same path relative to `Content/`* in
   the target project (missing folders are created), **sidecars included**. A status line
   reports how many were copied and how many failed.

The button stays disabled until at least one item is checked and a target is chosen. The
operation only ever **writes into the target project** — nothing in the current project is
modified — and it is not part of the undo stack, so review the list before confirming.

### 3.17 Keyboard & mouse reference

Shortcuts apply while the Content Browser is focused and no dialog or text field is
active.

| Input | Action |
| ----- | ------ |
| `Ctrl + C` | Copy the selection. |
| `Ctrl + X` | Cut the selection. |
| `Ctrl + V` | Paste into the current folder (moves on cut, duplicates on copy). |
| `Ctrl + A` | Select everything currently visible. |
| `Delete` | Delete the selection (opens the confirmation dialog). |
| `F2` | Rename the selected item. |
| `Ctrl + Z` / `Ctrl + Y` (or `Ctrl + Shift + Z`) | Undo / redo the last file operation — the browser must be focused, otherwise these undo scene edits. |
| `Esc` | Close the open dialog. |
| `Enter` | Confirm the rename / delete dialog. |
| Double-click | Enter a folder / open an asset's editor. |
| Click + drag on empty space | Marquee-select. |
| `Ctrl` + marquee | Add to the current selection. |

---

## 4. Asset type reference

This section documents every asset type: what it is, its on-disk extension, its sidecar
(if any), the editor that opens it, and the data it stores. Field names match the JSON
keys so you can read version-control diffs.

> **Shared material attributes.** Many visual assets (sprites, flipbooks, skeletons,
> tilesets) share three rendering attributes:
> * **Shading Mode** — `Lit` (affected by 2D lights & shadows) or `Unlit`.
> * **Blend Mode** — `Masked` (alpha-clipped), `Additive`, `Translucent`, or `Opaque`.
> * **Alpha Clip Threshold** — cutoff for `Masked` blending (default `0.5`).
> They also support assigning a **custom material** instead of the default.

### Common editor behavior

Every asset editor is a normal dockable panel, and they all follow the same rules:

* **One panel per asset.** Double-clicking an asset opens *its own* panel instance, so you
  can have three sprites, two materials and a tilemap open side by side and drag them into
  separate docks or tabs. Opening an asset that is already open just **focuses** the
  existing panel. Closing a panel closes only that asset.
* **Explicit save.** Editors work on an in-memory copy. A **Save** button (and `Ctrl+S`
  where the panel supports it) writes the file; an **unsaved changes** marker appears in
  the header while there are pending edits. Saving refreshes the asset manager so open
  levels, thumbnails and running previews pick the change up immediately.
* **Per-panel undo/redo.** Each editor keeps its own `Ctrl+Z` / `Ctrl+Y` history of the
  asset it is editing, independent of the scene and of the other editors.
* **Asset fields use the asset picker.** Anywhere an asset references another asset you get
  the same control: a button showing the current asset (with a thumbnail where one exists),
  an **X** to clear it, and a drop-down with a **search box** that lists every matching
  asset in the project by name and relative path. The picker is filtered to the types that
  field accepts, and it is also a **drop target** — drag an asset onto it straight from the
  Content Browser.
* **Live feedback.** Editors that can preview do (flipbook playback, FX simulation, widget
  animation, material compilation, skeleton posing), and renaming or moving an asset while
  its editor is open re-targets the panel instead of breaking it.
* **Resizable regions.** Wherever an editor splits its window into regions — lists,
  previews, graphs, timelines and inspectors side by side or stacked — a thin divider sits
  between them. Hover it (the cursor turns into a resize arrow) and drag to hand space from
  one region to its neighbour; **double-click** it to put it back to its default size. The
  region that fills the rest of the window follows the window when you resize it, and
  previews and palettes use whatever space they get (the Material Editor preview grows with
  its column, the Tilemap Editor palette wraps its tiles to the sidebar width). Divider
  positions are remembered per editor type — the next editor of that type you open starts
  with the layout you left — and are saved in `imgui.ini` together with the dock layout, so
  deleting that file resets them as well. On Android the grab area covers the whole gap
  between two regions, wide enough for a finger, and dragging it resizes instead of
  scrolling the panel.

### 4.1 Source files & their sidecars

These are raw media files. You import them, edit their **sidecar** settings, and
reference them (directly or via sprites/fonts/etc.). The source file stays byte-for-byte
unchanged.

#### 4.1.1 Textures and the `.ice_texture` sidecar

**Source:** `.png`, `.jpg`, `.jpeg`  **Sidecar:** `.ice_texture`  **Editor:** Texture Settings

The texture sidecar stores GPU import settings:

| Setting | Values / notes |
| ------- | -------------- |
| **Min/Mag Filter** | `Nearest`, `Linear`, and the four mipmap combinations. |
| **Wrap S / Wrap T** | `Repeat`, `ClampToEdge`, `MirroredRepeat`, `ClampToBorder`. |
| **Generate Mipmaps** | Build a mip chain. |
| **sRGB** | Treat as sRGB color (vs linear). |
| **Premultiply Alpha** | Premultiply RGB by alpha on load. |
| **Max Texture Size** | Clamp the largest dimension (`0` = source size). Used by cooking. |
| **Anisotropic Level** | Anisotropic filtering level. |
| **LOD Bias** | Mip selection bias. |
| **Border Color** | Color for `ClampToBorder`. |
| **Pixel Format** | `Auto`, `RGBA`, `RGB`, `RG`, `R`, `Grayscale`. |
| **Compression** | `Auto (verified)`, `Lossless (pixel-perfect)`, `Always Compressed`. Used by cooking. |
| **Use Atlas** | Pack this image into a shared atlas page (see *Texture atlas* below). |

For pixel-art, set **Min/Mag = Nearest** and disable mipmaps; for smooth UI/photographic
textures use **Linear** with mipmaps.

**Compression** controls what cooking is allowed to do to the pixels. On `Auto` the cooker
encodes with the build's texture format, decodes the result back and compares it against the
source; if the difference would be visible (which is what lossy WebP and GPU block formats
do to hard-edged pixel art) it discards that result and stores the texture losslessly
instead, so the cooked build matches an uncooked one pixel for pixel. `Lossless` skips the
lossy attempt entirely; `Always Compressed` keeps the build's format without verification.

**The Texture Settings panel** is split into a live preview and the settings list:

* The **preview** re-uploads the texture whenever you change a setting, so filtering,
  wrapping, mipmaps, max size and pixel format are shown as they will actually look.
  **Scroll** to zoom (towards the cursor), **middle-drag** to pan; the footer shows the
  source resolution and the current zoom.
* **R / G / B / A** buttons above the preview isolate individual channels — the fastest way
  to inspect an alpha mask or a packed data texture.
* Settings are grouped into **Filtering**, **Wrapping**, **Mipmaps**, **Advanced** and
  **Texture Atlas**; every field has a tooltip, and **Max Texture Size** is a preset list
  (`Full`, 32 … 4096).
* **Save** writes the sidecar (and reloads dependent assets), **Reset** restores engine
  defaults, and a **Create Sprite** button in the corner makes a `.ice_sprite` for the whole
  image without going back to the browser. It is named `SP_<name>` (the texture name without
  its `T_`) and replaces a sprite of that name if one already exists — unlike the browser's
  *Create Sprite (.ice_sprite)*, which picks a free name.

**Texture atlas.** Images with **Pack into Atlas** on share large atlas pages, so sprites that use them batch into fewer
draw calls:

* **What gets packed.** Only images whose `.ice_texture` has **Pack into Atlas** on and atlas-compatible settings:
  Wrap S/T set to Clamp to Edge, no mipmaps, Min/Mag filter Nearest or Bilinear, sRGB off, Max Texture Size set to
  Full and Pixel Format Auto or RGBA. Premultiply Alpha is applied to the packed copy. An image without an
  `.ice_texture` is never packed, and an image larger than **Max Sprite Size** (**Edit → Preferences → Optimization →
  Texture Atlas**) stays a standalone texture.
* **In the panel.** Turning **Pack into Atlas** on also sets Wrap S/T to Clamp to Edge. When other settings keep the
  image out, the section lists them and **Make Compatible** fixes them in one undoable step; otherwise it shows the page
  and position once the image is packed, or that it will be packed on first use.
* **Pages.** Atlas pages are RGBA, **Atlas Size** pixels square (capped to the GPU texture limit), and images with
  different filtering go to separate pages. Every image gets a 1-pixel border copied from its edge pixels, so filtering
  never picks up a neighbour. Images are packed the first time a sprite, flipbook, skeleton, widget, particle effect or
  `Draw.Flipbook` uses them, or ahead of time by Prewarm and asynchronous level loading, which decode them on worker
  threads.
* **Lifetime.** Pages stay for the whole session. New pixels or settings are applied in place when the image keeps its
  size and filtering; otherwise the image is removed and packed again, and its old area becomes dead space.
  `Atlas.Rebuild()` repacks everything that is still in use or being preloaded by Prewarm or asynchronous level loading.
* **Automatic standalone copy.** Whatever would sample outside the image's own rectangle draws from a standalone copy
  of the same file instead: sprites and flipbooks with a custom material, UV scroll or scale, or parallax; skeleton
  parts with a custom material or parallax; animated tiles and particles with a custom material; ribbons in **Tile**
  mode; and `Draw.Flipbook` / `Draw.Skeleton` with a material. The copy is loaded once and shared, so leave
  **Pack into Atlas** off for images that are mostly drawn this way.
* **The original image still counts.** 2D shadows trace its own alpha, destruction breaks the original image apart,
  and Lua region functions (`SetSpriteRegion`, `GetSpriteFrameRegion`, …) use its own pixel coordinates.
* **Inspecting.** The **Texture Atlas** section of **Window → Stats** shows the pages, their memory and dead space, and a
  page viewer; scripts use `Atlas.*` (see the Lua API guide).

#### 4.1.2 Audio and the `.ice_sound` sidecar

**Source:** `.wav`, `.mp3`, `.ogg`, `.flac`  **Sidecar:** `.ice_sound`  **Editor:** Sound Settings

The sound sidecar is a full per-clip mixing and DSP definition:

* **Volume & Pitch** — **Group** (`Master`, `Music`, `SFX`, `Voice`, `Ambient`, `UI`),
  Default Volume, Default Pitch, Pan (−1 left … +1 right), and Volume / Pitch / Pan Variation
  (±) for natural-sounding repeats.
* **Playback** — Loop, Fade In, Fade Out (seconds), **Playback Trim** (Start Time, End Time)
  and, for looping sounds, a **Loop Region** (Loop Start, Loop End).
* **Variations** — extra audio files that are picked instead of the main file, and the
  **Selection** mode: Random, Random (No Repeat), Sequence or Shuffle.
* **Voices & Priority** — Priority (0–255, higher = more important), **Max Instances**
  (how many copies may play at once), **When Limit Is Reached** (Stop Oldest, Stop Quietest or
  Ignore New Play) and **Retrigger Cooldown**.
* **Game Pause & Time Scale** — **On Game Pause** (Group Default, Pause, Keep Playing) and
  **Time Scale** (Group Default, Follow Time Scale, Ignore Time Scale).
* **3D / spatial** — Spatial toggle, Force Mono, **Attenuation Model**
  (`None`, `Inverse`, `Linear`, `Exponential`), Min/Max Distance, Rolloff, Doppler Factor,
  **Panning Strength**, **Occlusion**, and a directional **cone** (Inner/Outer angle,
  Outer volume).
* **Effects (DSP)** — fourteen stages that run in this order: Low-Pass and High-Pass filters
  (with Resonance), Band-Pass filter, Lo-Shelf EQ, Peak EQ, Hi-Shelf EQ, Distortion (Soft,
  Hard, Fuzz), Bitcrusher, Compressor, Chorus / Flanger, Tremolo, Delay/Echo (time,
  decay/feedback, wet, dry), Reverb (decay, wet, room size, damping, pre-delay, width) and
  Stereo Width.
* **Loading & Cooking** — **Load Mode** (Auto, Decompress Into Memory, Stream), **Cook
  Format** (Project Default, Keep Original, Ogg Vorbis, Opus) and **Cook Bitrate**
  (0 = project default).

**The Sound Settings panel** starts with a **Preview** block: a Play/Stop button, a
progress bar following the playhead, a **waveform**, and lines with the clip's **duration,
sample rate, channel count** and its **peak / RMS level**. The waveform shows the trim points as
yellow lines, the loop region as a green area and the playhead as a white line; click anywhere
on it to play the preview from that time. The preview uses your current (unsaved) settings, so
trim points, fades, variations, randomization, pitch and the DSP chain can be auditioned
before saving. It plays through the game's own mixer — exactly the playback path a build uses —
so its group volume, the group's bus effects and the
[editor audio monitor](Editor-EN-DOC.md#42-editor-audio-monitor) apply, and it is always
non-spatial. While it plays, **Volume**, **Pitch**, **Pan**, **Loop**, **Group** and every
**effect** follow the sliders live; changing trim, the loop region, variations, **Force Mono**
or **Load Mode** restarts the preview so you hear the result at once, and **Stop** uses the
**Fade Out** time (press it again to cut the fade short). The rest of the panel is the settings
list in the order above, followed by **Save** and **Reset to Defaults**. New sounds start with
the default distances from Preferences > Audio.

A few settings behave in ways worth knowing:

* **Start Time / End Time** edges get a 5 ms fade so a cut in the middle of a waveform does
  not click; leave both at `0` for a seamless loop of the whole file.
* **Loop Region** — a looping sound plays from Start Time to Loop End once, then jumps back to
  Loop Start without a gap, so everything before Loop Start works as an intro. Loop End `0` means
  the end of the sound. **Import WAV Loop Points** reads the loop that audio editors store
  inside a WAV file (its `smpl` chunk).
* **Variations** share every other setting of the sound. A variation with a different sample
  rate or channel count is converted when it loads. Scripts can ask for one file with the
  `variation` play option.
* **Max Instances** `1` (the default) keeps a single copy: playing the sound again
  restarts it. With a higher value each play starts another copy until the limit is reached.
  **Retrigger Cooldown** ignores plays that come faster than the given time — useful for
  footsteps or bullet impacts triggered many times per frame.
* **Priority** is also used by the project voice limit (**Max Voices** in Preferences > Audio):
  when too many sounds play, the least important one is stopped first.
* **On Game Pause / Time Scale** — Group Default uses the switches of the sound's group in
  Preferences > Audio; Pause / Keep Playing and Follow / Ignore override them for this sound.
* **Panning Strength** only narrows the left/right placement of a 3D sound (0 = always centered);
  the distance attenuation stays the same.
* **Occlusion** makes walls (physics colliders) between the listener and a 3D sound muffle and
  quiet it; how strong that is and which colliders count is set in Preferences > Audio >
  Occlusion.
* **Force Mono** downmixes the clip when it loads, which also halves its memory.
* **Load Mode** — with Auto, clips whose decoded audio is longer than 30 seconds (or larger than
  24 MB) are streamed instead of being held in memory
  ([Engine → 6](Engine-EN-DOC.md#6-the-audio-engine)); **Decompress Into Memory** always keeps
  the clip in memory (the fastest start) and **Stream** always reads it from disk. Every
  setting works the same either way.
* **Cook Format / Cook Bitrate** override the audio format of the build settings for this file
  only (for example keep a short UI click as WAV, or use Opus at a higher bitrate for music).
  Variation files are cooked with the settings of the sound that lists them.

> The Content Browser has its own one-click preview on the audio tile itself
> ([3.5](#35-thumbnails--live-previews)); it always plays non-spatial and non-looping so a
> looping ambience does not run away from you.

#### 4.1.3 Fonts and the `.ice_font` sidecar

**Source:** `.ttf`, `.otf`  **Sidecar:** `.ice_font`  **Editor:** Font Editor

The font sidecar (`FontSettings`) controls glyph atlas generation:

| Setting | Notes |
| ------- | ----- |
| **Default Size** | Pixel size the Font Editor preview is baked at (default 24); at runtime every pixel size a script or widget asks for is its own font instance. |
| **Antialiased** | Smooth glyph edges. |
| **Nearest Filter** | Crisp/pixel font rendering. |
| **Bold / Italic** | Synthetic styles for a family that has no real Bold or Italic file: **Bold** thickens every glyph by about 1/24 of the font size (the advance grows with it, so letters do not run into each other) and **Italic** slants every glyph by about 12°. They apply wherever the font draws — widgets, `Draw.Text`, the system font, the Font Editor preview. A real Bold or Italic file of the family still looks better. |
| **Bold File / Italic File / Bold Italic File** | **Style Files** in the Font Editor: other font files of the same family used where [text markup](LuaAPI-EN-DOC.md#83-richtext--text-markup) asks for `<b>`, `<i>` or both, in widgets and in `Draw.Text`. Without a file that style is drawn from this font, bolder or slanted like **Bold** / **Italic** above; a file that cannot be loaded writes a warning and is replaced the same way. A style file is a font of its own: it uses its own sidecar when it has one, and the cooker cooks it like any font. |
| **Char Range Start / End** | Codepoint range the font is declared to cover (default `32`–`1279`: Latin with its extended letters and the whole Cyrillic block). |
| **Additional Ranges** | Extra codepoint ranges (e.g. CJK blocks, symbols). A new font starts with one, `8192`–`8959`: typographic punctuation and symbols — dashes, curly quotes, ellipsis, currency signs, `№`, `™`, arrows, math signs. Ranges go up to `1114111` (U+10FFFF), so emoji and the other supplementary-plane blocks fit too. |
| **Keep Ranges in Auto-subset** | Off by default. With **Font Mode = Auto-subset** a build keeps only printable ASCII and the characters found in the project's text; turn this on for a font that shows text made while the game runs (console, player names, chat), and it keeps every range declared above as well. See [Profiling & Building Games → 9](Profiling-And-Building-EN-DOC.md#9-asset-cooking). |
| **Atlas Width / Height** | Size of one glyph atlas page (default 1024×1024). |

The renderer supports **right-to-left** scripts (Arabic, Hebrew) and bidirectional
text. The declared glyph ranges also drive font **subsetting** when cooking with
**Font Mode = Subset**, and with **Auto-subset** for a font that keeps its ranges.

At runtime glyphs are rasterized **on demand**. Loading a font — or a new pixel size of
it — only opens the face and allocates one empty atlas page of **Atlas Width × Height**;
each glyph is rendered into that page the first time a string uses it, so a new size
costs about a millisecond instead of a full bake, and a text-heavy scene never stalls on
a font. When a page fills up the engine adds another page (twice the size, up to the
GPU's texture limit) rather than dropping glyphs, and a string whose glyphs live on
several pages is simply drawn in several batches. Characters outside the declared
ranges still render as long as the face has them; the ranges are what the cooker
subsets to and what the Font Editor preview bakes eagerly, so keep them honest.

**Placement to a third of a pixel.** A smooth font — **Antialiased** on and **Nearest Filter** off — is hinted
lightly, vertically only, so its glyphs keep their designed widths. Where a string is drawn at the font's own pixel
size in screen space at a Render Scale of 100 % (interface text, `Draw.Text` in `screen` space at a whole size),
every glyph is placed to a third of a pixel: the first time each one is needed, the engine renders up to three
copies of a glyph shifted by a third of a pixel and draws the nearest, so the gaps between letters stay even at
small sizes instead of jumping by a whole pixel. Outlines use the same copies. Pixel fonts (**Antialiased** off or
**Nearest Filter** on), scaled text and world-space text keep whole-pixel positions.

**Text outline.** Everywhere text has a style — widget Text, Input Field and Dropdown
elements and their tooltips, the built-in Cinema dialogue box, `Draw.Text` and the Font
Editor preview — it can get an outline around its glyphs: an **Outline Width** (`0`–`16`,
in the units of the text size; `0` = no outline) and an **Outline Color**, whose alpha is
the outline's exact opacity. The first time a glyph appears at a width, the engine grows
the rasterized glyph evenly in every direction with round corners — counters such as the
hole of an `o` close up once the outline is thicker than half of them — and keeps the result
in the same atlas pages as the glyphs, so outlined text costs one more quad per glyph and no
extra draw call. The outline follows exactly what the font draws: synthetic **Bold** and
**Italic**, embedded bitmaps and **Antialiased** off (a crisp, pixel-exact outline for pixel
fonts) included. Widths are rounded to a quarter of a glyph pixel, so an animated width
rasterizes only a handful of shapes per glyph. The outline is drawn under the whole string;
where the outlines of two neighbouring glyphs overlap, a translucent outline is denser, so
give thick outlines an opaque color.

**The Font Editor** shows a live preview of the baked font next to the settings:

* **Preview** — type any sample text, scale it, change its color, give it an **Outline
  Width** and **Outline Color** (in pixels of the font's default size, so the outline scales
  with the preview) to see how outlined text looks in this font, or tick **Show Atlas** to
  look at the generated glyph atlas texture itself (the fastest way to tell whether your
  ranges overflow the atlas size).
* **Presets** — one-click character ranges: `ASCII`, `Extended`, `Cyrillic`, `Chinese`,
  `Japanese`, `Arabic`, `Hebrew`, `Hindi`, `Korean` and `All languages`. A preset replaces
  the main range **and** the whole list of additional ranges with everything its script
  needs, punctuation included: `Extended` is the Latin of every European language
  (through Latin Extended-B, so Polish or Czech letters are in), `Cyrillic` adds the
  whole Cyrillic block, and the Chinese, Japanese and Korean presets carry their own
  punctuation and fullwidth forms. Every preset except `ASCII` also keeps the
  typographic punctuation and symbols. The ranges are written into the sidecar at the
  moment you click, so a font set up in an earlier engine version keeps what it was
  saved with until you click its preset again.
* **+ Add Range** appends a custom start/end codepoint pair for anything the presets miss
  (symbols, emoji blocks, private-use areas).
* **Loaded font info** reports how many glyphs the preview has baked, the line height and
  the ascender.
* **Save Settings** writes the sidecar and reloads every font that uses it, so every widget
  and text draw in the editor picks up the change immediately; **Apply & Reload** re-bakes
  only the preview, to try settings out before saving them.

> Adding large ranges (CJK in particular) can exceed a 1024×1024 atlas in the Font Editor
> preview. At runtime extra pages are added automatically, but a larger
> **Atlas Width/Height** still saves page switches for glyph-heavy scripts.

> With **Font Mode = Auto-subset** the cooker trims every font to printable ASCII, the "…" that
> ends text cut by an **Ellipsis** overflow, plus the
> characters it finds in your project's text, whatever ranges the font declares — a font
> set up with the `Japanese`, `Korean` or `All languages` preset ships only the glyphs your
> game really uses. Text made at runtime is invisible to that scan: tick **Keep Ranges in
> Auto-subset** for a font that shows such text, and it keeps its declared ranges as well
> (see [Profiling & Building Games → 9](Profiling-And-Building-EN-DOC.md#9-asset-cooking)).

**Referencing a font.** Wherever a font is given by path — a widget element's font,
`Draw.Text`, `SystemFont.Set`, the dyslexia-friendly font, `Prewarm.Font` — the `.ttf` /
`.otf` itself and its `.ice_font` sidecar both work: for a sidecar the engine loads the
font file next to it, with the sidecar's settings either way.

**As the system font.** Any font asset can become the engine's *system font* — the one the
developer console, the on-screen debug text, the profiler overlays and every widget or
`Draw.Text` text without a font draw with — by passing its Content Browser path to
`SystemFont.Set` from Lua. Its sidecar settings apply there too (**Nearest Filter** for a
pixel-font console, for example). Without it those systems use the operating-system font,
which does not exist on Web and Xbox. See
[Lua API → SystemFont](LuaAPI-EN-DOC.md#66-systemfont--font-for-the-console-debug-overlays-and-font-less-text).

**Fonts without a file.** A script can also make a font from pixels it draws itself, with
`Font.Create` or `Font.CreateGrid`, and use its name wherever a font path goes, the system
font included. Such a font has no sidecar: its size, line height and filtering are passed
when it is made, and it is complete from that moment, so `Prewarm.Font` counts it as loaded
straight away. See [Lua API → Font](LuaAPI-EN-DOC.md#font--fonts-made-in-code).

#### 4.1.4 Video and the `.ice_video` sidecar

**Source:** `.mp4`, `.avi`, `.mkv`, `.mov`, `.webm`  **Sidecar:** `.ice_video`  **Editor:** Video Player

The editor and the Windows, Linux, macOS and Android runtimes decode video with **FFmpeg**;
an iOS build uses AVFoundation, a Web build the browser's own decoder and the Xbox consoles
Media Foundation. On import the engine probes the file and writes the sidecar with
**Width, Height, FPS** and **Duration**. Videos can be played back in-game as
full-screen movies or as textures on sprites, `Draw` geometry, materials and decals — all
driven from script (see the [Lua API](LuaAPI-EN-DOC.md#56-video--runtime-video-playback)).

Next to the probed metadata the sidecar stores how the engine presents the video when a
script plays it **full screen**:

| Setting | Default | Notes |
| ------- | ------- | ----- |
| **Is Post Processed** | Off | **On** draws the video inside the scene, so it receives the active post-processing (bloom, colour grading, vignette …). **Off** composites it after post-processing, keeping its original colours; the player's accessibility colour filters apply either way. |
| **Is Lit** | Off | **On** shades the video with the scene lighting and 2D shadows, the same way lit screen-space UI is shaded. **Off** shows it at full brightness. |

A script can override either setting for a single playback (the `Video.Play` options,
`Video.SetPostProcessed`, `Video.SetLit`). A video placed on a sprite or drawn with `Draw` does
not use them — it follows the lighting and post-processing of that surface.

**The Video Player panel** decodes and plays the clip in the editor with a **Play/Pause**
button and a seek bar, and shows an **Info** block with the resolution, frame rate and
duration. Below it, **Runtime Settings** holds the **Is Post Processed** and **Is Lit**
checkboxes (both with tooltips):

* The panel follows the [common editor behavior](#common-editor-behavior): changes mark it
  unsaved (`*` in the title), `Ctrl+Z` / `Ctrl+Y` undo and redo them, and closing it with
  unsaved changes asks whether to save.
* **Save** writes the sidecar; **Reset to Defaults** turns both settings off.
  **Update All Assets** (`Ctrl+R`) saves the panel together with the other asset editors.
* Saving while the game runs in the editor applies the new settings to the videos that are
  already playing.

Re-importing the video or replacing the file refreshes the probed metadata and keeps
**Is Post Processed** and **Is Lit**. The Content Browser uses the same decoder to pull the
**first frame** for the tile thumbnail.

> Video cooking (re-encode to VP9) is build-time and platform-restricted — see
> [Section 6](#6-asset-cooking--overview). iOS and the Xbox consoles cannot decode VP9 at run
> time and play the source file as it is, so videos meant for those targets should be MP4 with
> H.264 or HEVC video (and AAC-LC or AC-3 audio on the Xbox consoles).

### 4.2 Sprite (`.ice_sprite`)

**Editor:** Sprite Editor

A **sprite** wraps a texture (or a sub-rectangle of one) with a pivot, an optional
custom material, attach points, and a collision polygon. It is the fundamental 2D
visual unit.

| Field | Meaning |
| ----- | ------- |
| `TexturePath` | Source texture. |
| `PivotOffset` | Normalized pivot (default center `0.5, 0.5`): `0, 0` is the bottom-left corner, `1, 1` the top-right. |
| `SourceRect` | Sub-rectangle within the texture (for sheets), in pixels from the texture's top-left corner like any image rectangle. |
| `Border` | 9-slice border in pixels of the region: `[Left, Top, Right, Bottom]`, default `[0, 0, 0, 0]`. These strips do not stretch when an instance uses the *Sliced* or *Tiled* draw mode: the corners keep their size and the edges stretch or repeat only along their length. Borders that do not fit the region shrink proportionally. |
| `MaterialMode` | `Default` (engine material) or `Custom` (`MaterialPath`). |
| `DefaultShadingMode` / `DefaultBlendMode` / `DefaultAlphaClipThreshold` | Default render attributes (see the shared note above). |
| `AttachPoints[]` | Named local anchors (name, position, rotation) — e.g. *muzzle*, *hand* — for attaching effects or other entities. Positions are normalized like the pivot; rotation is in degrees, clockwise positive. |
| `CollisionPolygon[]` | Closed polygon for physics, convex or concave (up to 32 points), normalized like the pivot. It must not cross itself; at runtime it is split into convex pieces that cover exactly the outline. |
| Collision physics | `CollisionDensity`, `CollisionFriction`, `CollisionRestitution`, `CollisionIsSensor`, contact/sensor/hit/pre-solve event toggles, one-way platform flag + direction (the instance's Flip X swaps `Left` and `Right`, its Flip Y `Up` and `Down`), collision group index, and the **collision mode** (`No Collision`, `Query Only`, `Physics Only`, `Query and Physics`). |

The **Sprite Editor** is a preview on the left and the property list on the right:

* **Preview** — shows the sprite (the `SourceRect` region, not the whole sheet) with the
  pivot, attach points, collision polygon and border lines drawn on top. **Click** in the preview to set
  the pivot, **scroll** to zoom, **middle-drag** to pan; the footer reports the current
  zoom and pivot. With no texture assigned, the preview invites you to **drag a texture**
  onto it.
* **Pivot** — the exact normalized value plus a 3×3 grid of **preset buttons**
  (top-left … bottom-right).
* **Source Rectangle** — `X / Y / Width / Height` in pixels, with **Reset to Full Texture**
  to clear the crop.
* **Border (9-Slice)** — `Left / Top / Right / Bottom` in pixels of the region, **Show Border**
  for the overlay and **Clear Border**. The orange border lines on the preview can be dragged
  with the mouse; a border of `0` lies on the image edge, so grab the edge and pull it inward.
  The border is used by sprite and flipbook instances drawn in the *Sliced* or *Tiled* mode
  (see *Draw Mode* in the [component reference](#4171-component-reference)).
* **Material** — `Default` or `Custom` (asset picker), plus the shared shading / blend /
  alpha-clip attributes.
* **Attach points** — add, rename, position and rotate named sockets; each one is shown and
  draggable in the preview.
* **Collision** — toggle the overlay, drag points directly in the preview, add/remove
  points by hand, **- Remove Last** / **Clear Collision**, or press **Generate Collision** to trace an outline from the
  texture's alpha using the **Alpha Threshold** slider. Below it sit the physics values
  (density, friction, restitution), the sensor and one-way flags with a direction, the
  contact/sensor/hit/pre-solve event toggles, the collision group and the collision mode.
* **Save** / **Revert** at the bottom, with an unsaved-changes marker.

Attach points (sockets) are what the socket-attach system binds to. On a Sprite
or Flipbook instance — in the **Class Editor** and in the **Properties** panel —
set *Attach To Socket* to a socket name and the engine keeps that instance glued
to it every frame, correct under entity rotation, entity scale and FlipX.
*Socket Source* picks which component provides the socket (`Auto` searches the
skeleton first, then sprites, then flipbooks), *Socket Source Index* narrows it
to one instance (`-1` = any), and *Inherit Flip X* mirrors the attached art
together with its owner. *Socket Offset* / *Socket Offset Rotation* are layered
on top of the socket in socket space, so you can nudge the placement (or animate
recoil from a script) without moving the socket itself. A flipbook exposes the
sockets of its **current frame**, so an attachment follows the animation frame by
frame. From Lua the same thing is `AttachSpriteToSocket` /
`AttachFlipbookToSocket`.

#### 4.2.1 The Spritesheet Slicer

**Slice Spritesheet…** on a texture (item context menu) opens the **Spritesheet Slicer** — a
dedicated panel that cuts a sheet into many `.ice_sprite` assets in one pass. Each sheet you
open gets its own slicer panel. The sheet preview sits on the left with the slice list on its
right, and the slicing settings with the **Generate Sprites** button run along the bottom; dividers
between them resize all three, and **Fit to Window** fits the sheet into the preview region
at its current size.

**Slice modes**

| Mode | How it works |
| ---- | ------------ |
| **Grid** | Regular cells: **Cell Width/Height**, **Offset X/Y** (skip a margin) and **Padding X/Y** (gap between cells). On open, the slicer guesses a cell size that divides the image evenly (64, 32, 16, 48 or 24). |
| **Auto** | Detects sprites by **flood-filling non-transparent pixels**. **Alpha Threshold** decides what counts as empty; **Min Width / Min Height** discard specks. Results are sorted into reading order (top-to-bottom, left-to-right) and renumbered. |
| **Manual** | Draw the rectangles yourself: **right-click-drag** in the preview to add one. |

**Preview** — **scroll** to zoom, **middle-drag** to pan, plus **Fit to Window**,
**Reset Zoom** and **Square** helpers. Every slice is outlined and numbered; selecting one
in the list highlights it.

Grid and Auto mode are applied with the **Slice Grid** / **Auto Detect** button — change a
setting, press it again, and the list is rebuilt.

**Slice list** — every rectangle with a checkbox. **All / None / Invert** control which
slices are exported; **Delete** removes a rectangle; **Clear All** empties the list.

**Naming & pivot** — a **Base Name** and **Start Index** produce `Name_0`, `Name_1`, …
(the `SP_` prefix is added automatically if you don't type it), **Re-number** re-applies the
sequence after edits, and the **Pivot Preset** (9 positions plus **Custom**) is applied to
every generated sprite.

**Output** — **Generate Sprites** writes one `.ice_sprite` per checked slice next to the
texture. Tick **Also create Flipbook** and set an **FPS** to also emit an `FB_<BaseName>`
flipbook whose frames are those sprites in order.

> **Re-slicing is non-destructive.** When a generated sprite file already exists, the
> slicer loads it first and only rewrites the **texture path, source rect and pivot** — the
> attach points, collision polygon, collision settings, 9-slice border and custom material you
> authored are preserved. Re-cutting a sheet after the artist tweaks it therefore does not throw your
> setup away.

### 4.3 Flipbook (`.ice_flipbook`)

**Editor:** Flipbook Editor

A **flipbook** is a frame-by-frame animation built from a sequence of sprites — the
simplest way to animate.

| Field | Meaning |
| ----- | ------- |
| `DefaultFPS` | Default frame rate; per-frame `Duration` defaults to `1/FPS`. |
| `Loop` | Loop at the end. |
| `Frames[]` | Ordered list of `{ SpritePath, Duration }`. |
| `MaterialMode` + `Override…` | `From Sprites` (each frame keeps its own sprite's material and render attributes) or `Override` (one shading/blend/alpha-clip/material for the whole flipbook). |

Create one quickly by selecting several sprites and choosing
**Create Flipbook from Sprite(s)**, or from a GIF / Aseprite / spritesheet import.

A flipbook instance drawn in the *Sliced* or *Tiled* mode takes the 9-slice border of the sprite of its
**current frame**, so give all frames of such an animation the same border.

**The Flipbook Editor** has three parts:

* **Preview** — plays the animation with **Play / Pause / Stop**, showing the current frame
  number. Optional overlays draw the current frame's **attach points** and **collision
  polygon**, so you can check that a socket stays put across the whole animation.
* **Timeline** — every frame as a strip of thumbnails. Click to select, drag to reorder,
  **Add Frame** / **Delete Frame** to edit the sequence, or **drag sprites in from the
  Content Browser** and drop them on the `+` slot (multi-selections are appended in order).
* **Settings** — `Default FPS` and `Loop`, the selected frame's **sprite** (asset picker)
  and its **duration in seconds**, plus **Set from FPS** to derive the duration from the
  default frame rate and **Apply to All** to push it onto every frame at once. The material
  mode block below switches between *From Sprites* and *Override*.

### 4.4 Animation / State Machine (`.ice_animation`)

**Editor:** Animation Editor

An **animation asset** is a **state machine** that drives which flipbook plays based on
parameters.

* **Parameters** — typed variables that gameplay sets: `Bool`, `Int`, `Float`,
  `Trigger`.
* **States** — each plays a `FlipbookPath` at a `SpeedMultiplier`, optionally looping,
  positioned on the editor graph.
* **Transitions** — directed edges between states with **conditions** (parameter
  compared via `==`, `!=`, `>`, `<`, `>=`, `<=`), an optional **blend duration**,
  **Has Exit Time / Exit Time** (transition only after a fraction of the clip), and a
  **Priority**.
* **Any-State transitions** — transitions that can fire from any state (e.g. *hit* or
  *die*). Any-State transitions never use exit time — they are meant to interrupt.
* A **Default State** the machine starts in.

**The Animation Editor** is a node graph with an inspector:

* **Parameters panel** — add typed parameters (`Bool`, `Int`, `Float`, `Trigger`), rename
  them, and set the value used for the preview.
* **Graph** — **Add State** drops a new node; drag nodes to arrange them (positions are
  saved in the asset), drag from one node to another to create a **transition**, scroll to
  zoom. The default state is marked; **Set as Default** promotes the selected one, and the
  context menu deletes states and transitions.
* **Inspector** — for a **state**: name, `Flipbook` (asset picker), speed multiplier and
  loop. For a **transition**: the condition list (**+ Add Condition** → parameter, operator,
  value), **Duration** (blend), **Has Exit Time** + **Exit Time**, and **Priority** —
  when several transitions out of a state are satisfied at once, the highest priority wins.
* **Preview** — plays the currently selected state's flipbook so you can check speed and
  looping without leaving the panel.

### 4.5 Skeleton (`.ice_skeleton`)

**Editor:** Skeleton Editor

A full **2D skeletal animation** system (bones, slots, skins, meshes, constraints,
events, physics, hair and cloth). It is not limited to characters: the same asset rigs
animals, trees and foliage, ropes and banners, vehicles and machines.

| Group | Contents |
| ----- | -------- |
| **Bones** | Hierarchy with position, rotation, scale, shear, length, and inherit-rotation/scale flags. |
| **Slots** | Draw slots bound to a bone, with color, blend mode (`Normal`/`Additive`/`Multiply`/`Screen`) and the current attachment. The order of the slot list is the draw order — later slots draw on top. |
| **Attachments** | `Region` (textured quad), `Mesh` (weighted deformable mesh with vertices/UVs/triangles/weights), `Point`, or `BoundingBox`. |
| **Skins** | Named sets of slot→attachment overrides (e.g. costume variants). |
| **Animations** | Timelines per target: `Rotate`, `Translate`, `Scale`, `Shear`, `SlotColor`, `SlotAttachment`, `Deform`, `DrawOrder`, `IKMix`. Keyframes support `Linear`/`Stepped`/`Bezier` curves. Plus **events** at points in time. |
| **Constraints** | **IK** (target, mix, softness, bend, compress/stretch), **Transform** (rotate/translate/scale/shear mixes + offsets), and **Path** (follow a spline). |
| **Physics bones** | Per-bone physics (shape with local offset, density, friction, joints with limits/motors). Drives the animated bone colliders and the ragdoll. |
| **Dynamic bones** | Spring physics on a bone, optionally on its whole chain of children — tails, ears, antennas, ponytails, branches, chains, vehicle suspension. |
| **Hair** | Procedural strand groups grown from a line of emitter points — hairstyles, beards, fur, manes, grass and leaves. |
| **Cloth** | A physics layer over a `Mesh` attachment with per-vertex pins — cloaks, skirts, loose trousers, flags, curtains. |
| **Dynamics colliders** | Circles and capsules bound to bones that hair, cloth and dynamic bones collide with. |

Global settings include the default skin, default animation, pixels-per-unit, and the
shared render attributes.

**The Skeleton Editor** has the lists on the left, the viewport in the middle and a tabbed
inspector on the right:

* **Toolbar** — **Save**, **Play / Pause / Stop**, the viewport tools **Select / Move /
  Rotate**, **Auto Key**, **Bones** (show or hide the bone overlay), **Simulate** (run
  hair, cloth and dynamic bones in the preview) and **Reset Simulation**. Below it are the
  time slider and the duration of the selected animation.
* **Lists** — Bones, Slots (**Move Up / Move Down** change the draw order), Skins (with
  **Default Skin**), Animations (with **Default Animation**), Physics Bones, Constraints
  and Dynamics. Selecting an entry shows it in the matching inspector tab.
* **Viewport** — the live pose. It reflects the current animation time, so what you see is
  what the runtime produces. Meshes are drawn textured, with the wireframe and vertices of
  the selected slot's mesh on top; bounding boxes, physics shapes, dynamics colliders and
  the selected IK target or path are drawn as overlays.
  * **Select** — click a bone to select it; drag a point attachment or a mesh vertex.
  * **Move** — drag a bone by its origin.
  * **Rotate** — drag anywhere to rotate the selected bone, or start the drag on another
    bone to rotate that one.
  * With **Auto Key** off these edits change the setup pose. With it on, and an animation
    selected, they write `Translate`, `Rotate` and `Deform` keys at the current time.
  * Right mouse pans, the wheel zooms, and dragging with the **middle mouse button** moves
    the whole character so you can watch hair and cloth react to motion.
* **Bone** tab — the bone hierarchy (**Add Bone**, reparent, remove) with position,
  rotation, scale, shear, length and the inherit-rotation / inherit-scale flags. A bone
  cannot be parented to one of its own descendants.
* **Slot** tab — draw slots bound to a bone, with color, blend mode and the default
  attachment. **Add Region / Add Mesh / Add Point / + BBox** create attachments;
  **Mesh Grid** sets how many columns and rows a new mesh gets, **Convert to Mesh** turns
  a region into an editable mesh and **Rebuild Grid** regenerates a mesh with the current
  grid. For meshes you edit vertex positions (in the list or by dragging them in the
  viewport), add bone **weights** and **Normalize** them; bounding boxes take an arbitrary
  point list. **Skins** group slot→attachment overrides — **Add Skin** and **Set Active**
  switch costumes.
* **Animation** tab — the timeline. **Add Animation**, set its duration, then key
  `Rotate`, `Translate`, `Scale`, `Shear`, `Slot Color`, `Slot Attachment`, `Deform` and
  `Draw Order` tracks; keyframes support `Linear`, `Stepped` and `Bezier` interpolation.
  The **Timelines** list expands every track into its keys: jump to a key, change its
  time, value and curve, or delete it. **Add Event** places a named event at a point in
  time for gameplay to react to, with optional **Int**, **Float** and **String** values
  that scripts receive with the event.
  **Play / Pause / Stop** scrubs the animation in the viewport.
* **Constraints** tab — **IK** (target bone, mix, softness, bend direction, compress /
  stretch, and **Key IK Mix** to animate the mix), **Transform** (rotate/translate/scale/shear
  mixes plus rotation, position and scale offsets) and **Path** (a spline of points with
  spacing, percent spacing, closed flag, percent position and a rotation offset).
* **Physics** tab — per-bone physics: enable, shape with local offset, width and length
  scale, density, friction, restitution, the joint type with its lower/upper **limits**,
  **motor torque**, **break force** and a self-collision flag. These drive the animated
  bone colliders and the ragdoll.
* **Dynamics** tab — dynamic bones, hair, cloth and their colliders; see
  [4.5.1](#451-dynamic-bones-hair-and-cloth).

`Point` attachments are the skeleton's **sockets**. They are drawn in the Skeleton
Editor viewport as a diamond marker with a forward arrow and the attachment name,
positioned by the live pose of their slot's bone. Click one to select it, drag it to
move it — the drag writes back into the attachment's bone-local `Offset`, so what you
see is exactly what `GetSkeletonAttachPointWorld` will report at runtime. Because
socket positions come from the live pose, they also follow bone overrides
(`SetSkeletonBoneOverride`), IK constraints and ragdoll.

#### 4.5.1 Dynamic bones, hair and cloth

Three kinds of **secondary motion** are simulated on top of the animation: springy bones,
strands of hair and cloth. They need no physics bodies, follow the entity's movement,
rotation, scale and Flip X, keep working during crossfades, layers, IK and ragdoll, and
are purely visual — they never push gameplay objects.

In the **Dynamics** list pick the kind (**Dynamic Bones / Hair / Cloth / Colliders**) and
press **Add**, then tune the selected entry in the **Dynamics** inspector tab:

* a **dynamic bone** is added for the selected bone;
* **hair** is anchored to the selected slot and gets a two-point emitter on the selected
  bone;
* **cloth** takes the selected slot's active mesh attachment and pins its top edge;
* a **collider** is added on the selected bone.

With **Simulate** on the viewport runs the simulation live. **Preview Wind** blows on it,
dragging with the middle mouse button moves the character, and **Reset Simulation** puts
everything back to rest.

Parameters shared by all three kinds:

| Parameter | Meaning |
| --------- | ------- |
| **Enabled** | Simulate this entry. A disabled hair group is not drawn at all. |
| **Damping** | How quickly motion fades — higher is calmer, with less swinging. |
| **Inertia** | How much of the character's own movement is felt: `0` moves rigidly with the character, `1` lags fully behind. |
| **Gravity** | Multiplier of the scene gravity. Negative values float upward. |
| **Wind Influence** | How strongly the global and local wind push the entry. |
| **Collision Radius** | Thickness used against colliders, in pixels. |
| **Collide With Colliders** | Collide with this skeleton's dynamics colliders. |
| **Collide With World** | Collide with the physics shapes of the level. Costs more than skeleton colliders. |

**Dynamic bones** — spring physics for bones the animation leaves alone or only nudges.
New entries have no gravity and no wind; raise them for things that hang or flutter.

| Parameter | Meaning |
| --------- | ------- |
| **Bone** | The bone to simulate. |
| **Include Children** | Apply to this bone and every bone below it, so one entry drives a whole tail, braid or branch. |
| **Stiffness** | How strongly the bone is pulled back to its animated pose: `0` fully loose, `1` rigid. |
| **Tip Falloff** | Makes the chain softer toward its tip. `0` = the same stiffness everywhere. |
| **Max Angle** | The furthest the bone may swing away from its animated direction, in degrees. |
| **Stretch** | Lets the bone lengthen under load. `0` = fixed length. |
| **Position Spring** | Maximum distance in pixels the bone origin may spring away from the animation. `0` = off. Use it for vehicle suspension, a bouncing belly or a wobbling antenna base. |
| **Mix** | Blend between the animation (`0`) and the simulation (`1`). |

**Hair** — strands grown procedurally along an emitter line and drawn as tapered ribbons.

| Parameter | Meaning |
| --------- | ------- |
| **Draw At Slot**, **Draw Behind** | Where the group sits in the draw order: right after the chosen slot (on top of it), or right before it (underneath) with **Draw Behind**. Without a slot it is drawn on top of everything, or behind everything with **Draw Behind**. |
| **Only In Skin** | Show the group only while this skin is active — one hairstyle per costume. |
| **Texture** | Optional strand sprite: its top maps to the root, its bottom to the tip. Empty = solid color. |
| **Blend Mode** | `Inherit` uses the component's blend mode; otherwise `Masked`, `Additive`, `Translucent` or `Opaque`. |
| **Cast Shadow** | Let the strands cast 2D shadows. Off by default. |
| **Emitter Points** | Strands grow along the line through these points. Each point follows its own bone, so the line bends with the rig; drag the points in the viewport. A single point makes a tuft. |
| **Strands**, **Segments** | Number of strands (`1`–`512`) and of segments per strand (`1`–`24`). |
| **Seed** | Random seed of the variations. |
| **Length**, **Length Variance** | Strand length in pixels and its random spread. |
| **Angle**, **Angle Variance** | Growth direction relative to the emitter line, clockwise — `90` is perpendicular — and its random spread in degrees. |
| **Fan** | Spreads the direction from the first strand to the last by this many degrees. |
| **Curl**, **Curl Variance** | Bend added at every segment, in degrees, and its random spread. |
| **Root Width**, **Tip Width** | Ribbon width at both ends, in pixels. |
| **Root Color**, **Tip Color**, **Color Variance** | Color gradient along the strand and a random brightness spread between strands. |
| **Stiffness** | How strongly a strand resists bending. |
| **Shape Retention** | Pulls each strand back to its styled shape. Raise it for spiky or sculpted hair. |

**Cloth** — turns a `Mesh` attachment into fabric. The mesh keeps following its bones and
deform keys; the simulation moves the vertices that are not pinned.

| Parameter | Meaning |
| --------- | ------- |
| **Slot**, **Mesh Attachment** | The mesh to simulate. |
| **Stretch Stiffness** | How firmly the mesh keeps the length of its edges. |
| **Bend Stiffness** | How strongly it resists folding. |
| **Follow Animation** | Pulls free vertices back to the animated mesh. Raise it for clothing that should keep its fit. |
| **Max Distance** | Maximum distance in pixels a free vertex may move away from the animated mesh. `0` = unlimited. |
| **Iterations** | Solver passes per step (`1`–`16`). More passes make the fabric stiffer and cost more. |
| **Pins** | Per-vertex value from `0` (free) to `1` (glued to the animation). |

Pins are edited in three ways. **Paint Pins** turns the mouse into a brush: drag over the
vertices in the viewport to give them the **Pin Value** — red vertices are pinned, green
ones are free. **Pin Edge** with **Falloff** and **Apply** pins one side of the mesh
(`Top`, `Bottom`, `Left` or `Right`) and fades the pin toward the opposite side; with a
falloff of `0` only the row of vertices on that edge is pinned.
**Pin All** and **Free All** reset every vertex.

Cloth needs a mesh with enough vertices: set **Mesh Grid** (for example `4` × `6`) before
**Add Mesh**, **Convert to Mesh** or **Rebuild Grid**. Rebuilding the grid changes the
vertices, so apply the pins again afterwards.

**Colliders** — shapes hair, cloth and dynamic bones slide around: a head, a torso, a
shoulder.

| Parameter | Meaning |
| --------- | ------- |
| **Bone** | The bone the collider follows. |
| **Shape** | `Circle` or `Capsule`. |
| **Offset**, **Radius** | Position in the bone's local space and size in pixels. |
| **Length**, **Rotation** | Capsule only: its length and direction relative to the bone. |

How the same tools cover more than characters:

* **Tail, ponytail, ears, antennas** — one dynamic bone on the first bone of the chain with
  **Include Children**.
* **Tree** — dynamic bones on the trunk and branches with a little **Wind Influence**, hair
  groups for leaves or needles; the global wind moves the whole forest together.
* **Vehicle** — **Position Spring** on the body bone gives suspension; a dynamic bone on
  an antenna or a flag pole; cloth for the flag.
* **Catapult, crane, rope bridge** — animate the main motion and let dynamic bones add the
  overshoot and swing.
* **Level dressing** — curtains, banners and laundry are a skeleton with one bone, a grid
  mesh and cloth pinned along the top edge.

Performance: by default a skeleton outside every camera freezes its dynamics (see
**Simulate Offscreen** on the [Skeleton component](#4171-component-reference)). The cost
of hair grows with strands × segments — a few wide textured strands usually look better
and run faster than hundreds of thin ones — and the cost of cloth with vertices ×
iterations. Skeleton colliders are much cheaper than **Collide With World**.

At runtime everything here can be switched, retuned, recolored and pushed around from
scripts, and wind is set globally or per skeleton — see the Lua API,
[Skeleton → Dynamics](LuaAPI-EN-DOC.md#105-skeleton--bone-animation-and-ragdoll).

### 4.6 Tileset (`.ice_ts`)

**Editor:** Tileset Editor

A **tileset** slices a texture into a grid of tiles and stores per-tile data used when
painting tilemaps.

* `TexturePath`, `TileSize`, optional custom material + shared render attributes.
* Tiles are numbered from `0` at the top-left of the texture, left to right and then row by
  row. A tilemap cell whose number is past the last tile — after the map switched to a
  smaller tileset or texture, for example — draws nothing and casts no Contour shadow.
* Per-tile **`TileData`** (keyed by tile index):
  * **Collider** — on/off, **collider points** in **Polygon** mode (a solid shape; on a tilemap
    instance with **Seamless Collision** the solid tiles join one smooth outline) or **Chain**
    mode (a hollow one-sided outline of this tile alone, solid from outside, never joined with
    the neighbours).
  * **Flags** — sensor, destructible, one-way (with direction, in the axes of the tilemap: the
    instance's Flip X swaps `Left` and `Right`, its Flip Y `Up` and `Down`, and the tile's own
    rotation does not turn it).
  * **Events** — contact / sensor / hit / pre-solve toggles.
  * **Physics material** — density, friction, restitution.
  * **Filtering** — collision group index and collision mode (`No Collision`,
    `Query Only`, `Physics Only`, `Query and Physics`).
  * **Shadows** — cast shadow on/off, cast mode (`Contour` or `Colliders`), shadow origin
    (`Top` / `Center` / `Bottom`), Z-order, edge fade, light depth (how lit the inside of
    a solid area of box-shaped tiles is, `0`–`1`, `1` by default), and a *don't block
    shadows* flag.
  * **Fragments** (when the tile is destructible) — fragment count, break **pattern**
    (`Grid`, `Radial`, `Random`), piece **shape** (`Rectangles`, `Triangles`, `Shards`,
    `Splinters`) and seed, lifetime (`0` = permanent) and fade time, gravity scale, density,
    friction, restitution, linear and angular damping, sensor flag, event toggles, collision
    group, the fragments' own shadow settings, and **Debris Breaking** (generations, pieces
    per break, impact threshold, min size, force scale) so tile debris can keep breaking into
    smaller pieces.
  * An optional **data name/tag** you can read from script to identify the tile type.
  * **Terrain** — the terrain set the tile belongs to, the terrain its center, sides and
    corners show, and its **variant weight** (see *Terrains* below).
* **Terrain sets** — groups of terrains for automatic tile picking (see *Terrains* below).

**The Tileset Editor** shows the texture sliced into its grid on the left and the selected
tile's properties on the right, under a block of tileset settings; dividers resize all three
(the settings block starts exactly as tall as its content). The **Tiles / Terrains** switch
above the sheet chooses what you edit: the tiles themselves, or their terrains:

* Set the **Tile Size**; the grid overlay updates live. Drag a texture in from the Content
  Browser to (re)assign it. **Zoom** the sheet and the collider preview independently.
* **Click a tile** to select it, then author its collider directly on the enlarged tile
  preview: drag points, **+ Add Point**, **- Remove Last**, or use the **presets** —
  *Full Tile*, *Half Top*, *Half Bottom*, and the four *Triangle* corners. **Pixel Snap**
  keeps points on the pixel grid.
* The remaining property groups match the `TileData` list above; hints explain when a
  setting has no effect (a shadow needs a collider, a sensor ignores physics response, and
  a chain collider is a hollow outline of the tile, solid only from outside and not merged
  with its neighbours).
* The **Terrain** group of a tile shows its terrain set and terrain, its **Variant Weight**
  — how often it is picked among tiles that fit the same place equally well: a weight of 2
  comes up twice as often as 1, and 0 only when nothing else fits — and **Remove From
  Terrain Set**.

**Terrains (autotiling).** A terrain set groups terrains — grass, dirt, water, rock — whose
tiles fit together, and marks every tile of the set with the terrain its center, sides and
corners show. The Tilemap Editor and Lua then pick the tile that fits each cell by itself and
fix the cells around it when you paint (see the Tilemap Editor below and
[Lua API → Terrains](LuaAPI-EN-DOC.md#terrains-autotiling)). A terrain set has:

* **Name** — Lua finds the set by it.
* **Mode** — which parts of a tile are matched:

  | Mode | Matched | Typical use |
  | ---- | ------- | ----------- |
  | **Blob (Sides and Corners)** | center, sides and corners | One terrain over empty space — the ground of a platformer, walls: 47 tiles cover every case. |
  | **Corners** | corners only | Smooth transitions between terrains, grass – dirt – water: 16 tiles for each pair of terrains. |
  | **Edges (Sides)** | center and sides | Roads, pipes, fences, rivers: 16 tiles. |

* **Cell Shape** — the projection of the maps the set is drawn for: **Square (Orthogonal)**,
  **Isometric**, **Hexagonal, Pointy-top (Y)** or **Hexagonal, Flat-top (X)**, matching the
  projection and hex orientation in the tilemap settings. Square and isometric cells have 4
  sides and 4 corners, hexagonal ones 6 and 6. A set paints only maps of its own shape.
* **Rotate Tiles** — automatic picking may also use rotated copies of the tiles (4 turns, 6 on
  hexagonal maps), so one corner tile covers all four corners. Off by default, because art lit
  from one side gives the rotation away.
* **Terrains** — the terrains of the set in order, each with a name and a color that only
  shows it in the editors.

Switch the editor to **Terrains** to set them up: the panel on the right lists the terrain sets
(**+ Add Terrain Set**, right-click a set to delete it) with the name, mode, cell shape and
Rotate Tiles of the selected one, and its terrains (**+ Add Terrain**, the radio button picks
the terrain to mark with, the swatch sets the color, **Remove** deletes it). On the sheet every
tile of the set shows its marks as colored zones laid over the tile in the shape of the cell —
a 3 × 3 grid of center, sides and corners for a Blob set, the center and four side wedges for
an Edges set, four corner quarters for a Corners set, a diamond in the lower half of the tile
for isometric sets and a hexagon for hexagonal ones; tiles outside the set are darkened.

* **Left-click or drag** over a zone to mark it with the selected terrain; marking any zone of
  a tile outside the set adds it to the set, with that terrain in its center.
* **Right-click** clears a mark; clearing the center — or the last corner of a Corners tile —
  takes the tile out of the set.
* **Shift+Click** marks the whole tile with the terrain.

Changing the mode or the cell shape keeps the marks that still apply: between square and
isometric, or between the two hexagonal shapes, the sides and corners turn with the shape, and
between square or isometric and hexagonal they are cleared; a Corners set switched to Blob or
Edges gives each tile the terrain most of its corners show as its center. Removing a terrain
clears its marks, and a tile left without its center leaves the set. Everything is undoable.

**Tilesets without a file.** A script can also make a tileset while the game runs, from a
texture it draws itself or from any image in Content, with the same per-tile data, and give a
tilemap its name instead of a `.ice_ts` path: see
[Lua API → Tilesets made in code](LuaAPI-EN-DOC.md#tilesets-made-in-code--tileset).

### 4.7 Tilemap (`.ice_tm`)

**Editor:** Tilemap Editor

A **tilemap** is a multi-layer grid painted from one or more tilesets, with support for
several projections.

| Feature | Details |
| ------- | ------- |
| **Dimensions** | `Width`, `Height`, `TileSize`. |
| **Projection** | `Orthogonal`, `Isometric`, or `Hexagonal` (with cell width/height, hex side length, stagger axis & index). |
| **Layers** | Multiple `MapLayer`s, each with name, visibility, lock, and a tile grid. |
| **Tilesets** | A primary tileset plus up to 127 additional tilesets; tile IDs are encoded with the tileset index so one map can mix tilesets. |
| **Tile rotation** | Every painted cell stores a rotation step alongside the tile ID — 4 steps of 90° on orthogonal/isometric maps, 6 steps of 60° on hexagonal ones. The sprite, the collider, the shadow caster, the nav-grid footprint and the destruction fragments all rotate together, so one corner tile covers every orientation. |
| **Tile span** | A placed tile can cover more than one cell. The block grows **right (`+X`)** and **up (`+Y`)** from the cell that owns it, up to `64 x 64` cells, and the tile art (static **or** flipbook) is stretched over the whole block. The collider, the 2D shadow caster, the nav-grid footprint and the destruction fragments scale with it. Orthogonal maps only. |
| **Animated tiles** | Placeholder tiles that play a flipbook, each with a speed multiplier, its own **per-frame colliders**, and the same full set of physics, event, shadow and destructible-fragment settings a static tile has. |
| **Chunking** | Optional chunked storage with a configurable chunk size and per-chunk "empty" flags for fast culling of large maps. |
| **Show Coordinates** | Editor overlay for grid coordinates. |

**The Tilemap Editor** is a canvas with a tool sidebar:

* **Painting** — all on the active layer, using the tile currently selected in the palette:

  | Input | Tool |
  | ----- | ---- |
  | **Left-drag** | Paint. |
  | **Right-drag** | Erase. |
  | **Alt + Left-click** | **Flood fill** the contiguous region under the cursor. |
  | **Alt + Right-click** | **Eyedropper** — pick the tile (or animated tile) under the cursor as the active one. |
  | **Shift + Right-drag** | **Select a rectangle** and capture it as a **stamp**. |
  | **Shift + Left-drag** | **Stamp** the captured block, with a preview under the cursor. |
  | **`Q` / `E`** | **Rotate the brush** one step counter-clockwise / clockwise. |
  | **`Ctrl+Q` / `Ctrl+E`** | **Rotate the tile already under the cursor** in place. |
  | **`Shift+D` / `Shift+A`** | **Grow / shrink the tile under the cursor** by one cell to the **right**. |
  | **`Shift+W` / `Shift+S`** | **Grow / shrink the tile under the cursor** by one cell **upwards**. |
  | **`Shift+Wheel`** | Grow (up) / shrink (down) the tile under the cursor on **both** axes at once. |
  | **Middle-drag / scroll** | Pan / zoom the canvas. |

  The cell under the cursor is outlined and shows a translucent **ghost of the tile about
  to be placed**, already rotated, so you can dial in the orientation before you click.
  There is a separate editor zoom for the palette.

  On Android the same tools are on the touch screen: the modifiers come from the toolbar,
  erasing is an **Eraser** checkbox in the palette instead of a right-drag, a region is
  selected with two taps, and the canvas pans with two fingers and zooms with a pinch — see
  [The editor on Android](Editor-EN-DOC.md#the-editor-on-android).
* **Terrain painting** — tick **Terrains** next to **Tiles** and **Animated** above the palette,
  choose a **Terrain Set** of the active tileset (see *Terrains* in the Tileset section above)
  and click a terrain. The tiles are then picked for you: each painted cell gets the tile of the
  set that fits its neighbours, and the cells around it are fixed to match.

  | Input | Tool |
  | ----- | ---- |
  | **Left-drag** | Paint the terrain. Cells skipped by a fast stroke are painted too. |
  | **Right-drag** | Erase: empty the cells and fix the cells around them. |
  | **Alt + Left-click** | Fill the connected area under the cursor that holds the same terrain — or is empty, or holds the same tile without terrain. |
  | **Alt + Right-click** | Pick the terrain under the cursor as the brush. |

  **Path** connects only the cells of a stroke that follow one another, so two roads drawn side
  by side stay apart and a road crossing an old one keeps it; off, a painted cell connects to
  every neighbour of the same terrain. The cell under the cursor is tinted with the terrain
  color. Cells holding other tiles — another set or tileset, tiles without terrain, animated or
  multi-cell tiles — are only replaced where you paint, and the edge of the map counts as the
  same terrain. A set made for another cell shape than the projection of the map is marked so
  in the panel and does not paint, and neither does a terrain the set has no tiles for yet.
  When several tiles fit, their variant weights choose one the same way for the same cell every
  time. Each stroke is one undo step. Saving a tileset in
  the Tileset Editor updates the terrains the open Tilemap Editors paint with. The Android
  **Eraser** erases terrains in this mode. The same painting is available to scripts — see
  [Lua API → Terrains](LuaAPI-EN-DOC.md#terrains-autotiling).
* **Tile Rotation** — the sidebar shows the current brush rotation in degrees plus the step
  index, with **CCW / CW / Reset** buttons next to the `Q` / `E` shortcuts. Rotation is a
  property of the *placed cell*, not of the tileset, so the same tile can sit at several
  orientations across the map. Everything the tile owns rotates with it: the sprite (or
  flipbook frame), its collider polygon, its shadow caster, its nav-grid footprint and the
  fragments it shatters into. A
  tile using the plain full-tile collider is unchanged by rotation, so box merging and
  chunking treat it exactly like an unrotated tile. The eyedropper also picks up the rotation of
  the sampled cell.
* **Tile Span** — a tile does not have to be one cell. The sidebar shows the current brush
  span (`W x H` and the total cell count) with **Narrower / Wider**, **Shorter / Taller**,
  **Shrink Both / Grow Both** and **Reset** buttons next to the `Shift+A/D/S/W` and
  `Shift+Wheel` shortcuts. A block always grows **right** and **up** from its anchor cell —
  the one you painted — so the cell under your brush never moves. Paint with a `2 x 1` brush
  and you get a two-cell-wide tile in one click; or place a normal tile, hover it and press
  `Shift+D` to widen what is already on the map. The tile's texture (or flipbook frame) is
  **stretched over the whole block**, so a bush drawn two tiles wide stays one flipbook
  instead of being cut in half. Shrinking only works on an enlarged tile — a plain `1 x 1`
  tile is already the minimum. Growing over occupied cells overwrites them (`Ctrl+Z` undoes
  it); growing into the map edge simply stops. Everything the tile owns scales with the
  block: its collider (default box colliders still merge with their neighbours, custom
  polygons and chains are stretched across the block), its 2D shadow caster, its nav-grid
  footprint, particle collision and its destruction fragments — hitting any cell of a
  destructible block destroys the whole block. Erasing, flood-filling, stamping or
  eyedroppering any cell of a block treats the block as one tile. Tile span is stored per
  cell in the `.ice_tm` file and is **orthogonal-only**; on isometric and hexagonal maps the
  sidebar says so and the shortcuts do nothing.
* **Layers** — **+ Add Layer**, **Rename**, **Remove**, **Move Up / Down**, plus per-layer
  visibility and lock toggles. Painting always targets the selected layer, and locked
  layers are skipped.
* **Tilesets** — the **Active Tileset** drop-down switches the palette; drag a `.ice_ts`
  from the Content Browser onto the palette to add it to the map. Because tile IDs carry
  the tileset index, one map can freely mix tilesets.
* **Map settings** — `Width`, `Height`, `Tile Size`, **Projection** (`Orthogonal`,
  `Isometric`, `Hexagonal` with cell width/height, hex side length, stagger axis `X`/`Y`
  and stagger index `Even`/`Odd`), and **Show Coordinates**.
* **Optimization** — **Enable Chunking** with a **Chunk Size**, and a live **chunk stats**
  readout. A warning appears for very large maps suggesting you turn it on.
* **Animated tiles** — **+ Add Animated Tile** creates a placeholder you paint like any other
  tile; assign a flipbook (drag one in), set the speed multiplier, and author colliders
  **per frame** (**+ Add Collider For Frame** / remove, or **Copy To All Frames** to reuse one
  shape for the whole animation). The same collider presets, physics, event, shadow and
  fragment settings as a static tile are available.
* **Sidebar layout** — the sidebar is stacked into four sections: **Map settings** (with
  Optimization and Layers), **Tile Rotation**, **Tile Span** and **Tileset** (the palette,
  or the animated tiles list). Each of the first three starts exactly as tall as its content
  and the Tileset section takes the rest; drag the divider under a section to shrink or
  grow it — dragging the one under *Map settings* up is the quickest way to give the
  palette more room. The divider between the sidebar and the canvas sets the sidebar width,
  and the palette wraps its tiles to that width, so a wider sidebar shows more tiles per
  row.

**Tilemaps without a file.** A script can also make a whole tilemap while the game runs —
size, projection, tilesets and layers with their tiles — and give its name to a tilemap
instance instead of an `.ice_tm` path; the map of an instance, with everything changed in it,
can be read back as a string in the `.ice_tm` format and restored from it: see
[Lua API → Tilemaps made in code](LuaAPI-EN-DOC.md#tilemaps-made-in-code--tilemap).

### 4.8 Material (`.ice_material`)

**Editor:** Material Editor

A **material** is a **node-graph shader**. You build the look by wiring nodes into a
**Material Output**; the graph is compiled to a runtime shader.

* **Shading Mode** (`Lit`/`Unlit`), **Blend Mode** (`Masked`/`Additive`/`Translucent`/
  `Opaque`), **Domain** (`Surface`, `PostProcess` or `Decal`), and **Alpha Clip Threshold**.
* **Nodes & links** are stored with stable IDs and editor positions.

The node palette is extensive. The **Add Node** menu groups it into nine sub-menus:

| Menu | Nodes |
| ---- | ----- |
| **Constants** | Float, Vector2, Color (RGB), Color (RGBA). |
| **Textures** | Texture Sample. |
| **Coordinates** | Texture Coordinates, Vertex Color, Camera Position, Camera View, Screen To World, World To Screen, Panner, Rotator, Tiler. |
| **Math** | Add, Subtract, Multiply, Divide, Lerp, Clamp, One Minus, Power, Abs, Floor, Ceil, Frac, Sign, Step, SmoothStep, Min, Max, Sine, Cosine, Tangent, ATan2, Saturate, Fmod, Sqrt, Round, Remap, If. |
| **Vector Operations** | Dot Product, Distance, Length, Normalize, Append, Cross Product. |
| **Make / Break** | Make Float2/3/4, Break Float2/3/4, Component Mask. |
| **Utility** | Time, Desaturate, Fresnel, Noise, Sphere Mask, Linear Gradient, Radial Gradient, World Position, Screen UV, Pixel Size, Scene Color, Decal Data, Custom Expression. |
| **Parameters** | Scalar Param, Vector Param, Texture Param, Collection Param. |
| **Functions** | Material Function Call. |

Inside a **Material Function** the graph gains two more node kinds, **Function Input** and
**Function Output** — see [4.10](#410-material-function-ice_matfunc).

Pin types are `Float`, `Vector2`, `Vector3`, `Vector4`, and `Texture`. Values are converted
automatically when you connect pins of different widths (a `Float` fed into a `Vector3` is
splatted, a `Vector4` fed into a `Float` takes its first component).

#### 4.8.1 Material node reference

Every node in the palette, its pins and what it computes. **In** lists input pins (each with
the default used when the pin is left unconnected), **Out** lists output pins.

##### Material Output

The single root node of every material. It cannot be deleted, and only what reaches it is
compiled — unreachable nodes are ignored.

| Input | Type | Default | Meaning |
| ----- | ---- | ------- | ------- |
| **Base Color** | Vector3 | `1,1,1` | Albedo. Unconnected, the entity's own texture is used, multiplied by this default. |
| **Alpha** | Float | `1` | Opacity. Unconnected, the entity texture's alpha is used, multiplied by this default. This is also the value `Masked` compares against **Alpha Clip Threshold**. Ignored when Blend Mode is `Opaque`. |
| **Emissive** | Vector3 | `0,0,0` | Self-illumination, added after lighting — unaffected by lights, feeds bloom. |
| **Normal** | Vector3 | `0.5,0.5,1` | Tangent-space normal map (`0..1` encoded, unpacked to `-1..1`). `Lit` only, and ignored for `Additive`. |
| **Metallic** | Float | `0` | `Lit` only. |
| **Roughness** | Float | `0.5` | `Lit` only. |
| **Ambient Occlusion** | Float | `1` | `Lit` only. |
| **Subsurface Color** | Vector3 | `0,0,0` | `Lit` only — light that wraps through the surface, added on top of the normal lit response. |
| **Pixel World Offset** | Vector2 | `0,0` | Added to the UV **before** every other pin samples anything, so it distorts the whole material at once (heat shimmer, water wobble, flag ripple). |
| **Refraction** | Float | `0` | Blends the scene behind the surface into the result, sampled at a screen-UV offset derived from this value. Only read when Blend Mode is `Translucent`, and connecting it makes the material sample **Scene Color**. |

##### Constants

| Node | In | Out | Does |
| ---- | -- | --- | ---- |
| **Float** | — | `Value` (Float) | A literal number, edited on the node. |
| **Vector2** | — | `Value` (Vector2), `X`, `Y` | A literal 2-component value, plus its components. |
| **Color (RGB)** | — | `RGB` (Vector3), `R`, `G`, `B` | A literal color, edited with a color swatch. |
| **Color (RGBA)** | — | `RGBA` (Vector4), `RGB` (Vector3), `A` | A literal color with alpha. |

> Any constant node can be turned into an exposed parameter (and back) with
> **Convert to Parameter** / **Convert to Constant** in its context menu.

##### Textures

| Node | In | Out | Does |
| ---- | -- | --- | ---- |
| **Texture Sample** | `UV` (Vector2) | `RGB`, `R`, `G`, `B`, `A` | Samples a texture picked on the node itself. Leave `UV` unconnected to use the mesh's own texture coordinates. |

##### Coordinates

| Node | In | Out | Does |
| ---- | -- | --- | ---- |
| **Texture Coordinates** | — | `UV` (Vector2) | The interpolated UV of the surface being shaded, in texture space: `u` grows to the right and `v` downward from the image's top-left corner (the same raster layout as every pixel rectangle). |
| **Vertex Color** | — | `RGB`, `A` | The per-vertex color — for a sprite this is the tint set on the instance. |
| **Camera Position** | — | `XY` (Vector2), `X`, `Y` | The active camera's world position. |
| **Camera View** | — | `World Size` (Vector2), `Rotation`, `Zoom` | The slice of world the camera currently covers: its size in world units, its roll in degrees (clockwise positive) and how many world units one rendered pixel spans. |
| **Screen To World** | `UV` (Vector2) | `XY` (Vector2), `X`, `Y` | Turns a screen coordinate into the world position under it, camera roll included. Leave `UV` unconnected and it resolves to the pixel being shaded. |
| **World To Screen** | `World` (Vector2) | `UV` (Vector2), `U`, `V` | The inverse — where a world position lands on screen, camera roll included. |
| **Panner** | `UV`, `Speed X` (`1`), `Speed Y` (`0`) | `UV` (Vector2) | Scrolls UVs with time: `UV + vec2(SpeedX, SpeedY) * Time`. Conveyors, water, scrolling skies. It moves the *sampling coordinates* in texture space, so on a sprite a positive `Speed X` slides the image to the left and a positive `Speed Y` slides it up. |
| **Rotator** | `UV`, `Speed` (`1`), `Center` (`0.5,0.5`) | `UV` (Vector2) | Rotates UVs around `Center` at `Speed` radians per second. The *sampling coordinates* turn clockwise in texture space (`v` down), so on a sprite the image itself turns counter-clockwise; use a negative `Speed` to spin the image clockwise. |
| **Tiler** | `UV`, `Tiling` (`1,1`), `Offset` (`0,0`) | `UV` (Vector2) | `UV * Tiling + Offset` — repeats or shifts a texture. |

##### Math

Every math node accepts any pin width; the result follows the widest of its value inputs, and
secondary pins (`Min`/`Max`, `Alpha`, `Exp`) are adapted to it.

| Node | In | Out | Does |
| ---- | -- | --- | ---- |
| **Add** | `A` (`0`), `B` (`0`) | `Result` | `A + B` |
| **Subtract** | `A` (`0`), `B` (`0`) | `Result` | `A - B` |
| **Multiply** | `A` (`1`), `B` (`1`) | `Result` | `A * B` |
| **Divide** | `A` (`1`), `B` (`1`) | `Result` | `A / B` |
| **Lerp** | `A` (`0`), `B` (`1`), `Alpha` (`0.5`) | `Result` | Linear blend from `A` to `B` by `Alpha`. |
| **Clamp** | `Value` (`0`), `Min` (`0`), `Max` (`1`) | `Result` | Constrains `Value` to the range. |
| **One Minus** | `Value` (`0`) | `Result` | `1 - Value` — inverts a mask. |
| **Power** | `Base` (`2`), `Exp` (`2`) | `Result` | `Base ^ Exp` — sharpens or softens gradients. |
| **Abs** | `Value` (`0`) | `Result` | Absolute value. |
| **Floor** | `Value` (`0`) | `Result` | Rounds down. |
| **Ceil** | `Value` (`0`) | `Result` | Rounds up. |
| **Frac** | `Value` (`0`) | `Result` | Fractional part — the basis of most tiling tricks. |
| **Sign** | `Value` (`0`) | `Result` | `-1`, `0` or `+1`. |
| **Step** | `Edge` (`0.5`), `Value` (`0`) | `Result` | `0` below the edge, `1` at or above it — a hard cutoff. |
| **SmoothStep** | `Edge0` (`0`), `Edge1` (`1`), `Value` (`0.5`) | `Result` | Smooth (Hermite) ramp between the two edges. |
| **Min** | `A` (`0`), `B` (`1`) | `Result` | The smaller value. |
| **Max** | `A` (`0`), `B` (`1`) | `Result` | The larger value. |
| **Sine** | `Value` (`0`) | `Result` | `sin(Value)`, radians. |
| **Cosine** | `Value` (`0`) | `Result` | `cos(Value)`, radians. |
| **Tangent** | `Value` (`0`) | `Result` | `tan(Value)`, radians. |
| **ATan2** | `Y` (`0`), `X` (`1`) | `Result` | Angle of the vector `(X, Y)` in radians — polar coordinates, radial sweeps. |
| **Saturate** | `Value` (`0`) | `Result` | Clamps to `0..1`. |
| **Fmod** | `A` (`0`), `B` (`1`) | `Result` | Remainder of `A / B`. |
| **Sqrt** | `Value` (`0`) | `Result` | Square root. |
| **Round** | `Value` (`0`) | `Result` | Rounds to the nearest whole number. |
| **Remap** | `Value` (`0`), `In Low` (`0`), `In High` (`1`), `Out Low` (`0`), `Out High` (`1`) | `Result` | Rescales `Value` from the input range to the output range. |
| **If** | `A` (`0`), `B` (`0`), `A >= B` (`1`), `A < B` (`0`) | `Result` | Branch: outputs the third pin when `A >= B`, the fourth otherwise. |

##### Vector Operations

| Node | In | Out | Does |
| ---- | -- | --- | ---- |
| **Dot Product** | `A`, `B` (Vector3) | `Result` (Float) | Dot product — angle/facing tests. |
| **Distance** | `A`, `B` (Vector2) | `Result` (Float) | Distance between two points. |
| **Length** | `Value` (Vector2) | `Result` (Float) | Vector magnitude. |
| **Normalize** | `Value` (Vector3, default `0,1,0`) | `Result` (Vector3) | Unit-length version of the vector. |
| **Append** | `A` (Float), `B` (Float) | `Result` (Vector2) | Packs two floats into a Vector2. |
| **Cross Product** | `A` (`1,0,0`), `B` (`0,1,0`) | `Result` (Vector3) | Cross product — a vector perpendicular to both. |

##### Make / Break

| Node | In | Out | Does |
| ---- | -- | --- | ---- |
| **Make Float2** | `X`, `Y` | `Result` (Vector2) | Builds a Vector2 from components. |
| **Make Float3** | `X`, `Y`, `Z` | `Result` (Vector3) | Builds a Vector3. |
| **Make Float4** | `X`, `Y`, `Z`, `W` (`1`) | `Result` (Vector4) | Builds a Vector4. |
| **Break Float2** | `Input` (Vector2) | `X`, `Y` | Splits a Vector2 into floats. |
| **Break Float3** | `Input` (Vector3) | `X`, `Y`, `Z` | Splits a Vector3. |
| **Break Float4** | `Input` (Vector4) | `X`, `Y`, `Z`, `W` | Splits a Vector4. |
| **Component Mask** | `Input` (Vector4) | `R`, `G`, `B`, `A` | Picks individual channels out of a value. |

##### Utility

| Node | In | Out | Does |
| ---- | -- | --- | ---- |
| **Time** | — | `Time`, `Sin Time`, `Cos Time` | Seconds since start, plus its sine and cosine — the standard driver for animated materials. |
| **Desaturate** | `Color` (Vector3, `1,1,1`), `Amount` (`1`) | `Result` (Vector3) | Blends the color toward luminance grey by `Amount`. |
| **Fresnel** | `Power` (`5`), `Normal` (`0,0,1`) | `Result` (Float) | Rim factor — bright where the surface faces away from the viewer. Higher `Power` = tighter rim. |
| **Simple Noise** | `UV`, `Scale` (`10`) | `Result` (Float) | Smoothed value noise in `0..1` at the given scale. Listed as *Noise* in the **Add Node** menu. |
| **Sphere Mask** | `A`, `B` (`0.5,0.5`), `Radius` (`0.5`), `Hardness` (`1`) | `Result` (Float) | `1` inside a circle of `Radius` around `B`, falling to `0` outside; `Hardness` sets how soft the edge is. |
| **Linear Gradient** | `UV` | `Horizontal`, `Vertical` | The U and V coordinates as two 0→1 ramps. |
| **Radial Gradient** | `UV`, `Center` (`0.5,0.5`), `Radius` (`0.5`) | `Result` (Float) | `1` at the center falling linearly to `0` at `Radius`. |
| **World Position** | — | `XY` (Vector2), `X`, `Y` | The world-space position of the shaded pixel — for world-anchored patterns that do not swim when the object moves. |
| **Screen UV** | — | `UV` (Vector2) | Where the pixel sits in the view being drawn, `0..1` from its bottom-left corner: the player's own view in split screen, the texture of a camera that renders into one, the render target of `Draw.SetTarget`, the full-resolution overlay for overlay drawing. Render Scale, Pixel Perfect and the graphics backend do not change it. |
| **Pixel Size** | — | `Size` (Vector2), `Width`, `Height` | The size of that view in the target's own pixels — fewer at a Render Scale below 100 %, the virtual resolution with the Pixel Perfect low-resolution buffer — for one-pixel offsets, outlines and screen-space kernels. |
| **Scene Color** | `UV` (Vector2) | `RGB`, `R`, `G`, `B`, `A` | Samples what has already been rendered behind this surface, at `UV` in Screen UV coordinates (the shaded pixel when `UV` is unconnected). The basis of glass, distortion and post-process materials; how the copy is taken is described under **Scene Color** below. |
| **Decal Data** | — | `Fade`, `Normalized Age`, `Age`, `Lifetime`, `Random` | Live state of the decal being drawn: its fade factor, age in seconds, age divided by lifetime, its lifetime, and a stable per-decal random value. Meaningful in a `Decal` domain material; elsewhere it reads as neutral. |
| **Custom Expression** | `Input0`..`Input7` (configurable) | `Result` (float/vec2/vec3/vec4) | A full GLSL statement block written on the node. The escape hatch for anything the palette does not cover — see **Custom Expression** below. |


##### Scene Color

Right before a surface material that samples the scene is drawn — it has a **Scene Color** node or a connected
**Refraction** pin — the renderer copies the view the material is drawn into, at that view's own resolution, and then
draws the material back into the same target:

* the scene of the current camera, in the editor viewport and in the game alike — with or without post-processing, at
  any Render Scale, with Pixel Perfect and in split screen (each player's view on its own);
* the texture of a camera that renders into one, or the render target of `Draw.SetTarget`;
* for widgets and `Draw` geometry in the full-resolution overlay, the scene with the interface already drawn under the
  material — the same image panel backdrop blur sees.

It works the same on every graphics backend. One copy is taken per draw call, so the quads of one batch refract the
scene behind the batch, not each other; draw them separately when one has to refract another. Each copy covers the
whole view, so keep such materials to the surfaces that need them. On phones and tablets running OpenGL ES with MSAA,
a copy taken from a multisampled offscreen target (post-processing, a Render Scale other than 100 %, Pixel Perfect)
ends multisampling for everything drawn after it in that view in that frame: a tile-based GPU cannot keep the samples
once the image has been read.

In the Material Editor preview and in Content Browser thumbnails such a material is drawn over the preview scene, and
that scene is what it samples.

##### Custom Expression

The **Custom Expression** node drops raw GLSL into the generated shader. It is the escape hatch for effects the node palette
cannot express — loops, iterative sampling, per-pixel raymarching, custom filtering.

| Setting | Meaning |
| --- | --- |
| **Output type** | GLSL type of the node's `Result` pin and of the `output` variable: `float`, `vec2`, `vec3` or `vec4`. |
| **Input count** | How many input pins the node exposes, `0` to `8`. They are named `input0`, `input1`, ... in the code. |
| **input0..inputN** | The GLSL type of each input pin. Values arriving from links are converted to that type automatically. |
| **GLSL Code** | The statement block itself, up to 8191 characters. |

Inside the code block:

* each input is a local variable named `input0`, `input1`, ... of the type you selected for that pin;
* a variable named `output` is pre-declared with the chosen output type and zero-initialised;
* **assign your result to `output`**;
* the block has its own scope, so local variables, `for`/`while` loops and `if` branches are all allowed and cannot
  collide with the rest of the generated shader;
* uniforms of the material are in scope — `uTime`, `uCameraPosition`, `uScreenSize`, `uCameraView`, any
  `uParam_<Name>` from a Scalar or Vector Parameter node, and any `uTexture<N>` created by a Texture Sample node;
* so are the generated helpers `IceScreenSpaceUV()` — the Screen UV of the pixel being shaded, which is what to use
  instead of `gl_FragCoord`, because it stays right in split screen, at any Render Scale and on every backend — and
  `IceScreenToWorld(vec2 uv)` and `IceWorldToScreen(vec2 world)` — the same conversion the Screen To World and World
  To Screen nodes perform, camera roll included.

```glsl
// output type = float, 2 inputs (vec2, float)
float acc = 0.0;
for (int i = 0; i < 16; i++) {
    vec2 p = input0 + vec2(float(i)) * 0.01;
    acc += texture(uTexture0, p).r;
}
output = acc / 16.0 * input1;
```

> **Expression form.** Code that never mentions `output` is treated as a single expression, with an optional leading
> `return` — `input0 * 2.0` and `return input0 * 2.0;` both work.

> Because the code is inlined verbatim, a GLSL syntax error surfaces as a material compile error with the shader log — check
> the Material Editor's error banner.

##### Parameters

| Node | In | Out | Does |
| ---- | -- | --- | ---- |
| **Scalar Param** | — | `Value` (Float) | A named float exposed to **Material Instances** and to `SetMaterialScalar` from script. |
| **Vector Param** | — | `RGBA`, `RGB`, `R`, `G`, `B`, `A` | A named color/vector, exposed the same way. |
| **Texture Param** | `UV` (Vector2) | `RGB`, `R`, `G`, `B`, `A` | A named texture slot an instance can swap. |
| **Collection Param** | — | `Value` (Float), `Vector` (Vector4) | Reads a named parameter out of a [Material Parameter Collection](#411-material-parameter-collection-ice_mpc) — one global value that every material reading it picks up at once. Pick the collection and the parameter name on the node. |

The **Name** you give a parameter node is the key instances and scripts use, so renaming one
breaks the overrides that referenced the old name.

##### Functions

| Node | In | Out | Does |
| ---- | -- | --- | ---- |
| **Material Function Call** | (from the function) | (from the function) | Inlines a `.ice_matfunc` sub-graph. Pins come from the function's Function Input / Function Output declarations; press **Reload Pins** after changing the function's signature. |
| **Function Input** *(inside functions)* | — | `Value` | Declares one input pin of the function: name, type, **index** (the order pins appear in on the caller) and a default used when a caller leaves it unconnected. |
| **Function Output** *(inside functions)* | `Value` | — | Declares one output pin of the function. |

**The Material Editor** is the graph plus a live preview:

* **Graph** — right-click empty space for the **Add Node** menu (grouped by the categories
  above). Drag between pins to link, drag nodes to arrange, and box-select several at once.
  The node context menu offers **Copy**, **Duplicate** and **Delete** (the *Material Output*
  node cannot be deleted), and acts on the whole selection when you right-click inside it.
* **Convert to Parameter / Convert to Constant** — turn a constant node into an exposed
  `Scalar`/`Vector` parameter (so material instances can override it) or back again, keeping
  the value, the position and all existing links.
* **Unconnected inputs** are editable in place: a float field, a color swatch or a texture
  picker right on the node, so you rarely need a constant node just to feed a value.
* **Material Function Call** nodes take a `.ice_matfunc` asset; **Reload Pins** re-reads the
  function's inputs and outputs after you change its signature.
* **Compile** builds the graph and reports **OK** or the shader error; the preview
  recompiles automatically as you edit, and **Refresh** forces a rebuild.
* **Preview** — a live quad rendered with the compiled material. When the material is `Lit`
  you also get a preview **light**: color, intensity, radius, falloff, and a
  **spot light** toggle with an angle, so you can check how the material reacts to lighting
  without dropping it into a level.
* **Settings** — Shading Mode, Blend Mode, Alpha Clip Threshold, and **Domain**. Switching
  the domain to `PostProcess` turns the material into one you can plug into a
  [View](#414-view--post-process-volume-ice_view)'s custom post-process stack, and the panel
  says so. Switching it to `Decal` makes the material assignable to a
  [Decal](#421-decal-ice_decal) asset; a decal material uses the same Material Output pins as
  a surface one, and additionally gets the **Decal Data** node.

### 4.9 Material Instance (`.ice_matinst`)

**Editor:** Material Instance Editor

A lightweight **override** of a parent material — change exposed parameters without
duplicating the graph.

```json
{
    "Name": "MI_Hero_Red",
    "ParentMaterial": "Content/Materials/M_Character.ice_material",
    "AlphaClipOverride": 0.4,
    "ScalarOverrides": { "Roughness": 0.2 },
    "VectorOverrides": { "Tint": [1.0, 0.2, 0.2, 1.0] },
    "TextureOverrides": { "BaseColor": "Content/Textures/T_Hero_Red.png" }
}
```

It stores the parent path plus **scalar / vector / texture** override maps and an
optional alpha-clip override.

**The Material Instance Editor** starts with a **Parent Material** picker. Once a parent is
set, the panel lists that material's exposed parameters in three groups — **Scalar**,
**Vector** and **Texture** — each showing the parent's value until you override it. It also
shows the shading and blend mode inherited from the parent (an instance never changes the
graph, only its inputs) and exposes the one structural override an instance can make, the
**Alpha Clip Threshold**. If the parent cannot be loaded the panel says so instead of
silently showing an empty list.

### 4.10 Material Function (`.ice_matfunc`)

**Editor:** Material Function Editor

A reusable **sub-graph** with typed **Function Inputs** and **Function Outputs**. Call
it from any material via the **Material Function Call** node to share common shader
logic (e.g. a custom blend or a stylization). Stored as nodes/links plus the input and
output declarations.

**The Material Function Editor** is the same graph editor as the Material Editor, minus the
material settings and with two extra node kinds: **Function Input** (name, type, index and a
default value used when a caller leaves the pin unconnected) and **Function Output**. The
input **index** decides the order the pins appear in on the calling node — after changing it,
press **Reload Pins** on the callers.

### 4.11 Material Parameter Collection (`.ice_mpc`)

**Editor:** MPC Editor

A **global** bag of named **scalar** and **vector** parameters that any material can
read through a **Collection Parameter** node. Setting a value once (from script or the
editor) updates every material that reads it — perfect for global effects like time of
day, team color, or a global wetness factor. Each parameter stores a default and a
current value; the collection can be reset to defaults.

**The MPC Editor** is deliberately small: a **collection name**, an **Add Scalar** and an
**Add Vector** button, and the two parameter lists. Each row is a name plus its value, and
names are what materials look the parameter up by — renaming one breaks the
**Collection Parameter** nodes that referenced the old name, so use
[Asset References](#312-the-asset-references-viewer) to check first.

### 4.12 FX / Particle System (`.ice_fx`)

**Editor:** FX Editor

A powerful **particle system**. An FX asset contains one or more **emitters**, each
with **Spawn**, **Initialize** and **Update** module stacks plus a **Render** module.

**Emitter settings:** duration, looping, max particles, start delay, warm-up time,
simulation stages, **CPU or GPU** simulation, and a per-emitter **transform** (position,
rotation, scale) so one effect can compose several offset emitters.

**Modules** (each toggleable) by category:

| Category | Modules |
| -------- | ------- |
| **Spawn** | Spawn Rate, Spawn Burst, Spawn Shape (Point/Circle/Box/Edge/Ring), Spawn Per Unit (distance-based). |
| **Initialize** | Initial Lifetime, Velocity, Size, Color, Rotation. |
| **Update — motion** | Velocity Over Life, Gravity, Drag, Acceleration, Orbit, Noise, Attractor, Curl Noise, Vortex Force, Wind Force, Spring Force. |
| **Update — appearance** | Size Over Life, Color Over Life, Rotation Over Life, Opacity Over Life, Sub-UV Over Life, Stretch Over Life, Size/Color By Speed, Scale By Density. |
| **Update — interaction** | Collision (None/Destroy/Bounce/Slide), Particle Collision, Kill Condition (box/sphere/speed), Event Handler (spawn FX on collision/death/spawn), Conditional Module, Sub-FX (spawn another FX), Custom Script. |
| **Special** | **Light** (particles emit 2D light), **Fluid** (SPH fluid simulation with metaball or particle rendering, optional two-way coupling with rigid bodies). |
| **Render** | Sprite Renderer (sprite/material, blend mode, sub-image animation) or Ribbon Renderer (trails). |

Curves (`FXCurve`) and gradients (`FXGradient`) drive over-life properties with editable
keyframes and presets (Linear, EaseIn/Out/InOut, Bell, FadeIn/Out…).

**The FX Editor** has four regions:

* **Emitters** — the list of emitters with **+ Add Emitter** / **Remove**; selecting one
  drives everything else. Each row has a name and an **enable checkbox**, so an emitter can
  be muted without deleting it. Each emitter has its own settings block (duration, looping,
  max particles, start delay, warm-up, simulation stages, CPU/GPU) and its own transform.
* **Module stack** — four stacked lists, **Spawn**, **Initialize**, **Update** and
  **Render**, each with a `+` button whose menu offers only the modules valid for that
  stage. Each row has an enable checkbox, an `X` to remove it, and can be **dragged to
  reorder** within its stack (order matters — Update modules run top to bottom). Right-click
  a module for **Copy settings / Paste settings**, which transfers a tuned module between
  emitters or between effects.
* **Module properties** — the selected module's parameters, each with a tooltip and, where
  it applies, an editable **curve** or **gradient** with preset shapes. A short description
  at the top explains what the module does.
* **Preview** — the effect simulated live with **Play / Pause / Restart** and
  **Refresh Preview**; every edit takes effect immediately, and *Restart* clears existing
  particles so you can judge the spawn burst honestly.

Notes worth knowing:

* **Immortal particles** — *Initial Lifetime* can be set to immortal, which is what fluid
  and persistent-trail effects use; the emitter's max-particle count then becomes the real
  limit.
* **GPU simulation** is per emitter. The **Fluid** module always solves on the CPU; GPU mode
  still applies to everything else in that emitter.
* **Sub-FX** spawns another `.ice_fx` with its own offset, rotation, scale, start delay and
  timing — the way to build layered explosions without one giant emitter. It is placed in
  the frame of its parent emitter, so it turns and mirrors together with the parent.

#### 4.12.1 Emitter settings

Each emitter in the list has its own settings block, independent of its modules.

| Setting | Meaning |
| ------- | ------- |
| **Name** | Label in the emitter list. |
| **Enabled** | Mute the emitter without deleting it. |
| **Duration** | Length of one emitter cycle in seconds (default `5`). |
| **Looping** | Restart the cycle when the duration elapses (default on). |
| **Max Particles** | Hard cap on live particles for this emitter (default `1000`). Immortal particles make this the real limit. |
| **Start Delay** | Seconds before the emitter begins spawning. |
| **Warmup Time** | Pre-simulates the effect for this duration when it starts playing — when it is created playing and every time `PlayFX`, `PlayAllFX` or `PlayEntityFX` starts it — at the place it starts, so it looks already-running on its first frame. |
| **Simulation Stages** | Update sub-steps per frame; higher is more precise and more expensive. |
| **Simulation Mode** | `CPU` (multithreaded update) or `GPU` (compute-shader update). |
| **Emitter Transform** | Position offset, rotation offset and scale multiplier — lets one effect compose several offset emitters. |

#### 4.12.2 FX module reference

Every module, grouped by the stack it belongs to. Modules can be toggled individually, and
**Update** modules run top to bottom in the order they appear in the stack.

##### Spawn

| Module | Parameters |
| ------ | ---------- |
| **Spawn Rate** | **Spawn Rate** — particles emitted per second (continuous spawn). |
| **Spawn Burst** | **Burst Time** — emitter time at which the burst fires; **Burst Count** — particles released in one burst; **Cycle Time** — period over which the burst repeats (`0` = fire once). |
| **Spawn Shape** | **Shape** — `Point`, `Circle`, `Box`, `Edge`, `Ring`; **Radius** (circle/ring); **Inner Radius** (ring — particles spawn between inner and outer radius); **Size** (box/edge); **Spawn On Edge** — spawn only on the outline instead of filling the area; **Random Direction (Radial Velocity)** — launch particles outward from the shape center instead of using the velocity setting; from a `Point` shape, in random directions. |
| **Spawn Per Unit** | Spawns based on how far the emitter travels. **Distance Per Spawn** — pixels the emitter must move to emit the next batch; **Particles Per Spawn** — particles emitted per batch. |

##### Initialize

| Module | Parameters |
| ------ | ---------- |
| **Initial Lifetime** | **Immortal** — particles never die (use a Kill Condition to bound them; the basis of fluids and ambient effects); otherwise **Min Lifetime** / **Max Lifetime** in seconds. |
| **Initial Velocity** | **Velocity Min** / **Velocity Max** (per-axis range); **World Space** — take Velocity Min/Max in world space, so they do not turn or mirror with the emitter (smoke and flames rise from a rotated or flipped source); off, the default, they turn with the Emitter Transform and the entity and mirror with Flip; **Inherit Emitter Velocity** + **Inherit Scale** — add a fraction of the emitter's current velocity (pixels per second, in world space) to new particles (exhausts, trails, projectile sparks). |
| **Initial Size** | **Uniform Size** — one value for both axes; then **Size Min** / **Size Max**, or **Size Min XY** / **Size Max XY** when non-uniform. |
| **Initial Color** | **Color Mode** — `Single Color` (**Color**), `Random Between Two Colors` (each particle takes a random point of the blend from **Color Min** to **Color Max**, alpha included) or `Random From Gradient` (a random point of the **Color Gradient**, for confetti and other many-colored effects). **Color Over Life** replaces this color when present; **Color By Speed** multiplies it. |
| **Initial Rotation** | **Rotation Min** / **Rotation Max** in degrees; **Align To Velocity** — rotate each particle to face its direction of travel. Without this module particles start unrotated. |

Without a module of this stack its defaults apply: lifetime 1–2 s, velocity from (−50, 50) to (50, 150), size 8–16,
white color, rotation 0°.

##### Update — motion & forces

| Module | Parameters |
| ------ | ---------- |
| **Velocity Over Life** | **Velocity Multiplier** — a curve scaling speed across the particle's life. |
| **Gravity** | **Gravity** — a constant acceleration vector (default pulls down). |
| **Drag** | **Drag Coefficient** — air resistance; slows particles proportionally to speed. |
| **Acceleration** | **Acceleration** — a constant vector added every frame. |
| **Orbit** | **Orbit Speed** (deg/s, positive = clockwise) and **Orbit Radius** — particles circle the emitter. |
| **Noise** | **Noise Strength** — turbulence pushing particles around; **Noise Frequency** — spatial scale (lower = larger swirls). |
| **Curl Noise** | Divergence-free turbulence — smoke, magic, fire swirls. **Strength**; **Frequency** (smaller = larger swirls); **Animation Speed**; **Octaves** (layers of detail); **Lacunarity** (frequency step between octaves); **Persistence** (amplitude falloff between octaves). |
| **Attractor** | **Attractor Position**; **Strength** (positive attracts, negative repels); **Attractor Radius** — range of influence; **Attractor Falloff** — how the force weakens with distance; **Relative To Emitter** — position it relative to the emitter instead of in world space. |
| **Vortex Force** | Rotational force around a point — tornados, portals, whirlpools. **Center**; **Tangential Strength** (positive = clockwise); **Radius**; **Falloff**; **Inward Pull** (positive pulls in, negative pushes out); **Relative To Emitter**. |
| **Wind Force** | **Direction**; **Strength**; **Turbulence Amount** and **Turbulence Frequency** (random perpendicular displacement); **Gust Strength** and **Gust Frequency** (occasional bursts); **Wind Drag** — how strongly particles are dragged toward wind speed. |
| **Spring Force** | Pulls particles back to their spawn position — jelly, soft bodies, elastic effects. **Stiffness** (how strongly they return); **Damping** (velocity lost to oscillation). |

##### Update — appearance

| Module | Parameters |
| ------ | ---------- |
| **Size Over Life** | **Size Multiplier** — a curve scaling size across the particle's life. |
| **Color Over Life** | **Color Gradient** — a gradient sampled by particle age. |
| **Rotation Over Life** | **Speed Min** / **Speed Max** in degrees per second. |
| **Opacity Over Life** | **Opacity** — an alpha-multiplier curve over the particle's life. |
| **Stretch Over Life** | **Stretch X** and **Stretch Y** curves (per-axis size multiplier), plus **Velocity Stretch** — stretches the particle along X proportionally to its speed. |
| **SubUV Over Life** | Maps the sprite-sheet frame to particle age (`0..1`), so the sheet plays exactly once per lifetime. Set **Sub-Images H/V** in the Sprite Renderer. |
| **Size By Speed** | **Size At Rest**; **Size At Max Speed**; **Speed Range** — the speed at which the particle reaches the max multiplier. |
| **Color By Speed** | **Speed Gradient** — color mapped from speed; **Speed Range** — the speed that maps to the right end of the gradient. |
| **Scale By Density** | Scales particle size with local SPH density — requires the **Fluid** module. **Size At Low Density**; **Size At High Density**. |

##### Update — interaction & logic

| Module | Parameters |
| ------ | ---------- |
| **Collision** | **Collision Response** — `None (Pass Through)`, `Destroy`, `Bounce`, `Slide`; **Bounce Factor** (bounce only); **Friction** (slide only); **Radius Scale** — collision radius relative to the visual size; **Destroy On Second Hit**; **Ignore Sensors** — skip trigger colliders; **Ignore Groups** — collision groups whose colliders, sprite outlines and tiles the particles pass through as if they were not there: no response, no `OnFXCollision` or On Collision event, no push on bodies, and a fluid is neither woken nor kept awake by colliders of these groups. Nothing is checked by default, so every group collides. Check the characters' groups for water and blood that characters stand inside instead of pushing aside, while terrain, items and debris still hold the liquid. The group of a collider is its Collision Group, including changes made during Play with `SetCollisionGroupByName` and the `Set…ColliderGroup` functions; sprite outlines use the group the entity got from `SetCollisionGroupByName` when there is one, as physics does, tiles use the Collision Group of their tile data, and a group that does not exist counts as Default; **Sensor Overlap Events** — report overlaps with sensors to Lua via `OnFXSensorOverlap` (damage zones, "in water" checks) without any physical response, including sensors of ignored groups. Particle motion is swept against boxes, circles, capsules, polygon and chain colliders, sprite outlines and tile collider polygons/chains, including tile rotation, spans and animated collider frames. Fast particles stop at thin surfaces; Slide removes inward speed and applies Friction to tangential speed, while Bounce changes only normal speed. Repeated contacts keep body displacement from pushing particles through solid terrain. Disabled colliders are skipped; Query Only behaves as a sensor, and Physics Only is solid. Tile queries cover the swept cells, and tilemaps whose tilesets have no colliders are skipped. |
| **Particle Collision** | Particles collide with each other — balls, beads, marbles. **Collision Radius**; **Bounce**; **Repulsion Force** — extra push-apart that prevents stacking. |
| **Kill Condition** | **Condition Type** — `Box Zone`, `Sphere Zone`, `Speed Min`, `Speed Max`; **Mode** — `Kill Inside`, `Kill Outside`, `Contain (Bounce Back)`; **Zone Center**; **Zone Size** (box) or **Zone Radius** (sphere); **Speed Threshold** (speed conditions); **Relative To Emitter**. |
| **Event Handler** | **Trigger** — `On Spawn`, `On Collision`, `On Death`; the **FX asset** to spawn; **Spawn Count**; **Inherit Velocity** + **Velocity Scale** — every particle of the spawned effect gets the triggering particle's velocity times the scale (sparks keep flying the way the bullet went). |
| **Conditional** | If/Else logic per particle. **Check Value** — `Speed`, `Age`, `Size`, `Alpha`, `Density (Fluid)`; **Comparison** — `>`, `<`, `=`; **Threshold**; then an **Action** and **Value** for the TRUE branch and for the FALSE branch. Actions are `Do Nothing`, `Multiply Alpha`, `Multiply Size`, `Multiply Velocity`, `Kill Particle`. |
| **Sub FX** | Attaches another `.ice_fx` as a child effect that follows this emitter. **FX Asset**; **Position Offset**; **Scale**; **Rotation**; **Start Delay**. |
| **Custom Script** | A Lua snippet run per particle each frame. It must define `function Update(p, dt)`; `p` holds the particle's `x, y, z`, `vx, vy, vz`, `r, g, b, a`, `sx, sy` (size), `rotation` and `rotationSpeed` (degrees and degrees per second, clockwise positive — like every rotation in the engine), plus the read-only `age`, `lifetime`, `t` (normalized age `0..1`) and the emitter position `ex, ey, ez`. Whatever the function writes into the writable fields is applied to the particle. |

##### Update — special

| Module | Parameters |
| ------ | ---------- |
| **Light** | Each particle emits a point light. **Light Color**; **Light Intensity**; **Light Radius**; **Light Falloff** (`1` = linear, `2` = quadratic); **Inherit Particle Color** — use the particle's own color; **Cast Shadows** — allow the particle lights to cast 2D shadows (expensive with many particles). |
| **Fluid** | SPH fluid simulation between the emitter's particles. Grouped into six blocks — see the table below. |

**Fluid module parameters**

| Block | Parameters |
| ----- | ---------- |
| **SPH Core** | **Rest Density** — target density (lower = more spread out); **Stiffness (Pressure)** — how strongly particles push apart above rest density; **Near Stiffness** — near-pressure that stops particles collapsing into each other, key to the liquid look; **Viscosity** — velocity smoothing between neighbours (low = water, high = honey); **Surface Tension** — cohesion that minimizes surface area; **Interaction Radius** — neighbour search radius, best at ~2–4× particle size; **Particle Mass**. |
| **Stability & Control** | **Velocity Damping** per frame (`1.0` = none); **Max Speed** — prevents numerical blow-ups; **Collision Damping** — extra velocity lost when the fluid hits a collider; **Sub-Steps** per frame (2–3 is usually enough); **Allow Sleep** — stop simulating the settled areas of the fluid and wake an area when something disturbs it next to it, while the rest of the fluid keeps moving (a large CPU saving; automatically disabled when a force module is present) and, with it on, **Sleep Speed** — an area sleeps once, for about half a second, none of its particles has moved farther than this speed would carry it; particles trembling in place count as settled (`0` disables sleeping). How areas sleep and wake — [Lua API, Fluid sleep](LuaAPI-EN-DOC.md#fluid-sleep). |
| **Water / Pool Settings** | **Pre-Fill Area** — instantly fill the spawn shape on the first frame (use with a Box/Circle Spawn Shape); **Pre-Fill Count**. |
| **Render Mode** | **Fluid Render** — `Particles` (individual sprites) or `Metaball (Surface)` (a smooth merged surface); **Surface Threshold** — density cutoff at the edge (lower = thicker liquid); **Blob Scale** — multiplier of the drawn particle size (higher = wider, more connected blobs; collision sizes stay unchanged). Match Collision → Radius Scale to the drawn support: for square, unrotated blobs against axis-aligned terrain faces, use at least Blob Scale. A smaller radius allows the surface to overlap the collider even when particle centers stay outside. **Surface Opacity** — opacity of the whole surface, `0`–`1` (default `1`, opaque); below `1` the liquid is see-through. **Surface Resolution** — `Full`, `Half` or `Quarter`: the resolution of the surface's density buffer relative to the screen (default `Full`). `Half` and `Quarter` cost much less on phones and weak GPUs; the surface gets softer and tiny droplets lose detail. |
| **Physics Interaction** | **Affect Rigid Bodies** — two-way coupling, so objects float, sink and get carried by the flow; **Push Scale** — momentum transferred to bodies (`0` = the fluid reacts to bodies but never moves them); **Body Drag** — viscous drag on bodies moving through the fluid. Requires the Collision module and a dynamic Rigidbody; bodies of the Collision module's **Ignore Groups** are not touched by the fluid and get no push. |
| **Fluid-To-Fluid** | **Interact With Other Fluids** — push against particles of other fluid emitters that also have this on, so water and lava do not pass through each other; the lighter fluid (lower Particle Mass) floats on top. **Separation** — how hard they push apart; **Mixing Drag** — how much they drag each other along. |

`Metaball (Surface)` merges the particles of one emitter. Separate emitters remain
separate surfaces, even with **Interact With Other Fluids** enabled. Particle size,
color and opacity define the surface; overlapping particles blend their colors
without adding their RGB brightness. Opacity also reduces the density contribution,
so fading particles shrink out of the surface.

At full opacity, an isolated Gaussian blob's density cutoff has normalized radius
`sqrt(-ln(Surface Threshold) / 2.5)`. A threshold of `exp(-2.5)` (about `0.082085`)
matches the drawn support radius; a larger threshold shrinks the visible contour and can leave a gap
above physical contacts. The contour has a feathered alpha edge. For a circular collision bound that
contains the entire drawn quad at arbitrary rotations, use Radius Scale at least
`Blob Scale * length(particleSize) / max(particleSize.x, particleSize.y)` (`sqrt(2) * Blob Scale`
for square particles).

Inside the liquid the summed density reaches `1`, so the surface is opaque there and hides
whatever is behind it. **Surface Opacity** (`0`–`1`) multiplies the alpha of the whole surface,
edge included: below `1` the liquid is see-through, and characters that stand inside water
(Collision → **Ignore Groups**) stay visible, tinted by it.

Keep a surface's particles on one Z plane. Its particle Z, including the emitter's
position offset, is used for depth and Lit lighting/shadows. The surface uses alpha
blending and the Sprite Renderer's **Shading Mode**; sprite textures, sub-images and
custom materials are not used. Changing **Fluid Render**, **Blob Scale**, **Surface Opacity**
or **Surface Resolution** changes only the appearance, not the SPH simulation or collision radii.

The surface is built only inside the part of the screen its particles cover: particles
outside the camera view are skipped, and a puddle in a corner costs as much as its own
area, not the whole screen. The cost grows with that area, with **Blob Scale** (bigger
blobs overlap more) and with **Surface Resolution**: `Half` draws the density with a
quarter of the pixels and `Quarter` with a sixteenth. With the `Lit` **Shading Mode** the
surface evaluates only the lights whose radius reaches it.

> Tips shown in the panel: add a **Collision** module for the fluid to interact with
> colliders, and a **Gravity** module to make it fall and pool.

##### Render

An emitter has exactly one Render module, and it is either a sprite renderer or a ribbon
renderer.

| Module | Parameters |
| ------ | ---------- |
| **Sprite Renderer** | **Sprite Path** — the `.ice_sprite` drawn per particle; **Use Custom Material** + **Material Path** (`.ice_material` / `.ice_matinst`, `Surface` domain); **Blend Mode** — `Alpha`, `Additive` (glow), `Multiply`; **Sub-Images H** / **Sub-Images V** — sprite-sheet grid; **Animate Sprite** + **Animation Speed** (FPS) — play the sheet as an animation; **Shading Mode** — `Lit` (affected by scene lights, their shadows and light cookies, a Metaball fluid surface too) or `Unlit` (the default), stored as `0` = Lit and `1` = Unlit like sprites, tilesets and decals. Assigning a custom material takes over blend and shading. |
| **Ribbon Renderer** | Draws trails behind particles. **Sprite Path**; **Texture Mode** — `Stretch`, `Tile`, `Distance Based`; **Use Custom Material** + **Material Path**; **Blend Mode**; **Ribbon Width**; **Max Segments** — points kept in the trail; **Min Vertex Distance** — distance before a new point is added (smooths trails); **Width Over Life** curve; **Color Over Life** gradient. |

While the game runs, a script can draw either renderer's particles with another texture,
one made in code included, instead of the **Sprite Path**: see
[Lua API → `SetFXTexture`](LuaAPI-EN-DOC.md#particle-textures-from-code--setfxtexture--getfxtexture).

##### Curves and gradients

Any *Over Life* parameter is an editable **curve** (`FXCurve`) or **gradient**
(`FXGradient`). Both editors let you drag, add and remove keys, and both offer one-click
presets: curves have `Linear`, `Constant`, `Ease In`, `Ease Out`, `Ease In/Out` and `Bell`;
gradients have `Solid White`, `Fade Out`, `Fade In` and `Fade In/Out`.

### 4.13 Widget / UI (`.ice_widget`)

**Editor:** Widget Editor

A **widget** is a UI document — a canvas of UI **elements** with layout, styling,
animation and event hooks. It is the building block for menus, HUDs and dialogs.

There are **21 element types**, in five categories: `Panel`, `Text`, `Button` and
`Image` (*Common*); `InputField`, `Slider`, `Checkbox`, `Toggle` and `Dropdown`
(*Input*); `ProgressBar` and `Throbber` (*Display*); `HorizontalBox`, `VerticalBox`,
`GridBox`, `WrapBox`, `SizeBox`, `Overlay` and `ScrollView` (*Layout*); `Spacer`,
`WidgetSwitcher` and `SubWidget` (*Misc*). Each one is described in
[4.13.2](#4132-element-type-reference). Native plugins can add further element types of their
own, listed under *Plugins* ([Plugins & Mods → Widget elements](Plugins-And-Mods-EN-DOC.md#3146-widget-elements)).

Every element carries the same core set of properties — transform and anchoring,
optional content-driven sizing, depth and post-processing, appearance, tooltip,
clipping, nine-slice, gamepad navigation and interaction callbacks — plus the
document-level canvas settings. They are documented field by field in
[4.13.1](#4131-shared-element-properties).

**The Widget Editor** is a hierarchy, a canvas and an inspector:

* **Hierarchy** — the element tree with a **search box**, **+ Add Element** (grouped into
  *Common*, *Input*, *Display*, *Layout* and *Misc*, plus *Plugins* while a loaded plugin adds
  element types), a per-element *add child* menu with the same entries,
  **move up/down** to reorder siblings, **Move to Root**, copy/paste, and **Reparent** with
  cycle detection. Elements inherited from a parent widget are marked as such.
* **Canvas** — the widget rendered at its real proportions. Click to select, drag to move,
  and drag any of the eight **resize handles** (four corners, four edges). A **Grid** toggle
  snaps movement and resizing; **middle-drag** pans and **scroll** zooms. The anchor widget
  in the inspector shows the 9 presets plus the stretch variants.
* **Animation panel** — toggled from the toolbar and docked under the canvas. Any element at
  any depth of the hierarchy can be animated, and every property it draws or uses —
  transform, color and opacity, sprite, text and its color, size and outline, values, fills, toggle and
  checkbox state, scroll offset, layout spacing and padding, and more — through tracks,
  keyframes with easing, a timeline you can drag keyframes on, a **Record** (auto-key) mode and
  timed **events**. **Play / Stop** and a reset button preview the animation right on the
  canvas. Everything is described in [4.13.3](#4133-animations).
* **Script tab** — either a **Lua** text editor or a **Visual Script** node graph, chosen
  per widget, with a **Compile** button that validates the graph and reports the error
  inline.

> Event callbacks reference script function names; the Lua API itself is documented in
> [LuaAPI-EN-DOC.md](LuaAPI-EN-DOC.md).

#### 4.13.1 Shared element properties

The inspector shows these groups for **every** element, in this order. Type-specific groups
([4.13.2](#4132-element-type-reference)) are inserted where they apply.

**Transform**

| Property | Meaning |
| -------- | ------- |
| **Name** | Element name — also how scripts look the element up. Unique within the widget. |
| **Position** | Offset from the anchor, in canvas pixels. In the inspector (and in animation keyframes) X grows to the right and Y upward. Scripts read and write the raw layout value, in which Y grows downward as in every UI layout (a vertical box stacks from the top). |
| **Size** | Width and height. Read-only (and driven by the content) while **Desired Size** is on. |
| **Desired Size** | Off by default. While on, the element sizes itself to its content instead of a fixed value — measured text, sprite/flipbook pixel size, sub-widget canvas, throbber diameter, children bounds, the flow of a horizontal or vertical box (spacing + padding), the cells of a grid box or the rows of a wrap box — and the **Size** field shows the live computed value. A `GridBox` or `WrapBox` with a stretch anchor takes the parent's size on the stretched axis and sizes only the other one to its content. |
| **Scale** | X/Y multiplier applied around the pivot. |
| **Pivot** | Normalized pivot point (default `0.5, 0.5` — the center): `0, 0` is the element's bottom-left corner, `1, 1` its top-right. This is the point that is placed at **Position**, and the element rotates and scales around it. |
| **Rotation** | Rotation in degrees around the **Pivot**: positive values turn clockwise, negative ones counter-clockwise. Children rotate together with their parent, and hover and clicks follow the rotation. |
| **Flip X** / **Flip Y** | Off by default — the element is drawn exactly as authored. On mirrors the element horizontally / vertically **in place, around its own center**, together with all of its children: sprites, 9-slice frames, fills, slider thumbs, toggle handles and text glyphs are mirrored too. On a rotated element the mirror follows the element's own rotated axes. Flips nest: a child flipped on the same axis as its flipped parent faces its original way again, at the mirrored position. **Position**, **Size** and the layout are not changed. Hover, clicks, sliders, input fields, scroll views and gamepad navigation follow the mirrored image (a mirrored slider grows from the other side, the D-pad still moves its thumb in the pressed direction). An open dropdown list and tooltips are never mirrored, so they stay readable. The canvas previews flips live, and its selection frame and resize handles follow the mirrored element. |
| **Opacity** | `0..1`, multiplies down through children. |
| **Anchor** | One of 9 corner/edge presets plus 7 stretch variants (`StretchLeft/Center/Right`, `StretchTop/Middle/Bottom`, `StretchAll`). Picking one keeps the element where it is and only rewrites `Position`; **Shift + click** snaps it to `Position = 0,0` of that anchor instead. Stretch anchors make the element fill the parent rectangle on that axis, and `Scale` then grows or shrinks that rectangle around the pivot. |
| **Custom Anchors** | Use free **Anchor Min** / **Anchor Max** ranges (`0..1`) instead of a preset, so each edge tracks the parent independently. |
| **Z Order** | Draw order within this widget. |
| **Global Z** | Sort this element against the *scene* by Z instead of inside the UI overlay. A negative Z Order with Global Z on turns the element into a scene background. |
| **Post Processed** | Draw the element inside the scene so it receives bloom, exposure, depth of field and so on; it then also follows the scene's **Render Scale**. Off (default) draws it as a crisp full-resolution overlay after post-processing; the accessibility colour filters reach it as chosen in [Preferences → Accessibility → Filters on UI](Editor-EN-DOC.md#108-accessibility). Forced on, and disabled in the UI, for a Global-Z background. |
| **Visible** | Hide the element (and its children) without deleting it. |

**Appearance**

| Property | Meaning |
| -------- | ------- |
| **Color** | Tint (RGBA). For a Panel/Image it is the fill; for a sprite it multiplies the sprite. |
| **Lighting** | `Unlit` or `Lit` — whether the element takes part in the dynamic 2D lighting and shadow system. Available on Image, Button, Throbber, Panel, ProgressBar, Slider, Checkbox, Dropdown, ScrollView, Text, InputField, Toggle and plugin elements. |
| **Shadow Receiver** | (`Lit` only) let dynamic shadows fall onto this element, in both world-space and screen-space widgets. |
| **Sprite** | A `.ice_sprite` **or** `.ice_flipbook` drawn as the element's visual. Available on Image, Button, Throbber, InputField, Checkbox, Toggle and Dropdown. Assigning a flipbook clears the sprite and vice versa. |
| **Texture** | *(Image)* A texture shown instead of the sprite or flipbook: the **Render Target** of a camera, a texture made by a script or a texture file path. Empty shows the sprite. A camera's render target and script textures exist only while the game runs; until the texture exists the element shows its sprite. |

**Tooltip** *(all elements)*

| Property | Meaning |
| -------- | ------- |
| **Tooltip Text** | Text shown when the player hovers this element at runtime. |
| **Tooltip Localization Key** | A key from the game localization table ([4.18](#418-localization-ice_localization)). When set and a localization is loaded, the tooltip shows the key's translation for the current game language instead of **Tooltip Text**, and switches the moment the language changes — exactly like a Text element's **Localization Key**. A key missing from the table shows the key itself; with no localization loaded, **Tooltip Text** is used. |
| **Tooltip Delay** | Seconds the pointer must hover before it appears. |
| **Rich Text** | Read [text markup](LuaAPI-EN-DOC.md#83-richtext--text-markup) in the tooltip (on by default). A Text or Dropdown element has this switch in its own group, where it covers the element's text and tooltip together. |
| **Tooltip Mode** | `Dynamic` (default) — the tooltip follows the cursor. `Static` — it stays where it appeared until the pointer leaves the element. |
| **Tooltip Corner** | Corner of the cursor the tooltip opens from: `Bottom Right` (default), `Bottom Left`, `Top Right` or `Top Left`. Near a screen edge it flips to the opposite side, so it always stays on screen. |
| **Font** / **Font Size** / **Text Color** | The tooltip's own text style — independent of the element's text, so a Text or Input Field element can have a tooltip styled differently from its content. Default: the system font, `24` px, white. |
| **Outline Width** / **Outline Color** | An outline around the tooltip text, in pixels (`0`–`16`, default `0` — no outline) and its color (default opaque black; alpha is the outline's opacity). The color field appears once the width is above `0`. Drawn the same way as the [text outline](#413-fonts-and-the-ice_font-sidecar) everywhere else. |
| **Background** | A `.ice_sprite` (static image) or `.ice_flipbook` (animated) drawn behind the tooltip text. `None` keeps the default dark box with a thin border and a drop shadow. |
| **Background Color** | Tint multiplied with the background sprite or flipbook. Shown while a background is set. |
| **Use 9-Slice** / **Border (L,T,R,B)** | Sprite backgrounds only — stretch the sprite with fixed corners, so a framed background keeps its border at any tooltip size. |
| **Tooltip Size** | Width and height of the whole tooltip, in pixels. `0` on an axis fits that side to the text; a fixed width wraps the text to it, a fixed height centers the text vertically. |
| **Padding (L,T,R,B)** | Space between the tooltip edges and its text (default `8` on every side). |

Everything below **Tooltip Delay** appears once a tooltip text or a tooltip localization key is set. A tooltip works on every
element type — **Interactable** is not required, so a plain Text or Image label shows its tooltip
too — and it never takes clicks or hover callbacks away from the elements underneath. The tooltip
that appears is taken from the topmost element under the pointer that is interactable or has a
tooltip; when that element has none, its nearest parent with a tooltip is used, up to and including
the SubWidget element that embeds it — so a tooltip set on a SubWidget element covers everything
inside that sub-widget. Tooltips are drawn above every widget, in screen pixels.

**Clipping** *(all elements)* — **Clip Children** masks descendants to this element's rectangle.

**9-Slice** — on Panel, Button, Image, ScrollView, Slider, ProgressBar, InputField, Checkbox,
Toggle and Dropdown. **Use 9-Slice** stretches the sprite with fixed corners; **Border
(L,T,R,B)** sets the border widths in source-texture pixels.

**Gamepad Navigation** *(interactable elements)* — **Nav Up / Down / Left / Right** each
point at another element, or `Auto` to let the engine pick the nearest neighbour in that
direction. Neighbours are picked by where the elements actually are on screen, taking the
rotation of the elements and of their parents into account. Inside a `GridBox` or `WrapBox`,
`Auto` moves cell by cell and the box's **Edge Navigation** decides what happens at its edge
(see [GridBox and WrapBox](#4132-element-type-reference)).

**Interaction**

| Property | Meaning |
| -------- | ------- |
| **Interactable** | Allow the element to receive hover, click and focus input. The callbacks, state colors and state sounds below appear only while it is on. |
| **Modal** | Off by default. While a modal element is visible, mouse, touch, keyboard and gamepad input reaches only it and its children: the other elements of this widget and every widget drawn below it stop reacting to hover, clicks, the wheel and navigation. If several modal elements are visible, the one drawn on top of the others wins. The flag is independent of **Interactable** — it normally goes on the root panel of a dialog or overlay, so opening or closing the window is just toggling that panel's **Visible**. |
| **OnClick / OnHover / OnUnhover / OnPressed / OnReleased** | Names of Lua functions called on those events. |
| **OnValueChanged** | Only for Slider, InputField, Checkbox, Dropdown and Toggle. |
| **OnFocusGained / OnFocusLost** | Called when the element gains or loses input focus. |
| **OnSubmit** | Only for InputField. Called when the player confirms the text — Enter on a hardware keyboard or *Done* on an on-screen keyboard — right before the field loses focus and **OnFocusLost** runs. Esc or a tap somewhere else ends editing without it. |
| **State Colors** | **Use Custom State Colors** replaces the built-in hover/press tints with **Hovered Color** and **Pressed Color**. On a touch screen an element counts as hovered only while a finger is on it: once the finger lifts, the hover ends (with **OnUnhover**), so the element under the last touch never keeps its **Hovered Color** and is not mistaken for a selected one. |
| **State Sounds** | **Use Custom State Sounds** plays **Hovered Sound** and **Pressed Sound** on interaction. |

**Document-level settings** (the widget itself, not an element)

| Setting | Meaning |
| ------- | ------- |
| **Canvas Size** | The widget's design resolution. Read-only while **Desired Size** is on, which makes the canvas hug its root elements. |
| **Scale With Screen** | Scale the whole widget with the viewport instead of using raw pixels. |
| **Stretch Mode** | `Stretch`, `Letterbox`, `MatchWidth`, `MatchHeight`. |
| **Safe Area** + **Insets (L,T,R,B)** | Keep content clear of notches and rounded corners. |
| **Pauses With Game** | Off by default. While the game is paused (`PauseGame()`, a time scale of 0 or the editor's Pause button), the widget's animations, flipbooks, throbbers and plugin elements hold and its `OnUpdate` gets `dt = 0`; everything continues where it stopped when the game resumes, and clicks, hover and focus keep working. Turn it on for a HUD or a world-space widget that should freeze with the game and leave it off for pause menus, which have to keep running. Each widget has its own setting, including the widgets embedded through `SubWidget`; Lua: `SetPauseWithGame` / `SetWidgetPauseWithGame`. |
| **Parent Widget** | Inherit another widget's canvas settings and elements. **Reparent** changes it with cycle detection; inherited elements are marked in the hierarchy and can be overridden per field. |
| **Is Element** | Marks the document as a reusable building block meant to be embedded through `SubWidget` rather than shown on its own. Only widgets with this flag can be picked by a SubWidget element. |
| **Script** | A Lua text script or a Visual Script graph, chosen per widget. |
| **Animations** | See [4.13.3](#4133-animations). |

#### 4.13.2 Element type reference

| Element | Category | What it is | Own properties |
| ------- | -------- | ---------- | -------------- |
| **Panel** | Common | A rectangle used as a background or container. | **Backdrop Blur** — frosted-glass blur of whatever is behind the panel (lower the panel color's alpha to reveal it; the real blur appears in Play mode, the editor canvas shows an approximation) and **Blur Strength**. |
| **Text** | Common | A text label. | **Text** (multi-line) or **Localization Key**; **Font**, **Font Size**, **Text Color**; **Outline Width** (canvas pixels, `0`–`16`, `0` = none) and **Outline Color** — an outline around the glyphs that scales with the element like the font size; **Horizontal / Vertical Alignment**; **Text Wrap**; **Rich Text** — read [text markup](LuaAPI-EN-DOC.md#83-richtext--text-markup) (`<b>`, `<color=#FF8800>`, `<size=40>`, icons, button glyphs, links, wave, shake) in the text and the tooltip, on by default; **Letter Spacing** and **Line Spacing** (canvas pixels, negative values move characters or lines closer); **Shadow Offset** (`0, 0` = no shadow) and **Shadow Color**; **Auto Size** with **Min Font Size** — the font gets smaller until the text fits the element; **Overflow** — `Overflow` (drawn past the edges), `Ellipsis` (cut, ending with "…"), `Truncate` (cut), `Clip` (hidden outside the element); **Typewriter Speed** (characters per second, `0` = the whole text at once), **Typewriter Sound** and **Visible Characters** (`-1` = all) — the text types itself in the game; **OnLinkClicked**, **OnLinkHovered**, **OnTypewriterChar**, **OnTypewriterFinished** — work without **Interactable**. The canvas shows the markup, spacing, shadow and fitting as the game does, the whole text without typing. See [Lua API → Rich text, spacing, shadow, fitting and typewriter](LuaAPI-EN-DOC.md#rich-text-spacing-shadow-fitting-and-typewriter). |
| **Button** | Common | A clickable element with hover/press states. | Uses the shared sprite, state colors and state sounds; its label is normally a child Text element. |
| **Image** | Common | A sprite or flipbook, or a texture by name. | Uses the shared sprite and 9-slice groups; **Texture** shows a texture by name — for example the render target of a camera — instead. |
| **Input Field** | Input | An editable text box with a caret and selection on every platform. A tap or click focuses it, puts the caret where it landed and opens the on-screen keyboard on phones; with a gamepad the player reaches it with the D-pad / stick and presses **A** to open an on-screen keyboard — the engine's built-in one, or the system one where the platform has one for gamepads (Xbox, Android TV, Steam Big Picture on Linux). Dragging selects text, a double tap / click selects a word, a triple one everything, and arrows, Home / End, word jumps, undo / redo and Ctrl (Cmd on Apple) +C / X / V / A work on a hardware keyboard. Enter or the keyboard's *Done* key fires **OnSubmit** and removes the focus (firing **OnFocusLost**); Esc removes it without **OnSubmit**; the keyboard hides. Tapping a focused field brings back a keyboard the player hid, a long press selects a word and opens **Cut / Copy / Paste / Select all**, and text longer than the field scrolls inside it — see [Screen keyboard](LuaAPI-EN-DOC.md#screen-keyboard). | The Text group (text, font, size, color, outline, alignment, wrap) plus **Max Length** (`0` = unlimited) and **Input Type**: **Text**; **Number** — only digits, a minus sign in front and one decimal point (a comma becomes a point; full-width, Arabic-Indic and Devanagari digits become 0–9), on-screen keyboards show a number pad; **Email** — spaces are dropped, on-screen keyboards add **@** and **.com**; **Password** — dots are shown instead of the characters, the text cannot be copied or cut, text-to-speech does not read it, and word jumps and a double tap take the whole text. |
| **Slider** | Input | A draggable value control. | **Min**, **Max**, **Value**; **Fill Color**; **Bar Sprite/Flipbook**; **Fill Sprite/Flipbook**; **Thumb Sprite/Flipbook**. |
| **Checkbox** | Input | An on/off box. | **Is Checked**; **Check Color**; **Check Sprite**. |
| **Toggle** | Input | A sliding on/off switch. | **Toggled**; **Toggled Color**; **Untoggled Color**; **Handle Ratio** (`0.2`–`0.8`) sizes the handle relative to the track; **Handle Sprite**. |
| **Dropdown** | Input | A selection list. | **Options** list (add / edit / remove); **Selected Index**; **Max Height** before the list scrolls; **Font**, **Font Size**, **Text Color**, **Outline Width**, **Outline Color**, **Rich Text**, **Letter Spacing**, **Shadow Offset** / **Shadow Color** and **Overflow** (as on Text) — for the selected option and the open list alike. |
| **Progress Bar** | Display | A fill bar. | **Min**, **Max**, **Value**; **Fill Color**; **Bar Sprite/Flipbook**; **Fill Sprite/Flipbook**. |
| **Throbber** | Display | A loading spinner. | **Speed**; **Radius**; **Dots**; **Clockwise**; **Paused**. |
| **HorizontalBox** | Layout | Lays children out left to right. | **Spacing** between children; **Padding (L,T,R,B)**. |
| **VerticalBox** | Layout | Lays children out top to bottom. | **Spacing**; **Padding (L,T,R,B)**. |
| **GridBox** | Layout | Puts children into equal cells, row by row (column by column when vertical), in the order of the hierarchy — inventories, level select screens, card grids. | **Orientation**; **Columns** (**Rows** when vertical) — the cells of each line; **Cell Size** (`0` on an axis = automatic); **Fill Cells**; **Spacing** between the cells of a line; **Line Spacing** between lines; **Padding (L,T,R,B)**; **Content Alignment**; **Edge Navigation**. |
| **WrapBox** | Layout | Puts children one after another at their own size and continues on a new row when the next one does not fit (a new column when vertical) — tags, badges, button bars that adapt to the width. | **Orientation**; **Wrap Size**; **Spacing** between the children of a line; **Line Spacing** between lines; **Padding (L,T,R,B)**; **Content Alignment**; **Edge Navigation**. |
| **SizeBox** | Layout | Forces a fixed size on its child. | **Override Width**; **Override Height**; **Override Size** (the width/height applied when the overrides are on). |
| **Overlay** | Layout | Stacks children on top of each other in the same rectangle. | None beyond the shared groups. |
| **ScrollView** | Layout | A scrollable viewport. | **Content Size** (`0,0` = auto-calculate from children bounds); **Scroll Offset**; **Scrollbar V**; **Scrollbar H**; **Drag Scroll** (touch/mouse drag scrolling). |
| **Spacer** | Misc | An invisible gap, used inside layout boxes. | None beyond the shared groups. |
| **WidgetSwitcher** | Misc | Shows exactly one of its children. | **Active Child** — the index of the visible child. |
| **SubWidget** | Misc | Embeds another widget document. | **Widget (.ice_widget)** — only widgets marked **Is Element** can be picked. |
| *Plugin elements* | Plugins | An element type a native plugin adds: the plugin draws it and reacts to its pointer and gamepad input. | The properties the plugin declares, in a **Plugin Properties** section — or the plugin's own inspector. While the plugin is not loaded, the canvas shows a placeholder with the type name, the game draws nothing for the element and its values are kept as they are. |

> The categories match the **+ Add Element** menu, which is grouped into *Common*, *Input*,
> *Display*, *Layout* and *Misc*, plus *Plugins* for the element types of loaded plugins.

> **Text Wrap.** With **Text Wrap** on, the text is broken into lines that fit the element's
> width — in the game and on the editor canvas alike. Lines break at spaces; Chinese and
> Japanese text can also break between any two characters, but closing punctuation
> (`。`, `、`, `」`, `）`, `!`, `?` …) never starts a line and an opening bracket never ends
> one; Korean, like European languages, breaks at spaces. A line can also break after a
> hyphen or a slash inside a word — after a hyphen only when at least three letters or
> digits stand on each side of it, so «кого-то», «из-за» or «e-mail» stay whole — a word
> longer than the whole line is split between characters, and line breaks typed into the
> text — blank lines included — are kept.

> **Slider and Progress Bar fill.** The filled part covers the share of the element's width
> that **Value** takes between **Min** and **Max**, starting from the left edge. Without a
> **Fill Sprite/Flipbook** it is drawn as a flat **Fill Color**; a `Slider` that has a
> **Bar Sprite/Flipbook** draws no flat fill at all — only the bar and the thumb are visible.
> **Fill Sprite/Flipbook** gives the fill its own image, tinted by **Fill Color**, and it is
> always drawn, including on a `Slider` on top of the bar image. With **Use 9-Slice** on, a
> sprite is fitted into the filled area using the same **Border (L,T,R,B)** as the bar, so
> rounded caps stay intact; without 9-slice, and for a flipbook, the image is cropped from
> the right by the value.

> **Vertical Slider.** A Slider is horizontal by itself; a vertical one is made by rotating
> it — **Rotation** `90` (the value grows top to bottom) or `-90` (bottom to top). Clicks and
> dragging are measured along the slider itself at any angle.

> **Layout containers own the placement of their children.** `HorizontalBox`, `VerticalBox`,
> `GridBox`, `WrapBox`, `SizeBox` and `Overlay` rewrite the position of every child (and, for
> `SizeBox`, `Overlay` and a `GridBox` with **Fill Cells**, its size) on every frame,
> identically in the editor canvas and in the game. Dragging such a child around the canvas
> therefore has no lasting effect — control the layout with the settings of the container and
> the order of the children in the hierarchy. The same rules hold in every container:
>
> * Children are laid out in the order of the hierarchy; **Z Order** only decides which child
>   is drawn on top. A hidden child takes no place.
> * A child takes the place of its **Size**. Its **Scale** enlarges or shrinks it around its
>   pivot without moving its neighbours, so a hover "pop" never shifts a row or sends a child
>   to another line.
> * The anchor of a child does not move it: every one of the 9 anchor presets gives the same
>   place. On an axis where the anchor stretches (a stretch preset, or **Custom Anchors** with
>   a range), the child spans the whole container on that axis (its range of it for custom
>   anchors).
> * Containers inside containers are laid out from the outside in, in the same frame.

> **GridBox and WrapBox.** A `GridBox` puts its children into equal cells: **Columns** cells
> in a row, rows going down — or, with **Orientation** `Vertical`, **Rows** cells in a column,
> columns going right. **Cell Size** is the width and height of every cell; `0` on an axis is
> automatic — the cells share the inner area of the box (its size minus **Padding**), or, while
> the box has **Desired Size** on, take the size of its largest child and the box hugs them.
> With **Fill Cells** on (the default) every child takes the size of its cell, except a child
> with **Desired Size** and except on an automatic axis of a box with **Desired Size**, where
> the children keep their own size. A child smaller than its cell is placed in it, and a block
> of cells smaller than the box is placed in the box, by **Content Alignment**; the columns stay
> in line even when the last row is shorter.
>
> A `WrapBox` puts its children one after another at their own size and starts a new row when
> the next child would not fit — or, with **Orientation** `Vertical`, a new column. A row ends at
> **Wrap Size** pixels, or at the inner width of the box when it is `0`; a box with
> **Desired Size** on and **Wrap Size** `0` keeps everything on one line. **Content Alignment**
> places every row in the box (left, center or right) and the rows together (top, middle or
> bottom), and lines up children of different heights within their row.
>
> In both boxes **Spacing** is the gap between neighbours in a row (in a column when vertical)
> and **Line Spacing** the gap between rows (columns). With **Desired Size** on and a stretch
> anchor, a box takes the parent's size on the stretched axis and sizes only the other axis to
> its content: a `GridBox` with the `StretchTop` anchor inside a `ScrollView` fills the width
> of the view, its automatic cells share that width, and it grows downward with every new
> row, so the view scrolls over exactly its rows.
>
> **Gamepad and keyboard navigation** goes cell by cell in these boxes: left and right move to
> the neighbour in the row, up and down to the nearest child of the next row (for a vertical box
> the other way round), skipping cells with nothing to focus, and the directions follow the
> rotation and flip of the box. A cell with several focusable elements is walked through first.
> At the edge of the box, **Edge Navigation** decides: `Leave` (the default) moves the focus on
> to the nearest element outside the box, `Loop` jumps to the other end of the same row or
> column, and `Next Line` continues a move along a row on the previous or next row in reading
> order (a move across the rows then leaves the box). The explicit **Nav Up / Down / Left /
> Right** links of an element still come first. Scripts read where the layout put a child with
> `GetWidgetElementGridCell` and the other functions of
> [Lua API → Grid and wrap boxes](LuaAPI-EN-DOC.md#grid-and-wrap-boxes).

> **ScrollView scrollbars are interactive.** The visible bar can be dragged with the mouse
> or a finger, and pressing anywhere on the track jumps the thumb to that spot and keeps
> dragging from there. **Drag Scroll** additionally lets a press anywhere inside the
> viewport scroll the content: the content follows the pointer once it has moved past a
> small threshold, so buttons inside the list still receive normal clicks, and releasing a
> fast drag keeps the list gliding. A wheel over a `ScrollView` that cannot scroll
> vertically scrolls it horizontally instead, and a `ScrollView` whose content already fits
> passes the wheel on to a scrollable parent `ScrollView`.

#### 4.13.3 Animations

A widget holds any number of **animations**. Each one is a named timeline with a **Duration**
(seconds), a **Loop** flag and an **Auto Play** flag, made of **tracks** — a track drives one
property of one element through its **keyframes** — plus timed **events** that call a function
of the widget script.

**Any element, anywhere in the hierarchy.** A track can target any element of the widget, at
any depth. Children follow their parent: moving, scaling, rotating, flipping or fading a
parent moves, scales, rotates, flips and fades everything inside it, so one track on a panel
animates the whole dialog, and its children can carry their own tracks in the same animation.

**Animatable properties.** The property menu of a track lists what the target element type
actually draws or uses:

| Group | Properties | Elements |
| ----- | ---------- | -------- |
| Transform | Position X/Y, Size Width/Height, Rotation, Scale X/Y, Pivot X/Y, Anchor Min X/Y, Anchor Max X/Y, Flip X, Flip Y, Z Order, Visible | all |
| Appearance | Opacity | all |
| | Color R/G/B/A | all except SubWidget |
| | Sprite — a `.ice_sprite` or `.ice_flipbook` per keyframe (*Bar Sprite/Flipbook* on ProgressBar and Slider) | Image, Button, Throbber, InputField, Checkbox, Toggle, Dropdown, ProgressBar, Slider |
| Text | Text Color R/G/B/A, Font Size, Outline Color R/G/B/A, Outline Width | Text, InputField, Dropdown |
| | Letter Spacing | Text, Dropdown |
| | Visible Characters | Text |
| | Text | Text, InputField |
| Value | Value, Min, Max, Fill Color R/G/B/A | ProgressBar, Slider |
| Checkbox | Is Checked, Check Color R/G/B/A | Checkbox |
| Toggle | Toggled, Toggled Color R/G/B/A, Untoggled Color R/G/B/A, Handle Ratio | Toggle |
| Dropdown | Selected Index | Dropdown |
| WidgetSwitcher | Active Child | WidgetSwitcher |
| Panel | Backdrop Blur, Blur Strength | Panel |
| ScrollView | Scroll Offset X/Y | ScrollView |
| Layout | Spacing, Padding Left/Top/Right/Bottom | HorizontalBox, VerticalBox, GridBox, WrapBox |
| | Line Spacing | GridBox, WrapBox, Text |
| | Cells Per Line, Cell Size Width/Height | GridBox |
| | Wrap Size | WrapBox |
| SizeBox | Override Size Width/Height | SizeBox |
| Throbber | Speed, Radius, Dots | Throbber |
| Interaction | Interactable | all |
| | Hovered Color R/G/B/A, Pressed Color R/G/B/A (used with **Use Custom State Colors**) | all except SubWidget |

**Between keyframes.** Numbers — positions, sizes, colors, opacity, values, spacing and the
rest — are interpolated with the **easing** of the keyframe the segment starts from: `Linear`,
`EaseIn`, `EaseOut`, `EaseInOut`, `Bounce` or `Elastic`. Font Size, Visible Characters, Dots and Cells Per Line are
interpolated and rounded to whole numbers. On/off properties (Flip X/Y, Visible, Interactable, Is Checked,
Toggled, Backdrop Blur), indices (Z Order, Selected Index, Active Child), Sprite and Text switch
exactly at a keyframe and hold until the next one, so they have no easing. Before its first
keyframe a track holds the first value, after its last keyframe the last one. Keyframe values
use the units the inspector shows, Position Y included (up is positive).

**The Animation panel** (toolbar → **Animation**, docked under the canvas):

* The **animation list** with **+** and **−**, **Play** / **Stop**, **|<** (back to 0 s),
  **Record**, the current time, **Duration**, **Loop**, **Auto Play** and the name.
* **+ Add Track** — select the element on the canvas or in the hierarchy first; the menu lists
  its animatable properties by group. The new track starts with one keyframe at the playhead
  that holds the element's current value. An element can have only one track per property in
  an animation, so properties that already have one are greyed out.
* The **timeline** shows one row per track. Click a keyframe to select it and move the playhead
  onto it, drag it to change its time; click or drag anywhere else to scrub. Event markers sit
  on the bottom row, and clicking one moves the playhead to it.
* The **track details** — **Target Element** (picked from the hierarchy tree) and **Property**,
  **+ Add Keyframe**, which writes the value the track has at the playhead (the element's own
  value for an empty track) and updates a keyframe that already sits at that time, and the
  keyframe list: **>** jumps to the keyframe, then its time, its value — a number field,
  checkbox, asset picker or text field, depending on the property — and its easing.
* **Record** (auto-key). While it is on, changing the selected element on the canvas or in the
  inspector writes a keyframe at the playhead instead of changing the element: the inspector
  shows the animated values, a missing track is created (with the original value keyed at 0 s
  when the playhead is further on), and vector and color properties are keyed as a whole —
  both axes, all four channels. With Record off, the inspector edits the element's own values,
  and on the canvas a property the animation drives keeps showing the animated value.
* **Events** — a time, the name of a function of the widget script and an optional parameter.

The canvas always shows the selected animation at the playhead exactly as the game draws it.

**Playback in the game**

* **Play** shows the first frame at once, so a fade-in never flashes the element fully visible
  first. A non-looping animation stops on its last frame and keeps it; a negative speed plays it
  backwards from the end.
* **Stop** with reset returns the animated properties — and only them — to the values they had
  when the animation started; anything else a script changed meanwhile is kept. Stop without
  reset leaves the elements as they are.
* **Pause** freezes the animation, which keeps holding its properties. Setting the time of a
  stopped or finished animation shows that moment and pauses there; **Resume** continues from it.
* While an animation plays or is paused it wins over the layout containers: children of a
  `HorizontalBox`, `VerticalBox`, `GridBox`, `WrapBox`, `SizeBox` or `Overlay` follow their
  animated Position (and Size), and animated Spacing, Line Spacing, Padding, Cells Per Line,
  Cell Size or Wrap Size re-flows the box in the same frame. Once the animation ends or stops,
  the container lays its children out again. An element with **Desired Size** on
  keeps sizing itself to its content, so a Size track has no effect on it.
* A Sprite keyframe that switches to a flipbook restarts it from the first frame. A Text keyframe
  is visible only while the element has no **Localization Key**.
* While the scale or the font size of a text is animating, its glyphs keep the resolution of the
  value the animation started from, so a pop or zoom doesn't rebuild the font every frame.
* **Events** fire in time order — in reverse order while playing backwards — and again on every
  loop. The function receives the event's parameter, or the animation name when the parameter
  is empty.
* Widget animations advance with real time scaled by the accessibility game speed and a hit
  stop. The time scale (`SetTimeScale`, `PauseGame()`) doesn't affect them, so they keep
  playing while the game is paused or in slow motion, and pause menus can animate. A widget
  with **Pauses With Game** on holds its animations during a pause instead.

**Who plays an animation.** One widget asset can be shown by many entities at once. An
animation started from the widget's own script (`PlayAnimation`) or by **Auto Play** runs on
every instance of the widget, and its events and completion callback run once. The entity
functions (`PlayWidgetAnimation(name, speed, index)` and the rest) act on that one widget
instance only, so one enemy's health bar can flash without the others: the first entity call
that plays, stops, pauses, resumes or seeks an animation gives the instance its own playback of
it (picking up from where the shared one was). `PlayAnimation` or `StopAnimation` from the
widget script brings every instance back to the shared playback. The Lua functions are listed in
[LuaAPI-EN-DOC.md](LuaAPI-EN-DOC.md#widget-animations).

**Child widgets** inherit the animations of their parent widget. Editing an inherited animation
saves it in the child as an override — an animation of the child with the same name replaces
the parent's. Inherited animations are shown in blue in the list and can't be renamed or removed
in the child.

### 4.14 View / Post-Process Volume (`.ice_view`)

**Editor:** View Editor

A **view** defines a **post-processing volume**, a **navigation-grid volume** and/or an
**audio volume** with bounds, blend radius and priority — like a camera/post-process volume
that the active camera blends into.

The post-process stack is extensive:

* **Bloom** (intensity, threshold, radius) and **Bloom Dirt**.
* **Color Grading** (saturation, contrast, gamma, tint) and a **LUT**. Saturation and
  contrast work from `0`, gamma from `0.05`; values above `1` never break dark pixels.
* **Tonemap** (`None`/`Reinhard`/`ACES`) and **Auto Exposure** (compensation, min/max,
  speeds).
* **Vignette**, **Film Grain** (intensity and **Luminance Response**: at `1`, the default,
  the grain lives in the midtones and leaves pure black and white clean; at `0` it covers
  every pixel alike), **Chromatic Aberration**.
* **Ambient Occlusion (SSAO)**, **Screen-Space Reflections (SSR)**.
* **Godrays**, **Lens Flare**, **Lens Sharpen**, **CAS** (contrast-adaptive sharpen).
* **Depth of Field**, **Motion Blur**.
* **Global Illumination** (radiance cascades), a procedural **Sky**.
* **Fog** (Linear/Exp/Exp²) and **Volumetric Fog**.
* **Heat Haze** and **Underwater** (tint, distortion, caustics).
* **Custom post-process materials** (materials with `Domain = PostProcess`), each with
  strength, an enable toggle and **before/after** placement relative to the built-in stack.
  Add and remove them from the list at the bottom of the panel.

The **navigation grid** settings define how AI pathfinding is built in that volume:
**Mode** (`Top View` for top-down grids or `Side View` for platformers), **Cell Size**,
**Allow Diagonal**, **Auto Build From Colliders**, **Agent Radius** and **Agent Height**,
the side-view **Max Jump Height / Max Jump Distance / Max Fall Height** limits, and its own
bounds (or **Infinite Unbound**).

**Auto Build From Colliders** takes only what stays in place: static bodies, colliders without
a Rigidbody and the collision shapes of sprites and flipbooks on such entities. Colliders of
dynamic and kinematic bodies, and of the entities parented under them, move, so they are left
out, and AI agents get around them with [avoidance](LuaAPI-EN-DOC.md#avoidance-rvo--orca).

The **audio volume** applies a mixer snapshot (Preferences > Audio > Mixer Snapshots) while
the listener is inside the view: choose the **Snapshot**, and it fades in over the **Blend
Radius** as the listener enters. When audio volumes overlap, the one with the highest
**Priority** wins; an **Infinite Unbound** audio volume applies its snapshot everywhere in the
level. Typical uses are caves, underwater areas and interiors — for example a snapshot that
lowers the music and adds a low-pass and reverb to the SFX bus.

**The View Editor** mirrors the asset: the name, then three independently-toggled sections —
**Post Process Volume**, **Navigation Grid Volume** and **Audio Volume**. The **Volume
Settings** block (bounds or **Infinite Unbound**, blend radius, priority) is shared by the
post-process and the audio volume and is shown under whichever of them is enabled. Inside the
post-process section, **Enable Post Process** switches the whole effect stack on or off; every
effect is a collapsible group that only shows its parameters when enabled, and each field has
a tooltip. Saving
rebuilds the volumes in the open level, so changes are visible in the viewport at once; bounded
audio-only volumes are drawn in purple.

> A view is used by placing it as a **world asset** in a level; see the
> [Editor](Editor-EN-DOC.md) document for placing and blending volumes, and
> [Graphics](Graphics-EN-DOC.md) for what each effect actually does.

### 4.15 Cinema (`.ice_cinema`)

**Editor:** Cinema Editor

A **cinema** is a timeline for cutscenes: camera moves,
actors that walk, turn, animate and talk, dialogue lines, audio, screen effects (fade,
letterbox, flash, shake), **nested shots**, events and markers. A cinema plays when Lua calls
`Cinema.Play` (see [Lua API → Cinema](LuaAPI-EN-DOC.md#23-cinema--cinematics)), when the level
starts (**Auto Play**) or when a tagged entity walks into its trigger box (**Trigger On
Overlap**) — the last two are set on its placement in the level
(see [Editor → World Settings](Editor-EN-DOC.md#8-world-settings)).

The asset stores **Duration**, **Frame Rate**, **Loop**, **Playback Rate**, the **start camera**
(position, zoom, rotation), the cinema **settings**, the **tracks** with their **keys**, and the
**markers**.

#### Tracks and keys

Each track has a **type** that decides which keys it holds, plus a name, a color and
**Mute** (ignored everywhere) / **Lock** (can't be edited) flags. A key has a **Time**, a
**Duration** (`0` = instant) and, for keys that animate, an **Easing** curve: `Linear`,
`EaseIn`, `EaseOut`, `EaseInOut`, `Bounce`, `Elastic`, `EaseInCubic`, `EaseOutCubic`,
`EaseInOutCubic`, `EaseInOutSine`, `EaseOutBack` or `Step`.

| Track | Keys and what they do |
| ----- | --------------------- |
| **Camera** | Move the camera to a **position / zoom / roll** over the key's duration. **Path**: `Linear` (a straight line, speed follows the easing), `Smooth` (a rounded path through the neighboring keys) or `Cut` (an instant jump). **Follow Actor** aims at an actor track instead of a fixed point (with a **Follow Offset**) and keeps tracking it until the next camera key. |
| **Actor** | Drive a bound entity. Each key has an **Action**: **Transform** (position, rotation and/or scale — only the ticked channels are animated, the others keep the actor's own values; with the same **Path** choice as camera keys), **Visibility**, **Flip X**, **Animation** (force an animator state, fire an animator trigger, set an animator bool / int / float, swap the flipbook, or play a skeleton animation with a blend time) or **Call** (call a function in the actor's class script with arguments). |
| **Dialogue** | Show a line: **Speaker**, **Text** (or, with **Localized**, game localization keys), **Portrait**, **Voice** (played with the line, stopped when it ends), **Typing Speed** (characters per second, `0` = at once), **Wait For Input** (the cinema pauses at the end of the line until an advance button is pressed), **Box Position** (bottom, top or above an actor) and **Duck Music** (lower the music by this many dB while the line is shown). **Fit To Text** / **Fit To Voice** size the key for you. |
| **Audio** | Play a sound or music: **Sound**, **Play As Music**, **Volume**, **Pitch**, **Attach To Actor** (a 3D sound that follows the actor), **Fade In**, **Fade Out**, **Stop With Cinema** and **Length** (see below). |
| **Events** | Call a function or send an event at a moment (**Lua Callback** keys). The **Target** is `Level / Global`, `All Scripts`, `Actor Script` or `Event (On)`; **Arguments** are passed in order; **Fire On Skip** makes the call happen even when the cinema is skipped before it. See [Lua API → Event keys](LuaAPI-EN-DOC.md#event-keys). |
| **Fade** | Cover the screen with a color. **Opacity** is the value reached at the end of the key; it changes from the previous fade value over the key's duration. |
| **Letterbox** | Cinema bars. **Amount** `0`–`1` and **Aspect Ratio** — the shape of the picture between the bars (for example `2.35`); screens already wider than that get no bars. |
| **Camera Shake** | Shake the camera by **Intensity** screen pixels at **Frequency** Hz; it fades out over the key's duration. |
| **Flash** | A color flash with a peak **Intensity** that fades out over the key's duration. |
| **Shots** | Play another `.ice_cinema` **inside** this one for the length of the key, from a **Start Offset**. Its camera (if it controls the camera), actors, dialogue, audio and events run as part of this cinema and share its origin; shots can be nested up to 4 levels. **Fit To Shot** sizes the key to the rest of the shot. |
| **Generic** | Any key except actor keys. Cinemas made before track types existed load their tracks as Generic. |

Instant keys (events, calls, audio, visibility, flip, animation, markers) fire once each time
the playhead passes them; a key at `0` fires as soon as the cinema starts and again on every
loop. Seeking with `Cinema.SetTime` or `Cinema.JumpToMarker` does not fire the keys it jumps over.

**Audio keys:** with **Stop With Cinema** on, the sound stops when the cinema stops, loops or is
skipped, or when **Length** runs out (`0` = only when the cinema stops) — using **Fade Out** if it
is set; with it off the sound always plays to its end. The file's `.ice_sound` settings (group,
effects, variations) are used.

#### Actor binding

An **Actor** track names who it drives:

* **Entity Tag** — an entity already in the level, found by its tag. **Relative To Actor** makes
  the key positions offsets from where that entity stands when the cinema starts, so one
  cinema works anywhere; **Restore When Finished** puts the entity back (position, rotation,
  scale, visibility, flip) when the cinema ends.
* **Spawn Class** — a new entity is spawned from a `.ice_class` when the cinema starts, at the
  position of its first move key; **Destroy When Finished** removes it at the end.
* **Take Over Physics** — while the cinema moves the actor, its rigidbody becomes kinematic so
  physics does not fight the keys; the body type is restored at the end.

Lua can bind any entity to a track by name with `Cinema.BindActor` — for example the actual
player instead of a tag. Actors inside a hierarchy work too: moving a child entity updates its
local transform relative to its parent.

#### Positions and the origin

Camera keys, actor keys (unless **Relative To Actor**) and spawn positions are stored relative
to the cinema's **origin**: its placement in the level, the point passed to `Cinema.PlayAt`, or
the world origin when it has neither. The same cutscene can therefore be reused at different
spots in a map. Positions are in pixels (Y+ up); rotations are in **degrees**, clockwise
positive, and are interpolated directly rather than along the shortest arc — a key at `360`
spins the camera a full turn instead of standing still.

#### Markers

**Markers** are named points in time with a color, shown in their own lane above the tracks.
Lua can jump to them (`Cinema.JumpToMarker`) and react when the playhead passes them
(`OnCinemaMarker`, `Cinema.OnMarker`).

#### Settings

The **Settings** tab of the Cinema Editor holds the options of the whole cinema:

| Group | Setting | Meaning |
| ----- | ------- | ------- |
| Camera | **Control Camera** | The cinema drives the game camera with its camera keys. Off = the gameplay camera stays in control in the game (the editor still previews the keys). |
| | **Start Camera** | Position, zoom and rotation the shot begins at. **Capture Start** takes the current editor camera, **Go To Start** sends the editor camera there. |
| | **Blend In** / **Blend Out** | Seconds to blend from the gameplay camera into the cinema camera when it starts, and back when it finishes or is skipped (`0` = cut). A `Cinema.Stop` always cuts. |
| | **Blend Easing** | Curve of both blends. |
| Audio | **Audio Listener** | Where 3D sounds are heard from while the cinema controls the camera: **Cinema Camera** (the center of the shot, so what the shot shows is what you hear) or **Gameplay Camera** (as without the cinema). |
| Gameplay | **Block Gameplay Input** | Game input reads as released while the cinema plays; skip and dialogue buttons still work. |
| | **Hide HUD** | Hide screen-space widgets while the cinema plays. |
| | **Letterbox Color** | Color of the letterbox bars. |
| Skipping | **Skippable** | The player may skip the cinema (Lua can change it with `Cinema.SetSkippable`). |
| | **Skip Mode** | **Press** — one press skips; **Double Press** — the first press shows the prompt and a second press within **Second Press Window** seconds skips; **Hold** — hold a button for **Hold Time** seconds while a bar fills. |
| | **Skip Buttons** | Input bindings in the [action binding format](LuaAPI-EN-DOC.md#action-system-action-bindings): `escape`, `enter`, `space`, `mouse_left`, `gamepad_a`, `gamepad_start`, `touch`, … |
| | **Show Prompt** / **Prompt Text** | A prompt in the top-right corner (Double Press and Hold). The text is a game localization key or plain text; empty = the game key `ICE_CinemaSkipAgain` (Double Press) or `ICE_CinemaSkipHold` (Hold), falling back to built-in English text when the game has no such key. |
| | **Skip Fade** | Total time of the fade to black and back when skipping (`0` = skip at once). |
| Dialogue | **Dialogue UI** | **Built-in Box**, **Custom Widget** or **None (Lua only)** — with None, show lines yourself from `OnCinemaDialogue`. |
| | **Widget** | The `.ice_widget` used with Custom Widget. Elements named `Speaker`, `SpeakerPanel`, `Text`, `Portrait` and `Continue` are filled in automatically (`SpeakerPanel` hides when there is no speaker, `Portrait` when the line has no portrait, and `Continue` shows while a line waits for input). Like every widget in Play, it is drawn only after its first update, so it never shows up in its as-saved state. |
| | **Advance Buttons** | Buttons that reveal the whole line at once or continue after a line that waits for input. |
| | **Box Color**, **Text Color**, **Speaker Color**, **Font**, **Font Size**, **Outline Width**, **Outline Color**, **Box Width**, **Max Lines** | Look of the built-in box. Font size and outline width are in pixels at 1080p and scale with the screen height; the outline (`0`–`16`, default `0` — none) goes around the speaker name and the line, which keeps subtitles readable with a transparent box; width is a fraction of the screen width; longer text scrolls up as it is typed. |
| | **Continue Indicator** | A blinking marker when a line waits for input. |

#### Screen overlay

Letterbox bars, fades, flashes, the dialogue box and the skip prompt are drawn by the engine
**above the HUD**, in this order: fade, letterbox, flash, script fade (`Cinema.FadeOut`), then
the dialogue and the skip prompt on top — so lines stay readable over a fade to black. Right-to-
left languages and CJK text are laid out correctly in the built-in box.

#### The Cinema Editor

* **Toolbar** — **Save**, **+ Add Track**, **+ Marker**, **Cinema Mode**, **Frame All**,
  **Snap** (snap to whole frames), **Duration**, **FPS**, **Loop** and **Rate**.
* **Timeline** — track headers (color, name, the bound tag or spawn class, and mute / lock
  toggles), a time ruler, the marker lane and the keys: keys with a duration are bars with a
  label, instant keys are diamonds. Keys snap to the playhead, markers and other keys' edges
  while dragging (hold `Alt` to turn snapping off). Hover the top-left corner for the full list
  of mouse controls and shortcuts:

  | Input | Action |
  | ----- | ------ |
  | Click / drag the ruler | Move the playhead |
  | Click a key | Select (`Ctrl` + click toggles, `Shift` + click adds); drag in empty space to box-select |
  | Drag keys / a bar's right edge | Move keys / change a key's duration |
  | Double-click a key or marker | Move the playhead to it |
  | Right-click | Context menus for tracks, lanes, keys and markers |
  | Wheel / `Ctrl` + wheel / `Shift` + wheel / middle drag | Scroll tracks / zoom / scroll time / pan |
  | `Space` / `Home` / `End` | Play–pause / go to start / go to end |
  | `←` / `→` (`Shift` = next key) | Step one frame (or select the previous / next key) |
  | `K` / `M` / `F` / `Del` | Add a key on the selected track / add a marker / frame all / delete |
  | `Ctrl+C` / `Ctrl+V` / `Ctrl+D` / `Ctrl+S` | Copy / paste at the playhead / duplicate / save |

* **Inspector** tab — the selected key (time, duration, easing and everything above), the
  selected track (name, type — changeable while the track is empty —, color, mute, lock and
  actor binding) or the selected marker. For camera keys **Capture Current Camera** stores the
  editor camera and **Go To** shows the key's view; for actor keys **Capture From Actor** stores
  the actor's current transform.
* **Settings** tab — the settings above.
* **Transport** — play / pause, stop, previous / next frame, a time slider and the frame counter.

**Cinema Mode** previews the cinema in the viewport: the editor camera follows the cinema camera,
tag-bound actors move, animate and show or hide, audio and voices play, and the overlay (letterbox,
fades, dialogue box) is drawn on the viewport. The viewport also shows guides — the camera path,
the frame of every camera key (the selected one highlighted), the frame at the playhead, each
actor's path in its track color and markers for spawned actors. The trigger box of a placement with
**Trigger On Overlap** is always drawn in the viewport.
The preview never changes the level: actors get their original state back when you leave Cinema
Mode, press Play or close the editor, and saving the level always writes their original state.
Spawned actors appear only in the game. Cinema Mode is not available while the game runs in Play
mode.

### 4.16 AI / Behavior Tree (`.ice_ai`)

**Editor:** AI Editor

An **AI asset** is a **behavior tree** plus its **blackboard** key definitions. Trees
are ticked per-entity at runtime.

**Node types:**

| Kind | Nodes |
| ---- | ----- |
| **Composites** | `Selector`, `Sequence`, `Parallel` (require-one/require-all policy), `RandomSelector`, `Utility` (re-score interval, inertia, randomness). |
| **Decorators** | `Inverter`, `Repeater` (repeat count), `RepeatUntilFail`, `Cooldown` (seconds), `BlackboardCondition` (key, operation, value, **abort mode**), `ForceSuccess`, `ForceFailure`, `TimeLimit`. |
| **Tasks** | `Wait` (duration), `MoveTo` (target blackboard key + acceptable radius), `SetBlackboardValue` (typed value), `ClearBlackboardValue`, `PlayAnimation` (state name), `RunEQS` (query + result key), `CustomLua` (function name). |
| **Services** | Periodic ticks (interval + Lua function) attached to a node. |

Supporting systems: the **Blackboard** (typed key/value memory), **EQS**
(Environment Query System) for spatial scoring queries, and **AI Perception**
(sight/sense). Conditions and custom tasks can call into Lua.

**Utility** runs the child with the highest score. Every child of a `Utility` node has a
**Utility Score** section in its properties: a **Weight**, a **Cooldown** (seconds the option
scores 0 after it finishes or is replaced) and a list of **Considerations**. A consideration
reads an **Input** — **Blackboard Value** (a Float, Int or Bool key; a missing key gives 0),
**Distance to Key** (from the AI to the point or entity of a Vector2 or Entity key; without
one the consideration gives 0) or **Lua Function** (a function of the entity script that
returns a number; `true` counts as 1) — maps it between **Min** and **Max** to 0..1 and shapes
it with a **Curve**: `Linear`, `Power`, `Logistic (S-curve)`, `Step`, `Bell` or `Points`, each
with its own parameters and **Invert**, with a plot of the curve under it. While a child runs,
the node scores all children again every **Re-score Interval** seconds and a better child takes
over; the running child gets the **Inertia** bonus, and **Randomness** picks among the best
children at random. When the chosen child fails, the next best one with a score above 0 is
tried; the node fails when none succeeds. How the scores are combined is described in
[Lua API → Utility AI](LuaAPI-EN-DOC.md#utility-ai), along with the same scoring for scripts.
During Play the **AI State Overlay** shows the scores of every Utility node above its entity.

**The AI Editor** is a node graph with a blackboard panel:

* **Blackboard keys** — **+ Add Key**, name it and give it a type; every node that consumes a
  key picks from this list instead of accepting free text, so typos cannot silently break a
  tree.
* **Graph** — **Create Root (Selector)** starts the tree; the root can be neither deleted
  nor given a parent. Each node has an input strip at the top and, if it can take children,
  an output strip at the bottom:
  * **Adding nodes.** Right-click empty canvas for **Add Node** — the new node goes under the
    selected node when that node accepts children, otherwise under the root — and for
    **Paste** once something has been copied. Dragging a wire out of a node's bottom strip
    onto empty canvas opens the same list and adds the node under that parent.
  * **Node context menu.** **Add Node** (filtered to what that node type accepts), **Add
    Service** (composites), **Copy**, **Duplicate** and **Delete Node**. With several nodes
    selected the menu acts on all of them (*Delete Selected (N)*). **Services** are drawn as
    rows inside the node they belong to: click one to edit it in the properties pane,
    right-click it for **Delete**.
  * **Re-parenting.** Drag from a node's bottom strip to another node's top strip to move
    that node, with its whole subtree, under the new parent; a link that would create a
    cycle is refused. Deleting a link moves the child under the root.
  * **Order.** Children run left to right: drag a node sideways to change its place. Each
    child of a `Selector`, `Sequence` or `Parallel` carries a numbered badge with its
    position in that order; the children of a `RandomSelector` and of a `Utility` node have
    none, because they pick one at random or by score.
  * **Shortcuts** (graph focused): `Ctrl+C`, `Ctrl+X`, `Ctrl+V` (pastes at the mouse) and
    `Ctrl+D` copy, cut, paste and duplicate the selection, `Delete` removes the selected
    nodes or the selected service, and `Ctrl+Z` / `Ctrl+Y` undo and redo inside the editor.
    Node positions are saved with the asset, so a tree reopens exactly as you laid it out.
* **Node properties** — the selected node's parameters (the table above), each with a
  tooltip. `BlackboardCondition` also has an **Abort (Observer)** mode that decides whether a change in
  the key can interrupt a branch that is already running — the standard way to make an enemy
  drop what it is doing when it spots the player.
* Custom Lua tasks return their status to the tree; the panel reminds you of the expected
  return values.

### 4.17 Class (`.ice_class`)

**Editor:** Class Editor

A **class** is IceBoxEngine's **reusable game object**: an entity definition
with components, scripting and **inheritance**. Drop a class into a level (drag from the
browser) to instantiate it as an entity; create a **child class** to specialize a parent.

The Class Editor is a mini-scene with:

* **A viewport** showing the assembled entity, with a grid, a lit/unlit preview and the
  debug overlays. **Reset Camera** re-frames the entity; you can edit either the
  **local** or the **global** transform. A click selects the instance under the cursor:
  sprites, flipbooks, tilemaps, box and capsule colliders and decals by their drawn shape
  with rotation (a part without a picture by its grey placeholder box), circles, polygons
  and chains by their outline, the other components by their icon; the selected sprite,
  flipbook, tilemap or decal is outlined along its shape. Colliders and lights are drawn,
  picked and moved by the gizmo where the game puts them — with the class's Flip X on they
  sit on the mirrored side — turning a light with the gizmo turns its spot direction and
  cookie, and the lit preview shows light cookies.
* **A components panel** to add and configure components — Transform, Sprite Renderer,
  Collider (box/sphere/capsule/polygon/chain), Tilemap Renderer, Flipbook, Audio, FX, Widget,
  Rigidbody (with ragdoll settings), Animator, Skeleton, Camera, Decal, Light (point/spot),
  Point Marker, AI, Joint, Stencil, Destructible, **Replication** (multiplayer sync),
  nested **Class Components** (compose other classes), and the component types native
  plugins add.
* **Multiple instances per component.** Most visual and physical components are lists —
  a class can hold several sprites, colliders, lights, audio sources or joints at once.
  Each instance is named, can be reordered (**move up/down**), and has its own **socket
  attachment** settings. Right-click a component for **Copy settings / Paste settings**.
* **Three tabs** — **Components** (the list above), **Inheritance** (shown when the class
  has a parent) and **Debugging** (per-class viewport debug flags saved with the asset).
* **A script editor** offering either a **Lua text** script or a **Visual Script**
  node graph — your choice per class — with a **Compile** button. A child class shows its
  parent's script read-only alongside its own.
* **Inheritance** — a class can have a parent; it inherits the parent's components and
  script. Inherited components are labeled, can be **overridden** per field and
  **reset to parent** individually, and the *Inheritance* tab shows the full parent chain.
  **Reparent** changes the parent with cycle detection; **Show/Hide Parent** toggles the
  parent's visuals in the preview.
* **Is Component** marks the class as a building block intended to be nested inside other
  classes rather than placed in a level directly.

> Deleting a class from the Content Browser also deletes the classes that inherit from it
> — see [3.11](#311-deleting-assets--reference-safety).

> The class stores component data and script references. The Lua/Visual scripting APIs
> are out of scope here — see [LuaAPI-EN-DOC.md](LuaAPI-EN-DOC.md).

#### 4.17.1 Component reference

**Add Component** groups the catalogue into six sub-menus, plus a seventh while a loaded plugin
adds component types:

| Menu | Components |
| ---- | ---------- |
| **Rendering** | Sprite Renderer, Tilemap Renderer, Animator, Skeleton, Flipbook, Decal, Camera. |
| **Lighting** | Point Light, Spot Light. |
| **Collisions** | Rigidbody, Box Collider, Sphere Collider, Capsule Collider, Polygon Collider, Chain Collider, Joint, Destructible. |
| **Audio & Effects** | Audio, FX. |
| **UI** | Widget, Point Marker. |
| **Logic** | AI Brain, Class Component. |
| **Plugins** | The component types of loaded native plugins — see [Plugins](#plugins) below. |

**Stencil Mask** and **Replication** are always available on the entity rather than added
from this menu, and **Transform** is intrinsic. Its global transform has the **Enabled** checkbox: with it off, every
entity of the class starts off, placed in a level or spawned — see
[Lua API → Disabling an entity](LuaAPI-EN-DOC.md#disabling-an-entity). Components marked *(single)* below exist
once per class; the rest are lists you can add many instances to. A class marked
**Is Component** cannot take the single-instance components (Animator, Skeleton, Camera,
Rigidbody, Destructible, AI), because those belong to the class that hosts it.

**Properties every instance shares**

| Property | Meaning |
| -------- | ------- |
| **Name** | Instance name — how scripts and *Attach To* fields refer to it. |
| **Local Transform** | Position, Rotation and Scale relative to the entity. |
| **Visible** | Show the instance in the editor viewport. |
| **Render In Game** | Show the instance during Play mode. |

Instances can be reordered (**move up/down**), and any component header offers
**Copy settings / Paste settings**.

**Attachment** — offered on **Sprite Renderer** and **Flipbook** instances only:

| Property | Meaning |
| -------- | ------- |
| **Attach To Socket** | Follow a named socket (attach point) on this entity's sprite, flipbook or skeleton; the engine recomputes position and rotation every frame, correct under entity rotation and scale. |
| **Socket Source** | Which component provides the socket. `Auto` searches the skeleton first, then sprites, then flipbooks. |
| **Socket Source Index** | Instance index of the source component (`-1` searches every instance). |
| **Inherit Flip X** | Copy Flip X from the socket owner so the attached art mirrors with the character. |
| **Socket Offset** / **Socket Offset Rotation** | Extra offset and rotation applied on top of the socket, in socket space — scales with the entity and mirrors with Flip X. Use it to fine-tune placement or to drive recoil from a script. |
| **Attach To Collider** | Follow a **Separate Body** collider part of this entity (position and rotation). |

**Shadow properties** — shared by Sprite, Flipbook, Skeleton and the colliders:

| Property | Meaning |
| -------- | ------- |
| **Cast Shadow** | Whether this instance casts 2D shadows. |
| **Cast Shadow Mode** | `Colliders` — cast from the asset's collision shapes; `Contour` — cast from the texture's alpha silhouette, even without a collider. (Sprite / Flipbook / Skeleton.) |
| **Shadow Origin** | Where the shadow is cast from along the caster's vertical axis: `Top`, `Center` or `Bottom`. |
| **Shadow Edge Fade** | Softens shadow edges by shrinking the silhouette inward (`0` = sharp, `1` = fully collapsed). |
| **Shadow Z Order** | Z offset of the shadow plane relative to the caster. The shadow only darkens objects whose render Z is below that plane — negative pushes it toward the background, positive brings it forward. |
| **Don't Block Shadows** | With *Colliders Block Shadows* enabled globally, this object still lets shadows pass through it. Turn it off on terrain/tiles so they block shadows. |

##### Rendering

**Sprite Renderer** — one or more sprite instances.

| Property | Meaning |
| -------- | ------- |
| **Sprite** | The `.ice_sprite` to draw. |
| **Texture** | A texture to show instead of the sprite: the **Render Target** of a camera, a texture made by a script or a texture file path. Empty shows the sprite. A camera's render target and script textures exist only while the game runs, so they show from Play on; until a texture exists the sprite is drawn. |
| **Color** | Tint (RGBA). |
| **Flip X / Flip Y** | Mirror the sprite horizontally / vertically around its pivot. Both off = the image exactly as authored. |
| **Draw Mode** | `Simple` (default) draws the region at its own size. `Sliced` draws a 9-slice by the sprite's **Border** ([4.2](#42-sprite-ice_sprite)): the corners keep their size while the edges and the middle stretch. `Tiled` repeats the region at its native pixels from the bottom-left corner; with a border the corners stay fixed while the edges and the middle repeat. Switching to `Sliced` or `Tiled` fills an empty **Size** with the region size. |
| **Size** | *(Sliced / Tiled)* The drawn size in pixels before Scale; `0` on an axis uses the region size. It is set by typing values — there are no gizmo handles — and Scale still scales the whole result, borders included. **Reset Size** puts the region size back. |
| **Tile Mode** | *(Tiled)* `Continuous` keeps the native pixels and cuts the last tiles at the right and top; `Adaptive` fits a whole number of slightly stretched tiles. |
| **Material** | `Shading Mode`, `Blend Mode` and `Alpha Clip Threshold` for this instance, or a custom material assigned on the sprite asset. |
| **Render Layers** | The [render layers](Graphics-EN-DOC.md#111-render-layers-and-render-to-texture) the instance is on: a camera draws it only if the camera draws one of these layers. New instances are on `Default`. |
| shadows, visibility, socket/collider attach | See the shared tables above. |

**Tilemap Renderer** — one or more tilemap instances.

| Property | Meaning |
| -------- | ------- |
| **Tilemap** | The `.ice_tm` to draw (drag one in from the Content Browser). |
| **Layers** | Read-out of the map's layers. |
| **Flip X / Flip Y** | Mirror the whole map — the layout, every tile image and every tile collider and shadow — for orthogonal, isometric and hexagonal maps alike. Both off = the map as painted in the Tilemap editor. |
| **Seamless Collision** | On by default. Solid tiles collide through one smooth outline, joined with every touching tilemap instance that has it on too, so bodies slide over tile joints without snagging; ray casts and overlap tests still find the tiles solid inside. Off: every tile gets its own shape. Sensor, one-way, Chain-mode and per-frame animated tiles keep their own shapes either way — see [Lua API → Tile colliders](LuaAPI-EN-DOC.md#tile-colliders). |
| **Render Layers** | The [render layers](Graphics-EN-DOC.md#111-render-layers-and-render-to-texture) the instance is on: a camera draws it only if the camera draws one of these layers. New instances are on `Default`. |
| — | Shadows are authored **per tile** in the Tileset and Tilemap editors, not here. Box-shaped tiles with the same shadow settings act as one solid area — across layers and across instances placed side by side on the same grid — that light does not pass through and whose inside fades from the lit faces by the tiles' **Shadow Light Depth** (fully lit by default) — see [Graphics → 2D shadows](Graphics-EN-DOC.md#71-how-ray-cast-shadows-work). |

**Flipbook** — one or more flipbook instances.

| Property | Meaning |
| -------- | ------- |
| **Flipbook** | The `.ice_flipbook` to play. |
| **Playing** | Start playing immediately. |
| **Speed Multiplier** | Playback rate. |
| **Color**, **Flip X / Flip Y** | As for sprites. |
| **Draw Mode**, **Size**, **Tile Mode** | As for sprites; the border comes from the sprite of the current frame. |
| **Material** | Shading / blend / alpha-clip, or the flipbook's own material. |
| **Render Layers** | The [render layers](Graphics-EN-DOC.md#111-render-layers-and-render-to-texture) the instance is on: a camera draws it only if the camera draws one of these layers. New instances are on `Default`. |
| shadows, visibility, socket/collider attach | See the shared tables above. |

**Animator** *(single)* — drives a flipbook from an `.ice_animation` state machine.

| Property | Meaning |
| -------- | ------- |
| **Animation** | The `.ice_animation` state machine. |
| **Target Sprite** | Which sprite instance the animation drives (`Auto` = the first one). |
| **State** | Read-out of the current state, frame and time while previewing. |

**Skeleton** *(single)* — a `.ice_skeleton` rig.

| Property | Meaning |
| -------- | ------- |
| **Skeleton** | The `.ice_skeleton` asset. |
| **Animation** | The animation to play, and **Loop**. |
| **Color**, **Flip X / Flip Y** | As for sprites: Flip X / Flip Y mirror the whole rig — bones, attachments, meshes, sockets, bone colliders and the ragdoll. |
| **Shading Mode**, **Blend Mode**, **Material** | Render attributes for the whole rig. |
| **Bone Colliders** | Per-bone physics colliders that follow the animation and become dynamic when the ragdoll activates. |
| **Ragdoll Enabled** | Allow the physics ragdoll to be switched on at runtime. |
| **Ragdoll on Start** | Activate the ragdoll as soon as Play begins. |
| **Ragdoll Angular Damping** | Angular damping while the ragdoll is active (higher = less flailing). |
| **Ragdoll Gravity Scale** | Gravity multiplier while the ragdoll is active. |
| **Dynamics** | Simulate the dynamic bones, hair and cloth defined in the skeleton asset ([4.5.1](#451-dynamic-bones-hair-and-cloth)). Off = hair is drawn in its rest shape and cloth follows the animation rigidly. |
| **Simulate Offscreen** | Keep simulating while the skeleton is outside every camera. Off = frozen offscreen, which is cheaper. |
| **Local Wind** | Extra wind for this skeleton only, in pixels per second squared (X right, Y up). Added to the global wind. |
| **Global Wind Scale** | How much of the global wind this skeleton feels (`0` = sheltered). |
| **Dynamics Gravity Scale** | Gravity multiplier for the hair, cloth and dynamic bones of this skeleton. |
| **Render Layers** | The [render layers](Graphics-EN-DOC.md#111-render-layers-and-render-to-texture) of the whole skeleton (`Default` for a new one). |
| shadows, visibility | See the shared tables above. |

**Camera** *(single)*

| Property | Meaning |
| -------- | ------- |
| **Primary** | Use this camera as the active view. Only one primary camera renders at a time. |
| **Ortho Width** | Zoom: world units per pixel of the view (`1` shows the world at its own size); larger shows more of the scene. |
| **Offset** | Offset of the camera center from the entity position. |
| **Background** | Color the camera clears to where nothing is drawn. |
| **Near Plane / Far Plane** | Z clip planes. |
| **Player Index** | Split-screen slot (`-1` = not assigned, `0`–`3` = player). |
| **Viewport Rect** | Viewport rectangle (X, Y, Width, Height) in normalized `0..1` coordinates. |
| **Render Layers** | The [render layers](Graphics-EN-DOC.md#111-render-layers-and-render-to-texture) this camera draws (**Everything** for a new camera). |
| **Render Target** | *(Render to Texture)* Name of a texture to draw into instead of the screen — a minimap, a monitor, a mirror. Show it by putting the same name in the **Texture** field of a sprite or of a widget Image. Empty = a normal camera. Renders only while the game runs (Play and builds). |
| **Texture Size** | Width and height in pixels of the texture the camera creates (`1`–`8192`). A render target made by a script keeps its own size. |
| **Texture Filter** | `Bilinear` (smooth) or `Nearest (Point)` (sharp pixels) — how the texture looks when it is shown scaled. |
| **Background Alpha** | Opacity of the **Background** color in the texture; `0` leaves the empty parts transparent. |
| **Manual Update** | Draw only when a script calls `RenderCameraTarget`. |
| **Update Rate** | Redraws per second; `0` = every frame. |
| **Render Order** | Cameras with a lower order draw first in a frame, so one camera can show the texture of another. |
| **Lighting** | Draw the texture with the scene's lighting and shadows; off draws everything unlit, which is cheaper. |
| **Post Process** | Apply the project's post-processing and the post-process volumes at the camera's position to the texture (off by default). |

**Decal** — decals placed by hand as part of the level: graffiti, cracks, stains. Runtime
marks (bullet holes, blood) are spawned from script instead — see
[Lua API → Decal](LuaAPI-EN-DOC.md#62-decal--bullet-holes-blood-splatter-scorch-marks).

A placed instance uses the asset's own look, including its base rotation, size variance,
tint variance and random mirroring. Those random parts are derived from the instance
**name** and its index, so every placed instance keeps the same variation forever and two
instances of the same asset still differ. Lifetime and fade are ignored: placed decals do
not expire.

| Property | Meaning |
| -------- | ------- |
| **Decal Asset** | The `.ice_decal` this instance renders. |
| **Color** | Tint multiplied into the decal asset color; alpha scales opacity. |
| **Size Override** | Size in pixels; zero keeps the size from the decal asset. |
| **Variant** | Texture variant index; `-1` picks one automatically from the asset's weights. |
| **Override Sort Order** / **Sort Order** | Use an explicit draw order instead of the asset's. |
| **Flip X / Flip Y** | Mirror the decal. |
| **Visible** / **Render In Game** | Editor visibility, and whether it also draws in Play mode. |
| **Render Layers** | The [render layers](Graphics-EN-DOC.md#111-render-layers-and-render-to-texture) the instance is on: a camera draws it only if the camera draws one of these layers. New instances are on `Default`. |

##### Lighting

**Point Light** and **Spot Light** instances live in the same component.

| Property | Point | Spot | Meaning |
| -------- | :---: | :--: | ------- |
| **Enabled** | ● | ● | Turn the light on or off. |
| **Light Color** | ● | ● | Color of the light. |
| **Intensity** | ● | ● | Brightness. |
| **Radius** | ● | ● | Attenuation radius in pixels; the light fades to zero at this distance. |
| **Falloff Exponent** | ● | ● | How light fades with distance (`1` = linear, `2` = quadratic). |
| **Cast Shadows** | ● | ● | Requires `Lit` mode and shadows enabled in Settings. |
| **Direction** | | ● | Where the spot points, as an X, Y vector in the light's own axes (default `0, -1`, down). It turns with the light's and the entity's rotation and mirrors with the entity's Flip X. |
| **Inner Angle** | | ● | Cone angle of full brightness in the center. |
| **Outer Angle** | | ● | Cone angle where the light fades to zero; must be ≥ the inner angle. |
| **Cookie Texture** | ● | ● | A texture that masks/patterns the light, with its own **Cookie Intensity** and **Cookie Rotation** (degrees, clockwise positive). The image is projected as authored — upright on a point light, and upright on a spot light whose beam points down, turning with the beam. A point light's cookie also turns with the light's and the entity's rotation. On a mirrored light — the entity's Flip X, or a negative scale on one axis (two mirrors cancel out) — the image and its rotation are mirrored too. |
| **Render Layers** | ● | ● | The [render layers](Graphics-EN-DOC.md#111-render-layers-and-render-to-texture) the light is on: it shines only in the picture of cameras that draw one of these layers. |

A light sits at its **Local Transform** on the entity and follows it the way colliders do: it moves and turns
with the entity, and its offset grows with the entity's scale. The entity's **Flip X** — the Flip X of its first
sprite, flipbook or skeleton, the same one physics uses — moves the light to the mirrored side and mirrors its
rotation, the spot direction and the cookie, so a lamp held in front of a character stays in front when the
character turns around. A negative scale of the entity or of the light mirrors the direction and the cookie on
that axis. **Radius** stays in pixels: scale does not change it.

##### Collisions

**Rigidbody** *(single)*

| Property | Meaning |
| -------- | ------- |
| **Body Type** | `Static` (never moves), `Dynamic` (full physics) or `Kinematic` (script-driven, ignores forces). |
| **Fixed Rotation** | Lock rotation so the body never spins from collisions or torque. |
| **Gravity Scale** | Multiplier on world gravity (`0` floats, `1` normal, negative floats up). |
| **Linear Damping** | Slows linear velocity over time (air drag). |
| **Angular Damping** | Slows spin over time. |
| **Is Bullet (CCD)** | Continuous collision detection for fast-moving objects. |
| **Allow Sleep** | Let the body sleep at rest to save CPU. |
| **Ragdoll Enabled** | Allow ragdoll mode to be switched on from Lua. |
| **Ragdoll Gravity Scale** | Gravity multiplier while the ragdoll is active. |
| **Ragdoll Angular Damping** | Angular damping while the ragdoll is active. |

**Colliders** — Box, Sphere, Capsule, Polygon and Chain instances share one component and
almost all their properties.

| Property | Box | Sphere | Capsule | Polygon | Chain | Meaning |
| -------- | :-: | :----: | :-----: | :-----: | :---: | ------- |
| **Size** | ● | | | | | Width and height in sprite units (1 = 64 px). The box grows right and up from its position, its bottom-left corner, and turns around its own center. |
| **Radius** | | ● | ● | | | Circle / capsule radius in sprite units (1 = 64 px), around the collider's position. |
| **Length** | | | ● | | | Length of the capsule's straight section in sprite units (1 = 64 px); the capsule stands upright before its rotation. |
| **Points** | | | | ● | ● | The outline, point by point, in sprite units (1 = 64 px) around the collider's position. A polygon needs at least 3 points and must not cross itself; a chain needs at least 2. Up to 4096. |
| **Loop** | | | | | ● | Connect the last point back to the first. |
| **Reverse Side** | | | | | ● | An open chain collides from the left of its drawing direction (from above when drawn left to right), a loop from outside; this turns the side around. |
| **Density** | ● | ● | ● | ● | | Mass per area (kg/m²); with the shape this gives the body its mass. `0` = massless. |
| **Friction** | ● | ● | ● | ● | ● | Surface friction (`0` = ice, `1` = grippy), combined with the other contact's friction. |
| **Restitution** | ● | ● | ● | ● | ● | Bounciness (`0` = none, `1` = full). |
| **Is Sensor** | ● | ● | ● | ● | | Detect overlaps and fire events without blocking movement (trigger volume). |
| **One-Way Platform** + **Direction** | ● | ● | ● | ● | ● | Solid only from one side (`Up`, `Down`, `Left`, `Right`), in the axes of the body (of the part for a Separate Body collider): the entity's Flip X swaps `Left` and `Right`; the collider's rotation and a negative scale do not change the side. |
| **Collision Group** | ● | ● | ● | ● | ● | The Collision Matrix in Settings decides which groups interact. |
| **Collision Enabled** | ● | ● | ● | ● | ● | `NoCollision`, `QueryOnly`, `PhysicsOnly` or `QueryAndPhysics`. A chain cannot be a sensor and exists only with `PhysicsOnly` or `QueryAndPhysics`. |
| **Contact Events** | ● | ● | ● | ● | ● | Fire begin/end contact callbacks. |
| **Sensor Events** | ● | ● | ● | ● | ● | Fire overlap callbacks. |
| **Hit Events** | ● | ● | ● | ● | ● | Fire hit callbacks with impact speed and normal on hard collisions. |
| **Pre-Solve Events** | ● | ● | ● | ● | ● | Fire a callback before the solver resolves each contact (advanced custom response). |
| **Separate Body** | ● | ● | ● | ● | | Simulate this collider as its own dynamic body (a *part*) instead of a shape on the entity body. Connect it with a joint (*Target Part*) and attach sprites to it. |
| shadow properties | ● | ● | ● | ● | ● | See the shared shadow table; a chain has no **Shadow Origin**. |

A polygon is split into convex Box2D pieces of up to 8 points, so any simple outline works,
concave too; the panel shows how many pieces it makes, or warns when the outline gives
none. In the Class Editor viewport the selected polygon or chain shows its points: drag a
point to move it, double-click an edge to add a point there, right-click a point to remove
it. The point list in the panel edits the same points by number.

Sizes and points grow with the collider's and the entity's scale (a circle takes the larger of the two axes, a
capsule its radius from X and its length from Y). The entity's **Flip X** — the Flip X of its first sprite,
flipbook or skeleton — mirrors every collider to the other side like a mirror: positions, the side a box grows
to, rotations, polygon and chain points, the side a chain collides from and the side of a one-way collider,
together with Separate Body parts and their joints. Use it to turn a character or a machine around. A negative scale mirrors colliders the way it
mirrors the art: positions and points follow the scaled entity and a box grows from its corner to the other
side (left for a negative X, down for a negative Y), while rotations stay as authored. The editor's collider
overlays, physics, shadows, navigation, FX collisions and scripts all use the same shapes.

**Joint** — connects this entity's body to another body.

| Property | Applies to | Meaning |
| -------- | ---------- | ------- |
| **Joint Type** | all | `Revolute` (hinge), `Distance` (rope/spring), `Weld`, `Prismatic` (slider), `Wheel`, `Motor`. |
| **Target Entity Tag** | all | Tag of the entity to connect to (it needs a Rigidbody). |
| **Target Part** | all | Connect to a *Separate Body* collider part of **this** entity instead; overrides the target tag. |
| **Anchor A / Anchor B** | all but motor | Local anchors on each body, in pixels from the body origin, turning with the body: anchor A follows the scale and Flip X of this entity, anchor B those of the target entity, or of this entity when the target is a part (then from the part body — the center of a box, circle or capsule, the position of a polygon). |
| **Collide Connected** | all | Let the two connected bodies still collide with each other. |
| **Enable Spring**, **Hertz**, **Damping Ratio** | revolute, distance, prismatic, wheel | Make the joint springy: stiffness in oscillations per second, and damping (`0` = bouncy, `1` = critically damped). |
| **Enable Limit** | revolute, distance, prismatic, wheel | Restrict motion to the range below. |
| **Lower / Upper Angle** | revolute | Angle limits in degrees. |
| **Min / Max Length** | distance | Distance limits in pixels. |
| **Lower / Upper Translation** | prismatic, wheel | Slide limits in pixels along the axis. |
| **Enable Motor** | revolute, distance, prismatic, wheel | Drive the joint toward a target speed with a capped force/torque. |
| **Motor Speed** | revolute, wheel *(deg/s)*; distance, prismatic *(px/s)* | Target speed the motor drives toward. |
| **Max Motor Torque** | revolute, wheel | Cap on the torque the motor may apply. |
| **Max Motor Force** | distance, prismatic | Cap on the force the motor may apply. |
| **Reference Angle** | revolute, weld, prismatic | Resting angle between the two bodies when the joint is created. |
| **Local Axis A** | prismatic, wheel | Axis of allowed translation, in body A's local space. |
| **Linear / Angular Hertz** and **Linear / Angular Damping** | weld | Spring stiffness and damping of the weld — it has no Enable Spring toggle, these are always shown. |
| **Linear Offset**, **Angular Offset** | motor | Target position (pixels) and angle (degrees) of body B relative to body A. |
| **Max Force**, **Max Torque**, **Correction Factor** | motor | Corrective limits, and how aggressively the joint corrects position error (`0..1`). |
| **Break Force**, **Break Torque** | all | Thresholds at which the joint breaks. `0` = unbreakable. |

**Destructible** *(single)* — lets the entity fracture into debris.

| Property | Meaning |
| -------- | ------- |
| **Enabled** | Allow this entity to fracture at runtime. |
| **Destruct On Start** | Fracture automatically when Play mode starts (or when the entity is spawned during play). |
| **Health** | Hit points before it fractures, reduced by damage and qualifying impacts. |
| **Pattern** | How the cuts are laid out: `Grid`, `Radial` (around the impact point) or `Random`. |
| **Fragment Shape** | How the pieces are cut: `Rectangles` (classic boxes), `Triangles`, `Shards` (irregular polygons — glass, stone, ice) or `Splinters` (long slanted strips along the longest side — wood, beams, planks). Every shape except rectangles gets matching polygon colliders and polygon shadows. |
| **Fragment Count** | How many fragments it breaks into (`2..128`). |
| **Seed** | `0` = a different cut every time; any other value always produces the same pieces. |
| **Explosion Force** | Outward impulse applied to the fragments. |
| **Inherit Velocity** | `0..1` — how much of the entity's own movement and spin the pieces keep when it breaks. |
| **Impact Threshold** | Minimum hit speed (pixels per second) that breaks it by itself (`0` = only from scripts). Needs Hit Events on its collider (or on what it hits). |
| **Impact Damage Scale** | Above `0`, hits at or above the Impact Threshold deal *hit speed × scale* damage to Health instead of breaking it at once; it breaks when Health reaches `0`. |
| **Fragment Lifetime** / **Fragment Fade Time** | Total seconds a fragment exists (fade-out included; `0` = permanent debris), and how many of those seconds it spends fading out. Fragments using the built-in Masked or Opaque shader switch to Translucent while fading, preserving their texture and tint without writing depth. Custom material shaders keep their authored blend behavior. |
| **Fragment Gravity / Density / Friction / Restitution** | Physics of the debris. |
| **Fragment Linear / Angular Damping** | Drag that slows the movement / spinning of the debris over time. |
| **Fragment Is Sensor** | Make fragments non-blocking sensors instead of solid debris. |
| **Fragment Contact / Sensor / Hit / Pre-Solve Events** | Which callbacks fragments fire. |
| **Fragment Collision Group** | Collision group for the debris (`Default (Debris)` uses the built-in group). |
| **Max Debris Count** | Cap on live debris entities; the oldest are removed first. |
| **Debris Generations** | How many more times debris can break into smaller debris (`0..8`, `0` = never). Each generation breaks the pieces of the previous one and keeps their motion. |
| **Pieces Per Break** | How many smaller pieces a debris piece splits into each time it breaks (`2..32`). |
| **Debris Impact Threshold** | Minimum hit speed (pixels per second) that breaks a debris piece (`0` = only scripts and explosions). |
| **Debris Min Size** | Debris pieces smaller than this (pixels) never break further. |
| **Debris Force Scale** | Share of the explosion force used each time debris breaks again. |
| **Fragment shadow settings** | Cast Shadow, Don't Block Shadows, Shadow Origin, Shadow Edge Fade, Shadow Z Order — as in the shared shadow table, applied to fragments. |
| **Destroy Original** | Remove the original entity once it fractures. When off, the original is hidden instead — its sprites, colliders and physics body are switched off — and `RestoreDestructible()` brings it back. |

##### Audio & Effects

**Audio** — one or more sound sources.

| Property | Meaning |
| -------- | ------- |
| **Sound** | The audio file to play (its `.ice_sound` sidecar supplies the defaults). **Preview** plays it in the editor with the instance settings. |
| **Audio Group** | **From Asset (…)** (the default) uses the group of the sound asset; `Master`, `Music`, `SFX`, `Voice`, `Ambient` or `UI` overrides it for this instance. |
| **Custom Volume** / **Custom Pitch** | Off — the asset value is used and shown next to the checkbox; on — the instance's own value. |
| **Override Loop** + **Loop** | Override the asset's loop flag; without the override the asset's choice is shown. |
| **Play On Wake** | Start playing when the entity spawns / Play begins. |
| **Stop On Destroy** | On (default) — the sound stops when the entity is destroyed; off — a playing sound finishes on its own at the last position. |
| **Override Spatial** + **Spatial (3D)** | Override the asset's 3D flag, then **Min Distance**, **Max Distance** and **Rolloff** (they start from the asset values). Without the override the asset's 3D settings are shown. |
| **Position / Scale / Rotation** | Local transform of the source. For a directional sound the cone points along the local +X axis, so rotating the instance or the entity turns it. |

**FX** — one or more particle effects.

| Property | Meaning |
| -------- | ------- |
| **FX** | The `.ice_fx` asset. |
| **Playing** | Simulate immediately. |
| **Loop** | Restart the effect when its emitters finish. |
| **Speed Multiplier** | Simulation speed of the instance, `0`–`10` (`1` = normal, `0` freezes it); its sub-effects follow it. |
| **Play On Wake** | Start when the entity spawns / Play begins. |
| **Flip X / Flip Y** | Mirror the whole effect around the instance position — emitters, spawn shapes, velocities, forces, spin and particle images. |
| **Render Layers** | The [render layers](Graphics-EN-DOC.md#111-render-layers-and-render-to-texture) of the effect; its sub-effects and the effects its particle events spawn get the same layers. |
| shadow properties | Cast Shadow here means the effect's **particle lights** may cast shadows — the FX asset's Light module must also allow it. |

##### UI

**Widget** — one or more UI documents attached to the entity.

| Property | Meaning |
| -------- | ------- |
| **Widget** | The `.ice_widget` document. |
| **Screen Space** | Draw as a screen overlay (HUD) instead of in the world. |
| **Scale** | Size multiplier. |
| **Render Order** | Sorting among widgets. |
| **Interactable** | Whether the widget receives input. |
| **Player Index** | `-1` = shared across all players (HUD); `0`–`3` = visible only in that local player's split-screen viewport. |
| **Render Layers** | *(world-space widgets)* The [render layers](Graphics-EN-DOC.md#111-render-layers-and-render-to-texture) of the widget. A widget on the screen is always drawn on the screen and never in camera textures. |

**Point Marker** — editor-visible debug markers.

| Property | Meaning |
| -------- | ------- |
| **Shape** | `Arrow`, `Line`, `Circle`, `Square`. |
| **Color** | Marker color. |
| **Size** | Overall size in pixels. |
| **Thickness** | Line thickness in pixels. |
| **Arrow Head Size** / **Arrow Direction** | Arrow only — head size and the direction it points, in degrees. |
| **Line End Offset** | Line only — the end point relative to the entity. |
| **Visible** / **Render In Game** | Editor visibility, and whether it also draws in Play mode (off by default). |

##### Logic

**AI Brain** *(single)*

| Property | Meaning |
| -------- | ------- |
| **AI Asset** | The `.ice_ai` behavior tree. |
| **Move Speed** | Agent movement speed in pixels/second. |
| **Detection Radius** | Range within which the AI can detect targets. |
| **Attack Radius** | Range within which it attempts to attack. |
| **Movement Mode** | `Auto` (physics when it has a dynamic Rigidbody, otherwise transform), `Transform` (move directly) or `Physics` (drive the Rigidbody velocity). |
| **Arrival Radius** | Distance at which a physics-driven agent counts as having arrived. |
| **Perception Enabled** | Turn on sight/hearing perception, then: **Sight Radius**, **Sight Angle** (FOV cone), **Hearing Radius**, **Require Line of Sight**, **Forget Time** (seconds a lost target is remembered), **Use Facing X** (aim the cone along the sprite's FlipX facing instead of its rotation) and **Awareness Radius** (detect in any direction within this radius, ignoring the cone; `0` = off). |
| **Avoidance** | Steer around other agents with Avoidance and around walls (RVO/ORCA) while following a path or a flow field or running `MoveTo` / `MoveWithVelocity`, then: **Avoidance Radius** (the agent's size, pixels), **Avoidance Priority** (higher gives way less; `0` gives way completely), **Neighbor Distance** (pixels), **Max Neighbors**, **Time Horizon** and **Wall Time Horizon** (how many seconds ahead collisions with agents and with walls are avoided). See [Lua API → Avoidance](LuaAPI-EN-DOC.md#avoidance-rvo--orca). |

**Class Component** — nests another class inside this one.

| Property | Meaning |
| -------- | ------- |
| **Class (.ice_class)** | The class to embed. Only classes marked **Is Component** can be picked. |
| **Local Transform** | Where the embedded class sits relative to this entity. |
| — | The embedded class's components appear in this class's list, marked as provided by the component: you can override their values here, but add, delete and rename only in the source class. |

##### Plugins

The **Plugins** sub-menu lists the component types of the loaded native plugins, grouped into
further sub-menus by the category each type declares; hovering an entry shows its tooltip. A type
its plugin declares unique is greyed out once the class holds it. Each type gets its own section,
titled with the type's name and its instance count:

| Property | Meaning |
| -------- | ------- |
| **+ Add Instance** | Adds another instance with the default values (not offered for a unique type). |
| **Name** | Instance name, unique within the entity. |
| **Local Transform** | Position, Scale and Rotation relative to the entity. The viewport gizmo moves the selected instance, and a click at its position in the viewport selects it. |
| — | The properties the plugin declares, below the transform — or the plugin's own inspector. |

Instances are reordered with the arrows, and their context menu offers **Copy Preferences /
Paste Preferences** and **Delete**; the **X** on the section header removes every instance of the
type. Instances inherited from a parent class are marked `(P)`: like the instances a class
component provides, they are renamed and deleted only in their source class, while their values
can be overridden here and restored with **Reset Overrides To Inherited Values**. While the
plugin is not loaded, the section says so and keeps the saved values untouched
([Plugins & Mods → Class components](Plugins-And-Mods-EN-DOC.md#3144-class-components)).

##### Always available

**Stencil Mask**

| Property | Meaning |
| -------- | ------- |
| **Enabled** | Enable stencil masking for this entity. |
| **Mode** | `Off`, `Write` (mark the mask) or `Read` (clip rendering to the mask). |
| **Stencil ID** | Reference value (`1`–`255`). Writers and readers with the same ID interact. |
| **Compare Function** | `Equal` or `NotEqual` — used in `Read` mode to decide which pixels pass. |

A mask acts on every sprite, flipbook, skeleton, tilemap and particle effect of the frame,
whichever of them wrote it ([Graphics → Stencil masking](Graphics-EN-DOC.md#47-stencil-masking)).

**Replication** — multiplayer synchronization. Every field below **Replicate** appears once
it is ticked.

| Property | Meaning |
| -------- | ------- |
| **Replicate** | Replicate this entity over the network: the host simulates it and clients receive its state. Off = purely local, exactly like singleplayer. |
| **Owner** | `Server` (the host simulates it) or `Player` (the given player owns it — client-predicted characters). With `Player`, **Owner Player ID** (`0`–`255`, the owner's network player ID) appears. |
| **Transform / Velocity / Visuals** | Which parts to sync every tick: position-rotation-scale; rigidbody linear velocity; the first sprite and the first flipbook, the skeleton, and the animator's state and parameters. With **Visuals** off, the visual components are sent once, when the entity appears on a client. |
| **Full State** + **Full State Rate** | Sync every other component setting whenever it changes — the remaining sprite and flipbook instances, lights, tilemap, audio, FX, widgets, AI, plugin components, the rigidbody's and colliders' physics state, and components added or removed on the host. Only the changed fields are sent. **Full State Rate** (shown while Full State is on, `0`–`60` Hz) is how often changes are checked; `0` = the global replication rate. |
| **Scripts On Replicas** | `Auto`, `Always Run` or `Never Run` — whether Lua callbacks run on a client for this entity when someone else owns it. `Auto` follows the global replica script gating, which is on by default (the host simulates the entity, the client only applies its state); `Always Run` / `Never Run` override that for this entity. Turning the gating off with `Network.SetReplicaScriptGating(false)` lets every replica run its scripts — see [Lua API → Automatic replication](LuaAPI-EN-DOC.md#automatic-replication-recommended). |
| **Relevancy** | `Area Of Interest` (sent only to nearby players) or `Always Relevant` (sent to everyone — bosses, objectives). |
| **Kinematic On Clients** | Make the rigidbody kinematic on clients so local physics never fights the replicated position. |

### 4.18 Localization (`.ice_localization`)

**Editor:** Localization Creator

A **game localization** table — the translations your *game* ships (distinct from the
editor's own UI language). Structure:

```json
{
    "Languages": ["en", "ru", "de"],
    "Keys": {
        "menu_play": { "en": "Play", "ru": "Играть", "de": "Spielen" },
        "menu_quit": { "en": "Quit", "ru": "Выход",  "de": "Beenden" }
    }
}
```

The engine loads every `.ice_localization` of `Content` by itself when the game starts — on
every platform, from loose files, the game's paks (also with Protect Content), the APK and
the web build — and at every Play in the editor, so Play and the built game always have the
same texts and no script has to load a table. A project can split its texts over several
tables: they are read in the order of their paths, their languages add up, and the first
table keeps a key that two of them have. The game looks up keys (with `{}`-style format
arguments and automatic RTL handling for Arabic/Hebrew), and widgets can bind text and
tooltips directly to a localization key. The game starts in the first language of the first
table unless a script picks another: `SetGameLanguage` for a chosen one, `UseSystemLanguage`
for the player's own system language when the tables have it. `LoadLocalization` adds a table
from outside `Content` — a mod's — on top of them (Lua API, Localization).

Plural forms are ordinary keys named `key#form` — `coins#one`, `coins#few`, `coins#many`,
`coins#other` — so the Localization Creator edits them like any other key, and `LocalizePlural`
picks the form a number needs in the current language
([Lua API → Plural forms](LuaAPI-EN-DOC.md#plural-forms)).

**The Localization Creator** manages the language list and the key/translation grid:

* Opened with no asset, it offers **Scan Content Folder** — which finds every `.ice_localization`
  in the project and lets you open one from the list — and **Create New Localization Asset**, which makes a
  fresh table in `Content/`.
* **+ Add** appends a language code (`en`, `ru`, `de`, …) as a new column;
  **+ Add Key** adds a row. Deleting works on the selected key or language.
* A **filter** box narrows the key list, which matters once a real game reaches hundreds of
  strings.
* Selecting a key shows its translation for every language side by side, so gaps are
  obvious.

> This is the **game's** localization. The editor's own interface language is a
> Preferences setting — see [Editor](Editor-EN-DOC.md).

### 4.19 Level (`.icemap`)

**Editor:** main Viewport / Level Outliner

A **level** (`.icemap`) is a scene: the entities, their components, and world settings.
It is the one asset you edit in the **main Viewport** rather than a dedicated panel —
double-clicking it loads the level. Levels reference the assets above (sprites,
tilemaps, materials, classes, widgets, etc.).

> Editing levels, entities and components is the domain of the editor and scripting
> docs; this document focuses on the assets a level consumes.

### 4.20 Script (`.lua`) & Text (`.txt`)

* **`.lua`** — a standalone Lua script (badge `LU`), creatable via **Other ▸ Create Lua
  Script**. New scripts start as a module skeleton (`local M = {} … return M`) so they can be
  pulled into class, level and widget scripts with `require`. Double-clicking one opens the
  **Lua Script Editor** — the same Lua code editor the Class Editor uses, on its own and
  nothing else: syntax highlighting, **Save** (`Ctrl+S`), **Compile** with an inline
  `OK`/`Error` badge (the failing line is marked and the message shown as a tooltip), a
  cursor read-out, and the shared Lua helpers — undo/redo, search & replace, go-to-line,
  the function navigator, snippet templates, autocomplete and optional auto-compile.
  Scripts move, rename and delete like any other asset (references inside them are fixed up
  and a redirector is left behind), they are syntax-checked by **Compile Scripts**
  (`Ctrl+R`), and they can be stepped through in the **Lua Script Debugger**. A game built
  with **Protect Content** ships every `.lua` of `Content/` as bytecode inside its encrypted
  pak; `require` loads it the same way, and errors still name the file and the line
  ([Profiling & Building → Protect Content](Profiling-And-Building-EN-DOC.md#protect-content)).
  The **Lua language and engine API are documented separately** in
  [LuaAPI-EN-DOC.md](LuaAPI-EN-DOC.md).
* **`.txt`** — a plain text note (badge `NT`), creatable via **Other ▸ Text Note**.
  Double-clicking one opens the **Text Note editor**: a syntax-neutral code editor with a
  *File ▸ Save* (`Ctrl+S`) and an *Edit* menu (undo/redo, copy/cut/paste, select all).
  Useful for design notes, TODO lists and small data files; a script reads one with
  [`Content.ReadText`](LuaAPI-EN-DOC.md#content--reading-the-games-own-files).

### 4.21 Decal (`.ice_decal`)

**Editor:** Decal Editor

A **decal** is a mark the game leaves on a surface at runtime: a bullet hole, a blood
splatter, a scorch mark, a footprint, a crack. One `.ice_decal` asset describes how that
mark looks and behaves, and the engine's decal system takes care of everything else —
random variation, lifetime, fade in / fade out, sorting, culling, pooling and budget.

Create one from **Materials ▸ Create Decal**, or right-click a texture and pick
**Create Decal** to get an asset already pointing at it. Double-clicking opens the
**Decal Editor**: a live preview on the left, the settings on the right.

**Texture Variants** — the list of images the decal can use. Each row has a texture, a
**weight** (relative chance of being picked) and an optional **source rect** for pulling a
sub-image out of an atlas. A random variant is chosen on every spawn, which is what keeps
ten bullet holes on the same wall from looking identical. Leave a single variant for a
mark that always looks the same.

**Material** — an optional material whose **Domain** is **Decal** (or a material instance
of one). When set, it replaces the plain textured draw and the decal texture becomes the
material's entity texture, so the whole node graph works: texture samples, scalar / vector
/ texture parameters, material functions and parameter collections. The **Decal Data** node
additionally exposes the live state of the decal — fade, age, normalized age, lifetime and a
stable per-decal random value.

**Appearance** — size (zero takes it from the texture), size variance and whether that
variance keeps the aspect ratio, pivot, tint, tint variance, shading mode (Lit / Unlit),
blend mode and the alpha clip threshold used by Masked blending. The **pivot** is the
anchor inside the decal in normalized image coordinates — `0,0` is the bottom-left corner
of the image and `1,1` the top-right, the same convention the Sprite Editor uses. The decal
is positioned and rotated around that anchor, which is why raising the pivot moves the
image the other way in the preview.

**Rotation** — Fixed, Random (between a min and a max), Align To Normal, or Align To Normal
with a random 180° flip. Random horizontal and vertical mirroring can be enabled on top.
Positive angles turn clockwise, matching the rest of the editor. The normal-aligned modes
need a surface normal, so for hand-placed instances they fall back to the base angle.

**Lifetime** — how long a decal lives (zero = forever), how long it takes to fade in and
fade out, and **Max Instances**: a per-asset cap that starts fading the oldest decal of this
kind once it is exceeded.

**Placement** — the Z offset that lifts the decal in front of its surface, the sort order
among decals on the same Z (hand-placed and script-spawned decals are sorted together, so the
order is predictable no matter where a decal came from; a translucent or additive decal takes
its place among the other translucent draws of the scene by Z, see
[Graphics → The scene-drawing chain](Graphics-EN-DOC.md#33-the-scene-drawing-chain)), an offset along the hit normal, **Follow Receiver** (attach to the entity that
was hit so the decal moves with it) and **Clip To Receiver** (cut the decal to the bounds of
the surface it was placed on, so blood never hangs off the edge of a character).

Decals are spawned from script with the `Decal.*` API, and can also be **placed by hand**
with the **Decal** component in the Class Editor. See
[Lua API → Decal](LuaAPI-EN-DOC.md#62-decal--bullet-holes-blood-splatter-scorch-marks) for the scripting side.

---

## 5. Importers

Beyond plain copy-with-sidecar, two specialized importers turn external formats into
native assets automatically.

### 5.1 Aseprite importer

Drop an **Aseprite JSON export** (the `.json` produced by Aseprite's *Export Sprite
Sheet* with JSON data, in either the *Hash* or the *Array* layout) onto the browser or pick it
with **+ Import**, or use **Import Aseprite Spritesheet** on an Aseprite `.json` already in the
project. The importer:

* Detects whether the JSON is an Aseprite file and **finds the matching PNG**
  automatically — the image named in the JSON, or else a `.png` with the JSON's own name, in
  the JSON's folder; if the PNG is missing it says so in the Console instead of producing
  half an import.
* **Copies the sheet in** as `T_<name>.png` with a default `.ice_texture` sidecar. A sheet that
  already sits next to the JSON inside the project is used where it is, and an existing
  texture of the same name is never overwritten — so after changing the art in Aseprite,
  replace the texture yourself and re-import to refresh the sprites and flipbooks.
* Slices the sheet into **sprites** named `SP_<name>_0`, `SP_<name>_1`, … using the frame
  rectangles, with a centered pivot and the default sprite settings.
* Reconstructs looping **flipbooks** from Aseprite **frame tags**: one `FB_<name>_<tag>` per
  tag (or a single `FB_<name>` when the file has no tags), with per-frame durations taken
  from the JSON and the default FPS derived from the real total duration. A tag's
  **direction** is honored — `reverse` flips the frame order and `pingpong` appends the
  return leg; any other direction plays forward. A tag whose frame range is invalid is
  skipped with a Console error.

Re-importing overwrites the generated sprites and flipbooks of the same name. This is the
fastest path from Aseprite to in-engine animated sprites: draw, export with JSON data, drop
the JSON into the browser, done.

### 5.2 GIF importer

Importing a **`.gif`** (drag & drop or **+ Import**) decodes every frame and produces a
complete, ready-to-use set — the `.gif` itself is not copied into the project:

* All frames are packed into a **single spritesheet texture** `T_<name>.png` (a near-square
  grid) with a default `.ice_texture` sidecar. If that name is taken, the sheet gets a numbered
  name (`T_<name>_1.png`, …) instead of overwriting the existing texture.
* One **sprite** per frame, `SP_<name>_0`, `SP_<name>_1`, …, pointing at its cell in that
  sheet (centered pivot, default sprite settings).
* One looping **flipbook** `FB_<name>` whose per-frame durations come from the GIF's own
  frame delays (a frame without a delay lasts 100 ms).

Great for quickly bringing in animated pixel art or reference loops.

---

## 6. Asset cooking — overview

During development you work with **loose, uncompressed** assets for fast iteration. For
a shipping build, the optional **cooker** converts raw media into compressed,
runtime-friendly forms — typically shrinking build size dramatically while the runtime
loaders stay unchanged.

What cooking can do (summary):

| Media | Cooked forms |
| ----- | ------------ |
| **Textures** | WebP (lossy/lossless) or KTX2 (GPU-compressed: UASTC high-quality / ETC1S small). Driven by each texture's sidecar (sRGB, max size, compression…). Lossy results are verified and downgraded to lossless when they would visibly alter the art. |
| **Audio** | Ogg Vorbis or Opus at a chosen bitrate. |
| **Video** | VP9 at a chosen quality (CRF), with optional resolution/FPS caps and audio handling. |
| **Fonts** | Subset to declared glyph ranges (or auto-subset to used glyphs). |
| **JSON / sidecars** | Minify. |

The sidecars you author in this document are the **inputs** to cooking. The full cook
settings, per-platform restrictions, the IcePak archive format, packing/splitting, build
manifests and installers are documented in
[Profiling & Building Games](Profiling-And-Building-EN-DOC.md).

---

## 7. Quick reference tables

### 7.1 Extensions, types & editors

| Extension | Type | Badge | Editor |
| --------- | ---- | ----- | ------ |
| `.icemap` | Level | `LV` | Viewport |
| `.ice_class` | Class | `CL` | Class Editor |
| `.ice_view` | View / Post-Process Volume | `VW` | View Editor |
| `.ice_cinema` | Cinema | `CN` | Cinema Editor |
| `.ice_ai` | AI / Behavior Tree | `AI` | AI Editor |
| `.ice_sprite` | Sprite | `SP` | Sprite Editor |
| `.ice_flipbook` | Flipbook | `FB` | Flipbook Editor |
| `.ice_animation` | Animation / State Machine | `AN` | Animation Editor |
| `.ice_skeleton` | Skeleton | `SK` | Skeleton Editor |
| `.ice_ts` | Tileset | `TS` | Tileset Editor |
| `.ice_tm` | Tilemap | `TM` | Tilemap Editor |
| `.ice_material` | Material | `MA` | Material Editor |
| `.ice_matinst` | Material Instance | `MI` | Material Instance Editor |
| `.ice_matfunc` | Material Function | `MF` | Material Function Editor |
| `.ice_mpc` | Material Parameter Collection | `MC` | MPC Editor |
| `.ice_decal` | Decal | `DC` | Decal Editor |
| `.ice_fx` | FX / Particle System | `FX` | FX Editor |
| `.ice_widget` | Widget / UI | `WI` | Widget Editor |
| `.ice_localization` | Localization | `LC` | Localization Creator |
| `.png` `.jpg` `.jpeg` | Texture | `TX` | Texture Settings |
| `.wav` `.mp3` `.ogg` `.flac` | Audio | `AU` | Sound Settings |
| `.mp4` `.avi` `.mkv` `.mov` `.webm` | Video | `VD` | Video Player |
| `.ttf` `.otf` | Font | `FT` | Font Editor |
| `.lua` | Script | `LU` | Lua Script Editor |
| `.txt` | Text note | `NT` | Text Note editor |

Assets registered by **plugins** appear here too, with the badge, color and name the
plugin declares; double-clicking one calls the plugin's own open handler.

### 7.2 Source file → sidecar map

| Source | Sidecar (hidden) | Settings type |
| ------ | ---------------- | ------------- |
| `.png` / `.jpg` / `.jpeg` | `.ice_texture` | Texture import settings |
| `.wav` / `.mp3` / `.ogg` / `.flac` | `.ice_sound` | Sound definition |
| `.ttf` / `.otf` | `.ice_font` | Font settings |
| `.mp4` / `.avi` / `.mkv` / `.mov` / `.webm` | `.ice_video` | Video metadata and presentation settings |
| (moved/renamed asset) | `.ice_redirect` in `Saved/Redirectors/` | Path redirector |

### 7.3 Auto-prefixes on import

| Media | Prefix | Example |
| ----- | ------ | ------- |
| Texture | `T_` | `hero.png` → `T_hero.png` |
| Audio | `S_` | `jump.wav` → `S_jump.wav` |
| Font | `F_` | `title.ttf` → `F_title.ttf` |
| Video | `V_` | `intro.mp4` → `V_intro.mp4` |

A file that already starts with the right prefix is left alone. Videos get `V_` only through
**+ Import** (one dragged in from the OS keeps its name), and files copied straight into
`Content/` outside the editor get no prefix at all ([2.5](#25-external-changes--auto-refresh)).
The GIF and Aseprite importers name their output as described in [section 5](#5-importers).

### 7.4 Default names for new assets

Assets created from the **empty-space menu** ([3.7](#37-creating-assets)) get these names,
with a number appended if the name is taken (`SP_NewSprite1`, `SP_NewSprite2`, …):

| Asset | Default name | Asset | Default name |
| ----- | ------------ | ----- | ------------ |
| Folder | `NewFolder` | Material | `M_NewMaterial` |
| Class | `CL_NewActor` | Material Instance | `MI_NewInstance` |
| Cinema | `CN_NewCinema` | Material Function | `MF_NewFunction` |
| AI | `AI_NewBrain` | Material Collection | `MPC_NewCollection` |
| Sprite | `SP_NewSprite` | Widget | `WI_NewWidget` |
| Tileset | `TS_NewTileset` | Localization | `LC_GameLocalization` |
| Tilemap | `TM_NewTilemap` | Text Note | `NT_NewNote` |
| Flipbook | `FB_NewFlipbook` | View | `VW_NewView` |
| Animation | `AN_NewAnimation` | Skeleton | `SK_NewSkeleton` |
| FX | `FX_NewFX` | Lua Script | `LU_NewScript` |
| Decal | `DC_NewDecal` | | |

Assets created **from another asset** ([3.8](#38-the-item-context-menu)) derive their name
from the source. Those made from a texture keep the texture's full name; the others drop the
source's own prefix first:

| Action | Result |
| ------ | ------ |
| **Create Sprite (.ice_sprite)** on `T_Hero.png` | `SP_T_Hero.ice_sprite` |
| **Create Tileset (.ice_ts)** on `T_Cave.png` | `TS_T_Cave.ice_ts` |
| **Create Tilemap (.ice_tm)** on `TS_Cave.ice_ts` | `TM_Cave.ice_tm` |
| **Create Material Instance (.ice_matinst)** on `M_Char.ice_material` | `MI_Char.ice_matinst` |
| **Create Decal (.ice_decal)** on `T_Hole.png` | `DC_T_Hole.ice_decal` |
| **Create Child Class** on `CL_Enemy.ice_class` | `CL_Enemy_Child.ice_class` |
| **Create Child Widget** on `WG_Menu.ice_widget` | `WG_Menu_Child.ice_widget` (child widgets use the `WG_` prefix, and only an existing `WG_` is stripped) |
| **Create Flipbook from Sprite(s)** (first is `SP_Run_0`) | `FB_Run_0.ice_flipbook` |
| **Spritesheet Slicer** with base name `Hero` | `SP_Hero_0…`, plus `FB_Hero.ice_flipbook` |

---

## 8. FAQ & troubleshooting

**Why don't I see `.ice_texture` / `.ice_sound` files in the browser?**
They're **sidecars** and are hidden by design. Select the source file (e.g. the `.png`)
and open its settings panel. The sidecar moves/renames/deletes with the source
automatically.

**I moved an asset and a reference still works — how?**
Either the reference was rewritten to the new path, or a **redirector** now resolves the
old path. Use **Asset References** to inspect dependencies, and **Fix Up
Redirectors** periodically to tidy up.

**Where are redirectors stored?**
In **`Saved/Redirectors/`**, outside `Content/` — they are project metadata, not content.
That folder is safe to delete if you are certain no asset still points at an old path;
otherwise use **Fix Up Redirectors**, which rewrites the stragglers first. Redirectors
whose target no longer exists are pruned automatically.

**Why does the search show files from other folders?**
Because search is **recursive** — from the root it covers the whole project, from a
sub-folder it covers that subtree. Results outside the current folder are shown with their
relative path. The same applies to the type filters. Clear the search box (the **X**) or
the filters (the **All** button) to get the plain folder listing back.

**I deleted a class and other classes disappeared too.**
Classes that **inherit** from the deleted class are deleted with it — a child class cannot
exist without its parent. This happens after you confirm, so the dialog does not list them;
`Ctrl+Z` (with the browser focused) restores the whole batch.

**How do I copy assets into another project?**
Select them, right-click, **Migrate To...** ([3.16](#316-migrating-assets-to-another-project)).
It brings the dependencies along and preserves the folder layout, which plain file copying
does not.

**Can I have two assets open at once?**
Yes — each asset gets its own editor panel, and you can dock or tab them freely. Opening an
asset that is already open focuses the existing panel instead of duplicating it.

**Can I edit asset JSON by hand?**
Yes — engine assets are plain JSON — but the editors are safer (they keep IDs,
references and caches consistent). Hand-editing is mainly useful for understanding diffs.

**What's the difference between a Material, a Material Instance, and an MPC?**
A **Material** is the shader node graph. A **Material Instance** overrides a material's
exposed parameters cheaply. An **MPC** is a *global* parameter set that many materials
read at once.

**What's the difference between a Flipbook and an Animation asset?**
A **Flipbook** is a fixed frame sequence. An **Animation** asset is a *state machine*
that chooses which flipbook to play based on parameters and transitions.

**Class vs Level?**
A **Class** is a reusable game object (instantiate many in many levels). A **Level**
(`.icemap`) is a concrete scene that contains instances.

**How do I make my game smaller?**
Enable **Cook Assets** (and optionally **Pack Content**) at build time — see
[Profiling & Building Games](Profiling-And-Building-EN-DOC.md). Author texture max-size
and font glyph ranges in the sidecars to give the cooker good inputs.

---

<sub>© IceBoxCrew Studio. All rights reserved. See [`LICENSE.txt`](../../LICENSE.txt) for full terms.</sub>
