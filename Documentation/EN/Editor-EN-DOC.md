# 🛠️ IceBoxEngine — Editor & Interface

## Full documentation in English

### Actual for R-1.0.4 Version

> **IceBoxEngine** ships as a single editor application: a dockable, multi-panel
> workspace built on Dear ImGui where you build levels, place and edit entities,
> tune the world, run your game in-place, and ship it.
>
> This document is the complete reference for the **editor interface** itself —
> every menu and sub-menu, the toolbar, the **Viewport**, the **Level Outliner**,
> the **Properties** panel, **World Settings**, the **Console**, the **Preferences**
> window, the **Network Manager**, **Remote Preview**, and the **Help** panels
> (Hot-Keys, Documentation, About). It also covers level files, the editor dialogs,
> the editor's own config files, and the full keyboard/mouse reference.
>
> A few areas have their own dedicated documents and are **only linked** from here,
> not re-explained:
> * The **Content Browser** and every asset type/editor →
>   [Assets & Content Browser](Assets-EN-DOC.md).
> * The **Statistics** panel, **Profiler (Tracy)**, **Build Game…** and **DLC
>   Packager** → [Profiling & Building Games](Profiling-And-Building-EN-DOC.md).
> * **Run Python Script** and the editor Python API →
>   [Python API](PythonAPI-EN-DOC.md).
> * The **Lua Script Debugger** and gameplay scripting →
>   [Lua API](LuaAPI-EN-DOC.md).
> * **Plugins & Mods** → [Plugins & Mods](Plugins-And-Mods-EN-DOC.md).
>
> Rendering, lighting, shadows and physics are covered in the companion
> [Graphics, Rendering & Physics](Graphics-EN-DOC.md) document.

---

## 📑 Table of Contents

