# 🧩 IceBoxEngine — Plugins & Mods

## Full documentation in English

### Actual for R-1.0.4 Version

> **IceBoxEngine** is extensible in two complementary ways:
>
> * **Plugins** — native **C++** modules that extend the **editor** and/or the
>   **runtime** through a stable C ABI. Use them to add panels, tools, menu items,
>   custom asset types, toolbar buttons, viewport overlays, settings pages, Visual
>   Script nodes, and integrations with external services — each with its own
>   documentation and its own editor translations. They can also add pieces of the
>   engine itself: **engine settings**, **class components**, **world asset types** for
>   the Level Outliner and the viewport, and **widget elements** for the Widget Editor.
> * **Mods** — **Lua + content** bundles loaded at runtime. Use them to add or change
>   gameplay and ship new assets (sprites, classes, widgets, …) without
>   touching the base game or recompiling anything.
>
> This document explains how both systems work, how to enable and manage them, and how
> to **author your own** plugins and mods from scratch.
>
> The Lua and Python languages/APIs themselves are documented separately in
> [LuaAPI-EN-DOC.md](LuaAPI-EN-DOC.md) and [PythonAPI-EN-DOC.md](PythonAPI-EN-DOC.md).
> For the asset types a mod ships, see [Assets & Content Browser](Assets-EN-DOC.md);
> for how plugins/mods are bundled into a shipping build, see
> [Profiling & Building Games](Profiling-And-Building-EN-DOC.md).

---

## 📑 Table of Contents

1. [Introduction](#1-introduction)
2. [Plugins vs Mods — which should I use?](#2-plugins-vs-mods--which-should-i-use)

**Part I — Plugins (native C++)**

3. [The plugin system](#3-the-plugin-system)
   - 3.1 [What a plugin can do](#31-what-a-plugin-can-do)
   - 3.2 [Anatomy of a plugin](#32-anatomy-of-a-plugin)
   - 3.3 [The `plugin.json` manifest](#33-the-pluginjson-manifest)
   - 3.4 [The `IPlugin` interface & lifecycle](#34-the-iplugin-interface--lifecycle)
   - 3.5 [Host APIs — talking back to the engine](#35-host-apis--talking-back-to-the-engine)
   - 3.6 [Editor extension points](#36-editor-extension-points)
   - 3.7 [Plugin contexts & ImGui](#37-plugin-contexts--imgui)
   - 3.8 [Entry points: dynamic vs static](#38-entry-points-dynamic-vs-static)
   - 3.9 [API / ABI versioning](#39-api--abi-versioning)
   - 3.10 [The plugin's `CMakeLists.txt`](#310-the-plugins-cmakeliststxt)
   - 3.11 [Worked example: a minimal editor plugin](#311-worked-example-a-minimal-editor-plugin)
   - 3.12 [Shipping data & Visual Script nodes with a plugin](#312-shipping-data--visual-script-nodes-with-a-plugin)
   - 3.13 [Building a plugin — the Plugin Builder](#313-building-a-plugin--the-plugin-builder)
   - 3.14 [Extending the engine — settings, components, world assets & widget elements](#314-extending-the-engine--settings-components-world-assets--widget-elements)

**Part II — Mods (Lua + content)**

4. [The mod system](#4-the-mod-system)
   - 4.1 [What a mod can do](#41-what-a-mod-can-do)
   - 4.2 [Anatomy of a mod](#42-anatomy-of-a-mod)
   - 4.3 [The `mod.json` manifest](#43-the-modjson-manifest)
   - 4.4 [The mod environment & injected globals](#44-the-mod-environment--injected-globals)
   - 4.5 [Lifecycle hooks](#45-lifecycle-hooks)
   - 4.6 [Shipping content with a mod](#46-shipping-content-with-a-mod)
   - 4.7 [Load order & dependencies](#47-load-order--dependencies)
   - 4.8 [Worked example: a minimal mod](#48-worked-example-a-minimal-mod)

**Part III — Managing & shipping**

5. [Managing plugins & mods](#5-managing-plugins--mods)
   - 5.1 [The Plugins & Mods panel](#51-the-plugins--mods-panel)
   - 5.2 [Configuration files](#52-configuration-files)
   - 5.3 [Managing mods from Lua](#53-managing-mods-from-lua)
   - 5.4 [The launcher's Plugins & Mods tab](#54-the-launchers-plugins--mods-tab)
   - 5.5 [Player-installed plugins & mods](#55-player-installed-plugins--mods)
6. [How plugins & mods are loaded](#6-how-plugins--mods-are-loaded)
7. [Shipping plugins & mods in a build](#7-shipping-plugins--mods-in-a-build)
   - 7.1 [The two build switches](#71-the-two-build-switches)
   - 7.2 [What the build does](#72-what-the-build-does)

**Reference**

8. [Quick reference](#8-quick-reference)
   - 8.1 [Plugins vs Mods](#81-plugins-vs-mods)
   - 8.2 [IPlugin hooks](#82-iplugin-hooks)
   - 8.3 [Mod hooks & globals](#83-mod-hooks--globals)
   - 8.4 [Files & folders](#84-files--folders)
9. [FAQ & troubleshooting](#9-faq--troubleshooting)

---

## 1. Introduction

Both extension systems are managed by a single engine subsystem (the **Plugin
Manager**) and surfaced through a single editor panel (**Plugins & Mods**), but they
are very different tools:

* A **plugin** is compiled native code. It links against the engine's **Plugin SDK**,
  implements the `IPlugin` interface, and is loaded as a shared library
  (`.dll` / `.so` / `.dylib`) — or linked statically on platforms without dynamic
  loading. Plugins can reach deep into the editor and runtime through host APIs.
* A **mod** is a folder of Lua and content. Its entry script runs inside its own
  Lua environment with engine globals available; it can spawn the classes, widgets and
  assets it ships and hook into the level lifecycle. No compiler required.

Both live in their own top-level folders — `Plugins/` and `Mods/` — and both are
enabled per-project through small JSON config files.

The engine ships one reference example of each:

* **`Plugins/AIHelper`** — a native editor plugin that adds *Tools → AI Helper*, an
  assistant wired to a local Ollama LLM. It indexes every language folder under
  `Documentation/`, the scripting API catalog from `Config/VisualScriptAPI.json`, the
  documentation and API catalogs of the plugins, the project README files, the asset
  inventory of the open project and optionally your own Lua/Python sources, then retrieves
  the most relevant sections for each question.
  Beyond answering, it can act: in **Agent** and **Autonomous** mode it runs a tool loop
  over the `EditorHostAPI` and the editor Python bridge to create and edit assets, write
  Lua, place entities and save levels, then verify its work — compile-checking Lua,
  validating asset references, play-testing the level, reading the console and, with a
  vision model, looking at screenshots — with per-action approval, a project-scoped write
  sandbox, automatic backups and one-click revert. Role, answer style, sampling,
  retrieval, autonomy and permissions are all configurable in the panel and stored in
  `Config/AIHelper.json`; saved conversations live under `Saved/AIHelper/` and backups
  under `Saved/AIHelper/Backups/`. It is also the reference consumer of the environment,
  capability, scripting and localization host functions: every string of its interface
  comes from its own `Config/Languages/` folder, in all fifteen editor languages, and its
  manual ships in its own `Documentation/` folder. See
  [`Plugins/AIHelper/Documentation/EN/AIHelper-EN-DOC.md`](../../Plugins/AIHelper/Documentation/EN/AIHelper-EN-DOC.md).
* **`Mods/PlatformerTimeAttack`** — a Lua mod that turns the Frost Peaks level of the
  Platformer example into a time attack: a run timer, checkpoint splits against your best
  run and a saved record. It ships its own class, widget, sprites, font and sounds and
  hooks into the game only through its events and shared game values. See
  [`Mods/PlatformerTimeAttack/README.md`](../../Mods/PlatformerTimeAttack/README.md).

---

## 2. Plugins vs Mods — which should I use?

| | **Plugins** | **Mods** |
| --- | ----------- | -------- |
| **Language** | C++ (compiled) | Lua + content (interpreted) |
| **Primarily extends** | Editor **and** runtime (deeply, natively) | Runtime gameplay + ships assets |
| **Manifest** | `plugin.json` | `mod.json` |
| **Entry point** | `CreatePlugin()` → an `IPlugin` | `main.lua` (entry script) |
| **Needs building?** | Yes — CMake, ships as a library (or static) | No — ships as-is |
| **Folder** | `Plugins/<Name>/` | `Mods/<Name>/` |
| **Config** | `Config/Plugins.json` | `Config/Mods.json` |
| **Runs in the editor?** | Yes — that is the point of an editor plugin | No — mods run only in Play mode / the game |
| **Toggle without restarting?** | Yes, once the library is built (see [5.1](#51-the-plugins--mods-panel)) | Yes — enabled/disabled and refreshed live |
| **Sandboxed?** | No (native code, full power) | Own Lua environment: private globals, shared engine API that mods can hook ([4.4](#44-the-mod-environment--injected-globals)); no native code unless the project allows it |
| **Versioning** | C ABI version (`ICE_PLUGIN_API_VERSION`) | mod `APIVersion` |
| **Typical use** | New panels/tools, custom asset types, menu/toolbar items, viewport overlays, Visual Script nodes, engine settings, class components, world asset types, widget elements, external integrations | New levels/mechanics/content, total conversions, gameplay tweaks |

**Rule of thumb:** if you need new **editor tooling** or native performance/integration,
write a **plugin**. If you want to add or change **game content and behavior** with
scripting, write a **mod**.

---

# Part I — Plugins (native C++)

## 3. The plugin system

A plugin is a native module that implements `IceBox::IPlugin` (declared in
`PluginInterface.h`) and is built against the **`IceBoxPluginSDK`** CMake target. The
engine discovers it in `Plugins/<Name>/`, loads it when enabled, and calls into it
through a set of lifecycle hooks. In return, the plugin talks back to the engine through
a versioned **host API**.

### 3.1 What a plugin can do

Through the editor host API a plugin can, among other things:

* **Register new editor UI** — dockable panels, **Tools** menu items, toolbar buttons,
  viewport overlays, viewport/entity context-menu items, and settings pages.
* **Register custom asset types** — a new `.ext` with its own icon, color, display name
  and *open/create* handlers that integrate into the Content Browser.
* **Drive the scene** — create/duplicate/delete entities, query and set transforms, add
  or remove components, instantiate classes, import/export entity JSON.
* **Control the editor** — selection, camera/viewport, undo/redo, play/stop, save/load
  scenes, open assets, show/hide panels, log and notify.
* **Bind scripting** — register functions into the game and widget Lua states and/or
  the editor's Python module.
* **React to events** — receive editor/engine events, and run logic every runtime frame
  and on play start/stop.
* **Ship data** — bundle its own content folders, a `VisualScriptAPI.json` that adds
  nodes to the Visual Script graph editor, documentation that opens in the editor's
  **Documentation** panel, and translations of its own interface for every editor
  language (see [3.12](#312-shipping-data--visual-script-nodes-with-a-plugin)).

Through the runtime host API it can also extend the engine itself — described declaratively,
edited in the editor like the built-in features, saved with the project and running in the
shipped game (see [3.14](#314-extending-the-engine--settings-components-world-assets--widget-elements)):

* **Engine settings** — its own section in **Edit → Preferences → Plugins**, saved to
  `Config/Engine.json`.
* **Class components** — new component types in **Add Component**, with instances, local
  transforms, inheritance, viewport drawing and per-frame logic.
* **World asset types** — a file extension that is placed in levels through the **Level
  Outliner**, moved in the viewport and run every frame.
* **Widget elements** — new element types in the **Widget Editor** that draw themselves and
  react to the pointer and the gamepad.

### 3.2 Anatomy of a plugin

A plugin is a folder under `Plugins/`:

```
Plugins/MyPlugin/
    plugin.json           # manifest (name, version, icon, dependencies …)
    CMakeLists.txt        # builds the plugin against IceBoxPluginSDK
    Source/
        MyPlugin.cpp      # your IPlugin subclass + ICE_PLUGIN_ENTRY(...)
        ...               # any other source/headers
    Icon.png              # optional icon shown in the Plugins panel
    README.md             # optional; indexed by the AI Helper plugin
    VisualScriptAPI.json  # optional; extra Visual Script nodes
    Documentation/        # optional; EN/, RU/ … Markdown shown in the Documentation panel
    Config/Languages/     # optional; en.json, ru.json … translations of the plugin's editor text
    Content/  Assets/  Scripts/  Lua/    # optional data folders
    Binaries/             # optional; libraries the Plugin Builder built for game platforms
```

Build it with the [Plugin Builder](#313-building-a-plugin--the-plugin-builder): the
compiled desktop library (`MyPlugin.dll` / `.so` / `.dylib`) is placed right in the plugin
folder, next to `plugin.json`, and that is where the editor loads it from. A game build
compiles or packages the plugin for its own platform — on Android its `.so` goes into the
APK's native-library folder, on Web and iOS it is linked statically into the game; see
[7.2](#72-what-the-build-does) for every platform.

`Binaries/` holds ready-made libraries for the game platforms — `Android/<ABI>/`,
`iOS/<slice>/`, `Web/<variant>/` and `Xbox/<family>/` — which a game build uses for a
plugin it does not compile from source ([3.13](#313-building-a-plugin--the-plugin-builder)).
The editor never loads anything from it.

### 3.3 The `plugin.json` manifest

A small JSON file describing the plugin:

```json
{
    "Name": "MyPlugin",
    "Description": "Adds a Hello panel to the editor.",
    "Author": "You",
    "Version": "1.0.0",
    "Icon": "Icon.png",
    "EditorOnly": true,
    "Dependencies": []
}
```

| Field | Meaning | Default |
| ----- | ------- | ------- |
| `Name` | Unique plugin name (must match what you enable in `Plugins.json`). Keep it identical to the folder name. | folder name |
| `Description` | Shown in the Plugins panel. | `""` |
| `Author` | Shown in the Plugins panel. | `""` |
| `Version` | Display version string. | `"1.0.0"` |
| `Icon` | Path (relative to the plugin folder) to a `.png` / `.jpg` / `.jpeg` icon. | auto-detected |
| `EditorOnly` | `true` marks the plugin as **editor tooling**: it is never compiled into, packaged with, or loaded by a game on any platform. | `false` |
| `Dependencies` | Names of other plugins that must load first. | `[]` |

> **`EditorOnly` is the hard barrier between tooling and shipping.** A plugin that
> declares it is skipped by CMake in every runtime configuration (desktop, Android, Web,
> iOS), never copied or overlaid into a build output, and refused by the Plugin Manager
> if it somehow reaches a game anyway. Set it on anything that draws editor ImGui, talks
> to the `EditorHostAPI`, or has no meaning at runtime — the bundled `AIHelper` does.
> Plugins whose editor side is optional should leave it at `false`.

> **Name the folder after the plugin.** Game builds, the launcher and the Android packaging
> match a plugin by its **folder** name, while the Plugin Manager and `Plugins.json` use
> `Name`. When the two differ, the editor says so in the log —
> `Plugin folder '<folder>' declares the name '<name>'…` — because such a plugin is enabled
> under one name and skipped by the build under the other.

> **Icon resolution.** If `Icon` is missing, empty, points at a non-image or a
> non-existent file, the engine falls back to auto-detection and looks for
> `icon.png`, `icon.jpg`, `icon.jpeg`, `Icon.png`, `Icon.jpg`, `Icon.jpeg` in the plugin
> folder, in that order. With no icon at all the panel draws a gray square with a `?`.

> The authoritative `Name`, `Version` and **API version** also come from the plugin's
> `GetPluginInfo()` at load time; the manifest is what the editor shows before loading.

### 3.4 The `IPlugin` interface & lifecycle

Your plugin subclasses `IceBox::IPlugin` and overrides the hooks it needs. Only the
first three are required.

| Hook | When it's called |
| ---- | ---------------- |
| `PluginInfo GetPluginInfo() const` | Identify the plugin (name, description, author, version, **APIVersion**). **Required.** |
| `bool OnLoad()` | The plugin was loaded. Return `false` to abort loading. **Required.** |
| `void OnUnload()` | The plugin is being unloaded. **Required.** |
| `void OnUpdate(float dt)` | Every **runtime** frame — i.e. while the game or Play mode is running. It does **not** tick while the editor sits idle; use `OnEditorUI` for per-frame editor work. |
| `void OnRuntimeStart()` / `OnRuntimeStop()` | Play mode / the game started or stopped. |
| `void OnEditorInit(const EditorPluginContext&)` | The **editor** host is ready (gives you the ImGui context). |
| `void OnEditorShutdown()` | The editor is shutting the plugin's editor side down (also called just before unload). |
| `void OnEditorToolsMenu()` | Add items to the editor's **Tools** menu (draw `ImGui::MenuItem`s). |
| `void OnEditorUI(float dt)` | Draw your own ImGui every editor frame (panels, windows). |
| `void OnRegisterLua(void* L)` / `OnUnregisterLua(void* L)` | The game or widget Lua state was created/destroyed — bind/unbind your Lua functions. |
| `void OnEngineInit(const PluginRuntimeContext&)` | Right after `OnLoad`, handing you the `RuntimeHostAPI`. Dispatched in **both** the editor and the standalone runtime — it is not a game-process-only hook. |
| `void OnRegisterPython(void* module)` | The editor's Python bridge is up — register bindings into the editor's Python module. A plugin loaded later gets it right after `OnLoad`. |
| `void OnEditorEvent(const char* name, const char* payload)` | An editor event was dispatched. |
| `void OnEngineEvent(const char* name, const char* payload)` | A runtime/engine event was dispatched. |

A plugin can be **editor-only** (implement only the `OnEditor*` hooks), **runtime-only**
(implement `OnEngineInit`/`OnUpdate`/`OnRuntime*`), or both.

**Which Lua states you get.** `OnRegisterLua` is called for each of the two Lua states that
run scripts — when the engine creates it, or right after your `OnLoad` if it already
exists: the main gameplay/script state and the separate **widget runtime** state used by
`.ice_widget` UIs. A module started with `Worker.Start` runs in a Lua state of its own that
is never handed to plugins, so your functions do not exist there
([LuaAPI → Worker](LuaAPI-EN-DOC.md#worker--background-lua-machines)). Register your
functions into each `L` you are handed, and undo that in `OnUnregisterLua`. The two states
are independent: never hand a Lua value (a string, table, function or userdata from the
stack or a stored reference) from one of them to the other — keep plain C/C++ data on your
side and push it into the state you are calling.

**Which Python module you get.** `OnRegisterPython` receives a `pybind11::module_*`
pointing at the editor's `__main__` module — the same module that carries the built-in
`editor`, `scene`, `engine` and `browser` bindings. The pointer is valid during the call
only. The hook reaches every loaded plugin as soon as the editor's Python bridge is up,
and every plugin loaded after that — ticked in the panel or reloaded by **Refresh** —
right after its `OnLoad`.

It is also the signal that scripting has become available. At editor start the bridge
comes up *after* `OnEditorInit`, so `HasCapability("python")` still answers `false` there
and `RunScript` refuses to run; ask again from `OnRegisterPython` instead of remembering
the first answer.

Whatever you put into the module is yours to take out again: remove your functions,
classes and sub-modules from `__main__` in `OnEditorShutdown`, which runs before your
library is unloaded. A script that still holds one of them afterwards calls into code
that is no longer there.

**Which events you get.** `OnEditorEvent` fires for every event raised through the
editor's Python `FireEvent(...)`, with a `nullptr` payload, and with `"language_changed"`
whenever the editor language changes — the payload is then the new language code
(`"en"`, `"ru"`, …). `OnEngineEvent` fires with `"runtime_started"` and
`"runtime_stopped"` around play mode. Note that `RuntimeHostAPI::FireEvent` emits a
**Lua** event to script listeners — it does not re-enter `OnEngineEvent`.

> **Exceptions are contained.** Every hook the manager dispatches is wrapped in a
> `try/catch`; a throwing plugin is logged (`Plugin '<name>' <hook> threw: …`) and the
> other plugins keep running. An exception out of `CreatePlugin`, `GetPluginInfo` or
> `OnLoad` cancels the load of that plugin (`Plugin '<name>' threw while loading: …`). It
> is still your job not to throw across the ABI boundary.

### 3.5 Host APIs — talking back to the engine

The contexts handed to your plugin (Section [3.7](#37-plugin-contexts--imgui)) carry a
pointer to a host API — a plain C struct of function pointers — plus an opaque
`HostContext` handle you pass as the first argument to every call. Both structs start
with `StructSize` and `AbiVersion` so you can sanity-check what you were given.

**`EditorHostAPI`** (editor) exposes, among many others:

* **Logging / UX:** `Log`, `Notify`. Both take a level: `0` = trace, `1` = info,
  `2` = warning, `3` = error, and land in the editor **Console**.
* **Selection:** `EnumSelectedEntities`, `GetPrimarySelected`, `SetSelection`,
  `SelectEntity`, `ClearSelection`, `SelectAll`.
* **Entities:** `EnumAllEntities`, `GetEntityCount`, `CreateEntity`, `InstantiateClass`,
  `DuplicateEntity`, `DeleteEntity`, `EntityExists`, `FindEntityByName`,
  `Get/SetEntityName`, `Export/ImportEntityJson`.
* **Transforms:** `Get/SetPosition`, `Get/SetScale`, `Get/SetRotation`, `Translate`.
* **Components:** `HasComponent`, `AddComponent`, `RemoveComponent`, `EnumComponentTypes`.
* **Scene:** `GetScenePath`, `SaveScene`, `LoadScene`, `NewScene`, `MarkSceneDirty`,
  `IsSceneDirty`.
* **Assets / browser:** `OpenAsset`, `RefreshContentBrowser`, `GetContentBrowserPath`.
* **Viewport / camera:** `GetViewportSize`, `ScreenToWorld`, `WorldToScreen`,
  `GetViewportOrigin`, `IsViewportHovered`, `IsViewportFocused`, `Get/SetCamera`,
  `FocusEntity`. `WorldToScreen(wx, wy, &sx, &sy)` is the inverse of `ScreenToWorld`: it
  turns a world position into pixels relative to the viewport's top-left corner and
  returns `false` while no viewport exists. `GetViewportOrigin(&x, &y)` gives that corner
  in ImGui screen coordinates, so `origin + WorldToScreen(...)` is where a viewport overlay
  draws a world position.
* **Editor control:** `RecordUndo`, `Undo`, `Redo`, `IsPlayMode`, `Play`, `Stop`,
  `Set/IsPanelVisible`.
* **Environment:** `GetEngineRootPath`, `GetProjectRootPath`, `GetProjectName`.
  The engine root is the installation folder; the project root is the editor's working
  directory, which is the folder of the open project. Keeping them apart is what lets a
  plugin read the engine documentation while writing only inside the project.
* **Capabilities and scripting:** `HasCapability(name)` answers `"python"`,
  `"editor"` and `"scene"`; `RunScript(language, code, outBuf, bufSize, outOk)` runs a
  snippet against the editor scripting API and returns its combined stdout and stderr,
  with `outOk` set to `1` only when it completed without errors. `"python"` is the only
  language today, and it is the same interpreter and the same `editor` / `scene` /
  `engine` / `browser` modules as the **Run Python Script** window, so one call reaches
  the whole editor Python API. Each call is wrapped in a single undo group. Call it from
  the UI thread only — the editor state it touches is not thread safe.
* **Localization:** `Localize(key)` returns the text of `key` in the current editor
  language, ready to draw: it carries the same shaping the editor applies to its own
  strings, so Arabic, Hebrew and Hindi come out right. `LocalizeRaw(key)` returns the same
  text in logical order, for everything that is data rather than a label — a file you
  write, a prompt you send, a format string. Both look the key up in your plugin's own
  `Config/Languages/` files first
  ([3.12](#312-shipping-data--visual-script-nodes-with-a-plugin)), then in the editor's,
  and return the key itself when nobody translates it. The pointer you get stays valid
  until your plugin is unloaded, but after a language change it still holds the old text,
  so call again instead of storing it. `ShapeText(text, outBuf, bufSize)` applies the
  display shaping to a string you built yourself, such as a formatted one, and
  `GetLanguage(outBuf, bufSize)` gives the current language code (`en`, `ru`, …). Call
  all four from the UI thread only.
* **Plugin settings:** `GetSettingsDraft()` returns the editable draft of the settings your
  plugin declared with `RegisterSettings`, for a custom settings page to edit;
  `OpenSettings()` opens **Edit → Preferences → Plugins** at your plugin's section. See
  [3.14.3](#3143-engine-settings).
* **Registration:** see [Section 3.6](#36-editor-extension-points).

Functions that fill a buffer (`GetEntityName`, `GetScenePath`, `ExportEntityJson`,
`GetContentBrowserPath`, `GetEngineRootPath`, `GetProjectRootPath`, `GetProjectName`,
`RunScript`, `ShapeText`, `GetLanguage`, …) follow the usual C convention: they write at
most `bufSize - 1` bytes plus a terminator and return the **required** length, so you can
call them once with a small buffer to size the allocation.

`Set/IsPanelVisible` take one of the editor's panel names:
`Hierarchy`, `Properties`, `Stats`, `ContentBrowser`, `Settings`, `NetworkPanel`,
`AudioMixer`, `Profiler`, `WorldSettings`, `HotKeys`, `Documentation`, `LuaDebugger`, `Plugins`,
`Console`, `PythonConsole`, `About`, `PropertyMatrix`, `LevelScriptEditor`,
`TextNoteEditor`, `RemotePreview`, `BuildGame`, `DLCPackager`. Asset editor panels
(`ClassEditor`, `SpriteEditor`, `MaterialEditor`, …) can only be **closed** this way —
open them with `OpenAsset`.

**`RuntimeHostAPI`** (runtime) exposes: `Log`, `GetEngineRoot`, `IsPlaying`, `GetTime`,
`HasScene`, `EnumEntities`, `GetEntityName`, `GetConfigString` / `SetConfigString`,
`FireEvent`, `GetLuaState` and `CheckScriptPath`. `GetConfigString`/`SetConfigString` are a simple
in-memory key/value store shared by all runtime plugins; `FireEvent` emits a Lua event
that `On("name", handler)` listeners receive. `CheckScriptPath(h, path, write, errorBuf, errorBufSize)`
applies the engine's rules for file paths that scripts pass in (inside the game folders, no `..`, no addresses such
as `content://…`; see [LuaAPI 41.3](LuaAPI-EN-DOC.md#413-sandbox)) — call it before your plugin reads, writes or uploads a path a
script gave it. It returns `false` and writes the reason into `errorBuf` for a refused path.

API version 2 appends the functions that extend the engine itself
([3.14](#314-extending-the-engine--settings-components-world-assets--widget-elements)):

* **Registration:** `RegisterSettings`, `RegisterComponentType`, `RegisterWorldAssetType`,
  `RegisterWidgetElementType` — call them from `OnEngineInit`, so they run in the editor and
  in the game alike.
* **Settings:** `GetSettings()` — the applied values of your settings, read-only.
* **Components:** `EnumComponents(typeName, cb, user)` visits every instance of a type in the
  running scene; `WithComponent(entity, typeName, index, cb, user)` visits one;
  `AddComponent(entity, typeName)` returns the new instance's index among the entity's
  instances of that type (`-1` on failure); `RemoveComponent(entity, typeName, index)`.
* **World assets:** `EnumWorldAssets(extension, cb, user)` visits the placed world assets of
  the running level; an empty extension visits all of them.
* **Entities:** `EntityExists(uuid)`, `FindEntityByName(name)` (`0` when none),
  `GetEntityTransform(uuid, position[3], scale[2], &rotation)` and
  `SetEntityTransform(uuid, position, scale, rotation)` — pass `nullptr` for a part you do not
  want to read or change; a physics body moves to the new position and rotation together with
  its separate collider bodies, without the smoothing of physics interpolation, and a new scale
  rebuilds the entity's colliders, as the Lua setters do
  ([Lua API → Transform and physics bodies](LuaAPI-EN-DOC.md#transform-and-physics-bodies)).

Entities are addressed by their **UUID** — the `Entity` field of a component context, or the
value `EnumEntities` reports. All of these functions work on the scene that is running (Play
mode or the game); outside it they find nothing.

Every entry of a host API may be absent on another engine version, so test a function
pointer for null before you call it.

### 3.6 Editor extension points

These `EditorHostAPI` functions let a plugin add first-class editor features. Call them
from `OnEditorInit` (or later) — they are only available in editor builds.

| Function | Adds | Where it shows up |
| -------- | ---- | ----------------- |
| `RegisterPanel(id, title, render, user)` | A dockable panel; returns a panel id you can use with `ShowPanel`/`IsPanelOpen` (`0` means registration failed). | A checkable entry at the bottom of the **Window** menu; the window itself is `title`, 480×360 on first use, and your `render(bool* pOpen, user)` draws inside it. |
| `RegisterAssetType(const IceAssetTypeDesc*)` | A custom asset type — extension, display name, icon text + color, and `OnOpen`/`OnCreate` callbacks. | The Content Browser: badge text, badge color and type name for that extension, an entry at the top of the empty-space **create** context menu (only if `OnCreate` is set), and double-click handling through `OnOpen`. |
| `RegisterMenuItem(menuPath, shortcut, cb, user)` | A menu item. | The **Tools** menu, below the built-ins. A `menuPath` without `/` becomes a flat item; `Group/Item` puts `Item` inside a `Group` sub-menu. |
| `RegisterToolbarButton(id, tooltip, cb, user)` | A toolbar button. | The main toolbar, after the built-in buttons. `id` is the visible label; `tooltip` shows on hover. |
| `RegisterViewportOverlay(cb, user)` | A draw callback. | Rendered last inside the viewport window each frame, so `ImGui::GetWindowDrawList()` draws over the scene. |
| `RegisterContextMenuItem(context, label, cb, user)` | A context-menu item. | The viewport right-click menu. `context` must be `"viewport"` (always shown) or `"entity"` (shown only when at least one entity is selected). |
| `RegisterSettingsPage(category, cb, user)` | A settings page. | **Edit → Preferences → Plugins**, inside your plugin's section, under a heading named `category`. The **Plugins** tab appears once a loaded plugin has a page or declared settings ([3.14.3](#3143-engine-settings)), and the plugin's row in the Plugins & Mods panel gets a **Settings** button that opens it. |
| `RegisterInspector(kind, typeName, fn, user)` | A custom property editor for one of your component types, world asset types or widget element types. | Replaces the generated property fields of that type in the Properties panel, the Class Editor and the Widget Editor ([3.14.7](#3147-custom-inspectors)). |

Notes:

* **`IceAssetTypeDesc`** carries `StructSize`, `Extension` (lower-cased for you),
  `DisplayName`, `IconText`, `IconColor[4]`, `OnOpen`, `OnCreate` and `User`.
  `OnCreate` receives the content browser's **current folder**; `OnOpen` receives the
  **asset path**. Built-in engine extensions always win, so you cannot re-skin
  `.ice_class` & co.; if two plugins claim the same extension the **last** registration
  wins.
* **Labels follow the editor language.** Every label you register — a panel `title`, a
  `menuPath` (the group and the item separately), a toolbar `id` and `tooltip`, a
  context-menu `label`, a settings `category`, an asset type's `DisplayName` — is looked
  up on every frame as a key in your plugin's `Config/Languages/` files
  ([3.12](#312-shipping-data--visual-script-nodes-with-a-plugin)). A label that is not a
  key is shown as written, so plain text keeps working, and a translated one switches
  together with the editor language.
* **Unloading cleans up.** When a plugin is unloaded (or disabled), every panel, asset
  type, menu item, toolbar button, overlay, context item, settings page and inspector it
  registered is removed automatically — you do not have to unregister them yourself. The
  same goes for its settings, component types, world asset types and widget element types;
  their running instances get `OnStop` first.
* `RegisterAssetType` is how plugins introduce brand-new asset kinds; the Content
  Browser queries registered types for their icon, color and create-menu entry — see
  [Assets & Content Browser](Assets-EN-DOC.md).

### 3.7 Plugin contexts & ImGui

On initialization the engine hands your plugin a context struct:

* **`EditorPluginContext`** (to `OnEditorInit`) — contains the editor's `ImGuiContext*`
  and ImGui allocator functions, the engine root path, this plugin's folder path, a
  `Log` function, and the `EditorHostAPI* Host` + `HostContext`.
* **`PluginRuntimeContext`** (to `OnEngineInit`) — engine root path, plugin folder path,
  `Log`, and the `RuntimeHostAPI* Host` + `HostContext`.

`PluginFolderPath` always uses forward slashes and is the right base for loading your
own data files; `EngineRootPath` is the engine's working directory.

**Drawing ImGui across the DLL boundary.** Because a plugin is a separate binary with its
own ImGui, you must adopt the host's ImGui context and allocator before drawing — do this
once in `OnEditorInit`:

```cpp
void OnEditorInit(const IceBox::EditorPluginContext& ctx) override {
    m_Ctx = ctx;
    if (ctx.ImGuiCtx) ImGui::SetCurrentContext(ctx.ImGuiCtx);
    if (ctx.ImGuiAllocFn && ctx.ImGuiFreeFn)
        ImGui::SetAllocatorFunctions(ctx.ImGuiAllocFn, ctx.ImGuiFreeFn, ctx.ImGuiUserData);
}
```

After that, your `OnEditorToolsMenu` and `OnEditorUI` can call ImGui normally and your
widgets render inside the editor.

Text fields you draw with `ImGui::InputText*` get the editor's right-click menu on their own —
**Undo**, **Redo**, **Cut**, **Copy**, **Paste**, **Delete** and **Select All** (see
[Editor → Text fields & the right-click menu](Editor-EN-DOC.md#26-text-fields--the-right-click-menu));
there is nothing to call. If your field has a right-click menu of its own, that one opens
instead.

### 3.8 Entry points: dynamic vs static

A plugin exposes a factory pair, `CreatePlugin()` / `DestroyPlugin()`. The
`ICE_PLUGIN_ENTRY(MyPluginClass)` macro generates them for you:

```cpp
ICE_PLUGIN_ENTRY(MyPlugin)   // at file scope, after the class definition
```

* **Dynamic (default)** — on desktop, this exports `CreatePlugin`/`DestroyPlugin` from the
  shared library; the engine `dlopen`/`LoadLibrary`s it and resolves the symbols. The
  loader picks the library **named after the plugin**: it matches each `.dll` (Windows) or
  `.so`/`.dylib` (Unix) in the folder against the manifest `Name` and the folder name, with
  or without a `lib` prefix. That is what lets a plugin ship its own runtime libraries
  beside itself — `MyPlugin.dll` is picked over a bundled SDK's `vendor_sdk.dll`,
  `MyPlugin.so` over `libvendor_sdk.so`. If nothing matches the plugin name the
  loader falls back to the alphabetically first library and logs a warning, so **name your
  plugin library after your plugin**.
* **Static** — on platforms without dynamic loading (**Web**, **iOS**), or when you opt
  in, the engine builds plugins with `ICE_PLUGIN_STATIC_BUILD`. The same macro then
  **registers the plugin in a static registry** at startup, and the engine links it
  directly into the runtime with whole-archive linkage. The registration carries the
  plugin's manifest `Name` — the game build and the Plugin Builder pass it in as
  `ICE_PLUGIN_STATIC_NAME` — so the Plugin Manager finds the plugin whatever its C++ class
  is called; compiled without that definition, the registration falls back to the class
  name. (You can also register explicitly with `ICE_PLUGIN_REGISTER_STATIC(Name, Class)`.)
* **Android** is a hybrid: Gradle packs plugin `.so` files into the APK's
  `nativeLibraryDir`, so when no library is found next to `plugin.json` the loader
  retries `dlopen("lib<Name>.so")` using the sanitized plugin name, then falls back to
  the static registry. The Android library therefore has to be called `lib<Name>.so`:
  the Android build adds a missing `lib` prefix, the Plugin Builder names its libraries
  that way, and desktop libraries are kept out of the APK so they never shadow it.

Statically registered plugins that have no folder on disk are still discovered — the
manager synthesizes an entry named after the registration so you can enable it in
`Plugins.json` like any other plugin.

Your plugin code is identical in all modes — the macro handles the difference, driven by
the CMake variable `ICE_PLUGIN_BUILD_STATIC`.

#### Early boot — running before the engine exists

Some things have to happen before anything else does. The canonical case is a platform SDK
that requires the game to be started through its own launcher: a build must be *relaunched
through that launcher* if the player started the executable directly, and that decision has
to be made before a window is created, before the SDK is initialized, before any Lua runs.

For that, a plugin may export a second entry point:

```cpp
namespace {
int MyEarlyBoot(const IceBox::PluginEarlyBootContext* ctx) {
    // ctx->PluginFolderPath, ctx->WorkingDirectory, ctx->Argc / ctx->Argv, ctx->Log
    return 0;   // 0 = carry on, non-zero = this process must exit immediately
}
}

ICE_PLUGIN_ENTRY(MyPlugin)
ICE_PLUGIN_EARLY_BOOT(MyEarlyBoot)
```

The **game runtime** — never the editor — calls this on every enabled, non-editor-only
plugin, in folder-name order, as its very first act after resolving the working directory:

1. Read `Config/Plugins.json` for the enabled set. **No config, no early boot** — nothing
   runs if nothing is explicitly enabled.
2. For each enabled plugin, load its library, look up `IcePluginEarlyBoot`, call it, and
   unload the library again.
3. If any hook returns non-zero, the process returns from `main` immediately. Nothing is
   initialized, so there is nothing to tear down.

Constraints worth respecting, because the environment is deliberately bare:

* There is **no engine, no `IPlugin` instance and no Lua** at this point. Only the context
  struct and whatever your library can do on its own.
* Your library is loaded and unloaded **around this single call**, so do not start threads
  or register anything that outlives it.
* It is not called in the editor, on Web, iOS or Android, or for a plugin marked
  `EditorOnly`.
* Log through `ctx->Log(level, message)` — the engine log is already up.

Plugins that do not export the symbol are simply skipped; this is not part of the ABI
version gate.

### 3.9 API / ABI versioning

The plugin ABI is versioned by `IceBox::ICE_PLUGIN_API_VERSION` (currently **2**). Your
plugin reports the version it was built against in `PluginInfo::APIVersion` (set it to
`ICE_PLUGIN_API_VERSION`).

* If a plugin's `APIVersion` is **greater** than the engine's, the engine **refuses to
  load it** (it was built for a newer ABI) and logs
  `Plugin '<name>' requires API version N (engine has 2)`.
* Version **2** appended the engine-extension functions to both host APIs
  ([3.14](#314-extending-the-engine--settings-components-world-assets--widget-elements)); a
  plugin built for version 1 keeps working unchanged.
* A loaded plugin gets every hook of the table in [3.4](#34-the-iplugin-interface--lifecycle)
  and every entry of the host APIs; test each host function pointer for null before
  calling it.

Always rebuild plugins against the engine version you ship with.

### 3.10 The plugin's `CMakeLists.txt`

Every plugin folder carries a `CMakeLists.txt`. It is what the
[Plugin Builder](#313-building-a-plugin--the-plugin-builder) compiles
when you build the plugin, and what a **game build** picks up when the plugin ships with
your game — you never edit the engine's own build files, you just drop your plugin folder
in. Discovery rules:

* A folder is only added if it contains a **`CMakeLists.txt`**.
* Folders are searched in the **project root** first (the parent of `ICE_CONTENT_DIR`,
  when building a game project) and then in the **engine root**; the first folder with a
  given name wins, so a project can shadow an engine plugin. An **Android** game build
  compiles plugin sources from the engine root only; a project plugin reaches an Android
  game through the library the Plugin Builder files under its
  `Binaries/Android/<ABI>/` ([3.13](#313-building-a-plugin--the-plugin-builder)).
* If `Config/Plugins.json` exists and has an `Enabled` object, only plugins listed there
  with `true` are configured — everything else is skipped with
  `Skipping disabled plugin '<name>' (not enabled in Plugins.json)`. **Tick a new plugin
  in *Tools → Plugins & Mods* before you build a game with it.**
* A plugin whose `plugin.json` declares `"EditorOnly": true` is configured **only** for
  editor builds. Every runtime configuration skips it with
  `Skipping editor-only plugin '<name>' (never built into a game)`.
* Game builds can drop plugins entirely with `-DICE_INCLUDE_PLUGINS=OFF` (and mods with
  `-DICE_INCLUDE_MODS=OFF`) — this is what the editor's **Include Plugins** /
  **Include Mods** build options set (see [Section 7](#7-shipping-plugins--mods-in-a-build)).

A minimal `CMakeLists.txt`:

```cmake
cmake_minimum_required(VERSION 3.20)
project(MyPlugin LANGUAGES CXX)

if(ICE_PLUGIN_BUILD_STATIC)
    add_library(MyPlugin STATIC Source/MyPlugin.cpp)
    target_compile_definitions(MyPlugin PRIVATE ICE_PLUGIN_STATIC_BUILD)
else()
    add_library(MyPlugin SHARED Source/MyPlugin.cpp)
endif()

# The Plugin SDK provides PluginInterface.h and (for editor UI) imgui::imgui.
target_link_libraries(MyPlugin PRIVATE IceBoxPluginSDK)

# No "lib" prefix; the engine looks for "<Name>.dll/.so/.dylib".
set_target_properties(MyPlugin PROPERTIES PREFIX "" OUTPUT_NAME "MyPlugin")

# Ship the manifest next to the dynamic library so the engine can read it.
if(NOT ICE_PLUGIN_BUILD_STATIC)
    add_custom_command(TARGET MyPlugin POST_BUILD
        COMMAND ${CMAKE_COMMAND} -E copy_if_different
            "${CMAKE_CURRENT_SOURCE_DIR}/plugin.json"
            "$<TARGET_FILE_DIR:MyPlugin>/plugin.json")
endif()
```

Notes:

* **`IceBoxPluginSDK`** is an INTERFACE target. It puts `Source/Engine/Core` on the
  include path (that's where `PluginInterface.h` lives), links `nlohmann_json` and
  `fmt`, adds `imgui::imgui` when ImGui is available, and requires **C++23**. Link it
  `PRIVATE`.
* Guard editor-only plugins (those that include `imgui.h`) so they **skip** on platforms
  where they don't apply — e.g. `if(ANDROID OR EMSCRIPTEN OR IOS) return() endif()` and
  `if(NOT TARGET imgui::imgui) return() endif()`, as the bundled AIHelper does. Its build
  file ships next to the plugin as `Plugins/AIHelper/CMakeLists.txt.example` — a complete,
  working reference you can copy. It carries the `.example` suffix so neither a game build
  nor the Plugin Builder mistakes the bundled binary plugin for one to compile.
* The build that compiles your plugin sets `ICE_PLUGIN_OUTPUT_DIR` to wherever the binary
  has to land for that build to find it: the Plugin Builder's staging folder (the library
  is copied from there into the plugin folder), `bin/<platform>/Plugins/<Name>/` next to the
  game executable inside a **game** build's build tree, `lib/Android/<ABI>/` on Android, and
  `static_plugins/<Name>/` for static builds. Respect it if you customize output paths (`Plugins/AIHelper/CMakeLists.txt.example`
  shows the full set of `RUNTIME_/LIBRARY_/PDB_OUTPUT_DIRECTORY*` properties for
  multi-config generators). That is also the directory a game build packages from, so
  a plugin that ignores it will not ship. A static build produces an archive, so there
  `ARCHIVE_OUTPUT_DIRECTORY` is the property that counts; the Plugin Builder additionally
  points CMake's default output directories at `ICE_PLUGIN_OUTPUT_DIR`, so a plugin that
  sets no output directory at all still builds with it.
* On the static platforms (Web, iOS) the build defines `ICE_PLUGIN_STATIC_NAME` as the
  plugin's manifest `Name` for every source of the plugin — that is the name
  `ICE_PLUGIN_ENTRY` registers under ([3.8](#38-entry-points-dynamic-vs-static)). Do not
  define it yourself.
* Add `add_dependencies(IceBoxEngineRuntime <plugin>)` — guarded by
  `if(TARGET IceBoxEngineRuntime)` — so your plugin is rebuilt as part of every game build
  that includes it. `Plugins/AIHelper/CMakeLists.txt.example` also guards an
  `add_dependencies(IceBoxEngine <plugin>)` the same way; that target only exists in an
  engine source tree, so the guard simply skips it everywhere else. Keeping both makes
  one `CMakeLists.txt` work in either place.

### 3.11 Worked example: a minimal editor plugin

`Plugins/MyPlugin/Source/MyPlugin.cpp`:

```cpp
#include "PluginInterface.h"
#include <imgui.h>

namespace {

class MyPlugin final : public IceBox::IPlugin {
public:
    IceBox::PluginInfo GetPluginInfo() const override {
        IceBox::PluginInfo info;
        info.Name        = "MyPlugin";
        info.Description  = "Adds a Hello panel to the editor.";
        info.Author      = "You";
        info.Version     = "1.0.0";
        info.APIVersion  = IceBox::ICE_PLUGIN_API_VERSION;
        return info;
    }

    bool OnLoad() override  { return true; }
    void OnUnload() override {}

    void OnEditorInit(const IceBox::EditorPluginContext& ctx) override {
        m_Ctx = ctx;
        if (ctx.ImGuiCtx) ImGui::SetCurrentContext(ctx.ImGuiCtx);
        if (ctx.ImGuiAllocFn && ctx.ImGuiFreeFn)
            ImGui::SetAllocatorFunctions(ctx.ImGuiAllocFn, ctx.ImGuiFreeFn, ctx.ImGuiUserData);
    }

    void OnEditorToolsMenu() override {
        if (ImGui::MenuItem("My Plugin", nullptr, m_Show)) m_Show = !m_Show;
    }

    void OnEditorUI(float /*dt*/) override {
        if (!m_Show) return;
        if (ImGui::Begin("My Plugin", &m_Show)) {
            ImGui::TextUnformatted("Hello from a native plugin!");
            if (ImGui::Button("Spawn an entity") && m_Ctx.Host)
                m_Ctx.Host->CreateEntity(m_Ctx.HostContext, "FromPlugin");
        }
        ImGui::End();
    }

private:
    IceBox::EditorPluginContext m_Ctx{};
    bool m_Show = false;
};

}

ICE_PLUGIN_ENTRY(MyPlugin)
```

Drop this (plus `plugin.json` and `CMakeLists.txt` from above) into `Plugins/MyPlugin/`,
build it with the [Plugin Builder](#313-building-a-plugin--the-plugin-builder), tick it in
*Tools → Plugins & Mods*, and you'll find *Tools → My Plugin*.

### 3.12 Shipping data & Visual Script nodes with a plugin

A plugin folder is more than a library — the engine also treats it as a small package.

**Data folders.** `Content/`, `Assets/`, `Scripts/` and `Lua/` inside a plugin folder are
packaged with the plugin on Web (embedded into the Emscripten `.data`) and iOS (copied
into the signed `.app` bundle); on Web, loose `*.lua` files at the plugin root are
embedded too. Load them at runtime relative to `PluginFolderPath`.

**Visual Script nodes.** If a plugin folder contains a `VisualScriptAPI.json`, the editor
loads it alongside the engine's own `Config/VisualScriptAPI.json` and turns its entries
into nodes in the Visual Script graph editor. This is how a plugin that registers Lua
functions (via `OnRegisterLua`) makes them usable without writing code. The Lua script
editors read the same file for their autocomplete, so these functions are also suggested
as you type, with the signature built from `args` and `ret` / `rets`. The file has the
same shape as the engine catalog:

```json
{
    "functions": [
        {
            "name": "MyPluginPing",
            "call": "MyPluginPing",
            "surface": "class",
            "category": "MyPlugin",
            "pure": false,
            "args": [
                { "name": "message", "type": "String", "opt": false },
                { "name": "targets", "type": "Array<Entity>", "opt": true }
            ],
            "ret": "Bool"
        },
        {
            "name": "MyPluginGetBounds",
            "call": "MyPluginGetBounds",
            "surface": "any",
            "category": "MyPlugin",
            "pure": true,
            "args": [],
            "ret": "(Vec2, Vec2)",
            "rets": [
                { "name": "Min", "type": "Vec2" },
                { "name": "Max", "type": "Vec2" }
            ]
        }
    ]
}
```

| Key | Meaning |
| --- | ------- |
| `name` | The function name, and the node title unless `title`/`call` say otherwise. |
| `call` | The Lua expression actually emitted. |
| `title` | Explicit node title (defaults to `call` when it contains a dot, else `name`). |
| `surface` | Where the node is offered: `class`, `level`, `widget`, `any`. |
| `category` | Palette category. |
| `pure` | `true` for a value node with no execution pins (use it for functions that only read something). |
| `ret` / `rets` | Single return type, or — for functions that return several values — a list of named outputs; the node gets one output pin per value. |
| `args` | Input pins: `name`, `type`, optional `picker`, `values` (enum), `default`, `opt`. `values` gives an `Any` or `String` pin a dropdown of those Lua expressions; when they are all keys of one table (`MyEnum.A`, `MyEnum.B`), the autocomplete shows that table as the argument's type. An `opt` argument that is left unconnected and unset is not passed, so your function's own default applies — on a `pure` (value) node only while the argument's `default` is empty (none, `0`, `false` or `""`): a value node passes any other `default`. |
| `variadic` | `true` when the function takes extra arguments (`...`); the node gets **Add Pin** / **Remove Pin** for `Any` pins after the regular ones. |
| `method`, `object`, `colon` | A method of an object instead of a free function: the node gets a **Target** pin typed `Table<object>` and emits `target.name(...)`, or `target:name(...)` with `colon: true`. |
| `aliases`, `visual` | For the Lua editor's autocomplete: `aliases` lists other names of the same function, suggested as well (the graph ignores them), and an entry with `"visual": false` is only suggested by the autocomplete and gets no node. |

**Types.** `type` (and `ret`) use the same type names as the graph editor: `Bool`, `Int`,
`Float`, `String`, `Vec2`, `Vec3`, `Vec4`, `Color`, `Entity`, `Table`, `Function` and `Any`, plus
containers and named types — `Array<Float>`, `Set<String>`, `Map<String,Int>`, `Table<Name>`
for a table of a known shape, `Enum<Name>`. Prefer the most precise type: typed pins get
literal editors and type-checked wires, while `Any` accepts anything and its unconnected
value is written as a raw Lua expression. Use `Function` for callback parameters — the node
then takes a **Function Reference** to a custom event.

Duplicate names are ignored, and entries that collide with a curated engine node are
skipped, so you cannot accidentally overwrite the built-in palette.

**Documentation.** Markdown files under `Documentation/<LANG>/` inside a plugin folder —
`Documentation/EN/`, `Documentation/RU/`, any language folder you like — open in the
editor's **Documentation** panel (*Help → Documentation*) next to the engine manuals. They
are listed on the **Documents** tab under a heading with the plugin's name, are covered by
the panel's search across all documents, and follow its language switch: a file named
`MyPlugin-EN.md` or `MyPlugin-EN-DOC.md` turns into its `-RU` twin when the reader picks
RU. A language folder that only a plugin ships is added to the panel's language list. See
[Editor → Documentation](Editor-EN-DOC.md#132-documentation).

**Editor translations.** A plugin translates its own interface with one JSON file per
editor language in `Config/Languages/`, named like the editor's own files — `en.json`,
`ru.json`, `ua.json`, `de.json`, `es.json`, `fr.json`, `it.json`, `pt.json`, `pl.json`,
`ja.json`, `zh.json`, `kr.json`, `ar.json`, `he.json`, `hi.json`:

```json
{
    "myplugin_title": "My Plugin",
    "myplugin_spawn": "Spawn an entity",
    "myplugin_spawn_tooltip": "Creates an entity named FromPlugin in the open level."
}
```

The editor loads the file of the current language when the plugin's editor side starts and
again whenever the language changes. A key missing from that file — or a missing file —
falls back to the plugin's `en.json`, so ship English first and add languages as you go.
In code, ask the host for the text:

```cpp
const char* T(const char* key) const {
    return (m_Ctx.Host && m_Ctx.Host->Localize) ? m_Ctx.Host->Localize(m_Ctx.HostContext, key) : key;
}

void OnEditorToolsMenu() override {
    if (ImGui::MenuItem(T("myplugin_title"), nullptr, m_Show)) m_Show = !m_Show;
}
```

The same keys work as the labels you hand to the registration functions
([3.6](#36-editor-extension-points)): `RegisterPanel("myplugin", "myplugin_title", …)`
gives a panel whose title follows the editor language. A plugin's own keys win over the
editor's keys of the same name, and a key your files do not define is looked up in the
editor's table, so the editor's own strings (`btn_save`, `btn_cancel`, …) are yours to
reuse. Prefix your keys with the plugin's name to keep them apart from everyone else's.
`LocalizeRaw`, `ShapeText` and `GetLanguage` are described in
[3.5](#35-host-apis--talking-back-to-the-engine), the `language_changed` event in
[3.4](#34-the-iplugin-interface--lifecycle). The bundled AIHelper keeps all of its text
this way.

**Where the editor looks.** The node catalog, the documentation and — for loaded plugins —
the translations are read from the plugin folders of the open project. The catalog and
the documentation are also read from the engine's own `Plugins/` folder; a project plugin
shadows an engine plugin with the same folder name. The Documentation panel follows
plugin changes on its own, while the node palette and the autocomplete are built once per
editor session: restart the editor after adding a plugin that ships a catalog.

**Editor data stays out of games.** `Documentation/` and `Config/Languages/` exist for the
editor only, so no game build packages them ([7.2](#72-what-the-build-does)).

### 3.13 Building a plugin — the Plugin Builder

Because a plugin never links against the engine — it only includes `PluginInterface.h`
and talks through the host function tables — it is compiled entirely on its own, with no
engine build involved. That is how you build every plugin you write.

`Tools/PluginBuilder/` does exactly that, and ships with every engine installation:

| Platform | Script |
| -------- | ------ |
| Windows | `Tools\PluginBuilder\build_plugins_windows.bat` |
| Linux | `Tools/PluginBuilder/build_plugins_linux.sh` |
| macOS | `Tools/PluginBuilder/build_plugins_macos.sh` |
| Android | `Tools\PluginBuilder\build_plugins_android.bat` (Windows) · `Tools/PluginBuilder/build_plugins_android.sh` (Linux, macOS) |
| iOS | `Tools/PluginBuilder/build_plugins_ios.sh` (macOS with Xcode) |
| Web | `Tools\PluginBuilder\build_plugins_web.bat` (Windows) · `Tools/PluginBuilder/build_plugins_web.sh` (Linux, macOS) |
| Xbox | `Tools\PluginBuilder\build_plugins_xbox.bat` (Windows, Microsoft GDK) |

Run one and it scans `Plugins/`, lists every plugin with its state — `NOT BUILT`,
`OUTDATED`, `BUILT` or `NO BUILD` (no `CMakeLists.txt`, nothing to compile) — and lets
you pick what to build. Pressing Enter builds everything that needs it. The Android,
iOS, Web and Xbox scripts also show `EDITOR ONLY` for plugins that never ship with a
game.

For each selected plugin it configures the small CMake project in
`Tools/PluginBuilder/Harness/`, which recreates the `IceBoxPluginSDK` interface target
against the engine's own `Source/Engine/Core` headers, `add_subdirectory()`s the plugin
into it, and compiles **only the plugin** into a scratch tree under `out/pluginbuild/`.
The finished library is then copied into the plugin folder, so the folder ends up as:

```
Plugins/AIHelper/
    plugin.json
    AIHelper.dll        (.so on Linux, .dylib on macOS)
```

That folder is the shareable plugin: zip it, hand it to somebody, and they drop it into
their own `Plugins/` and tick it in *Tools → Plugins & Mods*. Nothing is compiled inside
the plugin folder, so no object files or CMake caches are left behind.

The dependencies (`nlohmann-json`, `fmt`, and the docking build of `imgui`) are resolved
in this order: an explicit `--vcpkg-installed <dir>`, then any `vcpkg_installed/<triplet>`
tree an earlier engine or game build already produced on this machine, then vcpkg with
`Harness/vcpkg.json` — which pins the engine's own baseline, ImGui feature set and
overlay ports. The harness refuses to build against a non-docking ImGui, because such a
plugin would corrupt the editor's ImGui state on its first draw call.

Three things must match the engine you load the plugin into: the **configuration**
(`Release` ↔ `Release`), the **architecture**, and the **ABI version**
([3.9](#39-api--abi-versioning)). Full option list, examples and troubleshooting are in
`Tools/PluginBuilder/README.md` (Russian: `README.ru.md`).

#### Game platforms — Android, iOS, Web and Xbox

The desktop scripts build the library the editor loads, which desktop games ship too. A
game on another platform needs the plugin built with that platform's toolchain, and the
other four scripts do exactly that, filing each result under the plugin's `Binaries/`
folder so one plugin folder can carry every platform:

| Script | Builds | Into |
| ------ | ------ | ---- |
| Android | one `.so` per ABI (`--abi arm64-v8a`, `armeabi-v7a`, `x86_64`, `x86` or `all`) | `Binaries/Android/<ABI>/lib<Name>.so` |
| iOS | a static library for devices or the Simulator (`--sdk device`, `simulator` or `all`) | `Binaries/iOS/arm64/` · `Binaries/iOS/arm64-simulator/` |
| Web | a static library per variant (`--variant wasm32`, `wasm32-pthreads`, `wasm64`, `wasm64-pthreads` or `all`) | `Binaries/Web/<variant>/` |
| Xbox | a DLL per device family (`--device-family desktop`, `xboxone`, `scarlett` or `all`) | `Binaries/Xbox/<family>/` |

A game build uses them for every plugin it does not compile from source — a plugin that
ships without sources, or a project plugin on Android:

* **Build Game → Android** packs `Binaries/Android/<ABI>/*.so` into the APK, and so does
  an on-device build in the Android editor, for the ABIs its runtime template carries.
* **Build Game → iOS** and **Build Game → Web** link the libraries of the slice or
  variant they build into the runtime.
* **Build Game → Xbox** packages the DLLs of the device family it builds in place of the
  plugin's Windows DLLs; an Xbox One or Xbox Series build without them leaves the Windows
  DLLs out, because they cannot load on a console.

Sources always win: a plugin the game compiles itself ignores its `Binaries/`. When a
plugin has neither, the build log names the Plugin Builder command that fills the gap,
and the game still ships the plugin's data. Pick the target that matches the game — the
Android ABI, the iOS destination, the Web memory model and pthreads switch, the Xbox
device family — and keep `--min-sdk` / `--deployment-target` at or below the game's.
`Tools/PluginBuilder/README.md` covers each platform in detail, including what a
`CMakeLists.txt` needs to build everywhere.

### 3.14 Extending the engine — settings, components, world assets & widget elements

Besides editor tooling, a plugin can add pieces of the engine itself. You describe them with
plain C structs, the editor builds their user interface, the project saves their values, and
the game runs them — with no editor code in your plugin at all.

| What | Register with | Where it shows up | Saved in |
| ---- | ------------- | ----------------- | -------- |
| Engine settings | `RegisterSettings` | **Edit → Preferences → Plugins** | `Config/Engine.json` → `"Plugins"` |
| Class components | `RegisterComponentType` | **Add Component → Plugins** in the Class Editor; the Properties panel of level entities | the class or level file |
| World asset types | `RegisterWorldAssetType` | the **Level Outliner** and the viewport | the level file (`WorldAssets`) |
| Widget elements | `RegisterWidgetElementType` | **Add Element → Plugins** in the Widget Editor | the `.ice_widget` file |

All four registration functions live in the `RuntimeHostAPI`, so the same registration
serves the editor and the shipped game. Call them from `OnEngineInit`:

```cpp
void OnEngineInit(const IceBox::PluginRuntimeContext& ctx) override {
    m_Host = ctx.Host;
    m_HostContext = ctx.HostContext;
    if (!m_Host || !m_Host->RegisterComponentType) return;
    m_Host->RegisterComponentType(m_HostContext, &kSpinnerType);
}
```

Every descriptor, context and table starts with `StructSize`; the defaults in
`PluginInterface.h` fill it in. Descriptors are copied when you register, so they can live on
the stack. The function pointers you register are called on the main thread.

#### 3.14.1 Properties

Settings, components, world assets and widget elements all describe their data the same way —
as an array of `IcePropertyDesc`:

| Field | Meaning |
| ----- | ------- |
| `Name` | The key the value is stored under. Unique within the array. |
| `Type` | One of the `IcePropertyType` values below. |
| `Label` | Text of the field in the editor; defaults to `Name`. |
| `Tooltip` | Hover text in the editor. |
| `Default` | The default value, written as text (see below). |
| `Min`, `Max` | When `Max > Min`, numbers are clamped to this range (also every component of a vector). |
| `Step` | Drag speed of numeric fields. |
| `Options` | `Enum`: the choices, separated by `\|` — `"Low\|Medium\|High"`. `Asset`: the allowed file extensions — `"png\|ice_sprite"`; without them the field takes any path, typed in or dragged from the Content Browser. |

`Label`, `Tooltip` and every enum choice are looked up as keys of your plugin's
`Config/Languages/` files ([3.12](#312-shipping-data--visual-script-nodes-with-a-plugin)), so
they follow the editor language.

| `IcePropertyType` | Editor field | Stored as | `Default` text |
| ----------------- | ------------ | --------- | -------------- |
| `Bool` | checkbox | `true` / `false` | `"true"`, `"1"`, `"yes"`, `"on"` — anything else is `false` |
| `Int` | integer drag | integer | `"10"` |
| `Float` | drag | number | `"0.5"` |
| `String` | text field | string | the text |
| `Text` | multi-line text field | string | the text |
| `Vec2` / `Vec3` | 2 / 3 drags | `[x, y]` / `[x, y, z]` | `"1, 2"` — separated by commas, semicolons or spaces |
| `Color` | color picker | `[r, g, b, a]`, 0…1 | `"1, 0.5, 0, 1"` — a missing component is `1` |
| `Enum` | combo box | index of the choice | a choice name or its index |
| `Asset` | asset picker | path relative to the project | the path |

Whatever reaches a value — a saved file, the editor, Lua, Python or your own code — is
**sanitized** against the declaration: a missing value takes its default, a value of another
type is converted (`"12"` becomes `12` for an `Int`), numbers are clamped to `Min`…`Max` and an
enum index to the list of choices. Keys you did not declare are kept as they are, so values
written by a newer version of your plugin survive an older one.

Your code reads and writes values through an **`IcePropertyBag`** — a table of functions plus
an opaque pointer, always called with the bag as the first argument:

| Function | Does |
| -------- | ---- |
| `Has(bag, key)` | Whether the key exists. |
| `GetBool` / `GetInt` / `GetFloat(bag, key, fallback)` | The value, or `fallback` when it is missing or not a number/bool. |
| `GetString(bag, key, outBuf, bufSize)` | Copies the text (a non-string value as JSON) and returns the length it needs. |
| `GetFloats(bag, key, outValues, count)` | Copies up to `count` numbers of a vector or color and returns how many it holds. |
| `SetBool` / `SetInt` / `SetFloat` / `SetString(bag, key, value)` | Writes a value; `false` when the bag is read-only. |
| `SetFloats(bag, key, values, count)` | Writes a vector or color. |
| `ToJson(bag, outBuf, bufSize)` | The whole bag as a JSON object. |
| `FromJson(bag, json)` | Merges the keys of a JSON object into the bag. |

Bags handed to drawing callbacks and the applied settings are **read-only**; everything else
— `OnStart`, `OnUpdate`, `OnStop`, `OnEvent`, the enumeration callbacks, the settings draft and
custom inspectors — gets a writable bag, and what you write is stored with the instance.

```cpp
static const IceBox::IcePropertyDesc kSpinnerProps[] = {
    { sizeof(IceBox::IcePropertyDesc), "speed",  IceBox::IcePropertyType::Float, "spinner_speed", "spinner_speed_tooltip", "90", -720.0f, 720.0f, 1.0f, nullptr },
    { sizeof(IceBox::IcePropertyDesc), "tint",   IceBox::IcePropertyType::Color, "spinner_tint",  nullptr,                 "1, 0.8, 0.2, 1" },
    { sizeof(IceBox::IcePropertyDesc), "shape",  IceBox::IcePropertyType::Enum,  "spinner_shape", nullptr,                 "Bar", 0.0f, 0.0f, 0.0f, "Bar|Cross" },
    { sizeof(IceBox::IcePropertyDesc), "sprite", IceBox::IcePropertyType::Asset, "spinner_sprite", nullptr,                "", 0.0f, 0.0f, 0.0f, "ice_sprite|png" },
};
```

#### 3.14.2 Drawing — `IceDrawContext`

Components, world assets and widget elements draw through an `IceDrawContext`. The same
callback serves the editor and the game; `Editor` tells them apart, and the engine maps your
coordinates to the screen:

* `x` grows to the **right** and `y` grows **up**; `(0, 0)` is the origin of the thing you draw —
  the component instance's position, the world asset's bottom-left corner, the widget
  element's bottom-left corner.
* Rotation, scale and mirroring of the owner are already applied: you always draw in its own
  unrotated, unscaled space.
* `Width` and `Height` are the size of the box you draw into — a world asset's `Size`, a widget
  element's size — and `0` for components.
* `Time` is a clock in seconds for animations. A widget element's clock holds while the game is
  paused if its widget has **Pauses With Game** on, and continues from there afterwards.

| Function | Draws |
| -------- | ----- |
| `Rect(dc, x, y, w, h, color)` | A filled rectangle; `(x, y)` is its bottom-left corner. |
| `RectOutline(dc, x, y, w, h, thickness, color)` | A rectangle outline whose stroke lies inside the rectangle. |
| `Line(dc, x1, y1, x2, y2, thickness, color)` | A line. |
| `Circle(dc, x, y, radius, thickness, color)` | A filled circle when `thickness <= 0`, otherwise a ring that thick, inside the radius. |
| `Image(dc, path, x, y, w, h, color)` | An `.ice_sprite` (its frame rectangle) or an image file, tinted by `color`. |
| `Text(dc, text, font, x, y, size, align, color)` | Text whose **baseline** starts at `(x, y)`; `size` is the font size, `align` is `0` left, `1` centered, `2` right of `x`; `font` is a `.ttf` / `.otf` path or `nullptr` for the default font. |

`color` points at four floats, RGBA from 0 to 1; `nullptr` is white. Lengths — sizes,
thickness, radius, text size — are in the same units as the coordinates.

The editor's own previews — components and world assets in the level viewport and the Class
Editor, elements on the Widget Editor canvas — are drawn with ImGui, so text there uses the
editor's font and stays upright. Everywhere else the engine renderer draws: components and
world assets into the world through the script draw list, where text stays upright as well and
only its position follows the owner's rotation; widget elements inside their widget (also in
the level viewport), with their text rotated and mirrored like the rest of the element, clipped
by **Clip Children** like the built-in elements and faded by the element's opacity.

#### 3.14.3 Engine settings

Settings a plugin declares show up in **Edit → Preferences → Plugins** and are saved with the
project:

```cpp
static void OnSettingsChanged(const IceBox::IcePropertyBag* settings, void* user) {
    static_cast<MyPlugin*>(user)->ApplyQuality(settings->GetInt(settings, "quality", 1));
}

static const IceBox::IcePropertyDesc kSettings[] = {
    { sizeof(IceBox::IcePropertyDesc), "quality", IceBox::IcePropertyType::Enum, "myplugin_quality", nullptr, "Medium", 0, 0, 0, "Low|Medium|High" },
    { sizeof(IceBox::IcePropertyDesc), "endpoint", IceBox::IcePropertyType::String, "myplugin_endpoint", nullptr, "https://example.com" },
};

void OnEngineInit(const IceBox::PluginRuntimeContext& ctx) override {
    IceBox::IceSettingsDesc desc;
    desc.Category = "myplugin_title";
    desc.Properties = kSettings;
    desc.PropertyCount = 2;
    desc.OnChanged = &OnSettingsChanged;
    desc.User = this;
    ctx.Host->RegisterSettings(ctx.HostContext, &desc);

    const IceBox::IcePropertyBag* settings = ctx.Host->GetSettings(ctx.HostContext);
    ApplyQuality(settings->GetInt(settings, "quality", 1));
}
```

| `IceSettingsDesc` field | Meaning |
| ----------------------- | ------- |
| `Category` | Heading of your section in the **Plugins** tab; defaults to the plugin name. |
| `Properties`, `PropertyCount` | The declared settings. |
| `OnChanged(settings, user)` | Called after the applied values changed, with the read-only applied bag. |
| `User` | Handed back to `OnChanged`. |

* **Values.** `GetSettings()` returns the **applied** values. They come from
  `Config/Engine.json` → `"Plugins"` → `"<PluginName>"`, completed with the defaults; the file
  ships with the game, so the game starts with the values you saved.
* **Editing.** The **Plugins** tab draws a field for each declared setting. The tab's buttons
  work like the other tabs: **Apply** makes the edited values live (calling `OnChanged` where
  something changed), **Save** writes them to `Config/Engine.json`, **Reset** returns the
  fields to the defaults; the global **Save All**, **Apply All** and **Reset All to Defaults**
  include the plugins.
* **Your own page.** A page registered with `RegisterSettingsPage` is drawn inside your
  section, below the generated fields. Edit the same values there through
  `EditorHostAPI::GetSettingsDraft()` — the draft the tab's buttons apply and save — and
  `OpenSettings()` brings the user to your section.
* **Scripts.** Lua reads the applied values with `Plugins.GetSettings(name)` and
  `Plugins.GetSetting(name, key)` ([LuaAPI](LuaAPI-EN-DOC.md)); editor Python reads them with
  `project.get_plugin_settings(name)` and changes them with
  `project.set_plugin_settings(name, values, save=False)` ([PythonAPI](PythonAPI-EN-DOC.md)).

Calling `RegisterSettings` again replaces the declaration and keeps the stored values.

#### 3.14.4 Class components

A component type adds an entry to **Add Component → Plugins** in the Class Editor; on the
entities of a level the Properties panel shows and edits its instances:

```cpp
static void SpinnerUpdate(IceBox::IceComponentContext* ctx, float dt, void* user) {
    const float speed = ctx->Properties->GetFloat(ctx->Properties, "speed", 90.0f);
    auto* host = static_cast<MyPlugin*>(user)->Host();
    float rotation = 0.0f;
    if (host->GetEntityTransform(static_cast<MyPlugin*>(user)->HostContext(), ctx->Entity, nullptr, nullptr, &rotation)) {
        rotation += speed * dt;
        host->SetEntityTransform(static_cast<MyPlugin*>(user)->HostContext(), ctx->Entity, nullptr, nullptr, &rotation);
    }
}

static void SpinnerDraw(IceBox::IceComponentContext* ctx, IceBox::IceDrawContext* draw, void*) {
    float tint[4] = { 1, 1, 1, 1 };
    ctx->Properties->GetFloats(ctx->Properties, "tint", tint, 4);
    draw->Rect(draw, -32, -4, 64, 8, tint);
}

IceBox::IceComponentTypeDesc kSpinnerType = [] {
    IceBox::IceComponentTypeDesc d;
    d.TypeName = "MyPlugin.Spinner";
    d.DisplayName = "spinner_title";
    d.Category = "MyPlugin";
    d.Flags = IceBox::ICE_COMPONENT_DRAW_IN_GAME;
    d.Properties = kSpinnerProps;
    d.PropertyCount = 4;
    d.OnUpdate = &SpinnerUpdate;
    d.OnDraw = &SpinnerDraw;
    return d;
}();
```

| `IceComponentTypeDesc` field | Meaning |
| ---------------------------- | ------- |
| `TypeName` | Unique type name: letters, digits, `_`, `-` and `.`. Prefix it with your plugin's name. It cannot be the name of a built-in component. |
| `DisplayName`, `Tooltip` | Text of the menu entry and the component header (localization keys or plain text). |
| `Category` | Groups types into a sub-menu of **Add Component → Plugins** (a localization key or plain text); types without one are listed directly. |
| `Flags` | `ICE_COMPONENT_UNIQUE` — at most one instance per entity. `ICE_COMPONENT_DRAW_IN_GAME` — `OnDraw` also runs in the game. |
| `Properties`, `PropertyCount` | The values every instance carries. |
| `OnStart(ctx, user)` | The instance starts running: the first runtime frame it exists in. |
| `OnUpdate(ctx, dt, user)` | Every runtime frame while the entity is enabled together with all its parents ([disabling an entity](LuaAPI-EN-DOC.md#disabling-an-entity)). `dt` is in the entity's own time — the game delta times its [time scale](LuaAPI-EN-DOC.md#per-entity-time-scale), like the `dt` of its scripts. |
| `OnStop(ctx, user)` | The instance stops: Play stops, the level changes, the component or its entity is removed, or your plugin unloads. |
| `OnDraw(ctx, draw, user)` | Draws the instance — in the editor viewport and the Class Editor always, in the game with `ICE_COMPONENT_DRAW_IN_GAME`. |
| `User` | Handed to every callback. |

`IceComponentContext` describes the instance a callback is about:

| Field | Meaning |
| ----- | ------- |
| `Entity` | UUID of the entity — the address of every `RuntimeHostAPI` entity function. |
| `TypeName`, `InstanceName` | The type, and the instance's name shown in the editor. |
| `Index` | The instance's index among the entity's instances of this type. |
| `Position[3]`, `Scale[2]`, `Rotation` | The instance's world transform — the entity's transform combined with the instance's local transform. |
| `Properties` | The instance's values (read-only in `OnDraw`). |
| `State` | A pointer of your own. What you store here comes back in every later callback of this instance — allocate in `OnStart`, free in `OnStop`. |

In the editor each instance has a name, a **local transform** (offset, scale and rotation from
the entity, with a gizmo in the Class Editor viewport) and its property fields. A type without
`ICE_COMPONENT_UNIQUE` can have several instances, added with **+ Add Instance**. Plugin
components take part in everything built-in components do:

* **Classes** — child classes inherit them, a value edited in the child overrides only that
  value (reset it from the instance's context menu), and class components contribute them.
* **Levels** — they are saved with the entity, duplicated with it, and the editor's undo
  covers them.
* **Multiplayer** — they replicate with the rest of the entity's components.
* **Scripts** — Lua's `HasComponent`, `AddComponent` and `RemoveComponent` accept your type
  name, and the `Plugins` table reads and writes their properties
  ([LuaAPI](LuaAPI-EN-DOC.md)); every component function of the editor Python API accepts it as
  well ([PythonAPI](PythonAPI-EN-DOC.md)).

From native code, `EnumComponents`, `WithComponent`, `AddComponent` and `RemoveComponent` of
the `RuntimeHostAPI` reach the instances of the running scene
([3.5](#35-host-apis--talking-back-to-the-engine)).

#### 3.14.5 World asset types

A world asset type turns a file extension into something that is **placed in levels**: drag a
file with that extension from the Content Browser into the Level Outliner or the viewport, and
the level gets an entry with a position, a scale and the type's properties. Combine it with
`RegisterAssetType` ([3.6](#36-editor-extension-points)) to let users create such files.

| `IceWorldAssetTypeDesc` field | Meaning |
| ----------------------------- | ------- |
| `Extension` | The file extension, with or without the dot; case does not matter. Extensions starting with `.ice` belong to the engine. |
| `DisplayName` | Type name shown in the Level Outliner. |
| `Badge`, `BadgeColor[4]` | The tag drawn before its entries in the Level Outliner; `[WA]` by default. |
| `Size[2]` | Size of its box in world units, starting at the position (the bottom-left corner) and scaled by the entry's scale. `0, 0` makes it a point with a small handle. |
| `Flags` | `ICE_WORLD_ASSET_DRAW_IN_GAME` — `OnDraw` also runs in the game. |
| `Properties`, `PropertyCount` | The values every placed entry carries. |
| `OnStart` / `OnUpdate` / `OnStop` | Like components: the level starts running, every runtime frame, the level stops or your plugin unloads. |
| `OnDraw` | Draws an entry — in the editor viewport always, in the game with the flag. |
| `User` | Handed to every callback. |

`IceWorldAssetContext` carries `AssetPath`, `Name`, `Index` (the entry's position in the level's
world asset list), `Position[3]`, `Scale[2]`, `Size[2]`, `Properties` and `State`, with the
same meaning as for components.

In the editor the entries are listed and managed in the Level Outliner like the built-in view
and cinema assets, under the type's badge; selecting one shows its transform and properties in
the Properties panel and a move/scale gizmo in the viewport, and a click on its box in the
viewport selects it. Lua reaches the entries of the running level through
`Plugins.GetWorldAssets` and the `Plugins.*WorldAssetProperty*` functions, editor Python
through `editor.get_world_assets()` / `editor.set_world_asset()`, which carry a `properties`
dictionary, and native code through `EnumWorldAssets`.

#### 3.14.6 Widget elements

A widget element type adds an entry to **Add Element → Plugins** in the Widget Editor (and to
the **Plugins** section of an element's right-click menu, as a child). The element has
everything a built-in element has — anchors, pivot, size, rotation, scale, flip, opacity,
color, visibility, Z order, clipping, tooltip, navigation, Lua callbacks and animations — and
your plugin draws its content and handles its input.

| `IceWidgetElementTypeDesc` field | Meaning |
| -------------------------------- | ------- |
| `TypeName` | Unique type name, with the same rules as components; it cannot be the name of a built-in element (`Button`, `Text`, …). |
| `DisplayName` | Text of the menu entry and of the element's type in the inspector. |
| `Badge` | The tag before the element in the hierarchy; `[PL]` by default. |
| `DefaultSize[2]` | The size of a new element, and its desired size when **Desired Size** is on. |
| `Properties`, `PropertyCount` | The values every element of this type carries, shown under **Plugin Properties**. |
| `OnDraw(ctx, draw, user)` | Draws the element every frame it is visible — in the Widget Editor, in the level viewport and in the game. |
| `OnEvent(ctx, eventName, x, y, user)` | Pointer and gamepad input; see below. A type without it ignores input. |
| `User` | Handed to every callback. |

`IceWidgetElementContext` fields:

| Field | Meaning |
| ----- | ------- |
| `TypeName`, `ElementName`, `ElementId` | The type, and the element's name and id inside its widget. |
| `WidgetPath` | The `.ice_widget` that holds the element. |
| `Entity`, `Instance` | UUID of the entity showing the widget and the id of that widget instance — together with `ElementId` they identify one element on screen. Both are `0` in the Widget Editor. |
| `Width`, `Height` | The element's size in widget units — the box you draw into. |
| `Color[4]` | The element's **Color**; while the element uses custom state colors, its hovered or pressed color. |
| `Opacity` | The element's effective opacity (parents and animations included). The draw context already applies it to everything you draw. |
| `Hovered`, `Pressed`, `Focused` | Pointer over the element, pressed (by the pointer or the gamepad), selected by gamepad navigation. |
| `Editor` | `true` when drawing outside a running game. |
| `Properties` | The element's values — read-only in `OnDraw`, writable in `OnEvent`; what you write stays on that widget instance. |

`OnEvent` receives these events while the element is visible and **Interactable**; `x`, `y`
are the pointer position in the element's own space (`(0, 0)` at its bottom-left corner,
`y` up):

| Event | When |
| ----- | ---- |
| `HoverEnter` / `HoverExit` | The pointer entered / left the element (`HoverExit` passes `0, 0`). |
| `Move` | The pointer moved over the element without a button held. |
| `Press` | A button was pressed on the element. |
| `Drag` | The pointer moved while the press that started on the element is held — also outside the element. |
| `Release` | That press ended — always sent after `Press`, wherever the pointer is. |
| `Click` | Sent after `Release` when the pointer is still over the element, and when gamepad navigation activates it (at its center). The element's **On Click** Lua callback runs as well. |

An element whose type has `OnEvent` can be focused by gamepad and keyboard navigation, and a
drag that starts on it is not taken over by a dragging **Scroll View**.

Scripts address plugin elements like the others: `AddWidgetElement`, `CreateElement` and
`AddSubWidgetElement` accept your type name, `GetElementType` returns `"Plugin"`, and the
`…PluginType`, `…PluginProperties`, `…PluginProperty` functions read and write the values
([LuaAPI](LuaAPI-EN-DOC.md)). In the `.ice_widget` file the element is saved as
`"Type": "Plugin"` with `"PluginType"` and `"PluginProperties"`.

#### 3.14.7 Custom inspectors

The editor generates fields for your properties. To draw them yourself, register an inspector
from `OnEditorInit`:

```cpp
static bool SpinnerInspector(IceBox::IcePropertyBag* properties, const char* typeName, void* user) {
    float speed = properties->GetFloat(properties, "speed", 90.0f);
    if (ImGui::SliderFloat("Speed", &speed, -720.0f, 720.0f)) {
        properties->SetFloat(properties, "speed", speed);
        return true;
    }
    return false;
}

ctx.Host->RegisterInspector(ctx.HostContext, IceBox::IceInspectorKind::Component, "MyPlugin.Spinner", &SpinnerInspector, this);
```

`kind` is `Component`, `WorldAsset` (then `typeName` is the extension) or `WidgetElement`. The
callback draws ImGui in place of the generated fields and edits a sanitized copy of the
values; the editor stores the copy and records an undo step when it changed. Return `true`
when you changed something the engine cannot see — for example after `FromJson`. Registering
the same type again replaces the callback, and unloading removes it.

#### 3.14.8 When the plugin is missing

A level, class or widget that uses your types stays valid when your plugin is disabled or not
installed: the entries keep all their values and are saved unchanged, the editor marks them
(a note in the component, the extension in the Level Outliner, a placeholder box in the Widget
Editor), and nothing runs or draws until the plugin is back.

---

# Part II — Mods (Lua + content)

## 4. The mod system

A mod is a folder under `Mods/` containing a `mod.json` manifest, an entry Lua script,
and any content it ships. The engine discovers it, and when enabled runs its entry script
inside its **own Lua environment**, then dispatches lifecycle hooks to it. Mods never
compile and can be toggled live.

> **Mods are a runtime feature.** They are loaded when Play mode (or the shipped game)
> starts and unloaded when it stops — they never run while you are just editing. The
> Mods tab says as much at the bottom of the list.

### 4.1 What a mod can do

* **Ship content** — bundle `.ice_class` game objects, `.ice_widget` UIs, sprites, textures and
  any other assets inside the mod folder, referenced relative to the mod directory.
* **Spawn and drive gameplay** — instantiate its classes at runtime, schedule timers,
  read/write shared game state, and generally use the engine's **Lua API**.
* **Hook the level lifecycle** — run logic when the mod loads/unloads, when levels
  start/end, and every frame or fixed tick.
* **Split itself into modules** — load extra Lua files from its own folder with
  `ModRequire`.
* **Extend the example/base game non-destructively** — add mechanics and UI without
  editing base-game files.

> What a mod *can call* is the engine's Lua API (e.g. `SpawnEntity`, `SetInterval`,
> `GetGameInt`/`SetGameInt`, …). That API is documented in
> [LuaAPI-EN-DOC.md](LuaAPI-EN-DOC.md), whose **§41 Mods** section is the scripting-side
> companion to this chapter. This document covers the mod *structure* and *lifecycle*.

### 4.2 Anatomy of a mod

```
Mods/MyMod/
    mod.json                      # manifest (name, version, entry script, load order …)
    main.lua                      # entry script (runs in the mod's own env)
    Icon.png                      # optional icon shown in the Mods tab
    README.md                     # optional; indexed by the AI Helper plugin
    modules/                      # optional extra Lua loaded with ModRequire
        helpers.lua
    Content/                      # assets the mod ships
        Classes/   *.ice_class
        Widgets/   *.ice_widget
        Assets/    *.png, *.ice_sprite, ...
```

This mirrors the bundled `Mods/PlatformerTimeAttack`, which ships a HUD class, a HUD
widget with its own script, a sprite atlas, a font, two sounds and a localization table.

### 4.3 The `mod.json` manifest

```json
{
    "Name": "MyMod",
    "Description": "Spawns a pickup when a level starts.",
    "Author": "You",
    "Version": "1.0.0",
    "Icon": "Icon.png",
    "EntryScript": "main.lua",
    "LoadOrder": 100,
    "APIVersion": 1,
    "Dependencies": []
}
```

| Field | Meaning | Default |
| ----- | ------- | ------- |
| `Name` | Unique mod name (matches `Mods.json`). | folder name |
| `Description` | Shown in the Mods tab. | `""` |
| `Author` | Shown in the Mods tab. | `""` |
| `Version` | Display version; also exposed to the script as `MOD_VERSION`. | `"1.0.0"` |
| `Icon` | Path (relative to the mod folder) to a `.png` / `.jpg` / `.jpeg` icon. | auto-detected |
| `EntryScript` | Lua file run on load. | `main.lua` |
| `LoadOrder` | Lower values load first. | `100` |
| `APIVersion` | Mod API version this mod targets. | `1` |
| `Dependencies` | Names of other mods that must load first. | `[]` |

Icon resolution is identical to plugins — see [3.3](#33-the-pluginjson-manifest).

> **`APIVersion` is checked against the engine's plugin ABI version** (currently **1**).
> A mod that declares a higher number is refused with
> `Mod '<name>' requires API version N (engine has 1)`. Leave it at `1` unless you have
> a reason to raise it.

### 4.4 The mod environment & injected globals

Each mod's entry script runs in its **own Lua environment**, so a mod's
top-level locals/globals don't collide with other mods or the level script. The
environment inherits the engine's global Lua API and, when a scene is active, the level
API is bound into it as well. The engine injects these globals:

| Global | Value |
| ------ | ----- |
| `MOD_NAME` | The mod's name. |
| `MOD_VERSION` | The mod's version string. |
| `MOD_DIR` | Absolute path to the mod folder (forward slashes). Use it to reference shipped content. |
| `ModRequire(name)` | Loads another Lua file from this mod. See below. |

Reference your bundled content relative to `MOD_DIR`:

```lua
local PICKUP = MOD_DIR .. "/Content/Classes/CL_Pickup.ice_class"
```

**`ModRequire`** is the mod-local equivalent of `require`. It replaces `.` with `/`,
appends `.lua`, resolves the path against `MOD_DIR`, runs the file **in the same environment**
as the mod (so `MOD_NAME`/`MOD_DIR` are visible there too) and returns whatever the file
returns:

```lua
local helpers = ModRequire("modules.helpers")   -- <MOD_DIR>/modules/helpers.lua
if helpers then helpers.SayHello() end
```

It soft-fails: a missing file, a syntax error or a runtime error is logged with the mod
name and `ModRequire` returns `nil`, leaving the rest of the mod loading. There is no
result cache — each call re-runs the file.

#### What is private and what is shared

The isolation covers the names a mod defines itself. Everything the mod reaches through
the engine's global table is shared with the game and with every other mod:

* **Private:** the mod's top-level variables and functions (its lifecycle hooks included),
  `MOD_NAME`, `MOD_VERSION`, `MOD_DIR` and `ModRequire`. Another mod cannot see or
  overwrite them.
* **Shared:** the engine module tables (`Audio`, `Map`, `Network`, …), the standard library
  tables (`string`, `table`, `math`, …) and the global table `_G` itself.

A mod can therefore **hook** the game by wrapping a shared function. This is intended: it
lets a mod change behavior that the game does not expose through an event. The change
applies to the game and to every other mod, so keep the original and call it rather than
replacing the function outright:

```lua
local originalPlaySound = Audio.PlaySound
Audio.PlaySound = function(name, options)
    Print("[" .. MOD_NAME .. "] sound: " .. tostring(name))
    return originalPlaySound(name, options)
end
```

* A plain assignment such as `Print = MyPrint` only shadows the name inside your mod. Assign
  through `_G` (`_G.Name = value`) to publish a value or function to every script that does
  not define its own `Name` — the way to offer an API to other mods.
* Functions the engine binds into each script's own environment — the entity functions
  such as `SetPosition` and the level functions such as `SpawnEntity` — are separate per
  script, so replacing one changes it only for your mod.
* Widget (UI) scripts run in a separate Lua state; a mod's changes do not reach them.

#### Mods started by the game

Because a mod shares `_G`, `package.loaded` and every module the game has loaded, a mod can replace any rule of the
game. A game that has to keep its rules out of reach of mod code turns on **Edit → Preferences → Engine →
Scripting → Mods Are Started by the Game** (`Engine.GameStartsMods` in `Config/Engine.json`). The engine then never
runs a mod: it still discovers mods, lists them in the `Mods` API, installs and removes player mods and saves which
ones are enabled, but runs no entry script and dispatches no hook of [4.5](#45-lifecycle-hooks). The game loads the
files of the mods it chooses into an environment it builds itself — `loadfile(path, "t", env)` reads the folders of
the discovered mods — so mod code reaches only what the game puts into that environment, and tables put there as
read-only views made with [`ReadOnly`](LuaAPI-EN-DOC.md#readonly--read-only-views-of-tables) can be read but not
changed; [Lua API → Mods started by the game](LuaAPI-EN-DOC.md#mods-started-by-the-game) has an example. Plugins that players
put into their own `Plugins/` folder on macOS and iOS ([5.5](#55-player-installed-plugins--mods)) are not loaded in
this mode, because native code cannot be sandboxed. The Mods tab of the Plugins & Mods panel says so above the list,
and ticking a mod there only marks it enabled.

Together with **Protect Content**
([Profiling & Building → Protect Content](Profiling-And-Building-EN-DOC.md#protect-content)) the game's own code also
stays out of sight: it ships as bytecode inside a pak encrypted with the game's key, the game mounts no pak a player
puts next to it, and scripts — mods included — have no `string.dump` to turn a game function back into bytecode.
Mods themselves stay Lua source and load as described above.

### 4.5 Lifecycle hooks

Define these as **global functions** in your entry script (or in a file pulled in with
`ModRequire`). The engine calls them automatically:

| Hook | When |
| ---- | ---- |
| `OnModLoad()` | Once, right after the mod's script loads — before the level script runs at play start. (If the mod is enabled mid-session while a level is already active, `OnLevelStart()` is then called too.) |
| `OnLevelStart()` | Each time a level becomes active, **after** the level script and every entity script has been initialized. Dispatched to every loaded mod. |
| `OnLevelUpdate(dt)` | Every frame while the level runs, after the level script's `OnLevelUpdate` and before entity scripts. |
| `OnLevelFixedUpdate(dt)` | Every fixed-timestep tick — use this for physics-adjacent work. |
| `OnLevelLateUpdate(dt)` | Every frame, after the regular update pass. |
| `OnLevelEnd()` | Each time the active level ends/unloads. Dispatched to every loaded mod. |
| `OnModUnload()` | When the mod is unloaded (disabled or on shutdown). Clean up timers, spawned entities, etc. here. |

A typical pattern: set up state and timers in `OnLevelStart`, tear them down in
`OnLevelEnd`/`OnModUnload`.

Errors are per-mod and non-fatal: a hook that raises is logged as
`[Mod:<name>] <hook> error: …` and the other mods still receive the same event. The
per-frame hooks are suppressed while the Lua debugger has execution paused.

Mod scripts can be debugged like any other gameplay Lua: during Play in the editor the
entry script and the files it pulls in with `ModRequire` appear in the script list of the
[Lua Script Debugger](LuaAPI-EN-DOC.md#lua-script-debugger-text-and-visual) under their
file paths, and runtime errors name them the same way (`Mods/MyMod/main.lua:12: …`).

### 4.6 Shipping content with a mod

Assets placed inside the mod folder travel with the mod. Reference them by path built from
`MOD_DIR`. Shipped `.ice_class` game objects and `.ice_widget` UIs can carry their **own**
embedded scripts and components — for example, the bundled time-attack mod spawns a class
that only carries its HUD widget, and that widget's script reads the run time from the game
state and listens to the mod's own events (`On("TimeAttack.Split", …)`). This means a mod
can deliver complete, self-contained mechanics purely as content + a thin entry script.

The Content Browser indexes the project's `Content/` tree, not `Mods/`, so mod assets are
not browsable in the editor — that is by design: a mod resolves its own files through
`MOD_DIR` at runtime. For the asset types you can ship (sprites, classes, widgets,
materials, …) and how they work, see [Assets & Content Browser](Assets-EN-DOC.md).

Data files of your own — item tables in JSON, dialogue texts, CSV balance sheets — are read
with [`Content`](LuaAPI-EN-DOC.md#content--reading-the-games-own-files):

```lua
local items = Content.ReadJson(MOD_DIR .. "/Data/Items.json")
for _, path in ipairs(Content.List(MOD_DIR .. "/Data/Quests", { extension = "json" })) do
    RegisterQuest(Content.ReadJson(path))
end
```

`Content` reads every file of a mod's folder, its Lua scripts included, so a mod menu can show a
mod's code; the code itself still runs through `ModRequire` and the other loaders. The game's own
code stays closed to `Content` — its levels, classes, widgets and effects give their data without
the code — unless the project turns on **Edit → Preferences → Engine → Scripting → Content Reads
Game Scripts**.

The engine loads the localization tables of the game's `Content` by itself; a mod's texts live in a
`.ice_localization` table of its own, which the mod adds on top with `LoadLocalization`. Its keys win
over the same keys of the game, so a mod can also retranslate the game
([Lua API → Localization](LuaAPI-EN-DOC.md#28-localization--localization)):

```lua
LoadLocalization(MOD_DIR .. "/Localization/LC_MyMod.ice_localization")
```

### 4.7 Load order & dependencies

* Mods load in ascending **`LoadOrder`** (default `100`). Use a lower number to load
  earlier, a higher number to load later.
* **`Dependencies`** lists other mod names that must load first. The engine resolves the
  order with a dependency-aware sort over the `LoadOrder` sequence and **detects cycles**
  (a mod in a dependency cycle, or one whose dependency is missing, broken or not
  enabled, is skipped with a warning).
* **Plugins work the same way.** `plugin.json` `Dependencies` are resolved with the same
  cycle-detecting sort before anything is loaded, and a plugin whose dependency is
  missing or broken is skipped with a warning.

### 4.8 Worked example: a minimal mod

`Mods/MyMod/mod.json` — see [4.3](#43-the-modjson-manifest).

`Mods/MyMod/main.lua`:

```lua
local PICKUP = MOD_DIR .. "/Content/Classes/CL_Pickup.ice_class"
local timerId = 0

function OnModLoad()
    print(string.format("[%s] v%s loaded from %s", MOD_NAME, MOD_VERSION, MOD_DIR))
end

function OnLevelStart()
    -- Spawn one pickup immediately, then one every 5 seconds.
    SpawnEntity(PICKUP, 0.0, 0.0, 0.0)
    timerId = SetInterval(5.0, function()
        SpawnEntity(PICKUP, 0.0, 0.0, 0.0)
    end)
end

function OnLevelEnd()
    if timerId ~= 0 then CancelTimer(timerId); timerId = 0 end
end

function OnModUnload()
    if timerId ~= 0 then CancelTimer(timerId); timerId = 0 end
end
```

Drop the folder into `Mods/`, ship a `CL_Pickup.ice_class` under
`Mods/MyMod/Content/Classes/`, enable **MyMod** in the Mods tab, and it runs the next time
you press Play — no rebuild needed. (`SpawnEntity`, `SetInterval`, `CancelTimer` are
engine Lua functions; see the Lua API doc.)

---

# Part III — Managing & shipping

## 5. Managing plugins & mods

### 5.1 The Plugins & Mods panel

Open it from `Tools → Plugins & Mods`. It has two tabs:

* **Plugins (C++)** — every discovered plugin with its icon, an **enable checkbox**, name
  (green when **loaded**, gray otherwise), version, a `[Loaded]` badge, an
  `[Editor Only]` badge for plugins that declare `"EditorOnly": true`, description,
  author, and a **Show in File Browser** button. A loaded plugin with settings — declared
  ones or a page registered with `RegisterSettingsPage` — also gets a **Settings** button that
  opens its section in **Edit → Preferences → Plugins**
  ([3.14.3](#3143-engine-settings)).
* **Mods (Lua)** — the same layout for mods, plus each mod's **Load Order**. A mod that is
  enabled but not yet running shows a yellow `[Pending]` badge; a running one turns green
  with `[Loaded]`. When the game starts mods itself ([4.4](#mods-started-by-the-game)), a
  note above the list says so and enabled mods get no `[Pending]` badge.

Both list tabs have a **Refresh** button and a **search box** that filters the list by
name (case-insensitive substring). Toggling a checkbox immediately writes the
corresponding config file. The panel's own visibility is remembered in
`Config/Editor.json` under `PanelVisibility.PluginsPanel`.

**What the buttons actually do:**

| Action | Effect |
| ------ | ------ |
| Plugin checkbox on | Loads the plugin **right away** if its library is present, dispatches `OnEngineInit`, then `OnEditorInit`, and saves `Config/Plugins.json`. Its Tools items, panels and asset types appear immediately. Enabled plugins that were waiting for it as a dependency are loaded along with it. |
| Plugin checkbox off | Unloads the plugin, removes everything it registered, and saves the config. Loaded plugins that depend on it are unloaded first; they stay ticked and come back when the plugin is enabled again. |
| Plugin **Refresh** | Unloads every plugin, re-scans `Plugins/`, re-reads the config, re-loads the enabled ones and re-runs `OnEditorInit`. Use it after rebuilding a plugin. |
| Mod checkbox | Saves `Config/Mods.json`. If a level is currently running the mod is loaded/unloaded immediately; otherwise it takes effect at the next Play. |
| Mod **Refresh** | Unloads all mods and re-scans `Mods/` + config. |

> **A brand-new plugin still needs a build.** The checkbox only loads a library that
> already exists, so the order is: add the folder → build it with the **Plugin Builder**
> ([3.13](#313-building-a-plugin--the-plugin-builder)) → tick it here
> → **Refresh**. Once the library exists, enabling and disabling is live.

### 5.2 Configuration files

Two small files under `Config/` record which extensions are enabled:

`Config/Plugins.json`:

```json
{
    "SearchDirectory": "Plugins",
    "Enabled": {
        "AIHelper": true
    }
}
```

`Config/Mods.json`:

```json
{
    "SearchDirectory": "Mods",
    "Enabled": {
        "PlatformerTimeAttack": false
    }
}
```

| Field | Meaning |
| ----- | ------- |
| `SearchDirectory` | Folder scanned for plugins/mods (`Plugins` / `Mods`). Changing it re-runs discovery against that folder. |
| `Enabled` | Map of `name → bool`. Only `true` entries are loaded, configured by CMake and bundled into builds. |

You can edit these by hand; the editor rewrites them when you toggle checkboxes, merging
into whatever else the file contains.

The values of the settings plugins declare live in a third file, `Config/Engine.json`, under
`"Plugins"` — one object per plugin, keyed by the plugin name:

```json
{
    "Plugins": {
        "MyPlugin": { "quality": 2, "endpoint": "https://example.com" }
    }
}
```

**Save** in **Edit → Preferences → Plugins** writes it ([3.14.3](#3143-engine-settings)). The
file ships with the game, so a game starts with the values you saved; the values of a plugin
that is not loaded stay in the file untouched.

> **Player choices outside the game folder.** When a shipped game does not write into its own
> folder — a macOS `.app` bundle, a game installed into `%ProgramFiles%` or `/opt`, a build
> with **Keep Player Data in the User Folder**
> ([Profiling & Building → 7.5](Profiling-And-Building-EN-DOC.md#75-where-a-shipped-game-keeps-its-player-data)) —
> the engine keeps the shipped file as the baseline and writes/reads a per-user override in
> the `Config/` folder of the game's writable data folder, so a player's choices survive
> without touching the installed files.

### 5.3 Managing mods from Lua

Mods can also be inspected and managed at runtime from script through the engine's
`Mods` module — the foundation for an in-game mod menu:

| Function | Returns |
| -------- | ------- |
| `Mods.GetAll()` | Array of tables: `name`, `description`, `author`, `version`, `enabled`, `loaded`, `loadOrder`, `folderPath`, `canUninstall`. |
| `Mods.GetInfo(name)` | The same table plus `entryScript`, or `nil`. |
| `Mods.GetCount()` / `Mods.GetEnabledCount()` | Totals. |
| `Mods.IsEnabled(name)` / `Mods.IsLoaded(name)` | Booleans. |
| `Mods.SetEnabled(name, enabled)` | Enables/disables and **saves** `Config/Mods.json`. |
| `Mods.Refresh()` | Unloads all mods, re-scans `Mods/` plus every extra search path, re-reads the config and re-loads the enabled ones. |
| `Mods.AddSearchPath(path)` | Registers an extra directory to scan for mods alongside `Mods/`. Session-only; returns `false` for a path that is not an existing directory. |
| `Mods.GetSearchPaths()` | Array of the extra search paths currently registered. |
| `Mods.ClearSearchPaths()` | Drops every extra search path. |
| `Mods.Import(options?, callback?)` | Shows the system file dialog, then installs the `.zip` or folder the player picks into the player's mods folder and loads it. Options: `source` (`"archive"` / `"folder"`), `title`, `enable`, `replace`. |
| `Mods.Install(path, options?, callback?)` | The same for a path the player already picked or dropped on the window. |
| `Mods.Uninstall(name)` / `Mods.CanUninstall(name)` | Removes a mod the player installed / tells whether that is allowed. |
| `Mods.GetUserFolder()` / `Mods.OpenUserFolder()` | The player's mods folder / opens it in the file manager (desktop). |
| `Mods.GetLastError()` | Why the last install or uninstall call failed. |

```lua
Mods.SetEnabled("PlatformerTimeAttack", false)
Mods.Refresh()
```

With **Mods Are Started by the Game** ([4.4](#mods-started-by-the-game)) none of these functions runs a mod: they
only change which mods are installed and enabled, and `loaded` stays `false`.

Extra search paths are what let mods live outside the game folder. Register the folders that hold them and rescan;
nothing is copied:

```lua
Mods.ClearSearchPaths()
for _, folder in ipairs(extraModFolders) do
    Mods.AddSearchPath(folder)
end
Mods.Refresh()
```

A search path is scanned exactly like `Mods/`: every mod sits in its own subfolder with a `mod.json`. A search
path that holds a `mod.json` itself is that one mod — the layout of a mod that a store or a launcher downloads
into a folder of its own. Newly discovered mods start disabled — enable them with `Mods.SetEnabled(name, true)`.

Registering a folder does not open it to scripts: `loadfile`, `dofile` and `require` can read only the folders of
the mods found in it, and file writes stay inside the project folder and the game's data folders.

The whole module is also available as **Visual Script** nodes under the `Mods` category.
See [LuaAPI-EN-DOC.md](LuaAPI-EN-DOC.md) for the full reference.

### 5.4 The launcher's Plugins & Mods tab

The launcher decides which of the engine's packages a project contains; the editor's panel
([5.1](#51-the-plugins--mods-panel)) then enables or disables what is inside the project. Its
**Plugins & Mods** tab (also reachable from a project's context menu via
*Manage Plugins & Mods…*, which pre-selects that project) lists everything found in the
**engine's** `Plugins/` and `Mods/` folders — name, version, author, description and
icon read straight from the manifests — and lets you tick the ones a project should use.

The one exception to "the launcher attaches, the editor enables" is a project created from
an example on the **New Project** tab: the plugins and mods that example declares start
switched on in the new project's `Config/Plugins.json` / `Config/Mods.json`
([Getting Started → New Project](Getting-Started-EN-DOC.md#33-new-project)).

Pressing **Apply** records the selection in the project's `.iceproject` manifest as the
string arrays `"Plugins"` and `"Mods"` (folder names), then makes the project folder match
it — copying in what you ticked and deleting the folders of what you unticked. The full
walkthrough of that tab, including which build leftovers the copy filters out, is in
[Getting Started → Plugins & Mods](Getting-Started-EN-DOC.md#34-plugins--mods).

Two consequences matter here:

* A package attached this way lives **inside the project**, so the project carries its own
  copy independent of the engine installation it was created from.
* Project-level `Plugins/` folders are also picked up by the build: CMake searches the
  project root before the engine root, so a project can ship — or shadow — a plugin
  ([3.10](#310-the-plugins-cmakeliststxt)).

### 5.5 Player-installed plugins & mods

A shipped game also loads mods the player installs, on **every platform**:

* **From inside the game.** `Mods.Import` shows the system file dialog; the player picks a
  downloaded `.zip` or folder, and the engine checks it, copies it into the player's mods
  folder and loads it at once. `Mods.Uninstall` removes it again. On Android this is the only
  way to add mods and on iOS the easiest one — see
  [LuaAPI → Installing mods from inside the game](LuaAPI-EN-DOC.md#4111-installing-and-removing-mods-from-inside-the-game).
* **By hand.** A folder with a valid `mod.json` put into the player's mods folder is found at
  the next launch.

The player's mods folder is `Mods/` in the game's writable data location, and
`Mods.GetUserFolder()` returns it. On Windows and Linux that is the game's own `Mods/` when the
game folder is writable and the game was not built with **Keep Player Data in the User Folder**,
otherwise `Mods/` in the game's per-user data folder; on macOS it lies
outside the signed `.app`, in that same per-user data folder, and on iOS it is
`Documents/Mods`, which players can also reach in the Files app. Every game has a data folder
of its own, named after its publisher and game name
([Profiling & Building 7.5](Profiling-And-Building-EN-DOC.md#75-where-a-shipped-game-keeps-its-player-data)),
so one game never loads another game's mods. It is scanned after the game's own packages. A
mod with the same name as a package that ships with the game is skipped with a log line, so a
player's mod never replaces the game's content. Mods put by hand into a separate player folder start **enabled**.

On **macOS and iOS** the first run also creates a user content root — the app's writable
data directory, or `Documents` on iOS — with `Saves/`, `Config/`, `Mods/`, `Plugins/` and a
short `README.txt` explaining the layout. A folder with a valid `plugin.json` dropped into that
`Plugins/` is loaded as well: player-installed **plugins** exist on those two platforms only.
This is what lets players extend a signed, read-only build. A game that starts mods itself
([4.4](#mods-started-by-the-game)) does not load them.

## 6. How plugins & mods are loaded

The **Plugin Manager** is a single engine subsystem used by both the editor and the
runtime. Its flow:

1. **Discover** — scan `Plugins/` and `Mods/` for subfolders with a `plugin.json` /
   `mod.json` (plugins also include any statically-registered ones; mods are sorted by
   `LoadOrder`). In the editor, missing folders are created.
2. **Read config** — load `Config/Plugins.json` and `Config/Mods.json` to know what's
   enabled. If a config names a different `SearchDirectory`, discovery re-runs against it.
3. **Load enabled plugins** — resolve dependency order (skipping cycles and broken
   dependencies), then for each plugin: load the library (or use the static
   registration), resolve `CreatePlugin`, instantiate, check the **API version**, call
   `OnLoad`, replay `OnRegisterLua` for the Lua states that already exist and
   `OnRegisterPython` when the editor's Python bridge is already up, then `OnEngineInit`,
   and — in the editor — load the plugin's `Config/Languages/` translations and call
   `OnEditorInit`. Outside the editor, plugins marked `"EditorOnly": true` are skipped
   before any of this happens (and are ignored when resolving other plugins'
   dependencies).
4. **Load enabled mods** — this happens at **play/runtime start**, not at editor startup.
   Resolve order from `LoadOrder` + dependencies (skipping cycles), run each mod's entry
   script in its own environment, and call `OnModLoad`. A game that starts mods itself
   ([4.4](#mods-started-by-the-game)) skips this step.
5. **Dispatch** — forward `OnUpdate` (runtime frames), runtime start/stop, level
   start/end/update, Lua/Python registration and events to the loaded plugins/mods, gated
   by API version where relevant. Every dispatch is exception-guarded.

Steps 1–3 run once when the editor or the game starts; step 4 runs on every Play.

**Unloading.** Mods are unloaded on play stop, in **reverse** load order, receiving
`OnLevelEnd` then `OnModUnload`. Plugins are unloaded on shutdown (or when you untick
them) in **reverse** load order as well, so a plugin always outlives the plugins that
depend on it; each one first loses every editor registration it made, then its running
component and world asset instances get `OnStop` and its settings, component types, world
asset types and widget element types are removed, then it gets `OnUnregisterLua`,
`OnEditorShutdown` (if its editor side is still live) and `OnUnload`, and only then are its
translations dropped and the library freed.

## 7. Shipping plugins & mods in a build

### 7.1 The two build switches

The **Build Game** dialog has a **Packages** section with two checkboxes, both **on** by
default and remembered in `Config/Editor.json` (`BuildSettings.IncludePlugins` /
`BuildSettings.IncludeMods`):

| Option | Effect |
| ------ | ------ |
| **Include Plugins** | On: the plugins ticked in the Plugins & Mods panel are compiled (or statically linked) and packaged for the target platform. Off: no plugin is configured, built, linked, copied or embedded, and `Config/Plugins.json` is not shipped. |
| **Include Mods** | On: the mods ticked in the panel are packaged for the target platform. Off: no mod folder is copied or embedded, and `Config/Mods.json` is not shipped. |

Under each checkbox the dialog shows how many enabled packages will actually be shipped,
plus how many enabled plugins are being skipped because they are **editor-only**.

Both options apply to **all seven platforms**. They are passed to the build scripts as
`--no-plugins` / `--no-mods`, which forward `-DICE_INCLUDE_PLUGINS=OFF` /
`-DICE_INCLUDE_MODS=OFF` to CMake, so the Web/iOS static link, the Android native
libraries and the APK assets, and the desktop copy step all agree on one decision.

Turning an option off is a *shipping* decision only — it never touches
`Config/Plugins.json` / `Config/Mods.json` in your project or what runs in the editor.

### 7.2 What the build does

When you build a game (see
[Profiling & Building Games](Profiling-And-Building-EN-DOC.md)), the build:

* Copies **only the enabled** plugins and mods (per `Plugins.json` / `Mods.json`, read
  from the project first and the engine second) into the output, logging each skipped
  package, and copies the two config files alongside.
* **Never** copies, overlays, links or embeds a plugin whose `plugin.json` declares
  `"EditorOnly": true` — on any platform, whatever `Plugins.json` says.
* Filters out build noise while copying — the `Source/`, `src/`, `build/`, `out/`,
  `CMakeFiles/`, `.cache/`, `.vs/`, `.vscode/`, `.idea/`, `.git/`, `node_modules/` and
  `__pycache__/` folders, the `.obj/.o/.lib/.a/.exp/.ilk/.pdb/.pyc/.pyo/.cmake` files and
  `CMakeLists.txt` / `CMakeCache.txt` / `.gitignore` / `.gitattributes`. A plugin's
  top-level `Binaries/` folder is left out too: the build takes the one library the
  target platform needs from it itself (see the table below).
* Leaves a plugin's **editor data** behind on every platform: its `Documentation/` folder
  and its `Config/Languages/` translations are read by the editor only, so they never
  reach a player. `VisualScriptAPI.json`, the README and the license files still travel
  with the plugin on Windows, Linux, macOS, Xbox and Android.
* Then **overlays the built plugin artifacts** on top: only the compiled library
  (`.dll`/`.so`/`.dylib`), its `.pdb` if present, and `plugin.json`.
* For **mods**, ships the whole enabled mod folder (its `Content/`, `main.lua`,
  `mod.json`, icon, README), since mods are loaded as-is at runtime. **Protect Content**
  ([Profiling & Building → Protect Content](Profiling-And-Building-EN-DOC.md#protect-content))
  encrypts and compiles only the game's own `Content/`: mod folders ship as they are, and mods
  stay Lua source.

Per-platform placement:

| Platform | Plugins | Mods |
| -------- | ------- | ---- |
| Windows / Linux | `<Output>/Plugins/<Name>/` | `<Output>/Mods/<Name>/` |
| macOS | `<Game>.app/Contents/Resources/Plugins/` | `<Game>.app/Contents/Resources/Mods/` |
| Android | `.so` → the APK's `jniLibs/<ABI>/` — compiled from the engine's plugin sources, or taken from the plugin's `Binaries/Android/<ABI>/`, with a missing `lib` prefix added; the rest of the folder, minus `Binaries/`, desktop libraries and the editor data → `assets/Plugins/<Name>/` | staged into the APK's `assets/Mods` |
| Android *(built on the device)* | assets, scripts and `plugin.json` → `assets/Plugins/<Name>/`; the plugin's `Binaries/Android/<ABI>/*.so` → the APK's `lib/<ABI>/` for the ABIs of the runtime template. A native `.so` cannot be compiled — there is no compiler on a phone — so the build log names every enabled plugin that has native sources but no prebuilt library | staged into the APK's `assets/Mods` |
| iOS | statically linked — compiled from source, or taken from the plugin's `Binaries/iOS/<slice>/`; `plugin.json` + data folders staged into the signed `.app` | staged into the `.app` bundle |
| Web | statically linked into the runtime — compiled from source, or taken from the plugin's `Binaries/Web/<variant>/` | embedded into the Emscripten `.data` via `--preload-file` |
| Xbox | `<Output>/Plugins/<Name>/`; the DLL comes from the GDK build of the plugin's sources or from its `Binaries/Xbox/<family>/`, and an Xbox One / Xbox Series build drops Windows DLLs it has no console build for | `<Output>/Mods/<Name>/` |

Cooked builds additionally stage `Config/`, `Plugins/` and `Mods/` next to the cooked
content so the packaged game sees the same layout — and skip the `Plugins/` or `Mods/`
staging when the matching **Include** option is off.

The result is that a shipped game loads exactly the plugins and mods you enabled, through
the same Plugin Manager flow as the editor.

---

## 8. Quick reference

### 8.1 Plugins vs Mods

| | Plugins | Mods |
| --- | ------- | ---- |
| Form | Native C++ library / static | Lua + content folder |
| Manifest | `plugin.json` | `mod.json` |
| Entry | `ICE_PLUGIN_ENTRY(Class)` → `IPlugin` | `main.lua` |
| SDK / API | `IceBoxPluginSDK`, C ABI v`2` | engine Lua API, mod `APIVersion` (≤ `1`) |
| Folder / config | `Plugins/` · `Config/Plugins.json` | `Mods/` · `Config/Mods.json` |
| Alive in | Editor + runtime | Play mode / game only |
| Live toggle | Yes, once built | Yes |
| Ships when | **Include Plugins** is on, the package is enabled, and it is not `EditorOnly` | **Include Mods** is on and the package is enabled |

### 8.2 IPlugin hooks

`GetPluginInfo` · `OnLoad` · `OnUnload` · `OnUpdate` · `OnRuntimeStart` ·
`OnRuntimeStop` · `OnEngineInit` · `OnEditorInit` · `OnEditorShutdown` ·
`OnEditorToolsMenu` · `OnEditorUI` · `OnRegisterLua` · `OnUnregisterLua` ·
`OnRegisterPython` · `OnEditorEvent` · `OnEngineEvent`

Editor registration: `RegisterPanel` · `RegisterAssetType` · `RegisterMenuItem` ·
`RegisterToolbarButton` · `RegisterViewportOverlay` · `RegisterContextMenuItem` ·
`RegisterSettingsPage` · `RegisterInspector` (+ `ShowPanel` · `IsPanelOpen` ·
`GetSettingsDraft` · `OpenSettings` · `WorldToScreen` · `GetViewportOrigin`)

Engine extension (`RuntimeHostAPI`): `RegisterSettings` · `GetSettings` ·
`RegisterComponentType` · `RegisterWorldAssetType` · `RegisterWidgetElementType` ·
`EnumComponents` · `WithComponent` · `AddComponent` · `RemoveComponent` · `EnumWorldAssets` ·
`EntityExists` · `FindEntityByName` · `GetEntityTransform` · `SetEntityTransform`

Editor localization: `Localize` · `LocalizeRaw` · `ShapeText` · `GetLanguage` · the
`language_changed` editor event

### 8.3 Mod hooks & globals

Hooks: `OnModLoad` · `OnLevelStart` · `OnLevelUpdate` · `OnLevelFixedUpdate` ·
`OnLevelLateUpdate` · `OnLevelEnd` · `OnModUnload`
Globals: `MOD_NAME` · `MOD_VERSION` · `MOD_DIR` · `ModRequire`
Lua module: `Mods.GetAll` · `GetInfo` · `GetCount` · `GetEnabledCount` · `IsEnabled` ·
`IsLoaded` · `SetEnabled` · `Refresh` · `AddSearchPath` · `GetSearchPaths` · `ClearSearchPaths` ·
`Import` · `Install` · `Uninstall` · `CanUninstall` · `GetUserFolder` · `OpenUserFolder` · `GetLastError`

### 8.4 Files & folders

| Path | What it is |
| ---- | ---------- |
| `Plugins/<Name>/plugin.json` | Plugin manifest (source folder); `"EditorOnly": true` keeps it out of every game build. |
| `Plugins/<Name>/VisualScriptAPI.json` | Optional extra Visual Script nodes. |
| `Plugins/<Name>/Documentation/<LANG>/*.md` | Optional documentation, shown in the editor's Documentation panel. Editor only — never packaged into a game. |
| `Plugins/<Name>/Config/Languages/<code>.json` | Optional translations of the plugin's editor text, one file per editor language. Editor only — never packaged into a game. |
| `Plugins/<Name>/Binaries/<Platform>/…` | Game-platform libraries from the Plugin Builder: `Android/<ABI>/*.so`, `iOS/<slice>/*.a`, `Web/<variant>/*.a`, `Xbox/<family>/*.dll`. |
| `Mods/<Name>/mod.json` | Mod manifest. |
| `Config/Plugins.json` · `Config/Mods.json` | Which packages are enabled. |
| `Config/Engine.json` → `"Plugins"` | The saved values of the settings plugins declare; ships with the game. |
| `Config/Editor.json` → `PanelVisibility.PluginsPanel` | Whether the panel is open. |
| `Config/Editor.json` → `BuildSettings.IncludePlugins` / `.IncludeMods` | The Build Game **Packages** switches. |
| `Plugins/<Name>/<Name>.dll` (`.so`, `.dylib`) | The desktop library the Plugin Builder built — the one the editor loads and desktop games ship. |
| `<Project>.iceproject` → `"Plugins"`, `"Mods"` | Per-project package selection (launcher). |
| `<user data>/Mods/` | Player-installed mods, on every platform; `Mods.GetUserFolder()` returns it. |
| `<user data>/Plugins/` | Player drop-in plugins (macOS/iOS builds). |
| `Mods/<Name>/.icebox-installed` | Marks a mod installed from inside the game, so it can be uninstalled. |

---

## 9. FAQ & troubleshooting

**Should I write a plugin or a mod?**
Plugin for **editor tooling / native integration**; mod for **content & gameplay** via
Lua. See [Section 2](#2-plugins-vs-mods--which-should-i-use).

**I enabled a plugin but nothing happened.**
If its library was already built, enabling loads it immediately. If it is a new plugin,
nothing has compiled it yet — build it with the Plugin Builder
([3.13](#313-building-a-plugin--the-plugin-builder)) and press
**Refresh**. Also check the log: a plugin whose `APIVersion` is newer than the engine's
is refused, as is one whose folder has no `.dll`/`.so`/`.dylib`.

**My plugin's ImGui windows don't show.**
You must adopt the host's ImGui context and allocator in `OnEditorInit` (Section
[3.7](#37-plugin-contexts--imgui)). Without it, ImGui calls from the plugin go nowhere.

**My plugin's `OnUpdate` never runs.**
`OnUpdate` is a **runtime** tick — it only fires while the game or Play mode is running.
For per-frame editor work use `OnEditorUI`.

**My plugin shows `myplugin_title` instead of the text.**
The key was not found. Check that the file is `Plugins/<Name>/Config/Languages/<code>.json`
with the editor's language code as its name, that it is valid JSON (a broken file is
reported in the log as `Failed to parse plugin language file …`), and that an `en.json`
exists for the languages you have not translated yet
([3.12](#312-shipping-data--visual-script-nodes-with-a-plugin)).

**My plugin's documentation is not in the Documentation panel.**
The files have to be Markdown under `Plugins/<Name>/Documentation/<LANG>/`, and the panel
shows one language at a time — pick the language whose folder holds them. Press the
panel's **Refresh** after adding files by hand.

**A component, world asset or widget element says its plugin is not loaded.**
The plugin that registered the type is disabled, failed to load or is not installed. The
values are kept and saved unchanged; enable or install the plugin and everything comes back
([3.14.8](#3148-when-the-plugin-is-missing)).

**My plugin's settings do not show up in Preferences.**
Register them from `OnEngineInit` with at least one property, or register a settings page in
the editor; the **Plugins** tab appears once a loaded plugin has either
([3.14.3](#3143-engine-settings)).

**`HasCapability("python")` says no in `OnEditorInit`.**
At editor start the Python bridge comes up after the plugins. Ask again from
`OnRegisterPython`, which is called once it is ready
([3.4](#34-the-iplugin-interface--lifecycle)).

**Where does the engine look for plugins/mods?**
In `Plugins/` and `Mods/` relative to the working directory (configurable via
`SearchDirectory` in the config files). For the editor that is the **open project's** folder —
the launcher copies packages there from the engine's own `Plugins/` and `Mods/`
([5.4](#54-the-launchers-plugins--mods-tab)) — and a plugin's library is loaded from its own
folder, `Plugins/<Name>/`. A shipped game looks next to its executable (inside the `.app` on
macOS, in the APK on Android — see [7.2](#72-what-the-build-does)) and additionally scans the
player's mods folder (every platform) and, on macOS/iOS, the player's `Plugins/` folder (not
when the game starts mods itself — [4.4](#mods-started-by-the-game)). When a
game is built, CMake looks for plugin sources in the project root first and then in the engine
root ([3.10](#310-the-plugins-cmakeliststxt)).

**Can mods run native code?**
Not by default. Lua scripts, mods included, cannot load native libraries (`package.loadlib`,
C modules through `require`) or precompiled bytecode unless the project enables
**Edit → Preferences → Engine → Allow Lua Native Modules and Bytecode** — and with that option on,
any mod can run native code on the player's machine. For native code of your own, write a plugin.

**Can a mod change my game's own rules?**
By default, yes: a mod shares `_G` and every loaded module with the game
([4.4](#44-the-mod-environment--injected-globals)). To keep your rules out of its reach, turn on
**Edit → Preferences → Engine → Scripting → Mods Are Started by the Game** and load the mods into
an environment of your own ([Mods started by the game](#mods-started-by-the-game)).

**Can a mod use the network or the web page?**
Yes, like any engine module: with [`Http`](LuaAPI-EN-DOC.md#81-http--web-requests-and-rest-apis) a mod
sends web requests to `https://` addresses (and to `http://` ones when the project allows plain HTTP),
and in a Web build [`Web`](LuaAPI-EN-DOC.md#82-web--javascript-bridge-for-web-builds) lets it call the
page's JavaScript. A game that has to keep the network or the page to itself turns on **Mods Are
Started by the Game** and leaves `Http` and `Web` out of the environment it gives the mods
([Mods started by the game](#mods-started-by-the-game)).

**Can players read my game's scripts and assets?**
In a build with **Pack Content** they cannot browse loose files, but the archive format is open: the
file names are in plain sight and every file is an ordinary zstd stream. **Protect Content** encrypts the
archive with the game's key, compiles the game's Lua to bytecode and removes `string.dump` from scripts
([Profiling & Building → Protect Content](Profiling-And-Building-EN-DOC.md#protect-content)). Mods are not
affected: they stay Lua source.

**My mod's content can't be found.**
Build paths from `MOD_DIR` (e.g. `MOD_DIR .. "/Content/Classes/Foo.ice_class"`); don't
hard-code absolute paths. Extra Lua files are loaded with `ModRequire("folder.file")`,
also relative to `MOD_DIR`.

**My mod's assets don't appear in the Content Browser.**
They aren't supposed to — the browser indexes the project's `Content/` tree only. Mods
resolve their own files at runtime through `MOD_DIR`.

**How do players install mods on a phone?**
From inside the game: call `Mods.Import()` from a menu button. The player picks a downloaded
`.zip` (or a folder) in the system picker, and the engine installs and loads it — no folders to
find and no permissions to ask for. See
[LuaAPI → Installing mods from inside the game](LuaAPI-EN-DOC.md#4111-installing-and-removing-mods-from-inside-the-game).

**A mod isn't loading.**
Check the log for: a missing/broken/not-enabled **dependency**, a dependency **cycle**, an
`APIVersion` higher than the engine supports, or a missing `EntryScript`. Disabled mods
(in `Mods.json`) won't load — and no mod loads until you press **Play**.

**Do plugins/mods ship with my game?**
Only the ones **enabled** in `Plugins.json` / `Mods.json`, and only while the Build Game
dialog's **Include Plugins** / **Include Mods** options are on. Plugins ship as compiled
artifacts (source is excluded); mods ship their whole folder. See
[Section 7](#7-shipping-plugins--mods-in-a-build).

**How do I keep an editor tool out of my game?**
Add `"EditorOnly": true` to its `plugin.json`. It then shows an `[Editor Only]` badge in
the Plugins panel, is skipped by CMake in every runtime configuration, is never copied or
embedded by any of the seven platform builds, and is refused by the Plugin Manager outside
the editor. It keeps working normally in the editor.

**I turned Include Plugins off but the game still finds a plugin.**
On macOS and iOS a shipped game also scans the player's writable `Plugins/` folder
([5.5](#55-player-installed-plugins--mods)); packages the player dropped there are still
discovered. The build option only controls what *your* build ships.

**How do I distribute a plugin to others?**
Build it with the Plugin Builder
([3.13](#313-building-a-plugin--the-plugin-builder)) and share the
plugin **folder** — after a build it holds `plugin.json` next to the compiled library,
which is everything the engine needs. Keep `CMakeLists.txt` and `Source/` in it if you
also want the recipient to be able to rebuild it for their platform, configuration or
engine ABI version. Build it for the game platforms as well (Android, iOS, Web, Xbox) and
the folder carries a `Binaries/` library for each, so games on those platforms can ship
it without its sources. Keep console builds (`Binaries/Xbox/XboxOne`, `Scarlett`) out of
anything public — the GDKX they are built with is under NDA.

**My plugin works in the editor but not in my Android / iOS / Web / Xbox game.**
The game needs the plugin built for its platform. A game build compiles a plugin from
source when it can; otherwise it uses the library under `Binaries/`, and the build log
warns when there is none, naming the Plugin Builder command to run
([3.13](#313-building-a-plugin--the-plugin-builder)). Build the target the game uses —
Android ABI, iOS device or Simulator, Web variant, Xbox device family — and build the
game again.

**How do I attach a plugin or mod to a specific project?**
Use the launcher's **Plugins & Mods** tab — it copies the package into the project and
records it in the `.iceproject` manifest. See
[Section 5.4](#54-the-launchers-plugins--mods-tab).

---

<sub>© IceBoxCrew Studio. All rights reserved. See [`LICENSE.txt`](../../LICENSE.txt) for full terms.</sub>