1. [Introduction](#1-introduction)
2. [The editor at a glance](#2-the-editor-at-a-glance)
   - 2.1 [Window regions](#21-window-regions)
   - 2.2 [Docking & layout](#22-docking--layout)
   - 2.3 [Panel persistence](#23-panel-persistence)
   - 2.4 [Live content watching](#24-live-content-watching)
   - 2.5 [Language, fonts & RTL layout](#25-language-fonts--rtl-layout)
   - 2.6 [Text fields & the right-click menu](#26-text-fields--the-right-click-menu)
3. [The main menu bar](#3-the-main-menu-bar)
   - 3.1 [File](#31-file)
   - 3.2 [Edit](#32-edit)
   - 3.3 [Window](#33-window)
   - 3.4 [Tools](#34-tools)
   - 3.5 [Help](#35-help)
4. [The toolbar](#4-the-toolbar)
   - 4.1 [Gizmo mode (Q / E / R)](#41-gizmo-mode-q--e--r)
   - 4.2 [Editor audio monitor](#42-editor-audio-monitor)
   - 4.3 [Grid toggle](#43-grid-toggle)
   - 4.4 [Screenshot](#44-screenshot)
   - 4.5 [Play, Pause & Eject](#45-play-pause--eject)
   - 4.6 [Remote Preview button](#46-remote-preview-button)
   - 4.7 [Project name & version](#47-project-name--version)
5. [The Viewport](#5-the-viewport)
   - 5.1 [Camera navigation](#51-camera-navigation)
   - 5.2 [Selecting entities](#52-selecting-entities)
   - 5.3 [Transform gizmos & snapping](#53-transform-gizmos--snapping)
   - 5.4 [The viewport context menu](#54-the-viewport-context-menu)
   - 5.5 [Dragging assets into the scene](#55-dragging-assets-into-the-scene)
   - 5.6 [Play mode in the viewport](#56-play-mode-in-the-viewport)
   - 5.7 [On-screen debug text](#57-on-screen-debug-text)
   - 5.8 [Debug overlays in the viewport](#58-debug-overlays-in-the-viewport)
6. [The Level Outliner](#6-the-level-outliner)
7. [The Properties panel](#7-the-properties-panel)
   - 7.1 [Entity header & class overrides](#71-entity-header--class-overrides)
   - 7.2 [Components](#72-components)
   - 7.3 [Multi-selection editing](#73-multi-selection-editing)
   - 7.4 [World-asset properties](#74-world-asset-properties)
   - 7.5 [Per-instance script overrides](#75-per-instance-script-overrides)
   - 7.6 [Instance variables](#76-instance-variables)
8. [World Settings](#8-world-settings)
9. [The Console](#9-the-console)
   - 9.1 [Menu bar](#91-menu-bar)
   - 9.2 [Toolbar & filters](#92-toolbar--filters)
   - 9.3 [The log list](#93-the-log-list)
   - 9.4 [The input bar & commands](#94-the-input-bar--commands)
   - 9.5 [Where console output comes from](#95-where-console-output-comes-from)
10. [Preferences](#10-preferences)
    - 10.1 [Engine](#101-engine)
    - 10.2 [Physics](#102-physics)
    - 10.3 [Collision](#103-collision)
    - 10.4 [Editor](#104-editor)
    - 10.5 [Rendering](#105-rendering)
    - 10.6 [Optimization](#106-optimization)
    - 10.7 [Audio](#107-audio)
    - 10.8 [Accessibility](#108-accessibility)
    - 10.9 [Network](#109-network)
    - 10.10 [Plugins](#1010-plugins)
11. [Network Manager (ENet)](#11-network-manager-enet)
12. [Remote Preview](#12-remote-preview)
13. [The Help panels](#13-the-help-panels)
    - 13.1 [Hot-Keys](#131-hot-keys)
    - 13.2 [Documentation](#132-documentation)
    - 13.3 [About](#133-about)
14. [Levels, dialogs & scripts](#14-levels-dialogs--scripts)
15. [Keyboard & mouse reference](#15-keyboard--mouse-reference)
16. [FAQ & troubleshooting](#16-faq--troubleshooting)

---

## 1. Introduction

The editor (`IceBoxEngine`, normally opened through the launcher) is the program you
use to make a game. It is a **single window** divided into dockable panels, with a menu bar and a toolbar across the
top. Everything you do — building a level, editing an entity, tuning physics,
testing gameplay — happens inside this window.

The workflow centres on one concept: a **level** (a `.icemap` file) is the scene
you are editing. You populate it with **entities** (objects made of components),
organize them in the **Level Outliner**, edit them in the **Properties** panel,
preview the result in the **Viewport**, and press **PLAY** to run the level
exactly as the shipped game will. Assets the level consumes — sprites, tilemaps,
materials, classes, widgets — come from the **Content Browser**.

While a project opens, the editor shows a start-up splash with a progress bar and its
loading stages, and ignores input until the workspace is ready — see
[Getting Started → Opening a project](Getting-Started-EN-DOC.md#37-opening-a-project-the-hand-off-to-the-editor).
When you are done, **File → Exit** closes the project and brings the launcher back
([3.1](#31-file)).

> The editor's own language and theme are configurable (see
> [Preferences → Editor](#104-editor)); this document uses the default English
> labels. Every label shown here is localized into all supported editor
> languages.

---

## 2. The editor at a glance

### 2.1 Window regions

A fresh editor window has five regions:

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ File Edit Window Tools Help │ Q E R │ 🔊 100% ▦ │ Screenshot Pause PLAY Eject │  ← Menu bar + toolbar
│                             │ Remote Preview │ MyNewGame       Release 1.0.4 │
├───────────────────────────────────────────────────┬──────────────────────────┤
│                                                   │  Level Outliner          │
│                                                   │  World Settings          │  ← Right dock
│                  Viewport                         │  Properties              │     (tabbed)
│             (the level you edit)                  │                          │
│                                                   │                          │
├───────────────────────────────────────┬───────────┴──────────────────────────┤
│  Content Browser │ Console            │              Statistics              │  ← Bottom dock
└───────────────────────────────────────┴──────────────────────────────────────┘
```

| Region | What it is |
| ------ | ---------- |
| **Menu bar** | `File`, `Edit`, `Window`, `Tools`, `Help` — see [Section 3](#3-the-main-menu-bar). |
| **Toolbar** | Gizmo buttons, editor audio monitor, grid toggle, the **Screenshot / Pause / PLAY / Eject** cluster, the **Remote Preview** button, any plugin buttons, the project name, and the version — see [Section 4](#4-the-toolbar). |
| **Viewport** | The central scene view where you edit the level — see [Section 5](#5-the-viewport). |
| **Right dock** | The **Level Outliner**, **World Settings** and **Properties** panels (tabbed by default). |
| **Bottom dock** | The **Content Browser** and **Console** (tabbed), plus the **Statistics** panel. |

The menu bar and the toolbar are one single ImGui main menu bar: the menus sit on
the left, then the gizmo/audio/grid controls, the Play cluster is centred, and the
project name and version are pushed to the right edge.

The **Content Browser** and **Statistics** panels are documented separately
([Assets](Assets-EN-DOC.md) and
[Profiling & Building](Profiling-And-Building-EN-DOC.md) respectively).

### 2.2 Docking & layout

The whole interface is a **dock space**. Every panel is a window you can:

* **Drag by its tab** to re-dock it anywhere (split a region, stack it as a tab,
  or float it free of the main window).
* **Resize** by dragging the splitter between docked regions.
* **Close** with its `X`, and re-open from the [Window](#33-window) menu.

The **default layout** is created automatically the first time you run the editor
(when no `imgui.ini` exists):

* **Viewport** fills the centre.
* **Level Outliner**, **World Settings** and **Properties** are docked on the
  **right** as tabs (25 % of the width, or 32 % when the window is narrower than about
  1100 logical pixels).
* **Content Browser** and **Console** are docked at the **bottom** as tabs
  (30 % of the height).
* **Statistics** is docked at the **bottom-right**.

A window that is very narrow (under about 700 logical pixels) or taller than it is wide
gets a **stacked** layout instead: the Viewport on top, Level Outliner / World Settings /
Properties as tabs below it, and Content Browser / Console / Statistics as tabs at the
bottom. This is the layout a phone in portrait gets (see
[The editor on Android](#the-editor-on-android)).

Every asset editor (Sprite Editor, Class Editor, Material Editor, …) opens as a
free-floating window that you can dock anywhere. Opening the same asset twice does
not create a second window — the existing one is focused instead.

Inside a panel, the regions of an editor — for example the folder tree, filters and
thumbnails of the Content Browser, the settings, graph and inspector of the Material
Editor, or the rows and columns of the Lua Script Debugger — are separated by dividers of
their own. Drag one to resize the regions on either side of it and double-click it to
reset it; the positions are remembered per editor type and stored in `imgui.ini` (see
[Assets → Common editor behavior](Assets-EN-DOC.md#common-editor-behavior)).

### 2.3 Panel persistence

Several files remember your workspace and your settings between sessions. All of them
live in the **project folder** (the editor works with the project folder as its working
folder), so every project keeps its own layout, panels and settings:

| File | Remembers |
| ---- | --------- |
| `imgui.ini` | The dock layout — panel positions, sizes, which are tabbed, and which float — plus the positions of the dividers inside the editors. Delete it to reset to the default layout. The editor writes it while **Layout AutoSave** is on ([Preferences → Editor](#104-editor)). |
| `Config/Editor.json` | Which panels are open, the list of open asset editors, the console preferences (auto-scroll, timestamps, word wrap, regex, collapse repeats, level mask, buffer limit), the gizmo mode, grid visibility, the per-level debug overlay flags, the editor audio monitor volume/mute and the editor's audio output device, **Update All Assets on Play**, **Auto-Compile on Play**, and every Build Game / DLC Packager field. |
| `Config/Engine.json` | Everything on the [Preferences](#10-preferences) tabs except collision groups and the start level — window, rendering, optimization, audio, accessibility and network defaults. Shipped games read the same file. |
| `Config/CollisionGroups.json` | The collision group names and the collision matrix ([Preferences → Collision](#103-collision)). |
| `Config/ContentKey.json` | The content key of a game built with **Protect Content**. The editor writes it once, when the option is first ticked, and never ships it with the game; keep it with the project in git and back it up ([Profiling & Building → Protect Content](Profiling-And-Building-EN-DOC.md#protect-content)). |
| `<Project>.iceproject` | The project manifest. `StartScene` is the project's start level — the level game builds start on and the editor opens with the project. By default the editor keeps it on the level you have open; with `UseCurrentLevelAsStartScene` off it holds the level picked in [Preferences → Engine → Start Level](#101-engine). The editor also refreshes `EngineVersion` when you open the project. |

`Config/Editor.json` is written **automatically every 5 seconds** and again on
exit, so panel state and build settings survive even an unclean shutdown. Toggling
the gizmo mode, the grid, or the editor audio monitor saves it immediately.

Open **asset editors** (Sprite Editor, Material Editor, etc.) are also restored:
when you reopen the editor, the asset panels you had open are reopened to the same
assets.

### 2.4 Live content watching

While it runs, the editor watches the whole `Content/` folder. Files you add, change or
delete with other tools show up without a restart: new images, sounds, fonts and videos
get their sidecar automatically, assets are reloaded (outside Play mode, the class
instances in the open level too), the Content Browser shows the change within about a
second and a half, and a small floating **File Changes** window lists what changed
(outside Play mode). Exactly what is watched and how it behaves is described in
[Assets → External changes & auto-refresh](Assets-EN-DOC.md#25-external-changes--auto-refresh).

During Play, a changed class (`.ice_class`) hot-reloads the scripts of its instances when
[Auto-Compile on Play](#32-edit) is on — see that entry for the exact behaviour.

### 2.5 Language, fonts & RTL layout

The editor UI language is chosen in [Preferences → Editor](#104-editor) and covers
**15 languages**: English, Russian, Ukrainian, Chinese, Arabic, Hindi, Spanish,
Portuguese, Japanese, French, German, Italian, Polish, Hebrew and Korean.

* The editor font is built from `Config/Fonts` as one merged font: the font chosen
  in Preferences first, then the Noto fonts as fallbacks — **Noto Sans** (Latin with
  the extended letters of Polish and the other European alphabets, Greek,
  **Cyrillic**), **Hebrew**, **Arabic**, **Devanagari**, **Simplified Chinese**,
  **Japanese** and **Korean**. When the editor runs in Japanese or Korean, that
  language's font comes before the other CJK fonts, so shared Han characters take
  its shapes. Glyphs are rendered the first time they are drawn, so every
  character these fonts contain shows up — in any UI language, in asset and file
  names, log lines and the text you type — and text stays sharp at every font
  size and UI scale on every renderer.
* For a right-to-left language (Arabic, Hebrew) the editor mirrors its own layout:
  window titles, button and selectable text align right, and the window
  collapse/menu button moves to the right side.
* With the accessibility **Dyslexia-Friendly Font** active, the editor rebuilds its
  UI font with your dyslexia font as the primary and the normal editor font merged
  in as a glyph fallback (see [Preferences → Accessibility](#108-accessibility)).
* Panels fade in and out over a fraction of a second when they open and close;
  this is purely cosmetic and needs no configuration.

Font file, size and colour, plus the UI scale (1×–4×, or `0.40×`–`2.00×` on Android), are also on the
[Editor](#104-editor) tab. Changing the font or the language rebuilds the font
atlas.

### 2.6 Text fields & the right-click menu

Right-clicking any text field opens a menu with the usual editing commands. It works in every
field of every panel, dialog and editor — names, paths, search boxes, multi-line text, password
fields, number boxes, and a drag or slider field while you are typing a value into it — and in
every code editor: the **Level Script**, the **Lua Script Editor**, the code editors of the
**Class Editor** and the **Widget Editor**, the per-instance Lua override in **Properties**, the
**Python Console**, text notes and the source view of the **Lua Script Debugger**. Text fields
drawn by plugins get it too.

| Item | Shortcut | Available when |
| ---- | -------- | -------------- |
| **Undo** | `Ctrl+Z` | the field has an edit to undo |
| **Redo** | `Ctrl+Y` | an undone edit can be applied again |
| **Cut** | `Ctrl+X` | text is selected and the field can be edited |
| **Copy** | `Ctrl+C` | text is selected |
| **Paste** | `Ctrl+V` | the clipboard holds text and the field can be edited |
| **Delete** | `Delete` | text is selected and the field can be edited |
| **Select All** | `Ctrl+A` | the field is not empty |

* Commands that do not apply are greyed out: a read-only field offers only **Copy** and
  **Select All**, and a password field never offers **Cut** or **Copy**.
* Every item does exactly what its shortcut does, with the same rules: a numeric field drops the
  letters from pasted text, a single-line field turns pasted line breaks into spaces, a field
  with a length limit takes only what fits, and each change is one more step for **Undo**.
* Right-clicking the field you are typing in keeps its caret and selection — select a part of
  the text, then right-click it to copy or cut just that part. Right-clicking a field you are not
  editing first activates it the way a left click does: the caret lands where you clicked, and a
  numeric field selects its whole value. In a code editor the caret and the selection stay where
  they are, and the editor takes the keyboard focus if it did not have it.
* While the menu is open the field stays active: the selection stays highlighted, and a value
  you are editing in place — an inline rename, for example — is neither confirmed nor cancelled
  by opening the menu.
* Click an item to run it: the menu closes and the command goes to the field. Both the left and
  the right mouse button work. An item runs when you let go of the button over it, so you can
  press, slide to another item and let go there. If you let go anywhere else — over a greyed-out
  item, on a separator or outside the menu — nothing runs and the menu stays open.
* `↑` / `↓` (and `Home` / `End`) move the highlight, `Enter` runs the highlighted item, and `Esc`
  closes the menu without touching the text or the dialog around it. Typing, or a shortcut such
  as `Ctrl+V`, closes the menu and goes to the field as usual; a click or a wheel scroll outside
  the menu closes it and then works as it normally would.
* Where an element has its own right-click menu — a colour picker, a node in a graph editor — that
  menu opens instead.
* On macOS text fields use `Cmd` for these shortcuts and the menu lists them that way; the code
  editors keep `Ctrl`.

The launcher's text fields — including the license key box — have the same menu (see
[Getting Started](Getting-Started-EN-DOC.md#31-the-window-at-a-glance)). On the Android editor
the touch menu with **Cut**, **Copy**, **Paste** and **Select All** takes its place — see
[The editor on Android](#the-editor-on-android).

---

## 3. The main menu bar

The menu bar runs across the very top of the window.

### 3.1 File

| Item | Shortcut | Action |
| ---- | -------- | ------ |
| **New Level** | — | Opens the **New Level** dialog: pick a destination folder, type a name, and the editor shows a live preview of the resulting `…/Name.icemap` path (with a warning if it already exists). **Create** makes and opens an empty level. If Play mode is running it is stopped first. |
| **Open Level** | — | Opens the **Open Level** dialog with an `.icemap` asset picker. **Open** loads the chosen level. If Play mode is running it is stopped first. |
| **Save Level** | `Ctrl+S` | Saves the current level (entities, Outliner folders, placed view/cinema volumes, World Settings, and the level script) to its `.icemap`. |
| **Level Script Editor** | — | Toggles the **Level Script** window — a Lua (or Visual Script) editor for the level's own `OnLevelStart` / `OnLevelUpdate(dt)` / `OnLevelEnd` callbacks. See [Section 14](#14-levels-dialogs--scripts). |
| **Update All Assets** | — | Saves the level and every dirty asset editor (including pending **Property Matrix** edits), refreshes all assets, **compiles all class scripts**, rebuilds the post-process volumes and reloads every class instance in the level. This is the manual "make everything current" button. |
| **Update All Assets on Play** | (toggle) | When **on** (default), pressing **PLAY** runs the same save-and-refresh pass first, so Play mode always reflects your latest edits. Turn it off for faster Play starts when you know nothing changed. |
| **Exit** | — | Closes the project and opens the launcher, so you can go straight on to another project. If the level has unsaved changes, the **Unsaved Changes** dialog appears first (Save / Don't Save / Cancel); **Cancel** keeps the editor open. Closing the editor any other way — the window's close button, `Alt+F4`, `Cmd+Q` on macOS — quits it without opening the launcher. Details in [Getting Started → Back to the launcher](Getting-Started-EN-DOC.md#37-opening-a-project-the-hand-off-to-the-editor). |

A separator sits between **Save Level** and **Level Script Editor**.

### 3.2 Edit

| Item | Shortcut | Action |
| ---- | -------- | ------ |
| **Undo** | `Ctrl+Z` | Reverts the last change. Which stack is used depends on focus — see the note below. |
| **Redo** | `Ctrl+Y` (or `Ctrl+Shift+Z`) | Re-applies the last undone change. |
| **Compile All Scripts** | `Ctrl+R` | Compiles all class scripts and reports the error count. Disabled while Play mode is running. (`Ctrl+R` in the editor also refreshes assets afterwards — it runs the same pass as **Update All Assets**.) |
| **Auto-Compile on Play** | (toggle) | Two effects, both on by default: (1) during Play, when an `.ice_class` changes on disk — saved in the Class Editor or by another program — the scripts of its instances and of the instances of classes that inherit from it **hot-reload**: each starts anew with `OnConstruct` and `OnCreate`, while the entity keeps its components (changes to the class's components reach the level's instances when Play stops); (2) if **Update All Assets on Play** is off, entering Play mode compiles all class scripts first and warns in the Console if any failed. |
| **Preferences** | — | Opens the [Preferences](#10-preferences) window. |

> **Three independent undo stacks.** The editor does not share one history:
> * The **scene** stack (move/scale/rotate/create/delete entities, folder and
>   world-volume edits) — used when the viewport or the Outliner has focus.
> * The **Content Browser file** stack (create/rename/move/copy/delete) — used
>   while the Content Browser is focused. File operations that were performed as
>   one batch are undone as one batch.
> * A **per-panel** stack inside each asset editor (Sprite, Tilemap, Material,
>   Widget, …). While that panel is focused, `Ctrl+Z`/`Ctrl+Y` act on it and the
>   global stacks are left alone.
>
> Each stack keeps up to **50 states**. Drags coalesce into a single step, so
> dragging a gizmo across the viewport is one undo. Scene and file undo are
> disabled while Play mode is running, and both stacks are cleared when you create
> or open a level.
>
> On Android the editor toolbar carries **Undo** and **Redo** buttons that do exactly
> what the two shortcuts do, on whichever panel you were last working in — see
> [The editor on Android](#the-editor-on-android).

### 3.3 Window

Toggles the visibility of the core panels. Each item is a checkable entry that
shows or hides its panel:

| Item | Panel |
| ---- | ----- |
| **Level Outliner** | The scene hierarchy — [Section 6](#6-the-level-outliner). |
| **Properties** | The selected entity's components — [Section 7](#7-the-properties-panel). |
| **Content Browser** | Project content — see [Assets](Assets-EN-DOC.md). |
| **Stats** | The **Statistics** panel — performance counters and the debug overlay toggles, see [Profiling & Building](Profiling-And-Building-EN-DOC.md). |
| **World Settings** | Per-level overrides — [Section 8](#8-world-settings). |
| **Show Console** | Logs & command input — [Section 9](#9-the-console). |
| *(Plugin panels)* | Any panels registered by installed plugins appear below a separator at the bottom — see [Plugins & Mods](Plugins-And-Mods-EN-DOC.md). |

Separators group the list as: the four main panels, then **World Settings**, then
**Show Console**, then plugin panels.

### 3.4 Tools

| Item | Documented in | Notes |
| ---- | ------------- | ----- |
| **Run Python Script** | [Python API](PythonAPI-EN-DOC.md) | Opens the **Python Console** panel — a script editor plus a command line for editor automation. **Not shown on Android** — that build carries no CPython. |
| **Network Manager (ENet)** | *This document, [Section 11](#11-network-manager-enet)* | Live multiplayer test client/host, chat, voice, rollback diagnostics and the network profiler. |
| **Audio Mixer** | *This document, [4.2](#the-audio-mixer-panel)* | Live group faders and level meters, editor mute/solo, snapshots, the editor's output device and the list of playing sounds. |
| **Build Game…** | [Profiling & Building](Profiling-And-Building-EN-DOC.md) | The packaging/cooking/installer pipeline for all seven platforms. |
| **DLC Packager** | [Profiling & Building](Profiling-And-Building-EN-DOC.md) | Builds add-on content packages. |
| **Remote Preview** | *This document, [Section 12](#12-remote-preview)* | Streams the running game to an Android device over ADB. **Not shown on macOS or on the Android editor** — on the device itself, Play mode already is the preview. |
| **Profiler (Tracy)** | [Profiling & Building](Profiling-And-Building-EN-DOC.md) | The advanced frame profiler. |
| **Lua Script Debugger** | [Lua API](LuaAPI-EN-DOC.md#lua-script-debugger-text-and-visual) | Breakpoints, stepping, variables, watches and a console for gameplay Lua; it opens by itself when a script stops. Visual Script graphs are debugged right in the graph editor. |
| **Plugins & Mods** | [Plugins & Mods](Plugins-And-Mods-EN-DOC.md) | Manage installed plugins and mods. |
| *(Plugin tools)* | [Plugins & Mods](Plugins-And-Mods-EN-DOC.md) | Plugins can add their own items (optionally grouped into sub-menus) below the built-ins. |

Only **Network Manager**, **Audio Mixer** and **Remote Preview** are explained in this document;
the rest link to their dedicated references.

### The editor on Android

The engine also ships as an Android APK that carries the launcher, the editor and the runtime
in one app, so a phone or a tablet is a development install of its own. It is the same editor
— the same panels, the same docking, the same shortcuts, the same Lua and Visual Scripting —
adjusted for a touch screen and for what a phone can actually do:

* **Touch-sized UI.** Fonts, paddings, scrollbars and grab handles scale with the screen
  density, hit areas are enlarged, and dragging a panel scrolls it — anywhere in the panel, not
  only its empty part — with a flick coasting on after you lift the finger. Tapping a text field
  opens the system keyboard automatically; a Bluetooth or USB keyboard and mouse work as ordinary
  input. The divider between two docked panels is thick enough to catch with a finger, so the
  panels can be resized by dragging it, and so are the dividers between the regions inside an
  editor: their grab area spans the whole gap between two regions.
  **Preferences → Editor → UI Scale** rides on top of the size the engine picks for the screen:
  `1.00x` keeps that size, lower values fit more on screen, higher values make everything
  bigger, and the change applies as you drag. The range on Android is `0.40x`–`2.00x`; the
  interface is never drawn smaller than its desktop `1.0x` size in screen pixels, so on a
  screen with a low resolution or a low pixel density the lowest values stop making a
  difference. On a desktop the same setting is the plain `1.0x`–`4.0x` HiDPI multiplier.
* **Text fields and the system keyboard.** Hiding the keyboard — with its own button or with the
  system *Back* / *hide keyboard* key — leaves the field active, and tapping the field again brings
  the keyboard back; this holds in every text field, the script and code editors included, and on
  the launcher. A single-line field gets a **Done** key: it confirms the value, leaves the field and
  closes the keyboard, while multi-line fields and the code editors keep Enter for a new line.
  Password fields, such as the keystore passwords in **Build Game**, open the keyboard without
  suggestions, so it does not learn them. Hold a finger on an active field for **Cut**, **Copy**,
  **Paste** and **Select All**; dragging across its text or double-tapping a word selects it and
  shows the same menu, and the keyboard's own clipboard and text-editing panels work as well.
  Sliding a finger over the keyboard's space bar moves the caret inside the field, and the
  keyboard sees the text before the caret: automatic capital letters follow it, so a tap into
  the middle of a sentence does not start a capital by mistake, and word suggestions take it
  into account too.
* **Right click without a mouse.** Hold one finger where you want the menu and tap with a second
  finger — the tap has to land and lift within half a second, and neither finger may slide. That
  is a right click at the first finger's position, which puts every context menu within reach:
  **Create Asset** in the Content Browser, the entity menu with **Delete** in the Level Outliner,
  the Viewport menu, the node menus in Visual Scripting, the project menu on the launcher's
  *My Projects* list, and the rest.
* **Play mode keeps the touch screen.** On a desktop, Play grabs the pointer so a game can read
  raw mouse movement. On Android it does not — there is no pointer to grab — so the toolbar, the
  panels and the running game all keep taking taps, and **Stop** is just another button.
* **Long press to pick up and to multi-select.** Press an item and hold it still for about a
  third of a second: it joins the selection and is picked up, so carrying on into a drag moves
  it. Long-press three assets in turn, then drag any one of them, and all three travel together
  into the folder you drop them on; entities in the Level Outliner work the same way. Dragging
  without the hold scrolls the panel instead, and while a drag is in flight, holding near the top
  or the bottom edge of a list scrolls it so a target that is off screen is still reachable. A
  short tap keeps its usual meaning and selects just the item you tapped.
* **A layout that follows the screen.** On a narrow screen the launcher turns its side bar into
  a strip of tabs across the top so the project list gets the full width, and the editor moves
  its toolbar — gizmo modes, the **F** focus button, audio monitor, grid, Screenshot, Pause,
  Play, Eject — onto its own row under the menu bar. The default docking is chosen for the
  shape of the screen: in portrait the Viewport sits on top with Level Outliner / Properties /
  World Settings and then Content Browser / Console / Statistics stacked below it as tabs, and
  on a wide screen it is the desktop arrangement with the panels down the side. Rotating the
  device rebuilds the default layout only when the new shape calls for the other one — a
  rotation that does not change which layout fits leaves your own arrangement alone.
* **Moving the viewport camera.** Drag with two fingers to pan, pinch to zoom around the point
  between them, and twist the two fingers around that point to roll the view — the scene on
  screen turns with your fingers. The roll only engages after a deliberate twist — about 15°,
  or about 40° once the same gesture has already panned or zoomed — so pinching and panning
  never tilt the view by accident. Level is magnetic: within 5° of upright the view sits at
  exactly 0°, and the fingers have to twist further to leave it, so you bring the roll back to
  zero by twisting back until it clicks in. One finger can pan too: hold it still on empty
  space for about a third of a second and then drag — the hold is what separates a pan from a
  rubber-band selection, and the gesture that turned into a pan leaves the selection untouched
  when you lift the finger. A short press keeps its usual meaning: select, drag a gizmo,
  rubber-band a selection. On a desktop the same camera is on the right mouse button with
  WASD, `Q` / `E` / `R` and the wheel.
* **Focus Selected is the F button.** Right after the **Q**, **E** and **R** gizmo buttons the
  toolbar carries an **F** button that centres the selected entity in the viewport, exactly as
  the `F` key does on a desktop. It is greyed out while no entity is selected and, in Play
  mode, until the camera is ejected.
* **Graphs and canvases navigate like the viewport.** The Material, Material Function, Behavior
  Tree, Animation State Machine and Visual Scripting graphs, the Class Editor viewport, the
  Widget canvas, the Tilemap grid, the sprite, flipbook, texture, font atlas, spritesheet,
  decal, FX and skeleton previews, the Cinema timeline and the Profiler flame graph all take the
  same gestures: drag with two fingers to pan, pinch to zoom around the point between them, and
  hold one finger still on empty background for about a third of a second and then drag to pan
  with it. They have no roll: twisting two fingers works in the level viewport only. A short
  press keeps its usual meaning — select a node, drag it, pull a wire out of a pin, rubber-band
  a selection, paint a tile, move a widget element — and a two-finger tap is still the right
  click that opens the node palette and the context menus. While a two-finger gesture is
  running the surface only navigates, so whatever was under your first finger is never dragged
  along with it, and a one-finger drag on such a surface does not scroll the panel behind it.
* **What a mouse draws with the right button held takes two taps.** An Animation State Machine
  transition and a manual slice box in the Spritesheet Slicer are both dragged out with the right
  mouse button on a desktop. On a phone the two-finger tap that stands in for a right click sets
  the first end — the source state, or the first corner of the box — and the next tap sets the
  other end and commits it. A second tap on the same spot, or on empty background, cancels
  instead.
* **Shift, Ctrl and Alt live on the toolbar.** A phone has no keyboard, so the editor toolbar
  starts with three sticky modifier keys. Tap one to hold it down for your next touch, tap it
  again to lock it on (a dot appears under it), and a third time to release it; a one-shot key
  lets go by itself as soon as the touch that used it ends. They drive everything a mouse does
  with a modifier held: Ctrl adds one item to a selection or takes it out in the viewport, the
  Level Outliner, the Content Browser, the node graphs and the Cinema timeline; Shift picks a
  range in lists, keeps an existing selection while you box-select, snaps a widget element to
  its anchor, and in the Tilemap Editor selects a region, stamps it back down and resizes the
  brush with a pinch; Alt picks the tile under your finger. Lock a key when you are about to do
  several of these in a row.
* **Undo and Redo sit next to them.** The same toolbar strip ends with an **Undo** and a **Redo**
  button, because Ctrl+Z and Ctrl+Y are the one pair of shortcuts you cannot reach by holding a
  sticky key — the finger that presses the button is the finger that would have to press the key.
  They act on whatever you were last working in, not on the toolbar: the level, the Content
  Browser, a node graph, a Visual Scripting graph, a script's code or any asset editor, exactly
  as the keyboard shortcut does on a desktop. Tap somewhere else and the buttons follow you
  there. A Shift, Ctrl or Alt you have latched does not change what they do — Undo stays Undo
  with Shift locked — and pressing them does not use up a one-shot key.
* **A Tilemap region is selected with two taps.** With Shift held, a two-finger tap sets one
  corner of the region and the next tap sets the other and copies it into the stamp, because a
  right-button drag has no touch equivalent.
* **The Tilemap eraser is a toggle.** On a desktop you rub tiles out by dragging with the right
  mouse button held. On a phone the tile palette has an **Eraser** checkbox next to **Tiles** and
  **Animated**: turn it on and a one-finger drag across the grid erases instead of painting, and
  the brush ghost goes away so you can see what you are removing. Everything a modifier does —
  Shift to select a region or stamp, Alt to pick a tile, Ctrl+Q/E to rotate — still works while
  the eraser is on; turn it off to paint again.
* **Copy and paste in the Visual Scripting graph.** The node and comment menus gain a **Copy**
  item, and the node palette opens with a **Paste** item above the search box whenever something
  is on the clipboard, so a selection can be carried across the graph without Ctrl+C and Ctrl+V.
  The Material, Material Function and Behavior Tree graphs already carry **Copy**, **Paste** and
  **Duplicate** in their own menus on every platform.
* **Small drag surfaces keep the finger.** The FX curve and gradient editors, the tile collider
  and animated-tile collider editors, the Widget animation timeline and the Visual Scripting
  timeline plot hand a one-finger drag to the points they edit instead of scrolling the panel
  underneath, and dragging a panel splitter resizes it rather than scrolling. Everywhere else a
  one-finger drag scrolls the panel.
* **Launcher and editor in one process.** The launcher screen opens first; picking a project
  hands it straight to the editor. There is no second executable to start. If the editor cannot
  open a project, the app returns to the launcher with the reason instead of closing.
  **File → Exit** closes the project and restarts the app on the launcher screen. While **All
  Files Access** is still missing, that restart does not ask for it again — the launcher's
  **Allow All Files Access…** button is there for that.
* **Leaving the app writes your preferences out.** Android can end a backgrounded app at any
  time, so switching away flushes the editor preferences and the panel layout to disk right then.
  Level content still follows the usual rule — you save it yourself.
* **No Updater.** Android apps update through the store or through the `.apk` you install, so
  the Launcher hides its Updater button.
* **No Remote Preview**, for the reason in the table above.
* **No Python.** The Python Console and the Python API are absent; Lua and Visual Scripting are
  the full scripting surface, exactly as they are in a shipped game.
* **Build Game targets Android only** — see
  [Profiling & Building, 8.8](Profiling-And-Building-EN-DOC.md#88-building-on-android-itself).
* **Projects travel as a .zip.** **Build Game… → Project Export → Export Project (.zip)** packs
  the open project into `IceBoxExports/` and into the phone's Downloads folder; the launcher's
  **Import Project (.zip)…** unpacks one back into `IceBoxProjects/`. That is the round trip
  between a phone and a PC — see
  [Profiling & Building, 8.8](Profiling-And-Building-EN-DOC.md#88-building-on-android-itself).
* **Assets come in through + Import.** Files cannot be dropped into the editor from other apps
  on Android, so the Content Browser's **+ Import** is the way in: it opens the system file
  picker, takes several files at once and brings them into the current folder under their own
  names, with the same prefixes, sidecars, name-conflict dialog and Undo as on a desktop — one
  Undo takes back the whole batch. See
  [Assets, 3.9](Assets-EN-DOC.md#39-importing-external-files).

Projects, builds, keystores, exports and your preferences live in
`/storage/emulated/0/IceBoxEngine/` — an ordinary folder that a file manager on the phone and a
PC over USB both open, so a project can also move by copying its folder, and nothing in it goes
away when the app is uninstalled. The app asks for **All Files Access** on first start to put
them there and opens the launcher once you have answered; while that permission is missing the
launcher keeps an **Allow All Files Access…** button on its *My Projects* tab and everything
falls back into `Android/data/com.iceboxengine.editor/files/` — the launcher also lists the
projects stored there, so nothing is lost either way. Granting the permission from that button
switches over as soon as you come back: the launcher reloads itself on the shared folder.

Every field that takes a folder has a browse button that opens the system folder picker: the
launcher's **Location**, **Move…** and **Duplicate…**, and the editor's **Output Path** and
**Export Folder** under Build Game. Android itself refuses to hand out `Download` and the top
level of storage through that picker — pick a subfolder there, or type the path into the field,
which works for any folder the app can write.

> Besides Tools items and panels, a plugin can also add **toolbar buttons**,
> **viewport overlays**, **right-click context items**, **settings** (on the
> [Plugins](#1010-plugins) tab of Preferences), **class components**, **world assets**,
> **widget elements** and even **new asset types** with their own editors. A plugin's
> labels are translated into the editor language from its own files, and its
> documentation opens in the **Documentation** panel. All of those surfaces are described
> in [Plugins & Mods](Plugins-And-Mods-EN-DOC.md).

### 3.5 Help

| Item | Action |
| ---- | ------ |
| **Hot-Keys** | Opens the **Hot-Keys** panel — a tabbed reference of every editor shortcut. See [Section 13.1](#131-hot-keys). |
| **Documentation** | Opens the in-editor **Documentation** reader (this very document set). See [Section 13.2](#132-documentation). |
| **About** | Opens the **About IceBoxEngine** window — version, studio, links and license. See [Section 13.3](#133-about). |

---

## 4. The toolbar

To the right of the menus, the toolbar packs the most-used controls. From left to
right:

### 4.1 Gizmo mode (Q / E / R)

Three buttons choose how the [transform gizmo](#53-transform-gizmos--snapping) in
the viewport behaves. The active mode is highlighted blue.

| Button | Mode | Hotkey |
| ------ | ---- | ------ |
| **Q** | **Translate** (move) | `Q` |
| **E** | **Scale** | `E` |
| **R** | **Rotate** | `R` |

The choice is saved to `Config/Editor.json` immediately and restored between
sessions. The `Q`/`E`/`R` keys switch modes only while the **viewport is hovered**
and no text field has keyboard focus, so typing a name in the Outliner never
changes the gizmo. The Class Editor keeps its own independent gizmo mode.

On Android a fourth button, **F**, follows these three: it focuses the camera on the
selected entity, like the `F` key (see
[The editor on Android](#the-editor-on-android)).

### 4.2 Editor audio monitor

A small **speaker icon** followed by a **volume slider** (shown as a percentage,
e.g. `100%`). This controls the **editor's audio monitoring** — the sound you hear
while editing (previewing sounds, animations, FX). It does **not** change project
settings and has no effect on game builds.

* Click the **speaker** to mute/unmute the editor monitor (the icon turns red when
  muted).
* Drag the **slider** to set the monitor volume from 0–100 %.

Both settings persist in `Config/Editor.json`.

#### The Audio Mixer panel

**Tools → Audio Mixer** opens a live view of the game's mixer. Nothing in it is saved into the
project — it is a monitoring and testing tool:

* **Output Device** — the speakers or headphones the *editor* plays through (**System Default**
  follows the operating system). The choice is saved in `Config/Editor.json` and never affects
  game builds; players pick their device in the game's own options
  (`Settings.SetAudioOutputDevice`). Play mode keeps this device unless a script changes the
  game's output device (`Settings.SetAudioOutputDevice`, `Settings.ResetDefaults`); stopping
  Play switches back. Below it: the active device, sample rate and channel count.
* **Mute Editor** / **Editor Volume** — the same monitor controls as the toolbar.
* **Voice statistics** — how many sounds play, how many wait for their delay, the voice limit,
  streams, listeners, and how many voices were stolen or rejected by the limits. **Limiter**
  shows how hard the master limiter works (0 dB = idle; large values mean the mix is too loud).
* **Groups** — one strip per group with a vertical **fader** (the live group volume), a stereo
  **peak meter** (green, yellow above −12 dB, red above −3 dB, a white line for RMS and a tick
  at 0 dB), **M** (mute the group in the editor only) and **S** (solo: while any group is
  soloed, only soloed groups are heard). **M** on the Master strip mutes the whole editor
  output. A strip also shows *Muted* when the game muted that group and the current
  **ducking** amount. Fader moves are temporary — they return to the Preferences values when
  Play stops; **Reset Mix** returns them at once and clears the editor mute and solo.
* **Snapshots** — the active snapshot (applied by a script or an audio zone), and **Apply** /
  **Clear** for any snapshot from Preferences → Audio or defined by a script.
* **Playing Sounds** — every playing voice with its group, state, time, volume, pitch and flags
  (music, loop, stream, 3D, detached, preview, occlusion). Hover the name for the file, priority
  and voice id, hover the flags of a 3D sound for its position, and **Stop** stops just that
  voice. The filter searches names and files; **Show Editor Previews** also lists the editor's
  own preview sounds.

### 4.3 Grid toggle

A **grid icon** that shows or hides the viewport's editor grid. This is
editor-only and never affects the game. The grid's size, colour, line thickness and
the snap-to-grid option live in [Preferences → Editor](#104-editor); the grid is
drawn in Edit mode only.

### 4.4 Screenshot

The **Screenshot** button captures the current viewport image and opens a native
Save dialog, defaulting to a timestamped `screenshot_YYYYMMDD_HHMMSS.png`. Notes:

* The capture is the **viewport framebuffer** at its physical resolution — the
  finished frame after the upscale from **Render Scale** (see
  [Preferences → Engine](#101-engine)), with the game UI on top — so its size is
  always the viewport's.
* Only the rendered scene is captured — no editor UI, no gizmos.
* The image is saved as **RGBA PNG**; if you type a filename without `.png` the
  extension is appended. The saved path is echoed in the Console.

### 4.5 Play, Pause & Eject

The central cluster runs and controls Play mode. **Play mode** runs the level
exactly as the shipped runtime would: scripts execute, physics simulates, input is
captured.

| Button | State | Action |
| ------ | ----- | ------ |
| **PLAY** / **STOP** | always enabled | Enters or leaves Play mode (`F3`). |
| **Pause** / **Continue** | only in Play | Pauses or resumes the running simulation (`F5`). |
| **Eject** / **Inject** | only in Play | Detaches the camera so you can fly around the running game with `RMB + WASD` while gameplay input is switched off; **Inject** returns control to the game (`F2`). |

**Entering Play** performs, in order:

1. Leaves **Cinema Mode** in every open Cinema Editor, so previewed actors are back in
   their original state. Then, if **Update All Assets on Play** is on — saves and
   refreshes all assets.
2. Records an undo step and takes a **full text snapshot of the scene** plus the
   current selection.
3. If **Auto-Compile on Play** is on and step 1 was skipped — compiles all class
   scripts and warns about failures.
4. Applies the effective physics settings (the level's
   [World Settings](#8-world-settings) override if enabled, otherwise the global
   Preferences values) and the rendering override.
5. Pushes the level script into the script engine (in a Visual Scripting level it is
   compiled from the current level graph) and hands the placed **cinema** volumes
   (auto-play / play-once / trigger flags, trigger tag and trigger size) to the
   cutscene player.
6. Hands the pointer to the game and applies the **custom cursor** from
   Preferences, or restores the default one.
7. Hides the OS cursor and switches to relative-mouse mode.
8. Arms the Lua debugger and starts the runtime, so breakpoints already work in
   `OnCreate` and `OnLevelStart`.

**Leaving Play** stops the runtime, clears pause and eject, destroys live FX
emitters, wipes the registry and **restores the pre-play snapshot** — any change
made during Play is discarded — then restores the cursor. A level change a script has
requested but that has not happened yet (`LoadLevel`, `ReloadLevel`, `LoadLevelAsync`) is
dropped too, so it never carries over into the next Play session. A script that calls
`QuitGame()` leaves Play mode the same way and the editor stays open; in a built game
the same call closes the application.

> **Stopped in the Lua debugger.** While a script is paused on a breakpoint the
> toolbar shows the game as paused: **Continue** (`F5`) resumes the script and
> **STOP** ends the session at once. Opening another level and refreshing assets wait
> until the script continues — see the
> [Lua Script Debugger](LuaAPI-EN-DOC.md#lua-script-debugger-text-and-visual).

> **Cursor in Play mode.** The editor keeps two separate pointers and only one of
> them owns the mouse at a time.
>
> * **Game cursor** (the default the moment Play starts). The pointer belongs to
>   the running game: it is **confined to the game viewport** — including after you
>   drag the viewport panel to another size or position — and the editor UI ignores
>   the mouse completely, so a click cannot land on a panel behind the game.
>   Its look and visibility come **only from the game**: the custom cursor from
>   Preferences and the Lua calls `ShowCursor()`, `HideCursor()`, `SetCursor*()` and
>   `SetRelativeMouseMode()`. Entering Play hides the OS cursor and switches to
>   relative-mouse mode (for FPS-style look), exactly like a shipped build.
> * **Editor cursor.** Press `Shift+F1` to take the pointer back: the barrier around
>   the viewport is removed, the normal editor cursor returns and every panel, menu
>   and toolbar button answers the mouse again. The game keeps running but receives
>   no mouse position, buttons, wheel or delta while you browse, so clicking a panel
>   never leaks into the game. The game's own cursor state is remembered and restored
>   the moment you press `Shift+F1` again. Ejecting the camera (`F2`) switches to the
>   editor cursor too, because the free camera and the gizmos need the mouse.
>
> The keyboard is never captured, so `Shift+F1`, `F2`, `F3` and `F5` work in both
> modes. The switch is also available to Python as
> `editor.set_editor_cursor()` / `editor.toggle_editor_cursor()` /
> `editor.is_editor_cursor()` / `editor.get_cursor_owner()`; nothing in the editor
> touches the game cursor, and nothing in the game touches the editor cursor.
>
> **Touch input is unaffected.** On Android (and on any touch screen) taps keep
> reaching the editor while the game owns the mouse, because a finger is not a
> pointer. Plug a mouse into an Android device and the split above applies to that
> mouse as well; unplug it and the editor takes the pointer back automatically.

> **The ejected camera is the frame.** While ejected, the free camera takes the place
> of the gameplay camera — or of the cinema that was on screen — for everything that
> depends on the view: the scene is rendered from it, post-process volumes are
> evaluated at its centre, and the audio listener sits at its centre, so 3D sounds,
> occlusion and audio zones are heard from where you are looking, also while the game
> is paused. Scripts see the same frame: the view functions of the Lua API and
> `Cinema.GetCameraPosition()` answer for the free camera, and `IsCameraEjected()`
> reports it (see [Lua API → Camera](LuaAPI-EN-DOC.md#11-camera--camera)). Ejecting
> during a cinema starts from the shot you were looking at; **Inject** hands the frame
> and the listener back to the gameplay camera or to the cinema that is playing.

> **Editing while playing.** With the camera **ejected**, you can select and move
> entities during Play mode; the gizmo and the Transform fields of the Properties
> panel write straight into the live simulation. Moving or rotating carries the
> physics body there together with its separate collider bodies, and scaling rebuilds
> the colliders for the new size. Remember that these edits are discarded when Play
> stops.

> **Live World Settings.** Editing a World Settings override during Play applies it
> to the running world immediately, so you can tune gravity or lighting while the
> game runs.

### 4.6 Remote Preview button

A toggle that starts/stops the [Remote Preview](#12-remote-preview) streaming
server. It turns **green** while active and its label reflects the connection
state: `Remote Preview` → `Remote (Waiting...)` → `Remote (Connected)`. Hover it
for the `adb reverse` command and, when a device is attached, live stream FPS and
bandwidth. The detailed settings panel is opened from **Tools → Remote Preview**.

This button is **not present on macOS builds or in the Android editor** (see the Tools table
in [3.4](#34-tools)).

### 4.7 Project name & version

* The **project name** (e.g. `MyNewGame`) is shown after a separator — it is the
  `Name` field of the project's `.iceproject` manifest.
* The **engine version** (e.g. `Release 1.0.0`) is right-aligned at the far end of the
  bar. It is read from `Config/Updater.json` (`R-1.0.0` → `Release 1.0.0`), falling
  back to the version the editor was compiled with.

Any **toolbar buttons registered by plugins** appear between the Remote Preview
button and the project name.

---

## 5. The Viewport

The **Viewport** is the central panel titled `Viewport - <LevelName>` (an asterisk
`*` marks unsaved changes). It shows the rendered level and is where you place,
select and transform entities.

### 5.1 Camera navigation

The editor camera is a 2D orthographic camera. Navigation works whenever the
viewport is hovered:

| Input | Action |
| ----- | ------ |
| **Right-Mouse + W/A/S/D** | Pan the camera (hold RMB, then use WASD). Pan speed = **Editor Camera Speed** × frame time × current zoom, so panning stays consistent as you zoom out. Panning follows the current roll, so W always moves "up the screen". |
| **Right-Mouse + Q / E** | Roll the view counter-clockwise / clockwise — the scene on screen turns the same way. Roll speed = 90°/s × (**Editor Camera Speed** ÷ its default), so the same `Left Shift+Scroll` that tunes panning tunes rolling with it. Degrees are clockwise-positive, exactly like `SetCameraRotation` at runtime. |
| **Right-Mouse + R** | Snap the roll back to zero. |
| **Mouse Wheel** | Zoom in/out, anchored on the cursor — the world point under the pointer stays put. |
| **Left Shift + Mouse Wheel** | Adjust the editor camera **pan speed** on the fly (clamped between the engine minimum and twice the configured speed). |
| **F** | Focus the camera on the selected entity (centres it in the viewport). |

> While the right mouse button is held the viewport is in camera mode, so `Q` / `E` / `R` roll the camera instead of
> switching the gizmo. Release RMB and they are gizmo shortcuts again.
>
> The roll is view-only editor state: it is not saved to the level, not written to `Config/Editor.json`, and it never
> touches the `Rotation` of any Camera component in the scene. Picking, rectangle selection, gizmos and asset
> drag-and-drop all follow the rolled view, so everything stays under the cursor where you expect it.
>
> On Android the same camera is driven by touch — a two-finger drag, a pinch and a two-finger twist in place of
> `RMB` + keys — and by the **F** button on the toolbar; see [The editor on Android](#the-editor-on-android).

Zoom limits and the zoom step are configured in
[Preferences → Editor](#104-editor). In Play mode the editor camera takes no input
while the game's own camera or a cinema is on screen: zooming is disabled, and
`Left Shift+Scroll` pressed in the running game does not change its speed. Once the
camera is **ejected** it is navigated with the same inputs and under the same rule:
the wheel, `Left Shift+Scroll` and `RMB` + keys act only while the cursor is over the
viewport, so scrolling another panel never moves the camera.

### 5.2 Selecting entities

| Input | Result |
| ----- | ------ |
| **Left-Click** | Select the topmost entity under the cursor. Hit-testing uses the **drawn shapes** of the entity's visible parts — sprites, flipbooks, tilemaps, skeleton slots and decals — with their rotation, pivot, flip, scale and Sliced/Tiled size (a part without a picture counts as its grey placeholder box); an entity without such parts uses a default box turned with the entity. Hidden entities and hidden parts are skipped, and the winner is the candidate whose part under the cursor has the **highest Z**. |
| **Ctrl + Click** | **Toggle** the clicked entity in the multi-selection — clicking a selected entity removes it. |
| **Left-Click + Drag** | Draw a **marquee** rectangle; every entity whose visible parts (the same shapes) touch it is selected (hold `Ctrl` to add to the current selection). The marquee is the rectangle drawn on the screen, also when the view is rolled. |
| **Click on empty space** | Clears the selection — unless the click lands inside a placed **view** volume (post-process or nav-grid bounds) or within the marker box of a **cinema** volume, in which case that world asset is selected instead. |

A drag shorter than 5 px counts as a click, so small hand jitter still selects.
Every selected entity is outlined by a frame turned with the entity: the smallest
rectangle in the entity's own axes around all its visible parts (around all of its parts
when none of them is visible, and the default box when it has none).
The selection is shared with the [Level Outliner](#6-the-level-outliner) and drives
the [Properties](#7-the-properties-panel) panel. Clicking in the viewport also
clears any Content Browser selection.

### 5.3 Transform gizmos & snapping

When an entity is selected, a **transform gizmo** appears at its origin, drawn in
**world space**. The active [gizmo mode](#41-gizmo-mode-q--e--r) decides what it
does:

* **Translate** — drag the axis handles to move.
* **Scale** — drag to scale; each axis is clamped to **0.01 – 10**.
* **Rotate** — drag the ring to rotate; the result is clamped to **±360°**.

With a **multi-selection**, dragging the gizmo applies the same delta (move, scale
or rotate) to every selected entity. Finishing a drag records one undo step. Axis
flipping is disabled so the handles never jump direction mid-drag.

**Snapping.** When **Snap to Grid** is enabled in
[Preferences → Editor](#104-editor), **translation** snaps to the grid size, and
assets dropped into the viewport snap to the grid as well. Scale and rotation are
never snapped.

**World assets.** A selected **view** or **cinema** volume also gets a gizmo, but
only a **translate** one — and only if the volume is bounded (an infinite/unbound
view volume has no position to drag). Moving a view volume rebuilds the
post-process volume list immediately.

### 5.4 The viewport context menu

A **short right-click** (a quick tap that doesn't pan — under 0.2 s and under 5 px
of movement) opens the viewport context menu:

* A greyed hint that you can drag a `.ice_class` into the viewport to create an
  entity.
* **Edit Class** — if exactly one entity is selected and it came from a class,
  opens its Class asset in the Class Editor (following the asset redirector if the
  class was moved).
* **Delete Selected** (`Del`) — deletes the selected entities.
* For a selected **view/cinema** volume: its name, then **Open in Editor** and
  **Remove**.
* Any `viewport` or `entity` context items registered by plugins.

Nothing but plugin items is shown while Play mode is running without an ejected
camera. A **long right-click or right-drag** pans the camera instead of opening the
menu.

### 5.5 Dragging assets into the scene

Drag from the **Content Browser** onto the viewport:

| Dragged asset | Result |
| ------------- | ------ |
| **Class** (`.ice_class`) | Instantiates the class as a new entity at the drop point (snapped to grid if enabled), then selects it. |
| **View** (`.ice_view`) | Places a **post-process / nav-grid volume** at the drop point (appears under *World Assets* in the Outliner). |
| **Cinema** (`.ice_cinema`) | Places a **cutscene trigger** at the drop point (also a *World Asset*). |
| **Plugin world asset** (a file type a plugin registers) | Places it at the drop point — centred on it when the type declares a size (also a *World Asset*). See [Plugins & Mods → World asset types](Plugins-And-Mods-EN-DOC.md#3145-world-asset-types). |

Any other asset type dropped on the viewport is ignored. Dropping is blocked while
Play mode is running unless the camera is ejected. Other asset types are placed via
the Class Editor; see [Assets](Assets-EN-DOC.md).

### 5.6 Play mode in the viewport

While in Play mode the viewport shows the **running game**. The Outliner and
Properties panels are greyed out (read-only) unless you **Eject** the camera, at
which point selection, the gizmo, `F`, `Delete` and `Ctrl+C/X/V` all work again for
debugging. See [Play, Pause & Eject](#45-play-pause--eject).

### 5.7 On-screen debug text

Gameplay scripts can print text onto the viewport — fixed HUD-style messages
anchored at the top-left and world-space labels that follow world coordinates (via
`PrintScreen` / `PrintScreenEx` / `DrawWorldText`). Both kinds are drawn directly
over the viewport in edit and Play mode, with a drop shadow, per-message colour and
scale, and a fade-out as their timer runs down. World-space labels outside the
viewport are skipped. The functions are part of the runtime debug API listed in the
[Hot-Keys](#131-hot-keys) panel and documented in the
[Lua API](LuaAPI-EN-DOC.md).

### 5.8 Debug overlays in the viewport

The **Statistics** panel's *Debug* section holds ~24 overlay toggles that draw into
the viewport — colliders, nav grid, entity markers, light radii, audio ranges (the min/max
distance circles of 3D sound sources and their cone edges),
camera frustum, joints, physics contacts, sleeping bodies (and the settled areas of FX fluids), velocity vectors,
tilemap grid, FX/widget bounds, Z-depth colouring, wireframe, freeze culling, plus
an advanced group (shadow maps, shadow edges, light heatmap, nav-grid heatmap, AI
state/perception/paths/avoidance).

Two things are worth knowing from the editor's side:

* The toggles are **saved per project** in `Config/Editor.json` and restored on the
  next launch.
* They are also readable and writable from script by name
  (`GetDebugFlag` / `SetDebugFlag` / `ToggleDebugFlag`), so a level script can
  switch an overlay on while you test.

The overlays themselves are described in
[Graphics → Debug visualization](Graphics-EN-DOC.md#12-debug-visualization); the
panel that hosts them is in
[Profiling & Building](Profiling-And-Building-EN-DOC.md#34-debug-visualization).

---

## 6. The Level Outliner

The **Level Outliner** (`Window → Level Outliner`) is the scene hierarchy: every
entity in the level, organized into optional folders, plus any placed world
volumes.

**Top controls**

* **Search…** — live, case-insensitive filter of entities by name. Folders stay
  visible; only their non-matching children are hidden.
* **Create Folder** — adds an organizational folder named `New Folder`.
* A greyed hint: *Drag .ice_class to Viewport*.
* **Delete** — appears only when entities are selected; deletes them.

**The tree**

Every row starts with a **marker** that says what the row *is*. The markers reuse the
Content Browser's asset-type codes, so an `.ice_class` instance reads the same way in
both panels:

| Marker | Meaning |
| ------ | ------- |
| `[F]` | **Folder** — an organizational grouping (drawn in folder amber). |
| `[CL]` | **Class instance** — an entity spawned from an `.ice_class` asset. |
| `[EN]` | **Entity** — an entity with no class behind it. |
| `[VW]` | **View** world asset (`.ice_view`). |
| `[CN]` | **Cinema** world asset (`.ice_cinema`). |
| *(the type's own)* | A world asset of a type a plugin adds — the badge and colour that type declares. |
| `[WA]` | Any other world asset. |

The same legend, with a row for each plugin world asset type, is printed at the bottom of the
**right-click-empty-space** menu, and hovering a row for a moment shows its type in a tooltip.

* **Entities** are listed by their tag (name). If an entity was instantiated from a
  class and later renamed, the row shows `Tag (ClassName)` so you can still tell what
  it is; its tooltip also shows the class asset path.
* **Folders** are purely organizational groupings. Drag entities onto a folder to file
  them; folders can be nested (the tree stops recursing past 10 levels). Expansion
  state and membership are saved with the level.
* **World Assets** — placed **view** and **cinema** volumes and the world assets of
  plugin types appear in their own section at the bottom, under a *World Assets* heading,
  tinted per type. Hovering one shows its type, asset path and position (and scale, for a
  bounded view volume or a plugin world asset, or *Infinite* for an unbounded view); a view
  with an audio volume also shows its snapshot.

**Operations**

| Input | Action |
| ----- | ------ |
| **Click** | Select an entity, folder or world asset — the three selection kinds are mutually exclusive. |
| **Ctrl + Click** | Toggle an entity in the multi-selection. |
| **Shift + Click** | Select the whole visible range between the last clicked entity and this one. |
| **Double-click** | On a class entity: opens its Class asset. On a world asset: opens the `.ice_view` / `.ice_cinema` asset, or a plugin world asset in the editor its plugin registers for that file type. |
| **F2** | Rename the selected entity, or the selected folder. |
| **Delete** | Delete the selected entity, folder or world asset. |
| **Ctrl + C / X / V** | Copy / cut / paste entities (pasted copies are offset slightly and renamed). Also works while the viewport is focused. [Instance variables](#76-instance-variables) that point at entities copied together are redirected to the new copies; after a cut and paste, other entities keep pointing at the moved ones. |
| **Ctrl + A** | Select all entities. |
| **Drag** | Re-file an entity (or the whole multi-selection) into a folder, or drag a folder into another folder. Dropping onto empty space in the panel moves items out of all folders. |
| **Right-click an entity** | Copy / Cut / Paste, and **Move to Folder ▸** with `(None)` plus every folder. |
| **Right-click a folder** | **Rename Folder**, **Create Subfolder**, **Delete Folder**, and **Move to Root** for a nested folder. |
| **Right-click a world asset** | **Remove**, **Open in Editor**. |
| **Right-click empty space** | **Create Folder**, the drag hints, plus the **marker legend**. |

All shortcuts require the Outliner to be focused, no popup open, and no text field
active.

> Dragging a **class** asset onto the Outliner instantiates it at the origin
> (drop it on a folder to file it there at the same time); dragging a **view**
> asset or a **plugin world asset** adds it as a world asset at the origin. **Cinema**
> volumes must be dropped on the [viewport](#55-dragging-assets-into-the-scene), where
> they get a position.

---

## 7. The Properties panel

The **Properties** panel (`Window → Properties`) edits whatever is currently
selected — an entity, several entities, or a placed world volume.

### 7.1 Entity header & class overrides

For a single entity, the top of the panel shows:

* **Tag** — the entity's name, editable inline.
* If the entity was **instantiated from a class**, a **class-sync** section:
  * **Override Class Defaults** — when **on**, edits you make here are stored
    per-entity in the level and are *not* overwritten by the class template on
    save/reload. When **off**, an amber warning notes that the class defaults are
    authoritative and local edits will reset on reload.
  * A live status line: green **"In sync with class defaults"**, or an amber
    collapsible **"Modified from class (N)"** listing exactly which components
    differ. A component the class defines but the entity no longer has is listed as
    `… (removed)`.
  * The [instance variables](#76-instance-variables) section, when the class has
    variables marked *Instance Editable*.
  * The [per-instance script override](#75-per-instance-script-overrides) section.

The diff deliberately **ignores the Transform's Position**, so simply placing an
instance somewhere in the level never counts as "modified from class". Identity
components (ID, tag, hierarchy) are ignored too, and the comparison is made against
the class's **fully merged** template, so inherited classes diff correctly.

### 7.2 Components

Below the header, each **component** on the entity is a collapsing section with its
own fields, open by default. The available component types are:

| Component | Purpose |
| --------- | ------- |
| **Transform** | Position, scale, rotation (the spatial root of every entity) and the switches of the whole entity: **Enabled** turns it off — in Play a disabled entity and its children are hidden and stop, see [Lua API → Disabling an entity](LuaAPI-EN-DOC.md#disabling-an-entity) — while **Visible** and **Render In Game** show it in the editor and in Play. |
| **Sprite Renderer** | Draws one or more sprites, with material/shading/blend/tint, per-instance transforms and a draw mode — `Simple`, `Sliced` (9-slice) or `Tiled` — with its own size in pixels (see [Assets → Component reference](Assets-EN-DOC.md#4171-component-reference)). |
| **Flipbook** | Plays frame-by-frame sprite animations, with the same draw modes as sprites. |
| **Animator** | Drives flipbooks from an Animation state machine (`.ice_animation`). |
| **Skeleton** | 2D skeletal animation (bones, slots, skins, IK, physics bones, hair, cloth). |
| **Tilemap Renderer** | Renders a tilemap (`.ice_tm`), optionally generating collision. |
| **Camera** | A game camera (primary flag, zoom, viewport rect, player index for split-screen). |
| **Rigidbody** | Box2D body (Static / Kinematic / Dynamic) with mass, damping, gravity scale, bullet (CCD), sleep. |
| **Collider** | Box / Circle (sphere) / Capsule shapes and Polygon / Chain outlines drawn point by point, with physics material, sensors, one-way, and collision groups. |
| **Destructible** | Breakable geometry that fractures on impact, on damage or from script — into rectangles, triangles, shards or splinters, with debris that can keep breaking into smaller pieces. |
| **Audio** | One or more sound sources (2D or spatial 3D). Each instance can be previewed, takes its group, volume, pitch, loop and 3D settings from the sound asset unless overridden, and chooses whether its sound stops when the entity is destroyed. |
| **FX** | A particle system instance (`.ice_fx`). |
| **Widget** | An attached UI widget (`.ice_widget`). |
| **Light** | Point and spot lights (color, intensity, radius, shadows, light cookie). |
| **Point Marker** | Named local anchors for scripting/attachment. |
| **Decal** | Decals placed by hand as part of the level — graffiti, cracks, stains. Each instance picks an `.ice_decal` asset and can override its tint, size, texture variant, flip and draw order (see [Assets → Decal](Assets-EN-DOC.md#421-decal-ice_decal)). |
| **AI Brain** | A behavior tree instance (`.ice_ai`) with its blackboard. |
| **Joint** | A physics joint connecting two bodies. |
| **Stencil Mask** | Stencil mask/clip control for masked rendering. |
| **Replication** | Network replication settings for the whole entity: whether it replicates, who owns it, which aspects sync (transform, velocity, visuals, full state — with its own send rate), whether Lua runs on replicas, Area-Of-Interest relevancy, and whether replicas are made kinematic on clients. Off by default, so singleplayer projects are unaffected. |
| **Class Component** | Embeds other classes as sub-objects (composition). Each instance has a name, a transform and its class path; below the list, a *Provides (resolved at runtime)* summary groups everything the embedded classes contribute (sprites, colliders, lights, …). |
| *Plugin components* | Component types added by native plugins, one section per type under its own name. Each instance has a name, a local position, scale and rotation, and the plugin's properties — or the plugin's own inspector. While the plugin is not loaded, the section says so and keeps the values untouched ([Plugins & Mods → Class components](Plugins-And-Mods-EN-DOC.md#3144-class-components)). |

> **Where components come from.** The Properties panel edits the components an
> entity **already has** — it has no *Add Component* button. Components are added to
> and removed from a **Class** in the [Class Editor](Assets-EN-DOC.md) — plugin
> components under **Add Component → Plugins** — and every instance of that class picks
> the change up. That is what keeps instances in sync
> with their template and what the "Modified from class" indicator measures.

> The data each component renders/simulates is detailed in the
> [Graphics, Rendering & Physics](Graphics-EN-DOC.md) document (rendering, lights,
> physics) and the [Assets](Assets-EN-DOC.md) document (the assets they reference).
> Scripting components are covered in the [Lua API](LuaAPI-EN-DOC.md).

### 7.3 Multi-selection editing

With several entities selected, the panel shows a *N entities selected* header and
a single **Transform** section holding the first selection's position, scale and
rotation. Editing a field applies the **delta** to every selected entity that has a
Transform, and position/rotation changes are pushed straight into the live physics
body during Play. Component sections are not shown for multi-selections — use the
gizmo or edit entities one at a time.

For bulk editing of *assets* (not entities), use the **Property Matrix** from the
Content Browser (see [Assets](Assets-EN-DOC.md)).

### 7.4 World-asset properties

When a placed **view** or **cinema** volume is selected (instead of an entity), the
Properties panel shows that volume's placement: its **name**, its **asset path**,
and an editable **Position**. Everything else lives elsewhere:

* The post-process stack, the nav-grid parameters and the audio volume belong to the `.ice_view` asset —
  double-click the volume (or use **Open in Editor**) to edit them in the View
  Editor. The stack itself is described in
  [Graphics → Post-processing](Graphics-EN-DOC.md#9-post-processing).
* A cinema's **Auto Play / Play Once / Trigger On Overlap / Trigger Tag / Trigger Size** settings are
  per-placement and live in [World Settings → Cutscene](#8-world-settings); the
  cutscene timeline itself is in the Cinema Editor.

A selected **plugin world asset** shows its type's badge and name under the asset path and
edits its **Position**, its **Scale** and the properties its plugin declares — or the plugin's
own inspector. The viewport gizmo moves it and, in scale mode, scales it
([Plugins & Mods → World asset types](Plugins-And-Mods-EN-DOC.md#3145-world-asset-types)).

### 7.5 Per-instance script overrides

Under the class-sync header, an entity created from a class gets a **Lua Script
(Class Override)** section. It exists so one instance can behave differently from
its class without cloning the class — for example wiring one specific button to one
specific door. When only *values* differ between instances (which door, how fast,
what color), [instance variables](#76-instance-variables) do the job without copying
the script.

**Lua projects**

* With **Override Lua Script** off, the class's script is shown **read-only**, and
  a **Clear Saved Override** button appears if a stale override is still stored in
  the level.
* Turning it **on** copies the class script into the level as the starting point
  and unlocks the editor. The toolbar then offers **Compile** with an inline
  `OK`/`Error` badge (errors are marked on the offending line and shown as a
  tooltip), **Reset to Class Script**, and **Show Parent** / **Hide Parent**, which
  opens a read-only pane of the class script for comparison.
* The override text is stored in the `.icemap`, not in the class file.

**Visual Script projects**

* The same checkbox switches between the class graph and a per-instance copy of it.
* **Edit Visual Graph** opens the graph in its own window with a **Compile** button
  and a status line; the node count is shown next to it. Edits recompile to Lua on
  the fly and are stored with the entity.
* **Reset to Class Script** re-copies the class graph.

### 7.6 Instance variables

When an entity's class is a Visual Script class with variables marked **Instance
Editable** (see [Visual Scripting reference](LuaAPI-EN-DOC.md#visual-scripting-reference)),
an **Instance Variables** section appears under the class-sync header. It lets one placed
instance differ from its class — the key a door needs, an enemy's patrol speed, the lamp a
switch controls — without touching the script.

* Variables are grouped by their **Category**. Each row shows the variable name (hover it
  for the type and tooltip) and an editor for its type: number fields respect the
  variable's **Value Range**, enums get a drop-down, and arrays, sets and maps get an item
  list with **+ Add**, **Clear** and a remove button per item.
* **Entity** variables point at another entity of the level. Pick it from the searchable
  list, or drag an entity from the Level Outliner onto the field. A reference to an entity
  that has been deleted shows **Missing entity** and is `nil` in the game.
* A value that differs from the class default is highlighted and gets a **reset arrow**
  that returns it to the class default. Setting a value equal to the class default removes
  the override, so the instance keeps following the class.
* Variables inherited from parent classes are listed too. If the entity uses a per-instance
  Visual Script override ([7.5](#75-per-instance-script-overrides)), the variables of that
  graph are shown.
* Values saved for variables that no longer exist, or whose type has changed, are listed as
  **Unused overrides** with a **Remove** button.
* After an edit the class's **On Construct** runs again in the editor, so construction logic
  that depends on the value updates the viewport.
* The values are stored with the entity in the `.icemap`, survive a class hot-reload whatever
  *Override Class Defaults* is set to, and travel with the entity when it is copied or cloned
  at runtime with `CloneEntity`.

---

## 8. World Settings

The **World Settings** panel (`Window → World Settings`) holds **per-level
overrides** — settings that apply only to the level you are editing, layered on top
of the global [Preferences](#10-preferences). It shows the current level's name and
path at the top; with no level open it says *No level loaded. Open or create a
level first.*

**Physics override** — tick **Override Level Physics** to give this level its own
physics. The fields mirror [Preferences → Physics](#102-physics): Pixels Per Meter (PPM),
Gravity X/Y, solver Sub-steps and Fixed Timestep, and the world flags (Allow
Sleep, Continuous Collision (CCD), Restitution Threshold, Hit Event Threshold, Contact
Hertz, Contact Damping Ratio, Max Contact Push Speed, Maximum Linear Speed).
**Reset to Global Values** copies the current global values in. When the override is
off the panel says so and the level uses the global physics.

> **Physics Worker Threads** is deliberately *not* overridable per level — it is
> engine-global and fixed when the physics world is created. See
> [Preferences → Physics](#102-physics).

**Rendering override** — tick **Override Level Rendering** to give this level its
own look. This mirrors [Preferences → Rendering](#105-rendering):

* **Lighting Mode** (Unlit / Lit) and, when Lit: **Ambient** color & intensity.
* **Lighting Pixel Size** and **Lighting Grid Origin** — the same world-space
  lighting grid as the project settings below; applied only when this level's
  rendering override is enabled.
* **2D Shadows** — enable, ray quality (Low/Medium/High/Ultra), softness,
  intensity, bias (X/Y), PCF samples, **directional shadow length**, **directional
  depth fade**, and **colliders block shadows**.
* **Ray Tracing** (only when the hardware supports it, otherwise the section says
  so) — enable, quality, intensity, bounce, max bounces, reflection, max distance,
  ray-traced AO and its radius, albedo response, sky light, detail sharpness,
  screen colour bleeding, denoise, shadow rays.
* **Directional Light** — enable, cast shadows, color, intensity, direction X/Y.
* **Clipping Planes** (Near / Far) and the **Clear Color** (background).

**Reset Rendering to Global Values** copies the current global values in.

**Cutscene section** — if the level contains placed **cinema** volumes, a
*Cutscene* header lists each of them with its path and position and lets you set
**Auto Play**, **Play Once**, **Trigger On Overlap** and, when overlap is on, the
**Trigger Tag** and the **Trigger Size** — the width and height of the trigger box in
pixels, centered on the placement (drawn in the viewport). An empty tag lets any entity
trigger the cinema.

All World Settings are saved inside the `.icemap`. They are applied automatically
when the level loads and when you press PLAY — and while Play is running, editing
any of them re-applies to the live world immediately. Any edit here also marks the
level dirty and records an undo step.

---

## 9. The Console

The **Console** (`Window → Show Console`, or the bottom-dock tab) shows engine and
game logs and lets you run commands. It tabs with the Content Browser by default.

### 9.1 Menu bar

* **Edit** — Copy (`Ctrl+C`), Copy Visible, Select All (`Ctrl+A`), Save Log…,
  Save Visible Log…, Clear (`Ctrl+L`). Items grey out when they have nothing to
  act on.
* **View** — toggles for **Auto-scroll**, **Show Timestamps**, **Word Wrap**,
  **Collapse Repeats** (fold identical consecutive lines into an `(xN)` counter),
  and the **Buffer Limit (lines)** — the maximum number of retained lines,
  100–50000, default 2000.

All of these preferences persist in `Config/Editor.json`.

### 9.2 Toolbar & filters

| Control | Function |
| ------- | -------- |
| **Pause / Resume** | Freeze incoming logs. They are buffered while paused (up to the same buffer limit) and flushed on resume. |
| **Clear** | Empty the log (`Ctrl+L`). |
| **Auto-scroll** | Stick to the newest line. Scrolling up with the wheel releases the stick; scrolling back to the bottom re-arms it. |
| **Trace / Info / Warn / Error** | Per-level toggle buttons with live counts, tinted by level. Left-click toggles a level; **right-click solos** just that level. |
| **Filter…** | Live, case-insensitive substring filter over the message text. |
| **.\*** | Toggle **regex** mode for the filter (ECMAScript, case-insensitive). An invalid pattern simply matches nothing until you fix it. |
| **[category]** | When you filter by a row's leading bracketed tag from its context menu, a chip appears here with an `x` to remove it. |

### 9.3 The log list

Each row is prefixed with a level letter (`T`, `I`, `W`, `E`), optionally a
timestamp (`HH:MM:SS.mmm`), and gets a `(xN)` suffix when repeats are collapsed.
Text is coloured by level — Trace grey, Info white, Warn amber, Error red — and
Warn/Error rows also get a tinted row background so they stand out while scrolling.

* **Click** to select a line; `Ctrl+Click` adds individual lines, `Shift+Click`
  extends a range, and dragging selects a range (auto-scrolling past the edges).
* **Double-click** copies that line.
* **F3 / Shift+F3** jump to the next/previous line matching the current filter,
  scrolling it into view and selecting it.
* **Right-click** a row for: Copy, Copy Visible, Select All, **Filter by
  category** (only when the message starts with a bracketed tag), **Hide this
  message** (permanently hides every line with that exact text for this session),
  **Open source** (`file:line` — parsed out of the message and opened in the
  matching editor), Save Log…, Save Visible Log…, and Clear.

The **status bar** at the bottom reports Total / Shown counts, per-level counts
(T/I/W/E, with warn and error highlighted when non-zero), the number of selected
lines, and a `[PAUSED]` badge when paused.

Long logs stay responsive: rows are clipped to what is visible, and the filtered
view is cached and only rebuilt when the log or a filter actually changes.

### 9.4 The input bar & commands

The bottom input line runs code or commands. A **language button** cycles the input
mode between **Lua**, **Py** (Python) and **Sh** (system shell) — the default is
**Sh** — and plain input runs in the selected language. **Up/Down** browse the
input history (the last 200 entries), **Esc** clears the field, and **Enter** or
the **Execute** button runs it. Focus returns to the field after each run.

Lines beginning with `/` (or `:`) are **console commands**:

| Command | Effect |
| ------- | ------ |
| `/clear`, `/cls` | Clear all logs. |
| `/help`, `/?` | List the commands. |
| `/pause`, `/resume` | Pause/resume incoming logs. |
| `/filter <text>` | Set the quick filter. |
| `/level <T\|I\|W\|E\|*>` | Solo a log level (`*` shows all). |
| `/save` | Save the full log to a file. |
| `/echo <text>` | Print text. |
| `/lua <code>` | Run a line of Lua. |
| `/py <code>` (`/python`) | Run a line of Python. |
| `/sh <command>` (`/cmd`, `/shell`, `/bash`) | Run a system shell command (supports pipes, `&&`, `.bat`, …). Output and the exit code are echoed into the log. |
| `/cd [dir]`, `/pwd` (`/cwd`) | Change / print the shell working directory. `~` and relative paths are resolved; the directory persists between commands. |
| `/mode <lua\|py\|sh>` | Set the default language for plain input. |

An unknown command prints a warning pointing at `/help`.

> The Lua and Python languages themselves are documented in the
> [Lua API](LuaAPI-EN-DOC.md) and [Python API](PythonAPI-EN-DOC.md). The console is
> just one place to invoke them. Python is only available in the desktop editor — the
> Android editor and shipped games have none, and **Py** input there only reports that.

> The **Console** panel here is the editor's log view. The separate in-game
> **developer console** (an overlay your shipped game can open at runtime) is part
> of the runtime, not this editor panel.

### 9.5 Where console output comes from

The Console is wired in as a **log sink** on both engine loggers at trace level, so
it receives everything the engine and your game emit — including messages logged
from Lua and Python and from plugins. Each line arrives already formatted as
`[HH:MM:SS] [logger] message`, which is what the *Filter by category* action reads
its tag from.

Log entries are captured on whatever thread produced them and merged under a lock,
so background work (asset loading, builds, the network threads) shows up safely and
in order.

---

## 10. Preferences

**Edit → Preferences** opens the editor's settings window. It is organized into
**nine tabs** — plus a [Plugins](#1010-plugins) tab while a loaded plugin adds settings — and
each tab ends with three buttons:

* **Save** — write that tab's settings to disk (`Config/Engine.json`, or
  `Config/CollisionGroups.json` for the Collision tab; the Engine tab's start level goes to
  the project's `.iceproject`) so they persist.
* **Apply** — apply that tab's settings to the running editor immediately.
* **Reset** — restore that tab's defaults.

Below the tabs, three window-wide buttons act on **every** tab at once:
**Save All**, **Apply All** and **Reset All to Defaults** (which resets, saves and
applies in one step).

Some settings note that they need a **restart** to take effect — the shader-limit values
on the Optimization tab, the physics worker-thread count and **Deterministic Lua**. Switching anti-aliasing
to or from MSAA shows the same note, but the new mode is in fact applied as soon as you press
**Apply**.

### 10.1 Engine

**Start Level** — the level the project starts on: game builds start the game on it, and
the editor opens it when you open the project from the launcher.

* **Use Current Level** — on by default. The start level is the level you have open, so
  opening another level makes that one the start level. A project made from a launcher
  example starts with it off and the example's start level picked
  ([Getting Started → New Project](Getting-Started-EN-DOC.md#33-new-project)).
* Turn it off and a **Level** picker appears: the `.icemap` you choose stays the start level
  whatever level you are editing. Renaming or moving it in the Content Browser updates the
  setting. While no level is chosen, or its file is gone, the tab shows a warning and a
  build stops at once with an error instead of shipping a game that starts without a
  level.
* **Apply** makes builds in this editor session use the setting; **Save** (or **Save All**)
  also writes it to the project's `.iceproject` as `StartScene` and
  `UseCurrentLevelAsStartScene`, the one place the start level is kept.

Window and top-level performance:

* **Window Width / Height**, **Target FPS** (0–500, 0 = no limit) — the frame cap of the game and of the editor
  itself. With VSync on it only matters below the display's refresh rate, and on the Web it does not apply: the
  browser paces frames there. During Play, `Settings.SetFPSLimit` changes the cap, and Play start and Stop bring
  back the value set here.
* **Max Delta Time** (0.01–1 s, 0.1 s by default) — the longest step of game time one frame may take. A longer
  frame — a freeze, a level load, a slow device — counts as only this long, so the game slows down for that moment
  instead of jumping ahead: scripts, physics, animations, FX, tweens, timers, coroutines and widgets get the same
  shortened step on every platform, the Web included, in Play and in a built game. `GetFPS`, `GetFrameTime`, the
  profiler, Adaptive Quality and networking keep the real frame time. Saved as `Engine.MaxDeltaTime` in
  `Config/Engine.json` and applied as soon as you press **Apply**
  ([Engine → Time, pause & suspend](Engine-EN-DOC.md#26-time-pause--suspend)).
* **Resizable Window**, **Minimum Window Width / Height** (0 = no limit), **Always on Top** and **Confine Cursor to
  Window** — how the window of a built game starts out. They are stored in `Config/Engine.json` (`WindowResizable`,
  `WindowMinWidth`, `WindowMinHeight`, `WindowAlwaysOnTop`, `ConfineCursor`) and are not applied to the editor. A
  platform that cannot do one of them skips it — always-on-top under Wayland, all of them on the Web, phones and
  Xbox. Scripts change them at runtime with the `System` window functions and `SetCursorConfined`
  ([Lua API → System](LuaAPI-EN-DOC.md#77-system--operating-system-and-window)).
* **Render Scale** (1–200 %) — internal resolution multiplier (upscale/downscale).
* **VSync**, **Low Latency Mode**, **Project Pre-Warm on Startup** (warm caches at
  load).
* **HDR10** output where supported, with **paper-white** (80–400 nits) and
  **max luminance** (400–10000 nits). It applies immediately — in the editor as well as
  in a built game — so the whole editor window and the viewport are presented through
  the HDR10 signal, and a status line reports whether the swapchain actually got an HDR
  surface. See [Graphics → HDR10 output](Graphics-EN-DOC.md#103-hdr10-output).
* **Window Mode** — Windowed / Fullscreen / Borderless.
* **Anti-Aliasing** — Off, FXAA (Post), MSAA 2×/4×/8×, SSAA 2×/4×. Switching to or
  from MSAA shows a restart note, yet the new mode takes effect as soon as it is applied;
  MSAA also exposes **MSAA Alpha-To-Coverage**.
* **Upscaling** — **FSR** (AMD FidelityFX Super Resolution 1.0) or **NIS**
  (NVIDIA Image Scaling), with a quality preset (Ultra Performance 33 % / Performance
  50 % / Balanced 59 % / Quality 67 % / Ultra Quality 77 % / Native 100 %), a
  **Sharpening** toggle and its 0–1 strength. Off by default. This is
  **Vulkan / Direct3D 12 / Metal / WebGPU only and gated on the GPU** — NIS additionally
  requires an NVIDIA card — and
  the section shows why it is unavailable when it is. The preset multiplies with Render
  Scale and the SSAA modes, and the panel prints the resulting internal resolution. See
  [Graphics → Upscaling](Graphics-EN-DOC.md#102-upscaling-fsr--nis).
* **Adaptive Quality** with a target FPS (30–240) — auto-tunes quality to hold the
  framerate.
* **Auto Detect** — probes the machine and fills in sensible FPS, render scale, AA,
  upscaling, VSync, HDR10, low-latency, pre-warm and audio-quality values.
* **Sound Quality** preset — Very Low (8000 Hz) / Low (16000 Hz) /
  Medium-Low (22050 Hz) / Medium (44100 Hz) / High (48000 Hz) /
  Very High (96000 Hz).
* **Custom Cursor** — a `.ice_sprite` or `.ice_flipbook`, its hotspot X/Y, and a
  scale (0.5–10). It is applied when Play mode starts and in the shipped game.
* **Rich Text → Text Icon Folder** — `Content/UI/Glyphs` by default. The folder where `<icon=name>` and the button
  glyphs of `<action=…>` in [text markup](LuaAPI-EN-DOC.md#83-richtext--text-markup) are looked up by file name
  (`name.ice_sprite`, `name.ice_flipbook`, `name.png`). Scripts can switch it while the game runs
  (`RichText.SetIconFolder`); Play start and Stop bring this value back. Saved as `Engine.TextIconFolder` in
  `Config/Engine.json`.
* **Scripting → Allow Lua Native Modules and Bytecode** — off by default. When on, every
  Lua script, players' mods included, can load native libraries (`package.loadlib`, C modules
  through `require`) and precompiled bytecode, so a mod can run any program on the player's
  computer. Turn it on only if your game needs it; native code of your own is safer in a C++
  plugin. Saved as `Engine.AllowLuaNativeCode` in `Config/Engine.json`; scripts cannot change
  it. See [Lua API → Standard libraries](LuaAPI-EN-DOC.md#standard-libraries).
* **Scripting → Deterministic Lua** — off by default. Uses a fixed Lua hash seed for the
  Game and Widget VMs when they are created or recreated. Saved as `Engine.DeterministicLua`
  in `Config/Engine.json`. Existing VMs keep their seed; restart the editor or game to apply
  the setting to both. With the same build and insertion history, `pairs` repeats the order
  of numeric/string keys. This does not guarantee full cross-platform determinism; table/function
  keys still depend on addresses. Seed the random generator separately; `table.sort` is stable in
  every machine anyway. Fixed hashing weakens protection against deliberately colliding
  keys. See [Lua API → Deterministic Lua and table traversal](LuaAPI-EN-DOC.md#deterministic-lua-and-table-traversal).
* **Scripting → Mods Are Started by the Game** — off by default. When on, the engine still finds
  mods, lists them in the `Mods` API and saves which ones are enabled, but never runs a mod itself:
  the game loads the files of the mods it chooses into an environment of its own, so mod code
  reaches only what the game gives it. Plugins players put into their own `Plugins/` folder
  (macOS, iOS) are not loaded either. Takes effect at the next Play. Saved as
  `Engine.GameStartsMods` in `Config/Engine.json`. See
  [Lua API → Mods started by the game](LuaAPI-EN-DOC.md#mods-started-by-the-game).
* **Scripting → Content Reads Game Scripts** — off by default. When on, `Content` also reads the
  game's own code — `.lua` and `.luac` files, and classes, widgets, levels and effects whole, whose
  data `ReadJson` otherwise returns without the code — for an open game that shows its code, teaches
  programming or gives modders templates; every script, players' mods included, can then read it.
  Scripts in mod folders are readable either way, and a pak encrypted by **Protect Content** never
  gives out its code, even with this on. Saved as `Engine.ContentReadsGameScripts` in
  `Config/Engine.json`; scripts cannot change it. See
  [Lua API → Content](LuaAPI-EN-DOC.md#content--reading-the-games-own-files).
* **Scripting → Input Simulation in Builds** — off by default. When on, a built game accepts the simulated keys,
  mouse, gamepads, touches and actions of the Lua `InputSim` table — for automated tests on phones, the Web or a
  console. In Play in the editor `InputSim` and the Python `inputsim` module always work, whatever this says. Leave it
  off in a release: with it on, every script that reaches `InputSim`, players' mods included, can press keys and
  buttons for the player. Read when the game starts. Saved as `Engine.InputSimulationInBuilds` in
  `Config/Engine.json`; scripts cannot change it. See
  [Lua API → Input simulation](LuaAPI-EN-DOC.md#input-simulation--automated-tests-inputsim).
* **Network → Allow Plain HTTP** — off by default. While it is off, the `Http` module refuses plain
  `http://` addresses on every platform and only `https://` works; turn it on for a test server on the
  local network or an old service without `https://`. When on, game builds for Android, iOS and macOS
  also lift the system block on unencrypted traffic (Android `usesCleartextTraffic`, iOS and macOS
  `NSAllowsArbitraryLoads`, which App Store review asks you to justify); a web page opened over
  `https://` still cannot reach `http://` addresses. Requests over `http://` are not encrypted, so the
  panel shows a warning while the setting is on. Takes effect as soon as it is applied, also during
  Play. Saved as `Engine.AllowPlainHttp` in `Config/Engine.json`; scripts cannot change it. See
  [Lua API → Plain HTTP](LuaAPI-EN-DOC.md#plain-http).

### 10.2 Physics

Global Box2D defaults (a level can override these in [World Settings](#8-world-settings)):
**Pixels Per Meter (PPM)**, **Gravity X/Y**, solver **Sub-steps** (1–16) and
**Fixed Timestep**, and the world flags: **Allow Sleep**, **Continuous Collision**
(CCD), **Restitution Threshold**, **Hit Event Threshold**, **Contact Hertz**,
**Contact Damping Ratio**, **Max Contact Push Speed**, **Maximum Linear Speed**.
These feed directly into the physics world; see
[Graphics → Physics](Graphics-EN-DOC.md#13-physics).

**Physics Worker Threads** controls how many threads Box2D uses to solve a physics
step, counting the main thread. **Auto** (the default) derives a safe value from the
CPU core count — at most 8 on desktop, at most 4 on mobile — and `1` turns physics
multithreading off. Unlike the other fields, this one is engine-global, cannot be
overridden per level, and only takes effect after an engine restart, because the
worker count is fixed when the physics world is created. It pays off in scenes with
many awake bodies and contacts; small scenes see no difference. The Statistics
panel's **Physics World** section reports the count actually in use. Web builds
always run physics single-threaded.

### 10.3 Collision

Manages the **collision groups** and the **collision matrix**:

* Add, rename and remove named collision groups (group `0` is the default and
  cannot be removed).
* The **matrix** is a grid of checkboxes deciding which groups collide with which.
* **Save / Apply / Reset** write `Config/CollisionGroups.json`.

Colliders reference these groups by index; see
[Graphics → Physics](Graphics-EN-DOC.md#13-physics).

### 10.4 Editor

Look-and-feel of the editor itself:

* **Theme** — Dark / Light / **Custom**. Choosing *Custom* seeds the palette from
  the current theme and reveals a full ImGui colour editor grouped into
  **General** (text, disabled text, window/child/popup backgrounds, border, menu
  bar), **Frames** (frame background and its hovered/active states, scrollbar,
  checkmark, slider grab), **Buttons**, **Headers** (header states and separator),
  **Tabs** and **Title** (title bar, active, collapsed).
* **Language** — the editor UI language, from the 15 supported languages.
* **Font** — file (scanned from `Config/Fonts`), size (8–72 px) and colour, with a
  **Refresh** button that rescans the folder. In Play mode it is also the fallback for
  widget text and `Draw.Text` that have no font of their own, until the game assigns a
  font asset with `SystemFont.Set` (see
  [Lua API → SystemFont](LuaAPI-EN-DOC.md#66-systemfont--font-for-the-console-debug-overlays-and-font-less-text)).
* **UI Scale** (1×–4×; on Android `0.40×`–`2.00×`, applied on top of the scale the
  engine picks for the screen — see [The editor on Android](#the-editor-on-android)).
* **Grid** — size (1–1000), line thickness (0.01–1), colour, **Snap to Grid**,
  **Show Grid**.
* **Camera** — editor camera speed, min zoom, max zoom (the two clamp each other)
  and zoom step.
* **Project Thumbnails** — **Thumbnails AutoSave**, on by default. When the editor
  closes, it saves a snapshot of the viewport into the project folder as
  `project_thumbnail.png` (256 × 256) and `project_thumbnail_high.png` (512 × 512) —
  the pictures the launcher shows for the project (see
  [Getting Started → My Projects](Getting-Started-EN-DOC.md#32-my-projects)). Turn it
  off to keep pictures of your own, or a capture you like: the editor then leaves both
  files untouched. Because the snapshot is taken on exit, the switch counts for the
  current session as soon as you press either **Apply** or **Save**; **Save** also
  keeps it for the next sessions.
* **Panel Layout** — **Layout AutoSave**, on by default. While you work and when it
  closes, the editor writes the dock layout of its panels to `imgui.ini` in the project
  folder (see [Panel persistence](#23-panel-persistence)). Turn it off to keep `imgui.ini`
  untouched, for automated runs or a layout you want to keep: the editor still opens with
  the saved layout but no longer writes it. The switch counts for the current session as
  soon as you press **Apply** or **Save**; **Save** also keeps it for the next sessions.
  Python scripts can switch it and **Thumbnails AutoSave** for one session with
  `editor.set_editor_settings` ([Python API](PythonAPI-EN-DOC.md)).

### 10.5 Rendering

Global rendering defaults (a level can override these in
[World Settings](#8-world-settings)):

* **Lighting Mode** (Unlit / Lit).
* When **Lit**: **Lighting Pixel Size** sets the world-space lighting and shadow
  grid (`0` disables it, `1` samples each world pixel); **Lighting Grid Origin**
  sets its lower-left X/Y. Soft lighting keeps discrete pixel steps without
  changing geometry or textures. These fields follow the usual Apply, Save and
  Reset controls and can be overridden per level.
* **Render Backend** — the list depends on the platform and the build: OpenGL 4.6 /
  OpenGL 3.3 (/ Vulkan when compiled in, / Direct3D 12 on Windows when compiled in) on
  Windows and Linux, Metal (native, the default) / Metal (ANGLE) / Metal (MoltenVK)
  on macOS, and Vulkan / OpenGL ES 3.2 on Android. The choice is written to
  `Config/Engine.json` and applied on the next editor start, with an automatic fallback
  chain when the selected backend is not available on the machine. On Android a project
  that does not record Vulkan — every project brought over from a desktop, for example —
  opens on OpenGL ES 3.2, and saving the preferences on the phone keeps that desktop
  renderer in `Config/Engine.json` unless you switch the phone to Vulkan, so the project
  still opens on its own renderer when it goes back to the PC. Switching the phone from
  Vulkan back to OpenGL ES 3.2 clears the recorded renderer, so the next desktop start
  picks the best one again by itself. If Vulkan cannot start on the device, the editor
  falls back to OpenGL ES 3.2 on its own, and to OpenGL ES 3.0 on a GPU without ES 3.2.
* **Active renderer** — read-only: the backend the editor is rendering with *right now*,
  and the **GPU** behind it. A project that has never recorded a renderer gets one the
  first time it is opened on a desktop, by probing the platform chain from the top
  (Windows: Direct3D 12 → Vulkan → OpenGL 4.6 → OpenGL 3.3; Linux: Vulkan → OpenGL 4.6 →
  OpenGL 3.3; macOS: Metal → Metal (MoltenVK) → Metal (ANGLE)) — new projects already
  carry the probe result from the moment the Launcher creates them, on Android too, where
  the Launcher probes Vulkan → OpenGL ES 3.2 → OpenGL ES 3.0. When the combo above
  names something other than the active renderer, a reminder to restart the editor
  appears under this line. The details are in
  [Graphics → Backends & platforms](Graphics-EN-DOC.md#22-backends--platforms).
* When **Lit**: **Ambient** color & intensity; **2D Shadows** (enable, ray quality,
  softness, intensity, bias, PCF samples, directional length and depth fade,
  colliders-block-shadows); **Ray Tracing** (when supported); **Directional Light**
  (enable, cast shadows, color, intensity, direction).
* **Clipping Planes** (Near / Far) and the **Clear Color** (background).
* **Render Layers** — **Layer Names** lists the 32 render layers. Layer 0 is always
  **Default**; give the others names (unused ones stay empty, names are unique and ignore
  letter case). Objects are put on layers in their **Render Layers** field and every
  camera chooses which layers it draws — see
  [Graphics → Render layers and render to texture](Graphics-EN-DOC.md#111-render-layers-and-render-to-texture).
  Objects store layer numbers, so renaming a layer keeps them on it. The names are saved
  in `Config/Engine.json` → `Rendering` → `RenderLayers`.
* **Pixel Perfect** — **Enabled** draws the game at a fixed **Virtual Resolution**
  enlarged by a whole number (Play and builds only). **Method**: **Low-resolution buffer**
  (pixelated rotation and scaling) or **Full resolution** (the camera and objects snap to
  the game pixel grid, rotation stays smooth). **Fill**: **Bars** in the **Bar Color**
  or **Expand view** to the window. **Screen UI** in **Full resolution** or **Virtual
  resolution**, and **Smooth Camera** to scroll by screen pixels. The settings are saved
  in `Config/Engine.json` → `Rendering` → `PixelPerfect` — see
  [Graphics → Pixel-perfect rendering](Graphics-EN-DOC.md#112-pixel-perfect-rendering).

The full meaning of each is in the
[Graphics, Rendering & Physics](Graphics-EN-DOC.md) document.

### 10.6 Optimization

Tuning knobs for the renderer and memory:

* **Culling** — cull padding in pixels, and culling mode (**AABB (Default)** /
  **PerPixel (Precise)**).
* **Batching** — max quads / particles / instances per batch.
* **Texture Slots** — max texture units for the GL and GLES backends.
* **Lighting Limits** — max active point lights.
* **Cameras Rendering to Textures** — **Max Cameras per Frame**: how many cameras with a
  Render Target may draw in one frame (default 4, `0` = no limit); when more are due,
  the ones that waited longest go first. Applies at once; games can change it with
  `Settings.SetMaxTargetCamerasPerFrame`.
* **Debug** — the debug vertex buffer size.
* **Texture Atlas** — atlas page size, max sprite size, max texture size. Below the two
  atlas sizes the tab shows how much VRAM one page uses, warns when the page size is
  above the GPU texture limit, and notes when Max Sprite Size is larger than a page can
  hold.
* **Suspend** — **Is Suspended**: when on (the default behaviour), the app pauses
  update, render and audio while the window is unfocused, minimized or
  backgrounded, on all seven platforms (except during an active network session, which
  keeps running); when off, the game keeps running and playing audio without focus. Also
  scriptable via `Settings.SetIsSuspended`.
* **Lua Garbage Collector** — the collector of both script VMs (game and UI):
  * **GC Preset** — **Default (generational)** for most games, **Low memory
    (incremental)** with pause 150 and step multiplier 300. Compare it on your workload:
    memory use and CPU time can increase or decrease; lower peak memory is not guaranteed.
    **Throughput (generational)** for less collector time at a higher memory
    cost, or **Custom**.
  * With **Custom**: the **GC Mode** (Generational / Incremental) and the six Lua 5.5
    parameters — **Minor Multiplier**, **Minor-to-Major Threshold** and
    **Major-to-Minor Threshold** for generational mode; **Pause**, **Step Multiplier**
    and **Step Size** for incremental mode and major collections. Every field has a
    tooltip with its meaning and the Lua default.
  * **Full Collection on Level Load** — collects both VMs right after a level loads
    (on by default), so the previous level's garbage is not collected during play.
  * **Idle-Frame GC Budget** — up to this many milliseconds of collector work in the
    spare time of each frame, before the frame limiter sleeps (0 = off). Needs an FPS
    limit; no effect on the Web.
  * **Pooled Allocator** — serves small Lua allocations from per-VM pools (on by
    default, 20–30% faster allocation-heavy scripts); can be switched at any time.
  * **Live statistics** of each VM (memory, mode, pool usage), the duration of the last
    full collection and of the last idle-frame GC slice, and a **Collect Now** button.
    A warning appears while a game override (Lua API or `GameSettings.json`) is active.

  The values are stored in `Config/Engine.json` → `Optimization` → `LuaGC` and apply
  immediately with **Apply**, without a restart. Games can change them at runtime with
  `Settings.SetLuaGCPreset` and related functions ([Lua API → 24](LuaAPI-EN-DOC.md#lua-garbage-collector)).
* A read-out of the compile-time **Hard Caps** the engine enforces (max point
  lights, max texture slots).

Changing texture slots, point-light limits, the debug buffer, atlas sizes or any
batch size shows an amber "requires engine restart" note, because those values are
baked into the shaders at startup.

### 10.7 Audio

The project's mixer. The shipped game starts from these values:

* **Master Controls** — Mute All, Master Volume, Global Gain (0–2).
* **Group Volumes** — Music, SFX, Voice, Ambient, UI. The game's own options menu can change
  them per player (`Settings.SetMusicVolume` …).
* **Voices** — **Max Voices**: how many sounds may play at once (0 = unlimited). At the limit
  the least important sound (lowest Priority, then the oldest) makes room for a new one; music
  and editor previews do not count.
* **Game Pause & Time Scale** — two switches per group: **Pauses With Game** (sounds playing
  when the game pauses freeze and continue afterwards) and **Follows Time Scale** (the pitch
  follows the game time scale, so slow motion lowers it). Both are off by default; a sound asset
  can override them for one sound.
* **3D Audio** — Spatial Audio toggle and, when on, Doppler Factor, Speed of Sound (m/s,
  converted with the physics pixels-per-meter), **Automatic Doppler Velocity** (velocities are
  calculated from movement every frame) and the default attenuation min/max distance and
  rolloff that new sound assets start with.
* **Occlusion** — how walls muffle 3D sounds that have *Occlusion* enabled: on/off, which
  collision groups block sound (All Groups or a selection), Static Colliders Only, the volume
  and low-pass of a fully occluded sound, how much each obstacle adds, the smoothing time and
  how often the raycasts run.
* **Group Bus Effects** — a full effect chain (the same fourteen stages as a sound asset) for
  each group bus; Master processes the whole mix.
* **Ducking** — rules that lower one group while another is audible: the group to lower, the
  group that triggers it, amount, attack, release and threshold. A rule that uses the same
  group twice is ignored and marked.
* **Mixer Snapshots** — named mixes with a fade time and, for each group, a volume and optional
  replacement bus effects. Scripts apply them by name (`Audio.ApplySnapshot`) and View assets
  apply them as audio zones. Names must be unique.
* **External Audio Routing** — which group's volume and mute also apply to **video** sound and to
  incoming network **voice chat** (Master by default).
* **Platform** — the **iOS Audio Session**: Playback (always audible, stops other apps' audio),
  Ambient (mixes with other apps and follows the silent switch) or Solo Ambient (follows the
  silent switch and stops other apps' audio).
* An **Audio Info** read-out of the active device name, sample rate and channel
  count (shown once the audio system is initialized).

When Play stops, every change a script made to the mixer — group volumes, bus effects, ducking,
snapshots, voice limit — returns to these values. The live mix can be watched and tested in the
[Audio Mixer](#the-audio-mixer-panel).

### 10.8 Accessibility

A broad accessibility suite (master **Enable Accessibility Features** toggle, then):
Gamma, Contrast with its **Contrast Pivot**, Brightness, Saturation; **Field of View (Lens)** with its angle
slider; **Colorblind** mode (Protanopia /
Deuteranopia / Tritanopia / Achromatopsia) with strength; a
**Dyslexia-Friendly Font**; **Text-to-Speech** (enable, rate, volume, pitch);
**Game Speed** (0.25×–2×, applied to gameplay delta time); and **Force Mono Audio**.
These settings are exposed to games so they can honor the player's accessibility
choices.

**Contrast** turns the tones around the **Contrast Pivot**: darker tones get darker, lighter
ones lighter, and the curve bends smoothly into both ends, so pure black and white stay in
place and no shade is cut off into flat black or white. The pivot (0.5 by default) is the tone
that does not move; a dark game sets it to the middle tone of its own picture (for example
0.1), so a player who raises the contrast gets a crisper picture instead of a darker one
([Lua API → Accessibility](LuaAPI-EN-DOC.md#accessibility)).

The colour pass applies the tone first — Saturation, Contrast, Brightness, Gamma — and then
the **Colorblind** correction of the resulting colours. **Filters on UI** decides which of
these filters also reach the interface drawn after post-processing — script `Draw`
geometry on the `overlay` layer, widgets that are not *Post Processed*, the on-screen
keyboard and the cinema overlay: **None**, **Colorblind Correction Only** (gamma,
contrast, brightness and saturation stay on the world — a brightness setting that leaves
the HUD as designed) or **All Filters** (the default). Widgets marked *Post Processed* are
part of the scene and always get every filter, and so do full-screen videos that are not
post-processed. The filters the world shares with the interface run once over the
finished frame — world, videos and UI together — so translucent panels, fades and the
edges of text are corrected exactly like the rest of the picture. The **Field of View**
lens never bends the interface. The bars around a pixel-perfect game image and the
split-screen dividers stay as they are, and cameras that render into a texture get no
accessibility filters. The editor recolours its own interface with all active filters.
Games change the choice at run time with `Settings.SetUIFilters`
([Lua API → Accessibility](LuaAPI-EN-DOC.md#accessibility)).

**Field of View** is a lens, not a camera frustum. The 2D camera stays
orthographic, so culling, lighting, physics and screen-to-world math are all
untouched — the slider drives a screen-space lens warp instead. `90°` is neutral,
above `90°` the frame bulges outward (wide angle, barrel distortion), below `90°`
it pinches inward (telephoto, pincushion); the range is `60°–120°`. The warp is
aspect-corrected, so the same value looks the same at 16:9, 21:9 and portrait
mobile, and the frame is kept completely filled — no smeared edges, no black bars.
It runs as one full-screen pass at the end of the post-process chain on every
render backend, activates the post-process path on its own (so it works in a level
with no post-process volume) and is skipped entirely while the toggle is off.
Widget elements are composited after post-processing unless marked
*Post Processed*, so the HUD is not distorted. Being a screen-space warp, mouse
coordinates are not re-projected: at high angles the cursor and the picked world
point drift apart near the frame corners, exactly like the Heat Haze and
Underwater post effects.

The **Dyslexia Font Path** points at a `.ttf`/`.otf` inside the project's
`Content/` folder (picked via the asset picker; stored Content-relative, but
`Content/`-prefixed and absolute paths work too). When active, the editor's own
UI font is rebuilt with the dyslexia font as primary (the regular editor font
stays merged in as a glyph fallback), and every font used by game text
rendering — widget elements with or without custom fonts, tooltips, dropdown
lists — is overridden in both the editor viewport and the running game.

With **Text-to-Speech** enabled, the editor reads hovered UI text and tooltips
aloud after a short dwell; in play mode and in the packaged game the widget runtime
automatically speaks the widget element under the cursor (including
non-interactable text labels), tooltips, hovered dropdown options, and the element
focused with gamepad/keyboard navigation. Both features follow `Config/Engine.json`,
so a shipped game picks them up automatically — press **Save** (or **Save All**) so
the values persist beyond the current editor session.

### 10.9 Network

Default values for the multiplayer subsystem while you work in the editor — they apply to
the [Network Manager](#11-network-manager-enet) and to Play mode. They are not shipped: a game
build drops this section from `Config/Engine.json`, so a game starts from the engine's
built-in defaults and configures networking from script
([Engine → Network quick reference](Engine-EN-DOC.md#513-network-quick-reference)). Grouped
into:

* **Server Settings** — max players, port.
* **Connection Settings** — server IP, timeout.
* **Reconnection** — enable, max attempts, interval.
* **Performance** — tick rate, snapshot rate, interpolation delay.
* **Security** — password, whitelist, entity validation, max entity speed.
* **Voice Chat** — enable, proximity mode, proximity range, activity timeout, max
  relayed voice players.
* **Advanced** — dedicated-server mode, **WebSocket Port (0 = Off)** for web
  clients, **Trust Model** (*Competitive (Authoritative)* / *Co-op (Trusted
  Peers)*), lag compensation, delta compression, prediction, max history duration.
* **Moderation** — profanity filter, chat cooldown, chat burst limit, chat rate
  window.
* **Limits** — max chat history, max entity history, max rate-limit violations.
* **Live Status** — role, players online, capacity and ping while a session is
  running; otherwise a note that the network is not active.

The **live** test client/host is the [Network Manager](#11-network-manager-enet).

### 10.10 Plugins

This tab follows the nine built-in ones as soon as a loaded native plugin declares settings or
registers a settings page of its own
([Plugins & Mods → Engine settings](Plugins-And-Mods-EN-DOC.md#3143-engine-settings)). Each
such plugin gets a collapsible section — titled with the category its settings declare, or with
its name — holding the fields generated from its declaration and, below them, its own pages. The
**Settings** button of a plugin's row in the Plugins & Mods panel opens this tab at that
plugin's section.

The tab's buttons act on every plugin section: **Save** writes the values to the `Plugins`
section of `Config/Engine.json`, which a game build keeps, so the plugin finds the same values
in the shipped game; **Apply** makes the edited values live and tells each plugin about its
changes; **Reset** puts the fields back to their defaults until you apply or save them.
**Save All**, **Apply All** and **Reset All to Defaults** include the plugin settings too.

---

## 11. Network Manager (ENet)

**Tools → Network Manager (ENet)** opens a live multiplayer test harness built on
ENet. Its own menu bar has **Network → Clear Log**, and the window has two top-level
tabs.

**Test Network** — host or join a session and exercise it:

* A coloured **Status** line: *Offline*, *Connecting…*, *Reconnecting…*,
  *Connection Failed*, *Connected* or *Server Running*.
* **Mode** radio buttons — **Offline / Host / Client / Host Online / Join by Code**.
  * **Host** and **Client** are the classic direct session: hosting exposes **Max
    Players**, joining exposes **Server IP**; both expose **Port** (1024–65535) and a
    masked **Password**.
  * **Host Online** and **Join by Code** test
    [online rooms](Engine-EN-DOC.md#510-server-discovery--nat-traversal) — there is no
    port or IP to enter. Both show **Connection Method** (**Auto / Serverless P2P /
    Rendezvous Server**), the **Rendezvous Server** address (host or host:port; hidden
    for serverless P2P), **Local Network Discovery** (hidden for the rendezvous server)
    and **Password**. **Host Online** adds **Max Players**, an optional fixed **Room
    Code** (empty = a random code) and **Public Room**; the session port is picked
    automatically. **Join by Code** takes the friend's **Room Code**.

  All of these lock while a session is up.
* **Start Server** / **Connect** / **Host Online** / **Join Room**, and **Stop Server** /
  **Disconnect** (red) once connected; while a join is still in progress the button
  reads **Cancel**. Connect/host events and online errors are echoed into the chat log
  as system messages, including the room code as soon as the room is ready.
* An **online status** block while a room session runs: the **Online** state
  (registering, hosting, searching, punching, connecting, connected, …), the
  **Connection Method**, the **Public Address** the internet sees for this machine,
  **DHT Nodes** with *reachable* / *not reached yet* (serverless P2P), the **Room Code**
  with a **Copy** button, the **Route** to the host (client), the **NAT Type** and, on
  the host, **Router Port Mapping** (the UPnP / NAT-PMP result with the mapped address).
* **Local Rendezvous Server** — a collapsible section that starts a rendezvous server
  inside the editor (UDP 7790–7791, relays 7800–7899, web gateway 7792/7793) to test the
  rendezvous backend on one machine or in the local network; while it runs it shows
  *Rooms / Relays / Web players* and a stop button. Enter `127.0.0.1` as the
  **Rendezvous Server** to use it.
* Four inner tabs:
  * **Chat** — a message log with a **Mode** selector: **Public / Channel / DM**.
    Channel mode adds a channel name field with **Join** and **Leave** and lists the
    channels you are in; DM mode adds a target player name. Messages are
    colour-coded by kind (system, public, `#channel`, private) and the view
    auto-scrolls.
  * **Peers** — as a server, the connected players with per-peer **Kick**, **Ban**
    and **Mute Voice**; as a client, the server address and your round-trip time.
  * **Stats** — connection type, ping, tick rate, snapshot rate, bytes sent and
    received, peer count, entity count, server time and interpolation delay, plus
    the feature flags. As a server it also gives live sliders and checkboxes for
    **Tick Rate** (1–128), **Snapshot Rate** (1–60), **Delta Compression**,
    **Prediction** and **Entity Validation**.
  * **Voice** — only present when voice chat is enabled in the config: enable/mute
    yourself, and per-player mute, volume (0–2) and a *transmitting* indicator.
* **Rollback Diagnostics** — a collapsible section that reports the rollback
  netcode state when it is running: synchronizing/running, local player handle,
  player count, current and confirmed frame, predicted frames, rollbacks per second,
  average and maximum rollback depth, and frame advantage.

Sessions started while the game runs in **Play** mode — by scripts or from this panel
— are closed when you press **Stop**, and so is a local rendezvous server started during
Play; a session or server that was already running before Play keeps running.

**Network Profiler** — a second tab that shows the engine's network profiler, the same
one behind the Debug-runtime overlay, Lua's `NetworkProfiler.*` and Python's
`engine.network_*()`. It is always active in the editor and counts every session,
whoever started it. Its graphs are sampled a few times a second:

* **Toolbar** — **Pause** freezes the graphs; **Reset** zeroes the profiler totals,
  per-type statistics and history together with the graphs (a running trace keeps
  recording); **Save Report** writes a JSON snapshot; **Open Folder** opens
  `Tools/Helpers/NetworkProfiler/`. Below it are the **trace controls**: a *[REC]* /
  *Idle* indicator with the running trace's name and length, an optional **trace name**
  and **Start Trace** / **Stop Trace**. A stopped trace is saved as JSON to the same
  folder, and the last written file is shown under the toolbar.
* **Latency** — ping (green/amber/red by threshold): the round-trip time to the host
  on a client, the average round-trip time to the connected clients on a server;
  interpolation delay and time-sync offset for clients, plus a ping graph.
* **Bandwidth** — payload bytes sent/received and current send/receive rates with two
  rate graphs, then the **wire** counters: what ENet actually sent and received on the
  UDP socket (after packet compression, with protocol headers, acknowledgements and
  pings), their rates and the **Wire / Payload** ratio — below 1 packet compression
  pays off, above 1 many small messages drown in protocol overhead.
* **Packets & Tick** — packets sent/received, the packet rate (with a graph), tick
  rate and snapshot rate.
* **Message Types** — a sortable table of every message type with traffic: channel,
  packets and bytes in each direction, average and **maximum** message size, and its
  share of the traffic. A maximum above the ENet MTU (about 1400 bytes) turns amber —
  such messages are split into fragments.
* **Channels** — the same traffic per ENet channel (control, state, input, voice).
* **Entity Sync** — replicated entity count (with a graph) and, as a server,
  connected peers against capacity.
* **Features** — lag compensation, delta compression, packet compression, prediction,
  entity validation and encryption, plus a dedicated-server badge.
* **Peer Statistics** — an expandable node per connection (every client on a server,
  the host link on a client) with uptime, RTT, packet loss, packets lost and bytes
  sent/received.
* **Traces** — the network traces recorded in this session, newest first, with
  duration, average and peak TX/RX and the number of spike seconds; hover a name for
  its file.

> The network configuration defaults live in
> [Preferences → Network](#109-network); the gameplay-facing networking API is in
> the [Lua API](LuaAPI-EN-DOC.md). The scriptable `NetworkProfiler.*` surface that
> mirrors this panel is listed in the [Hot-Keys](#131-hot-keys) panel, and the
> Python functions are in [Python API → Network profiler](PythonAPI-EN-DOC.md#78-network-profiler).

---

## 12. Remote Preview

**Tools → Remote Preview** (and the toolbar button) streams the running game to an
**Android device over USB**, with touch and motion input sent back — ideal for
testing mobile controls without a full build. The feature is **not available on
macOS or in the Android editor** (on the device itself Play mode already is the preview).

**How it works.** The editor runs a small TCP server that binds to **localhost
only**, and a companion Android app connects to it through `adb reverse`. While Play
mode runs, the editor sends JPEG frames, game audio and haptics to the device, and the
device sends touch, accelerometer and gyroscope events back into the engine's input
system. Nothing is streamed in edit mode — enter Play mode to see a picture.

**Haptics.** While a device is connected, `PlayHaptic`, `PlayHapticPreset`,
`PlayHapticPattern` and `StopHaptic` are routed to the phone's own vibration motor
instead of the desktop, and `IsHapticSupported()` reports `true` so the usual
`if IsHapticSupported() then …` guard in game code does not skip them. Strength,
presets and looping waveforms all cross the wire, so mobile vibration can be tuned
from the editor without a full build. The routing is torn down — with a stop command
sent first — the moment the device disconnects or Play mode ends, and the local
backend takes over again.

The panel shows:

* **Status** — *Stopped*, *Waiting for device…*, *Handshaking…* or
  *Device Connected*, colour-coded.
* **Port** (1024–65535, default 7780). If the port is busy the server tries the next
  15 ports automatically and reports the one it actually bound.
* **Stream FPS** (10–60), **JPEG Quality** (10–100) and **Resolution Scale**
  (0.1–1.0, default 0.5) to trade bandwidth for fidelity.
* **Start Server** / **Stop Server**.
* When running: the `adb reverse tcp:<port> tcp:<port>` command, and a one-click
  **Deploy to Device** button.
* When connected: the device's live **Stream FPS**, **Bandwidth**, and — only while frames are
  actually being skipped — an amber **Dropped** counter.

**Deploy to Device** does the whole set-up in one step, reporting progress inline:

1. Verifies that `adb` is on `PATH` (and tells you to install the Android SDK
   Platform-Tools if not).
2. Detects an authorized device (and tells you if the USB-debugging prompt is still
   pending).
3. Runs `adb reverse` for the bound port.
4. Makes sure the **IceBoxEngine Preview** companion APK is present — the engine normally
   ships it pre-built in `Tools/IceBoxPreview`, and only builds it there itself
   (which needs an Android SDK and can take a few minutes) when no pre-built one
   is available — then installs or updates it on the device, reinstalling from
   scratch if the signatures don't match.
5. Force-stops any previous instance, launches the companion with the port, and
   waits up to 25 seconds for the handshake.

The connection is kept alive with a heartbeat and drops cleanly if the device goes
away. The toolbar [Remote Preview button](#46-remote-preview-button) starts/stops the
same server and reflects the connection state.

---

## 13. The Help panels

### 13.1 Hot-Keys

**Help → Hot-Keys** opens a tabbed shortcut reference. Six tabs:

* **Editor** — file (`Ctrl+S`, `Alt+F4`), edit (`Ctrl+Z/Y/R`, `Del`), selection
  (`F`, `Ctrl+Click`, LMB-drag marquee).
* **Play Mode** — `F5` pause/resume, `F3` toggle Play, `F2` toggle free camera
  (Eject), `Shift+F1` toggle the editor cursor (pointer to the editor or back to
  the game), and the Lua Script Debugger keys: `F9` toggle a breakpoint, `F5`
  continue, `F10` / `F11` / `Shift+F11` step over / into / out.
* **Viewport** — gizmos (`Q/E/R`), camera (`RMB+WASD`, scroll, `Shift+Scroll`),
  mouse (LMB select, RMB context menu).
* **Tilemap Editor** — paint/erase/fill/pick (tiles, or terrains in the Terrains mode
  of the palette), region/stamp, tile rotation (`Q`/`E`, `Ctrl+Q`/`Ctrl+E`), tile span
  (`Shift+W/A/S/D`, `Shift+Wheel`) and `Ctrl+S` (see the Tilemap Editor in
  [Assets](Assets-EN-DOC.md)).
* **Documentation** — the documentation reader: search (`Ctrl+F`, `Ctrl+Shift+F`,
  `Enter`/`F3`), history (`Alt+←`/`Alt+→`), scrolling, selecting and copying text,
  and text size (`Ctrl+Scroll`, `Ctrl+0`) — see [13.2](#132-documentation).
* **Runtime (Debug)** — not shortcuts but the **runtime debug API surface**: the
  `PrintScreen` / `PrintScreenEx` / `RemoveScreenMessage` / `ClearScreenMessages` /
  `DrawWorldText` overlay calls, the `GetDebug…` / `ToggleDebug…` flag helpers,
  `IsDebugBuild`, the profiler-trace calls (`StartProfilerTrace`,
  `StopProfilerTrace`, `SaveChromeTrace`), the `SystemFont.*` table that sets the font
  of the developer console and the debug overlays, the whole `NetworkProfiler.*` table,
  and a list of viewers that can open an exported Chrome trace. These are reference for
  scripting — see [Lua API](LuaAPI-EN-DOC.md).

The full shortcut list is reproduced in [Section 15](#15-keyboard--mouse-reference).

### 13.2 Documentation

**Help → Documentation** opens an in-editor Markdown reader for this very
documentation set, so the manuals can be read without leaving the editor.

**Top bar**

* **◀ / ▶** — back / forward through the pages and sections you have visited
  (`Alt+←` / `Alt+→` or the side mouse buttons).
* **Language:** — the reader treats **every sub-folder of `Documentation/`** — the
  engine's and every plugin's — as a language, so adding a folder adds a language, and it
  pre-selects the one matching the current editor language. Switching the language keeps
  the same document (`Editor-EN-DOC.md` → `Editor-RU-DOC.md`) and, when both versions
  have the same headings, the same section.
* **Refresh** — rescans the folder tree and re-reads the open document. Changes saved
  to the open file are also picked up automatically, keeping the reading position, and
  the document list refreshes on its own when the plugins are rescanned.
* **Search:** — case-insensitive search in the open document (`Ctrl+F`). Every hit is
  highlighted, a `current / total` counter shows where you are, the up/down arrows,
  `Enter` / `Shift+Enter` and `F3` / `Shift+F3` jump between matches, and `x` or `Esc`
  clears the search. If nothing matches it says so.
* **− / 100% / +** — text size from 60% to 250% (`Ctrl+Scroll`, `Ctrl+Plus` /
  `Ctrl+Minus`); click the percentage or press `Ctrl+0` to reset it.

**Sidebar** — three tabs:

* **Documents** — the files of the selected language, with a filter box: the engine
  manuals first, then the documentation of each plugin under a heading with its name.
* **Contents** — the open document's headings as a collapsible tree that follows the
  reading position (the current section is highlighted). Click a heading to jump to
  it; the filter box narrows the list, and `+` / `−` expand or collapse every branch.
* **Search** — searches every document of the selected language at once
  (`Ctrl+Shift+F`). Results are grouped by document and show their section and the
  matching line with the hit highlighted; click one to open it at that spot. The first
  600 results are listed.

**What is rendered**

* Markdown with its common extensions: headings, paragraphs, **bold**, *italic*,
  ~~strikethrough~~, `inline code`, links and bare URLs, ordered, unordered and nested
  lists, task lists with check boxes, tables (column alignment is kept), block quotes,
  horizontal rules, HTML entities and the common inline HTML tags (`<kbd>`, `<br>`,
  `<sub>`, `<sup>`, `<mark>`, `<a id="…">`).
* Alerts — `> [!NOTE]`, `> [!TIP]`, `> [!IMPORTANT]`, `> [!WARNING]` and
  `> [!CAUTION]` — as coloured boxes with a translated title.
* Code blocks with syntax highlighting for Lua, Python, C, C++, C#, GLSL, HLSL and other
  C-like languages, JSON, shell / PowerShell, batch, CMake and INI / TOML. Hovering a
  block shows a **Copy** button.
* Wide code blocks and tables scroll sideways on their own (`Shift+Scroll` or their
  scroll bar), so the page itself never needs a horizontal scroll bar.
* Images appear as an image icon with their caption; clicking one opens the image file.
* Emoji are drawn with the Noto Emoji font that ships in `Config/Fonts`
  (`NotoEmoji-Regular.ttf`), so they look the same on every platform (without that file
  the operating system's emoji font is used). Special symbols use the operating
  system's symbol fonts and code its monospace font; a `NotoSansSymbols2-Regular.ttf`,
  `NotoSansSymbols-Regular.ttf` or `NotoSansMono-Regular.ttf` placed in `Config/Fonts`
  is used instead when present.

**Links**

* A section link (`#…`) jumps to its heading and briefly highlights it. A link to
  another `.md` file opens it in the reader, also from another language folder. Web
  and `mailto:` links open in the browser or the mail client, and links to other local
  files open them in their default application. If the target does not exist, a short
  notice says so.
* Hovering a link shows its address in the lower-left corner of the page.
* Hovering a heading shows a **#** to its left: click it to copy a link to that section
  (`Document.md#section`).

**Selecting and copying**

* Drag to select text (in the Android editor dragging scrolls the page instead); a
  double click selects a word, a triple click a whole paragraph, and `Shift+Click`
  extends the selection. `Ctrl+C` copies, `Ctrl+A` selects the whole document.
* Right-click opens a menu with **Copy** and **Select All**, plus **Open Link** /
  **Copy Link Address** over a link, **Copy Code** over a code block and **Copy Link to
  Section** over a heading.

**Moving around** — `↑` / `↓`, `PgUp` / `PgDn`, `Space` / `Shift+Space` and `Home` /
`End` scroll the page; once you have scrolled down, a round **↑** button in the
lower-right corner returns to the top.

The reader remembers the language, the open document, the reading position, the text
size and the sidebar tab between sessions (in `imgui.ini`).

> Any `.md` file you place in `Documentation/EN` (such as this one) appears here
> automatically. If no documentation can be found at all — neither the `Documentation`
> folder nor a plugin's — the panel says so and offers a **Refresh**.

> **Plugin documentation.** A plugin ships its own documentation in
> `Plugins/<Name>/Documentation/<LANG>/` — the same language folders, the same Markdown.
> The panel reads it from the plugins of the open project and from the engine's own
> `Plugins/` folder, so a plugin's reference sits next to the engine manuals: it can be
> searched, its links can be followed, and it switches together with the language. See
> [Plugins & Mods](Plugins-And-Mods-EN-DOC.md#312-shipping-data--visual-script-nodes-with-a-plugin).

### 13.3 About

**Help → About** opens the **About IceBoxEngine** window: the studio name, the
engine name and version, a tagline, the copyright, clickable links (website,
contact email, issue tracker — each opens in your browser or mail client and shows
the target as a tooltip), and a short license summary. Close it with the **Close**
button.

---

## 14. Levels, dialogs & scripts

**Levels.** A level is a `.icemap` file (see [Assets](Assets-EN-DOC.md#419-level-icemap)).
The Viewport title shows the open level and a `*` when it has unsaved changes.
Saving writes the entities, the Outliner's folders and world volumes, the World
Settings and the level script into that one file. The project's start level is kept in
its `.iceproject` as **StartScene**: by default the editor keeps it on the level you have
open, so a build starts the game on that level and reopening the project brings you back
to it. To start on one particular level instead, pick it in
[Preferences → Engine → Start Level](#101-engine).

Creating or opening a level clears the scene and file undo stacks, resets the
Outliner folders and world assets and the World Settings, and fires the
corresponding editor Python events (`scene_new`, `scene_loaded`, `scene_saved`) —
see [Python API](PythonAPI-EN-DOC.md).

**Dialogs.**

| Dialog | When | Buttons |
| ------ | ---- | ------- |
| **New Level** | File → New Level | Folder picker + name + path preview (+ "already exists" warning) → **Create** / **Cancel**. `Enter` creates, `Esc` cancels; **Create** is disabled for an empty name or an existing path. |
| **Open Level** | File → Open Level | `.icemap` picker → **Open** / **Cancel**. **Open** is disabled until an existing file is picked; `Esc` cancels. |
| **Unsaved Changes** | Exit with a dirty level | **Save** (save & quit) / **Don't Save** (quit) / **Cancel**. |

Double-clicking a `.icemap` in the Content Browser opens it directly, without the
dialog.

**Level Script.** **File → Level Script Editor** opens an editor for the level's own
script — the `OnLevelStart()`, `OnLevelUpdate(dt)` and `OnLevelEnd()` callbacks. It
is saved inside the `.icemap`.

* In a **code project** it is a Lua editor with syntax highlighting, a **Save**
  button, a **Compile** button with an inline `OK`/`Error` badge (the failing line
  is marked and the message shown as a tooltip), a cursor position read-out, and the
  shared Lua editing helpers (autocomplete and overlays). Its menu bar offers
  File → Save Level and Edit → Undo/Redo/Copy/Paste.
* In a **visual-scripting project** — or when the level already contains a saved
  graph — the same window hosts a **Visual Script graph** instead, with **Save**,
  **Compile** and a status line; the graph compiles to Lua on save.
* Pressing `Ctrl+S` while the Level Script window is focused **during Play mode**
  hot-reloads the script into the running game instead of saving the level.

**Lua scripts.** A standalone `.lua` asset opens in the **Lua Script Editor** — the
same Lua code editor the Class Editor hosts, on its own: **Save** (`Ctrl+S` while the
window is focused), **Compile** with an inline `OK`/`Error` badge (the failing line is
marked and the message shown as a tooltip), a cursor read-out, and the shared Lua
helpers — undo/redo, search & replace, go-to-line, the function navigator, snippet
templates, autocomplete and optional auto-compile. Each script gets its own dockable
window; closing one with unsaved edits asks Save / Don't Save / Cancel. Create scripts
from the Content Browser's **Other ▸ Create Lua Script** (see
[Assets](Assets-EN-DOC.md)).

**Text notes.** Plain `.txt` notes open in a small built-in text editor titled
`Text Note: <name>`, with File → Save (`Ctrl+S`) and Edit → Undo / Redo / Copy /
Cut / Paste / Select All (see [Assets](Assets-EN-DOC.md)).

---

## 15. Keyboard & mouse reference

**File & edit**

| Shortcut | Action |
| -------- | ------ |
| `Ctrl+S` | Save level (or hot-reload the level script during Play, when its window is focused) |
| `Alt+F4` | Quit the editor without opening the launcher (**File → Exit** opens it) |
| `Ctrl+Z` | Undo (scene, Content Browser files, or the focused asset editor) |
| `Ctrl+Y` / `Ctrl+Shift+Z` | Redo |
| `Ctrl+R` | Compile scripts + refresh assets |
| `Delete` | Delete selected |

**Text fields and code editors** (see [2.6](#26-text-fields--the-right-click-menu))

| Shortcut | Action |
| -------- | ------ |
| `RMB` | Menu: Undo, Redo, Cut, Copy, Paste, Delete, Select All |
| `Ctrl+X` / `Ctrl+C` / `Ctrl+V` | Cut / copy / paste text |
| `Ctrl+A` | Select all text |
| `Ctrl+Z` / `Ctrl+Y` | Undo / redo your edits of the text |
| `Delete` | Delete the selected text, or the character after the caret |
| `↑` / `↓`, `Enter`, `Esc` | Move through the right-click menu, run the highlighted item, close it |

**Selection**

| Shortcut | Action |
| -------- | ------ |
| `LMB` | Select entity |
| `Ctrl+Click` | Toggle entity in the multi-selection |
| `Shift+Click` | Range-select (in the Outliner) |
| `LMB` drag | Marquee (rectangle) select |
| `F` | Focus selected |
| `F2` | Rename entity or folder (in the Outliner) |
| `Ctrl+C / X / V` | Copy / cut / paste entities (Outliner or viewport) |
| `Ctrl+A` | Select all (in the Outliner) |

**Viewport — gizmos & camera**

| Shortcut | Action |
| -------- | ------ |
| `Q` / `E` / `R` | Translate / Scale / Rotate gizmo (viewport hovered, RMB not held) |
| `RMB + W/A/S/D` | Pan camera |
| `RMB + Q` / `RMB + E` | Roll the view counter-clockwise / clockwise |
| `RMB + R` | Reset the camera roll to zero |
| `Scroll` | Zoom at the cursor |
| `Left Shift+Scroll` | Camera pan and roll speed |
| `RMB` (short) | Context menu |
| `RMB` (held / dragged) | Pan instead of opening the menu |

**Play mode**

| Shortcut | Action |
| -------- | ------ |
| `F3` | Toggle Play mode |
| `F5` | Pause / resume |
| `F2` | Toggle free camera (Eject / Inject) |
| `Shift+F1` | Toggle the editor cursor (pointer to the editor or back to the game) |

**Lua Script Debugger**

| Shortcut | Action |
| -------- | ------ |
| `F9` | Toggle a breakpoint on the current line of a script editor |
| `F5` | Continue (while a script is paused) |
| `F10` | Step Over |
| `F11` | Step Into |
| `Shift+F11` | Step Out |

**Console**

| Shortcut | Action |
| -------- | ------ |
| `Ctrl+C` | Copy selected lines |
| `Ctrl+A` | Select all lines |
| `Ctrl+L` | Clear |
| `F3` / `Shift+F3` | Next / previous filter match |
| `Up` / `Down` | Browse input history (input bar) |
| `Enter` / `Esc` | Execute / clear the input bar |

**Dialogs**

| Shortcut | Action |
| -------- | ------ |
| `Enter` | Confirm (New Level) |
| `Esc` | Cancel / close |

**Tileset Editor**, Terrains mode (see [Assets](Assets-EN-DOC.md#46-tileset-ice_ts))

| Shortcut | Action |
| -------- | ------ |
| `LMB` | Mark the center, side or corner under the cursor with the selected terrain |
| `RMB` | Clear the mark under the cursor |
| `Shift+LMB` | Mark the whole tile |

**Tilemap Editor** (see [Assets](Assets-EN-DOC.md))

| Shortcut | Action |
| -------- | ------ |
| `LMB` / `RMB` | Paint / erase (tiles, or terrains in the Terrains mode) |
| `Alt+LMB` / `Alt+RMB` | Fill / pick (tile or terrain) |
| `Shift+RMB` / `Shift+LMB` | Select region / stamp |
| `Q` / `E` | Rotate the brush counter-clockwise / clockwise |
| `Ctrl+Q` / `Ctrl+E` | Rotate the tile under the cursor counter-clockwise / clockwise |
| `Shift+D` / `Shift+A` | Grow / shrink the tile under the cursor one cell to the right |
| `Shift+W` / `Shift+S` | Grow / shrink the tile under the cursor one cell upwards |
| `Shift+Wheel` | Grow / shrink the tile under the cursor on both axes |
| `Ctrl+S` | Save tilemap |

**Documentation reader** (see [13.2](#132-documentation))

| Shortcut | Action |
| -------- | ------ |
| `Ctrl+F` | Search in the open document |
| `Ctrl+Shift+F` | Search in all documents of the language |
| `Enter` / `F3` | Next match |
| `Shift+Enter` / `Shift+F3` | Previous match |
| `Esc` | Clear the search field or the text selection |
| `Alt+←` / `Alt+→` | Back / forward (also the side mouse buttons) |
| `↑` / `↓`, `PgUp` / `PgDn`, `Space` / `Shift+Space` | Scroll |
| `Home` / `End` | Beginning / end of the document |
| `Ctrl+C` / `Ctrl+A` | Copy the selection / select the whole document |
| Double / triple click | Select a word / a paragraph |
| `Shift+Click` | Extend the selection |
| `RMB` | Context menu (copy, link, code, link to section) |
| `Ctrl+Scroll`, `Ctrl+Plus` / `Ctrl+Minus` | Text size |
| `Ctrl+0` | Reset the text size |
| `Shift+Scroll` | Scroll a wide code block or table sideways |

---

## 16. FAQ & troubleshooting

**My panel layout is broken — how do I reset it?**
Close the editor, delete `imgui.ini` in the project folder and open the project again; the
default layout is rebuilt, and the
dividers inside the editors go back to their default positions too. A single divider can be
reset without that by double-clicking it. Individual panels can be re-opened from the
[Window](#33-window) menu.

**I closed the Console / Outliner / Properties — where did it go?**
Re-enable it from the **Window** menu (the Console is `Window → Show Console`).

**Why did my changes disappear after I stopped Play mode?**
Play mode runs on a **snapshot**; the scene is restored to its pre-Play state when
you press STOP. Make edits in edit mode, or **Eject** during Play knowing the edits
are temporary.

**`Ctrl+Z` undid the wrong thing.**
Undo follows focus. With the Content Browser focused it undoes the last **file**
operation; with an asset editor focused it undoes inside that editor; otherwise it
undoes the last **scene** change. Click the panel you mean first. Undo is disabled
entirely while Play mode is running.

**Changes to a class instance keep resetting on reload.**
Turn on **Override Class Defaults** for that entity in the
[Properties](#71-entity-header--class-overrides) panel, or edit the class itself so
all instances inherit the change.

**I can't find the Add Component button.**
There isn't one on an entity — components belong to the **class**. Open the entity's
class (double-click it in the Outliner, or **Edit Class** in the viewport context
menu), add the component there, and every instance picks it up. See
[7.2](#72-components).

**I edited a file outside the editor and nothing happened.**
The editor watches the whole `Content/` folder and reloads automatically — check
the **File Changes** window and the Console. If the file lives outside `Content/`,
or you want a forced pass, use **File → Update All Assets** (`Ctrl+R`). See
[2.4](#24-live-content-watching).

**A setting in Preferences had no effect.**
Press **Apply** (or **Apply All**) — most settings only change the running editor
when applied — and note that a few require a **restart**: the Optimization tab's
shader-limit values and the physics worker-thread count. Use **Save** / **Save All** to
make settings persist.

**This level needs different gravity/lighting than the rest of the game.**
Use [World Settings](#8-world-settings) to override physics and/or rendering for
that level only. You can even tune them while Play mode runs.

**Remote Preview never connects.**
It binds to localhost only, so the device must reach it through `adb reverse` —
use **Deploy to Device**, which sets that up, installs the companion app and
launches it. Also remember that frames are only sent **in Play mode**, and that the
feature is unavailable on macOS and in the Android editor. See [Section 12](#12-remote-preview).

**Where are the Build, Profiler, Content Browser and scripting docs?**
Build/Profiler/DLC/Statistics → [Profiling & Building](Profiling-And-Building-EN-DOC.md);
Content Browser & assets → [Assets](Assets-EN-DOC.md);
Lua → [Lua API](LuaAPI-EN-DOC.md); Python → [Python API](PythonAPI-EN-DOC.md);
Plugins/Mods → [Plugins & Mods](Plugins-And-Mods-EN-DOC.md);
rendering/physics → [Graphics, Rendering & Physics](Graphics-EN-DOC.md).

---

<sub>© IceBoxCrew Studio. All rights reserved. See [`LICENSE.txt`](../../LICENSE.txt) for full terms.</sub>
