# ⚙️ IceBoxEngine — Engine, Multiplayer & Physics

## Full documentation in English

### Actual for R-1.0.4 Version

> This document covers the parts of **IceBoxEngine** that live *below* the editor and
> *beside* the scripting API: how the runtime is put together, how **multiplayer** works
> (both **split-screen / local** and **online**), and the parts of **physics** that the
> graphics document does not reach.
>
> It is deliberately **complementary**, never a repeat:
>
> * Renderers, lighting, shadows, post-processing, and the **fundamentals of the physics
>   world** (bodies, colliders, joints, one-way platforms, the fixed timestep, world
>   settings) are in [Graphics, Rendering & Physics](Graphics-EN-DOC.md).
> * Every panel, menu, preference and the **Network Manager** test harness are in
>   [Editor & Interface](Editor-EN-DOC.md).
> * Asset types and their editors are in [Assets & Content Browser](Assets-EN-DOC.md).
> * The **scripting surface** — every `Network.*`, `Rollback.*`, `LocalPlayer.*`,
>   physics, audio and input function you call from gameplay code — is in the
>   [Lua API](LuaAPI-EN-DOC.md) and [Python API](PythonAPI-EN-DOC.md). This document
>   explains *what the engine does*, not *how to call it*.
> * Profilers, the developer console, headless servers and shipping are in
>   [Profiling & Building Games](Profiling-And-Building-EN-DOC.md).
>
> Where a topic belongs to another document, this one links to it instead of restating it.
> [Section 9](#9-where-everything-is-documented) is a map of the whole set.

---

## 📑 Table of Contents

1. [Overview & scope](#1-overview--scope)
2. [Runtime architecture](#2-runtime-architecture)
   - 2.1 [Modes: editor, standalone, headless](#21-modes-editor-standalone-headless)
   - 2.2 [The frame, step by step](#22-the-frame-step-by-step)
   - 2.3 [Inside the scene update](#23-inside-the-scene-update)
   - 2.4 [Scenes, entities & components](#24-scenes-entities--components)
   - 2.5 [The job system](#25-the-job-system)
   - 2.6 [Time, pause & suspend](#26-time-pause--suspend)
   - 2.7 [Determinism & random streams](#27-determinism--random-streams)
   - 2.8 [Coordinate conventions](#28-coordinate-conventions)
3. [Physics — beyond the basics](#3-physics--beyond-the-basics)
   - 3.1 [What this section adds](#31-what-this-section-adds)
   - 3.2 [Collision modes, per shape](#32-collision-modes-per-shape)
   - 3.3 [Separate bodies — multi-body entities](#33-separate-bodies--multi-body-entities)
   - 3.4 [Generated collision: sprites, flipbooks & tilemaps](#34-generated-collision-sprites-flipbooks--tilemaps)
   - 3.5 [How collision events reach your code](#35-how-collision-events-reach-your-code)
   - 3.6 [Joints at runtime, targets & breaking](#36-joints-at-runtime-targets--breaking)
   - 3.7 [Ragdolls & bone physics](#37-ragdolls--bone-physics)
   - 3.8 [Interpolation, teleports & threading](#38-interpolation-teleports--threading)
   - 3.9 [Live edits: collision groups, flipping & scale](#39-live-edits-collision-groups-flipping--scale)
   - 3.10 [Physics quick reference](#310-physics-quick-reference)
4. [Local multiplayer & split-screen](#4-local-multiplayer--split-screen)
   - 4.1 [Local players & input devices](#41-local-players--input-devices)
   - 4.2 [Layouts & viewport rectangles](#42-layouts--viewport-rectangles)
   - 4.3 [Cameras, UI & audio per player](#43-cameras-ui--audio-per-player)
   - 4.4 [What runs where](#44-what-runs-where)
   - 4.5 [Split-screen quick reference](#45-split-screen-quick-reference)
5. [Online multiplayer](#5-online-multiplayer)
   - 5.1 [Architecture & transports](#51-architecture--transports)
   - 5.2 [Session lifecycle](#52-session-lifecycle)
   - 5.3 [Channels & message types](#53-channels--message-types)
   - 5.4 [Entity state & world snapshots](#54-entity-state--world-snapshots)
   - 5.5 [Delta compression & area of interest](#55-delta-compression--area-of-interest)
   - 5.6 [Time sync, interpolation, prediction & lag compensation](#56-time-sync-interpolation-prediction--lag-compensation)
   - 5.7 [Automatic replication](#57-automatic-replication)
   - 5.8 [Rollback netcode](#58-rollback-netcode)
   - 5.9 [Chat & voice](#59-chat--voice)
   - 5.10 [Server discovery & NAT traversal](#510-server-discovery--nat-traversal)
   - 5.11 [Security, validation & moderation](#511-security-validation--moderation)
   - 5.12 [Dedicated servers & web clients](#512-dedicated-servers--web-clients)
   - 5.13 [Network quick reference](#513-network-quick-reference)
6. [The audio engine](#6-the-audio-engine)
7. [The input stack](#7-the-input-stack)
8. [Other runtime services](#8-other-runtime-services)
9. [Where everything is documented](#9-where-everything-is-documented)
10. [FAQ & troubleshooting](#10-faq--troubleshooting)

---

## 1. Overview & scope

IceBoxEngine is one engine compiled into several front-ends. The **editor** embeds the whole
runtime so **PLAY** is the real game; a **standalone build** is the same runtime without
the editor UI; a **headless** run is the same standalone binary with the renderer replaced
by a no-op backend. Everything in this document is shared by all three unless it says
otherwise.

The engine is built on a small set of third-party foundations, and knowing which is which
explains a lot of behaviour:

| Area | Foundation | Consequence |
| ---- | ---------- | ----------- |
| **Windowing, input, audio devices** | **SDL3** | One event pump feeds keyboard, mouse, gamepads, joysticks, touch, pen, sensors and haptics on all seven platforms. |
| **Entities** | **EnTT** registry | Entities are integer handles; components are stored in packed arrays and iterated as views. |
| **Physics** | **Box2D v3** | Fixed-step solving, shape-level events, multithreaded solve. |
| **Polygon clipping** | **Clipper2** | Boolean operations and offsets of the [`Geometry`](LuaAPI-EN-DOC.md#80-geometry--polygons-clipping-offsets-and-contours) module run on exact integer coordinates. |
| **Audio** | **miniaudio** | One engine object with multiple listeners, node-graph effects and streaming decoders. |
| **Online transport** | **ENet** (native) / **WebSocket** (Web) | Reliable and unreliable delivery over UDP, with a WebSocket path for browsers. |
| **Web requests** | **WinHTTP**, **libcurl**, **NSURLSession**, the Android HTTP stack, the browser, **XCurl** | The [`Http`](LuaAPI-EN-DOC.md#81-http--web-requests-and-rest-apis) module sends its requests through the HTTP stack of each platform, with its proxy and certificate settings, behind one API. |
| **Crypto** | **libsodium** | Packet AEAD, password hashing, nonces and secure random. |
| **Voice** | **Opus** (when compiled in) | Encoded voice frames instead of raw PCM. |

Everything else — replication, rollback, split-screen, ragdolls, the job system — is
engine code, and that is what the rest of this document describes.

---

## 2. Runtime architecture

### 2.1 Modes: editor, standalone, headless

| Mode | How it starts | What is different |
| ---- | ------------- | ----------------- |
| **Editor** | The `IceBoxEngine` application; the scene renders into a framebuffer that the Viewport panel displays. | The full ImGui workspace, the Python interpreter, the asset watchers and the editor undo stacks exist. Play mode runs on a scene snapshot that is restored on STOP (see [Editor → Play, Pause & Eject](Editor-EN-DOC.md#45-play-pause--eject)). |
| **Standalone** | A packaged game; the scene renders straight to the window. | No editor UI, no Python. Split-screen, the developer console and the runtime overlays are active here. |
| **Headless** | The standalone binary with `--headless` (or `-headless`). | The **Null** RHI backend is selected, no window/context/audio device is created, and `Render()` is replaced by an FX-only update. Everything else ticks normally. Details in [Profiling & Building → Headless](Profiling-And-Building-EN-DOC.md#headless-dedicated-server). |

Two build-time distinctions matter for behaviour described later:

* **Editor vs. standalone** — split-screen rendering and split-screen UI input routing are
  compiled into the standalone runtime only ([4.4](#44-what-runs-where)).
* **Debug vs. Release** — Debug standalone builds carry the profiler and network overlays
  and Tracy instrumentation; Release strips them
  ([Profiling & Building → 5.6](Profiling-And-Building-EN-DOC.md#56-profiling-a-shipped-build)).

### 2.2 The frame, step by step

One iteration of the main loop, in order:

1. **Frame mark & profiler start** — the Tracy frame boundary is emitted and the scope
   profiler starts a new frame.
2. **`ProcessInput()`** — the SDL event queue is drained into the [input state](#7-the-input-stack),
   the mouse movement of the frame is measured, and window events (resize, focus, close) are
   applied.
3. **Suspend check** — if the app is suspended ([2.6](#26-time-pause--suspend)) the loop
   waits on an event with a 100 ms timeout and starts over, so a backgrounded game costs
   nothing.
4. **`Update()`** — gameplay: scene simulation, replication, UI, cameras
   ([2.3](#23-inside-the-scene-update)).
5. **`Audio.Update`** — the [audio engine](#6-the-audio-engine) housekeeping: sounds whose
   fade-out or effect tail has finished are released, a lost or interrupted output device is
   restarted, the Android output buffer is tuned, and streaming sounds are refilled on
   platforms without a streaming thread. Mixing itself never waits for this step.
6. **Prewarm tick** — the [project prewarm](Graphics-EN-DOC.md#24-the-shader-pipeline--caches)
   consumes its per-frame time budget.
7. **Pending texture flush** — textures decoded on worker threads are uploaded to the GPU
   on the main thread, where a GPU context exists.
8. **`Render()`** — the render graphs execute ([Graphics → 3.2](Graphics-EN-DOC.md#32-the-frame-step-by-step)).
   In headless mode this step is replaced by an FX-only update: the emitters of FX components
   follow their entities and simulate as in a drawn game, so particle lifetimes still expire
   and the FX events that gameplay can use (sensor overlaps, fluids pushing bodies) still
   happen.
9. **Level change** — a pending level change — `LoadLevel`, `ReloadLevel`, or
   `ApplyAsyncLevel` / an async load set to apply itself once its level is ready — is carried
   out here, after the render step: the old level ends (`OnDestroy`, `OnLevelEnd`), the new
   one is loaded, its World Settings rendering override is applied and it starts
   (`OnLevelStart`, `OnCreate`). The frame that asked for the change is therefore still shown,
   and the new level is first drawn by the next frame, after its first full `Update()` —
   scripts, widgets (auto-play animations and the widgets embedded in them included), its own
   camera. It is never shown in its raw, as-saved state. Input roll-over and networking run
   after this step, so they already belong to the new level. The step shows up in the
   [Profiler](Profiling-And-Building-EN-DOC.md#43-cpu-tab) as `LevelChange`.
10. **Input roll-over** — per-frame edge state (*just pressed* / *just released*) and the
    mouse and touch deltas are cleared for the next frame; the wheel scroll is cleared when
    the next frame's events are read. The edges and amounts kept for the fixed step stay for
    the next frame's steps while the game runs and is not paused, and are dropped otherwise
    ([7](#7-the-input-stack)).
11. **Counters** — entity/component statistics and the profiler are updated.
12. **Networking** — `Network.*`, `Rollback.*` and LAN discovery are ticked, in that
    order, followed by the network profiler in the editor and in Debug builds.
13. **Applied settings** — the editor pushes its live Preferences (FPS target, clipping
    planes, backend, lighting) into the engine; a level's rendering override is re-applied
    if it is enabled.
14. **Frame pacing** — if a target FPS is set, the loop sleeps the remaining time. On
    desktop it sleeps to within ~1.5 ms and then spins to hit the deadline precisely; on
    Android and iOS it sleeps the whole remainder; on Web the browser owns the cadence and
    the limiter is skipped.

> **Networking ticks after rendering.** Networking runs at the end of the
> frame, so a snapshot always reflects the state the frame just finished producing. It
> also has its own accumulator: it only does work once per **Tick Rate** interval
> ([5.4](#54-entity-state--world-snapshots)), regardless of your framerate.

### 2.3 Inside the scene update

`Update()` in Play mode does, in order:

1. **Resolve the game delta** — the real frame delta is cut to the project's **Max Delta
   Time** and multiplied by the accessibility **Game Speed**, the script **Time Scale** and an
   active **hit stop** ([2.6](#26-time-pause--suspend)). Widgets get their own delta — the same
   one without the Time Scale — so pause menus keep running in a pause and the HUD keeps its
   pace in slow motion; a widget with **Pauses With Game** on stops during a pause instead.
   The unscaled delta — the cut frame delta without any multiplier — is kept separately for
   timers, tweens and coroutines that must ignore slow motion.
2. **Pause requests** — a pause requested from script or by `F5` in the editor is
   consumed, and the resulting state is published so every subsystem sees the same flag.
   Then the built-in on-screen keyboard handles the gamepad and the taps it received, so
   the text, Enter or Esc it types reaches scripts and widgets in this same frame — paused
   or not ([Lua API → Screen keyboard](LuaAPI-EN-DOC.md#screen-keyboard)).
3. **Scene simulation** — run on the game delta; detailed below.
4. **Replication** — replication runs *after* the simulation, on the
   **real** frame delta, so neither slow motion nor Max Delta Time changes network rates
   ([5.7](#57-automatic-replication)).
5. **Pixel world** — when the game has a [pixel world](LuaAPI-EN-DOC.md#78-pixelworld--cell-simulation-pixel-bodies-and-per-pixel-light), it is updated
   on the game delta (`Update.PixelWorld`): chunks are streamed around the camera and the
   anchors, the world runs its own fixed-rate ticks spread over the worker threads
   ([2.5](#25-the-job-system)), its events are delivered to scripts, and its chunks, pixel
   bodies and particles are submitted for drawing.
6. **Widgets** — the UI runtime updates and then processes pointer/text input, with
   [split-screen routing](#43-cameras-ui--audio-per-player) in standalone builds. A widget is
   updated together with the widgets embedded in its visible SubWidget elements, which load
   with it. A widget is drawn only once it has been updated, so one that first loads later in
   the frame — for example when a button callback shows it — appears on the next frame,
   already initialized, never in its as-saved state.
7. **Camera** — the primary Camera component (with optional camera lag) or a free (ejected)
   camera sets the gameplay view. When a level starts, the view begins exactly at the
   camera's target; camera lag only smooths the movement after that. A playing cinema that
   controls the camera is then blended over the gameplay view — by its blend-in / blend-out
   weight, zoom and roll included — and `Cinema.ShakeCamera` is added. The resulting frame is
   what is rendered, what `Cinema.GetCameraPosition`, the screen ↔ world conversions and the
   cinema audio listener use. Finally camera shake is decayed for the primary and every
   split-screen camera. While the game is paused (`PauseGame()`, a time scale of 0 or the
   editor's Pause button), neither `ShakeCamera` nor `Cinema.ShakeCamera` runs down or moves
   the camera, so the view behind a pause menu stays still; both continue when the game
   resumes.

   While the editor camera is [ejected](Editor-EN-DOC.md#45-play-pause--eject), the free
   camera is the frame as it is: no cinema is blended over it and no shake is added. The
   audio listener, occlusion and audio zones are then updated in this step from the centre of
   that frame instead of in **`Update.Audio`**, so they keep following the free camera while
   the game is paused.

The scene simulation itself runs these stages, each of which appears by name in the
[Profiler](Profiling-And-Building-EN-DOC.md#43-cpu-tab):

| Stage | What happens |
| ----- | ------------ |
| *(collision groups)* | If the collision matrix changed since last frame, every live shape's filter is rewritten ([3.9](#39-live-edits-collision-groups-flipping--scale)). |
| **`Update.Physics`** | The fixed-timestep loop: the forces of effectors, ropes, platformer controllers and a pixel world's buoyancy and drag, `b2World_Step`, contact/sensor/hit event dispatch, transform read-back, part-body sync, interpolation bookkeeping, joint-break checks, and `OnFixedUpdate` — repeated until the accumulator is drained, then render interpolation is applied. |
| **`Update.TilemapAnimColliders`** | Animated tiles advance and their collider shapes are rebuilt when the visible frame has another collider. |
| **`Update.Scripts`** | `OnUpdate` for every scripted entity and the level script. |
| **`Update.BehaviorTree`** | AI behavior trees tick. |
| **`Update.Avoidance`** | AI agents with avoidance are moved together (RVO/ORCA) — parallelized across worker threads at 64 or more agents. It does nothing after `Nav.SetAvoidanceAutoStep(false)`, when the game steps avoidance itself with `Nav.StepAvoidance`. |
| **`Update.Perception`** | AI perception (sight/hearing) updates — parallelized across worker threads at 8 or more perceiving agents. |
| **`Update.Cinema`** | Cinemas advance: event keys and markers fire, actors are posed, dialogue, audio and nested shots update, and cinema hooks are delivered to scripts. It runs after scripts and physics interpolation, so an actor ends the frame exactly where its keys put it. |
| **`Update.Hierarchy`** | Parent→child transforms are propagated. |
| **`Update.Audio`** | Listener position(s) and every spatial audio source position — the entity transform combined with the instance's local offset — are pushed to the audio engine ([4.3](#43-cameras-ui--audio-per-player), [6](#6-the-audio-engine)). |
| **`Update.Video`** | Video players advance. On the FFmpeg platforms and the Xbox consoles a video with sound follows its own sound, so picture and sound stay together through long frames; a video without sound advances on the unscaled frame delta, cut to Max Delta Time like the rest of the game. While the game is paused, while a script is stopped in the Lua debugger and while the app is suspended, videos pause — picture and sound. |
| **`Update.CinemaTriggers`** | Placed cinemas with **Trigger On Overlap** check their trigger boxes and start when a matching entity enters. |
| **`Update.Debris`** | Destructible entities spawned during play with **Destruct On Start** break, destruction fragments age, fade and expire (permanent debris is kept), and the live debris cap is enforced. |
| *(animation)* | Flipbooks, animators and skeletons advance and resolve their frames. Skeletons also simulate their dynamic bones, hair and cloth here ([3.7](#37-ragdolls--bone-physics)). |
| **`Update.SocketAttachments`** | Entities attached to bones/sockets are placed. |
| *(late)* | `OnLateUpdate` for scripts, then socket attachments are resolved **a second time** so anything a late-update moved is still correctly attached. |
| *(sync)* | Sprite/flipbook collision shapes bound to physics bodies are re-synchronized. |

### 2.4 Scenes, entities & components

A **scene** is an ECS world plus a Box2D physics world. An **entity** is a handle into that
world; everything about it lives in components:

* Every entity carries an **`IDComponent`** (a 64-bit **UUID**, stable across save/load and
  used by joints, replication and replays), a **`TagComponent`** (its name) and a
  **`TransformComponent`**.
* **Hierarchy** is a component, not a container: a child stores its parent and its local
  transform, and the engine walks the tree each frame. Destroying a parent destroys its
  children with it.
* **Multi-instance components.** Sprite Renderer, Flipbook, Collider, Audio, FX, Widget,
  Joint, Point Marker and Class Component each hold a **list of named instances** with
  their own local transforms — one entity can carry several sprites, several colliders and
  several joints without extra entities.
* **Destroy signals** clean up non-registry resources automatically: destroying an entity
  releases its FX emitters, stops its sounds and detaches its children.
* **Enabled.** An entity is active while it and all its parents are enabled. In Play a
  disabled entity (`SetEnabled(false)`, the **Enabled** checkbox of its Transform) leaves the
  game with its children: its bodies leave the physics world, its scripts, animations, FX and
  sounds stand, nothing of it is drawn or casts a shadow, AI does not perceive it, and its
  widgets take no input — see
  [Lua API → Disabling an entity](LuaAPI-EN-DOC.md#disabling-an-entity).
* The set of components an entity has is defined by its **class** (`.ice_class`), which is
  why the Properties panel edits components but never adds them — see
  [Editor → Components](Editor-EN-DOC.md#72-components) and
  [Assets → Class](Assets-EN-DOC.md#417-class-ice_class).

Component *contents* are documented per component in the
[Editor](Editor-EN-DOC.md#72-components) and [Assets](Assets-EN-DOC.md) documents; the
scripting view of entities is in the [Lua API](LuaAPI-EN-DOC.md).

### 2.5 The job system

A single global **thread pool** is created at startup with `hardware_concurrency − 1`
workers (minimum 2), and is shut down last. It offers two primitives: `Submit` for a
one-off task that returns a future, and `ParallelFor`, which splits a range into chunks
across the workers and blocks until they finish.

The pool is used opportunistically — every caller checks a **threshold** first and falls
back to a plain serial loop below it, so small scenes never pay for synchronization:

| Work | Runs in parallel when |
| ---- | --------------------- |
| Physics transform read-back | ≥ 64 rigidbodies |
| AI perception | ≥ 8 perceiving agents |
| Particle simulation | ≥ 256 particles (per emitter) |
| Emitter updates | ≥ 4 emitters |
| Fluid (SPH) neighbour/force passes | ≥ 512 awake particles |
| Fluid (SPH) movement and collision | ≥ 512 awake particles, unless the fluid affects rigid bodies |
| Sprite culling & sort | chunked across all workers |
| CPU shadow ray casts, edge collection | chunked across all workers |
| Pixel world: chunk simulation (four checkerboard passes per tick), heat, air, collider outlines, chunk generation | ≥ 2 chunks in a pass |
| Pixel world particles | > 1024 particles (blocks of 1024) |
| Pixel world gameplay light map | always (via `Submit`), a few times per second |
| Texture decode / async asset loads | always (via `Submit`) |
| Script file requests (`ReadFileAsync`, `WriteFileAsync`, `Content.ReadAsync`) | always (via `Submit`) |

Fluid passes stay on the calling thread below 512 awake particles: every pass handed to the
pool waits for the workers to wake up, which costs about as much as simulating a few hundred
particles, so a smaller fluid is cheaper on one thread. From 512 awake particles a pass is split
across all workers. Particles in the sleeping areas of a fluid are not simulated and do not
count ([Lua API, Fluid sleep](LuaAPI-EN-DOC.md#fluid-sleep)).

On Web the pool exists but has **zero workers** unless the build enables pthreads, in
which case it is capped at 4; every call site therefore has to work single-threaded, and
does.

> Box2D's own solver threading is **separate** — it uses the physics task scheduler
> configured by **Physics Worker Threads**, described in
> [Graphics → 13.1](Graphics-EN-DOC.md#131-the-simulation-loop).

### 2.6 Time, pause & suspend

A limit and three independent multipliers sit between the wall clock and gameplay:

| Layer | Set by | Affects |
| ----- | ------ | ------- |
| **Real frame delta** | The frame loop | The editor camera, debug overlays, the developer console, networking and rollback, the profiler, Adaptive Quality, audio housekeeping, `GetFPS()` and `GetFrameTime()`. Never scaled or cut. |
| **Max Delta Time** | [Preferences → Engine](Editor-EN-DOC.md#101-engine) (0.01–1 s, 0.1 s by default) | Cuts the real frame delta before anything below applies, so no frame hands the game more time than this. The scene, widgets and the unscaled script clock — `GetUnscaledDeltaTime()`, `GetRealTime()` and timers, tweens and coroutines on real time — all get the cut delta. |
| **Game Speed** | [Preferences → Accessibility](Editor-EN-DOC.md#108-accessibility) (0.25×–2×) | The delta handed to the scene simulation and to widgets in Play mode. A player-facing accessibility setting. |
| **Time Scale** | Gameplay script | Multiplies the scene delta once, together with Game Speed and Hit stop, for slow motion and pause. Physics, scripts, animations, FX and game clocks share this delta. Widgets ignore it, so a pause menu keeps working and animating after `PauseGame()` and the HUD keeps its pace in slow motion. A widget with **Pauses With Game** on stops during a pause instead: its animations, flipbooks and throbbers hold and its `OnUpdate` gets `dt = 0`. |
| **Hit stop** | Gameplay script (`HitStop`) | Multiplies the delta handed to the scene simulation and to widgets for a moment of real time — a freeze or a slow-down on impact. While the game is paused (`PauseGame()`, a time scale of 0 or the editor's Pause button) it leaves widgets alone, so a pause menu opened during the freeze works at once. |
| **Entity time scale** | Gameplay script (`SetEntityTimeScale`) | Multiplies the scene delta for one entity and its children on top of all of the above: their physics bodies, scripts, animations, FX, sounds that follow the time scale, and the timers, tweens and coroutines of their scripts ([Lua API → Per-entity time scale](LuaAPI-EN-DOC.md#per-entity-time-scale)). A [disabled](LuaAPI-EN-DOC.md#disabling-an-entity) entity stands as at 0. |

When the effective scale reaches zero the engine broadcasts **`OnPause`** to scripts, and
**`OnResume`** when it leaves zero — so systems can stop and restart cleanly instead of
polling. A hit stop is the exception: it can stop the scene for a moment without `OnPause`, and
sounds keep playing through it ([Lua API → HitStop](LuaAPI-EN-DOC.md#hitstop--freeze-frames-on-impact)).

Script timers, tweens, coroutines and auto-updated timelines run on the scene delta by default. Started with
`unscaledTime = true` they run on the unscaled frame delta instead — the clock of
`GetUnscaledDeltaTime()` and `GetRealTime()`, the real frame delta cut to Max Delta Time — so
Time Scale, Game Speed and Hit stop leave their pace alone and they keep running while the game
is paused (`PauseGame()`, a time scale of 0 or the editor's Pause), which is what a pause menu
needs; `pausesWithGame = true` holds them during a pause while they still ignore slow motion
([Lua API → Real time](LuaAPI-EN-DOC.md#real-time--unscaledtime-and-pauseswithgame)).
`GetRealTime()`, `GetUnscaledDeltaTime()`, `GetFrameTime()` and `GetFPS()` keep counting during a
pause as well, while `GetDeltaTime()` returns `0` then, as at a time scale of 0. Input device
events — `OnInputDeviceChanged`, `OnGamepadConnected` and `OnGamepadDisconnected` — reach scripts
during a pause too, so a pause menu can swap its button prompts or ask for a gamepad.

**Suspend** is a different thing: with **Is Suspended** on (the default, in
[Preferences → Optimization](Editor-EN-DOC.md#106-optimization)) the app stops updating,
rendering and playing audio whenever the window loses focus, is minimized or is
backgrounded, on all seven platforms. The loop then blocks on an event wait instead of
spinning. A dedicated server never suspends, which is what lets it run unattended.
When the app leaves the screen or its window is minimized, scripts get **`OnAppBackground`**
first — the moment to save, because a phone may close a background app without warning —
and **`OnAppForeground`** when it comes back. When the window loses or gets the keyboard
focus, scripts get **`OnWindowFocusChanged(focused)`**; with Suspend on it, too, comes before
the app stops.
Changes of the window have events of their own: **`OnWindowStateChanged(state)`** when it is
minimized, maximized, restored or switched to or from fullscreen, **`OnWindowMoved(x, y, display)`**
when it moves and **`OnScreenResized(width, height)`** when the game area changes size
([Lua API → Script lifecycle](LuaAPI-EN-DOC.md#3-script-lifecycle)).

A **message box** (`System.ShowMessageBox`) stops the game as well, until the player answers it.
On desktop and mobile the system dialog holds the frame; on the Web and Xbox, where the dialog
does not block, the engine suspends the game for as long as it is open — whatever **Is
Suspended** says — and lets the audio play again only after it closes. Everything waits, the
network session included ([Lua API → Message box](LuaAPI-EN-DOC.md#message-box)).

A **debugger stop** is different again: when the
[Lua Script Debugger](LuaAPI-EN-DOC.md#lua-script-debugger-text-and-visual) pauses a
script in the editor, the frame is frozen in the middle of that script call — nothing
else in the frame runs until you continue — and the time spent stopped is left out of the
frame delta, so the game does not jump ahead afterwards.

A **long frame** — a hitch, a freeze while something loads, a slow device — is cut to **Max
Delta Time** before the game sees it, so the game slows down through it instead of jumping
ahead: physics, scripts, animations, FX, tweens, timers, coroutines, widgets, the camera and
the unscaled script clock all advance by the same cut step, on every platform, the Web
included. The physics step also never runs more than 8 fixed steps in one frame. `GetFPS()`,
`GetFrameTime()`, the profiler, Adaptive Quality, networking and rollback keep the real frame
length. Sounds play in real time, so after a frame longer than the limit the game runs behind
the sounds it started by the difference — a video with sound follows its own sound and is not
affected. Raise Max Delta Time when exact sync with real-time sound matters more to a game than
smoothness after a freeze.

A **level start** is kept out of gameplay time in the same spirit. The frame that swaps a new
level in spends most of its time loading it, and that time belongs to no level — the new
level's clocks (`GetTime`, `GetRealTime`) start from zero when it starts. So the first update
of a new level reuses the delta of the update before it — a normal frame — instead of the
length of the frame that loaded the level; the same goes for the start of Play in the editor,
and at the start of the game the first update advances by nothing. The game delta, the
unscaled script delta, widgets, timers and the camera of the new level therefore begin with
a normal frame — a fade-in or an intro animation starts from its first frame instead of
jumping ahead by the loading time; `GetFrameTime()` and `GetFPS()` leave the loading frame
out the same way. From the second update on the real frame length counts again, including
the slow first frame of the new level — cut to Max Delta Time like every frame — so gameplay
and cinemas stay in step with sounds and videos that started with the level and play in real
time as long as that frame fits the limit. Adaptive Quality skips the frame that starts the
level and the level's first frame, so loading never lowers the quality. Outside the browser
build, the profiler, the audio engine and networking still see the real frame delta.

### 2.7 Determinism & random streams

Determinism matters for [rollback netcode](#58-rollback-netcode), replays and reproducible
procedural generation, so randomness is a service rather than a global:

* A **master seed** derives every named **stream** by hashing the seed together with the
  stream name, so `Stream("loot")` and `Stream("terrain")` are independent and reproducible
  regardless of the order in which they are used.
* Each stream is an **xoshiro256-family** generator with an explicit **state** that can be
  read and restored — which is how a rollback frame can save and reload randomness
  together with the world state.
* The whole service can be **serialized to a string** and reloaded, so a save file can
  restore not only the world but the exact position of every random sequence.

Physics contributes the other half of determinism: it advances in **fixed steps** with a
sanitized timestep and sub-step count ([Graphics → 13.1](Graphics-EN-DOC.md#131-the-simulation-loop)),
so the same inputs produce the same result at any framerate.

A [pixel world](LuaAPI-EN-DOC.md#78-pixelworld--cell-simulation-pixel-bodies-and-per-pixel-light) does not draw from the random service: every chunk
takes its random choices from a hash of the world's `seed`, the tick number and the chunk's
position, so the result does not depend on the order in which the worker threads run the
chunks.

### 2.8 Coordinate conventions

One set of rules holds on every renderer and platform, in the editor and in every API:

* **X+** is right and **Y+** is up — in the world, on screen and in normalized spaces.
* **Rotation** is in degrees and **clockwise is positive**.
* **Pivots** and other normalized points run from `(0, 0)` at the bottom-left to `(1, 1)` at
  the top-right.
* **Flip X / Flip Y** off means *as authored*; on, they mirror horizontally / vertically — the
  same for sprites, flipbooks, skeletons, tilemaps, widget elements, FX and decals. The entity's
  Flip X (of its first sprite, flipbook or skeleton) also mirrors its colliders, joints and point
  and spot lights — a true mirror of the whole layout.
* **Negative scale** mirrors positions, images and shapes along that axis the way the art is
  mirrored, while rotated children keep their turn as authored; for a full physical mirror use
  Flip X.
* **Screen pixels** (input, `Draw` screen space, screen↔world conversion) have their origin
  at the bottom-left of the game viewport.

The deliberate exceptions are rectangles and UVs *inside an image* (raster layout, origin
top-left), widget layout positions (they grow downward, like any UI layout) and the raw grid
coordinates of isometric tilemaps. The full table, with the API functions
each rule covers, is in the [Lua API](LuaAPI-EN-DOC.md#coordinate-conventions).

---

## 3. Physics — beyond the basics

### 3.1 What this section adds

[Graphics → 13. Physics](Graphics-EN-DOC.md#13-physics) is the primary physics reference:
the fixed timestep and interpolation, body types, collider shapes and materials, collision
groups and the matrix, contacts and sensors, one-way platforms, joint types, queries,
destruction, and the world-settings table.

This section covers what that document does not: the **per-shape collision mode**, entities
made of **several bodies**, how collision geometry is **generated** from sprites and
tilemaps, exactly **how events are delivered** to scripts, **runtime joint** resolution and
breaking, **ragdolls and bone physics**, and the interpolation/threading details that
explain most "why does it look like that" questions.

### 3.2 Collision modes, per shape

Every collider instance — box, sphere (circle), capsule, polygon or chain, and every
generated sprite, flipbook and tile collider — has a **Collision Enabled** mode in addition
to its **Is Sensor** flag (chains have none) and its collision group. The mode is the master
switch:

| Mode | Physical blocking | Overlap (sensor) events | Notes |
| ---- | ----------------- | ----------------------- | ----- |
| **NoCollision** | No | No | The shape is never created — nothing in the physics world knows about it, and the [2D shadow system](Graphics-EN-DOC.md#72-shadow-casters) skips it as a caster too. It still exists as authored data. |
| **QueryOnly** | No | Yes | Forced to a sensor with sensor events on — the classic trigger volume. |
| **PhysicsOnly** | Yes | No | Forced solid with sensor events off — cheapest solid collision. |
| **QueryAndPhysics** | Follows **Is Sensor** | Follows **Is Sensor** | The default. The shape behaves exactly as its own Is Sensor flag says. |

Two consequences worth knowing:

* **NoCollision means no shape.** Switching a collider to NoCollision while the game runs
  (`SetCollisionEnabled` for the whole entity, `Set…ColliderCollisionEnabled` for one collider)
  removes its shape — a Separate Body part goes away together with its joints — and switching
  it back builds the shape again, the part with its joints. A switch between a solid and a
  sensor mode builds the shape again too, and every switch leaves the shape exactly as it would
  be built in that mode. A dynamic body keeps the mass it had when no shape with density is
  left. The collision polygons of sprites and flipbooks take the mode set for the whole entity
  and keep it through frame changes and flips. Changing the *group* of an existing shape is
  live as well ([3.9](#39-live-edits-collision-groups-flipping--scale)).
* **Chains** — chain collider instances and tilemap outlines — support only *PhysicsOnly*
  and *QueryAndPhysics*; a chain set to NoCollision or QueryOnly is skipped, because a Box2D
  chain cannot be a sensor. A tile whose collider mode is Chain but that is a sensor (its
  **Is Sensor** flag or QueryOnly) works as a sensor polygon of its outline instead.

> **Collider shadows follow the same rule.** When the shadow system collects casters from
> collider shapes and sprite or flipbook collision polygons, it skips shapes that are
> **NoCollision** *and* shapes that are **sensors** — QueryOnly, or QueryAndPhysics with
> **Is Sensor** (a PhysicsOnly shape is solid and casts) — so a trigger volume never casts a
> collider-shaped shadow. Contour shadows are
> unaffected, because those are traced from the artwork rather than from the collider; see
> [Graphics → Shadow casters](Graphics-EN-DOC.md#72-shadow-casters).

### 3.3 Separate bodies — multi-body entities

Normally every collider on an entity becomes a **shape on the entity's single rigidbody**.
Ticking **Separate Body** on a box, circle, capsule or polygon collider instead gives that
collider **its own dynamic body** (chains have no such option), which is how one entity
becomes a jointed assembly — a vehicle with wheels, a crane with an arm, a character built
from limbs — without splitting it into several entities:

* Each part body is created as **dynamic**, inheriting the entity Rigidbody's gravity
  scale, damping, bullet and sleep settings, positioned from the collider's local
  transform (mirrored when the entity is flipped).
* The entity must have an **active Rigidbody**; without one, the engine logs a warning and
  creates no part bodies at all.
* Part bodies carry the **same user data as the owner entity**, so a contact on a wheel is
  reported as a contact on the entity that owns it.
* Every frame after the solve, the engine writes each part body's world
  transform **back into the collider instance's local transform**, so the shapes you see in
  the editor overlays and in the shadow system follow the simulation.
* A **sprite or flipbook instance** can name a part in its **Attach To Collider** field. On
  the first runtime tick the engine records that instance's offset from the part and then
  keeps it glued to it — so the wheel sprite rides the wheel body, and if that instance has
  a collision polygon it is created **on the part body** rather than on the entity body.
* **Joints** target a part by name (see below), which is what actually holds the assembly
  together.

Parts do not follow the entity transform on their own, so the engine carries them along:
moving or turning an entity — from a script, the editor, a cinema, a replay, a plugin or the
network — moves every part body with the same rigid motion, so each part keeps its offset
and turn relative to the entity, and wakes them; flipping an entity **rebuilds** the parts on
the mirrored side; changing its scale **stretches** each part's offset with the scale and
resizes its shape ([3.9](#39-live-edits-collision-groups-flipping--scale)).

### 3.4 Generated collision: sprites, flipbooks & tilemaps

Not all collision is authored as primitives. Four sources generate shapes:

**Sprite and flipbook collision polygons.** A sprite's collision polygon (authored in the
[Sprite Editor](Assets-EN-DOC.md#42-sprite-ice_sprite)) is normalized to the sprite's UV
box, so it survives resizing, flipping and pivot changes. At runtime it is converted to
body space and split into convex pieces for Box2D:

* The outline is triangulated and the triangles are merged back into **convex pieces of up
  to 8 vertices**, Box2D's limit. A convex outline stays one shape; a concave silhouette
  becomes a few shapes that cover exactly the outline — never more of it, so a notch in a
  sprite stays open. The split is cached per outline, so an animated flipbook reuses it on
  every pass through its frames. [Polygon colliders](LuaAPI-EN-DOC.md#polygon-and-chain-colliders)
  and the polygon tiles of a tilemap are split the same way.
* In the **Sliced** and **Tiled** draw modes
  ([Lua API → Draw mode](LuaAPI-EN-DOC.md#draw-mode-9-slice-and-tiled)) the polygon follows the drawn shape. Sliced
  warps it with the 9-slice: the parts inside the border keep their size and the rest stretches with the art. Tiled lays
  it on every tile, cuts it at the cut tiles and joins the copies across the tile edges into one outline before it is
  split. Physics follows the tile density (`SetSpriteUVScale`) but not UV scroll or parallax, so a scrolling pattern
  never drags its colliders. The mapped outline is cached as well.
* The result is cached against a hash of the polygon, the flip flags, the pivot and the draw mode, plus a
  second hash of the local transform and size (for sliced and tiled sprites also the border, the draw size and the tile
  density). When only the transform changed the shapes are **moved** rather than rebuilt; when the polygon itself
  changed they are recreated.

**Tilemap collision.** Each tilemap instance gets one **static body** that follows the
instance: moving or rotating the entity or the instance moves the body, scaling or flipping
it rebuilds the shapes. The shapes are kept in blocks of 16 × 16 cells, so editing a few
tiles rebuilds only the blocks around them.

* **Seamless Collision** (on by default, a property of each instance): the solid tiles of one
  collision group are united into one area and its boundary is traced as **one-sided chains**.
  The boundary is split at every tile corner, each piece belongs to the tile it lies on and
  takes that tile's friction, restitution and contact, hit and pre-solve events, and each
  block builds the pieces of its own tiles as chains whose ghost vertices run on into the
  neighbouring pieces — so there is no inner edge for a sliding body to catch on, across
  blocks too. Touching instances in this mode are traced together (the boundary between
  them disappears) when the colliders are built; an instance moved, rotated, scaled or
  flipped during play leaves that join until it is rebuilt.
* The outline of **square tiles** is traced cell by cell along the grid, so its cost grows
  with the cells of a block, and the square tiles of a touching instance whose grid lines up
  with this one (the same cell size, rotation and scale, cell edges on the same lines) are
  traced together with them the same way. A group that also has tiles with a polygon
  collider, and every group of an isometric or hexagonal map, is united as polygons.
* The **fill shapes** of a block (below) are rebuilt as soon as its tiles change; its
  outline is rebuilt **once per physics step** — before each step and at the end of the
  frame — however many edits came in between, and only where it can have changed. On a map of
  single-cell square tiles that is around the cells that became solid or empty or changed
  collision group, and around the tiles on the outline whose friction, restitution or events
  changed — a tile changing deep inside the rock rebuilds nothing; a touching instance is
  rebuilt only when solid cells change at its edge, and only the chains of the outline next to
  the changed cells are made anew, the rest are kept. Otherwise every block around the edit is
  rebuilt whole. Ray casts and overlap tests see the new tiles at once through the fill shapes.
* Inside the outline every solid tile also has a **fill shape** — box-shaped tiles merged
  into rectangles. A world filter keeps fill shapes out of collisions, so they never push a
  body (one that ends up inside the rock is not shoved sideways), but ray casts and overlap
  tests find them, so the rock stays solid for queries.
* With seamless collision off, every solid tile collides through its own shape;
  **box-shaped tiles** with identical settings are **greedily merged into rectangles** inside
  each block — each run is extended as far right as it can go, then as far up as whole rows
  allow.
* **Sensor tiles** are merged into rectangles the same way in both modes. **One-way
  platforms**, **Chain-mode tiles** (a hollow loop of the tile's own outline) and tiles with
  a polygon collider are never merged: each keeps a shape of its own (for a solid polygon
  tile in seamless mode, that is its fill shape).
* **Animated tiles** are re-evaluated every frame; when the visible frame changes and its
  collider differs, that tile's shapes are rebuilt in place.

**Skeletons** generate bone bodies, covered in [3.7](#37-ragdolls--bone-physics).

**Pixel worlds.** A [pixel world](LuaAPI-EN-DOC.md#78-pixelworld--cell-simulation-pixel-bodies-and-per-pixel-light) traces its solid cells into chain
loops, one static body per 64 × 64 chunk, rebuilt only where cells changed, and turns each
of its pixel bodies into convex polygons of up to 8 vertices — see
[Graphics → 13.9](Graphics-EN-DOC.md#139-pixel-worlds).

### 3.5 How collision events reach your code

Box2D reports events per **shape**; the engine turns them into per-**entity** callbacks:

1. After each step, a **body→entity map** is rebuilt from every rigidbody, every separate
   part body, every tilemap body and every skeleton bone body. This is what lets a contact
   on a wheel or on a tilemap resolve to the owning entity.
2. For each event, both sides are resolved to entities, their **tags** are read, and the
   **name of the specific collider** that touched is looked up — which is why collision
   callbacks can tell you *"the `Feet` collider touched something tagged `Ground`"* rather
   than just *"something touched me"*.
3. Both directions are dispatched: A is told about B, and B about A. An entity with an
   empty tag is not reported to the other side.

| Event | Delivered as |
| ----- | ------------ |
| **Begin touch** | Collision-enter on both entities, with the other's tag, id and the local collider name. The contact data — the other collider's name, the contact points and normal, and the approach speed — comes from the pair's manifold after the step, when the solver has measured how fast the bodies met. |
| **End touch** | Collision-exit. The pair is remembered while touching, so the exit still carries the right tags and collider names even if a shape was destroyed in between. Box2D reports no geometry here, so the contact data holds only the other collider's name. |
| **Hit** | A collision whose approach speed exceeds the world's **Hit Event Threshold**, with the speed converted back to world units and the hit point and normal of the event. This is also what feeds impact-triggered [destruction](Graphics-EN-DOC.md#137-joints-queries--destruction). |
| **Sensor begin/end** | Sensor-enter/exit, dispatched to the sensor and to the visitor, with the other side's collider name. |
| **Stay** | Recomputed each step by walking the set of currently-touching pairs — **only for entities whose script actually implements a stay callback**. If nobody wants them, the whole pass is skipped. The pair's current manifold is read only for a stay callback that declares the contact parameter. |
| **Pre-solve** | Used internally to cancel contacts for [one-way platforms](Graphics-EN-DOC.md#136-one-way-platforms). |

Each shape independently enables the event kinds it wants (contact / sensor / hit /
pre-solve), so you only pay for what you use — and a shape flagged **one-way** gets
pre-solve enabled automatically even if you left the flag off.

The contact data is a table the engine builds only for a callback whose Lua function declares
the parameter for it, which keeps old scripts unchanged and leaves stay callbacks without it
free of extra work. Normals are turned to point from the other entity toward the one being told.

**Ignored pairs.** Two entities can be told to ignore each other at runtime. The engine joins
every body of one with every body of the other by a Box2D **filter joint**, so the broad phase
never pairs them; it drops a contact that already exists at that moment (the bodies then get
the collision-exit), and before every step it re-creates the joints for bodies that were rebuilt
or added since — a ragdoll switching on, a rebuilt tilemap. Box2D's sensors ignore joints, so
the engine filters the sensor events of such a pair itself: it keeps the overlap aside while the
pair is ignored and reports it as an exit when the ignore starts, or as an enter when it ends
during the overlap. The engine's own ground, wall and ceiling probes and the platformer
controller skip the other entity as well. The pairs are runtime state: they are part of scene
snapshots and of network replication, not of the level file.

The script-side signatures are in the [Lua API](LuaAPI-EN-DOC.md#14-collision--collisions-aabb).

### 3.6 Joints at runtime, targets & breaking

A **Joint** instance names its second body in one of three ways, resolved in this order:

1. **Target Part** — a named **Separate Body** collider on the *same* entity
   ([3.3](#33-separate-bodies--multi-body-entities)). If the part does not exist or has no
   body, the joint is skipped with an explicit warning naming the part. A part switched off
   with the NoCollision mode has no body on purpose: its joints are skipped without a warning
   and come back with the part.
2. **Target entity UUID** — an exact entity, stable across renames. It is not a field in the
   Properties panel: the engine stores it once a tag has resolved (below), and an editor
   Python script can set it directly.
3. **Target Entity Tag** — the first entity with that tag. If several match, the engine
   warns with the count and uses the first, so ambiguity is visible rather than silent.

When a joint resolves by tag, the engine **writes the resolved UUID back** into the
instance, so subsequent rebuilds are exact. A joint whose target does not exist yet is left
pending and **retried when a matching entity appears** — which is what makes joints work
when the two halves of an assembly spawn in an unpredictable order.

**Breaking.** Every step, each live joint's constraint force and torque are read back and
compared against its **Break Force** and **Break Torque** (either can be `0` to disable
that test). When one is exceeded the joint's bodies are woken, the joint is destroyed and
flagged broken, and a **joint-break event** is raised to script with the joint's index,
name and target tag — after the whole pass, so destroying things inside the callback is
safe.

Anchors and axes are mirrored when the owning or the target entity is flipped, so a jointed
assembly behaves identically facing left or right. An anchor is measured in pixels from the
origin of its body and scaled with its entity: anchor A with the owner, anchor B with the
target entity or, for a Target Part, with the owner and from the part body. The **Joints**
debug overlay draws them where the joint holds them — from the component data in Edit mode,
and from the live Box2D joints in Play.

### 3.7 Ragdolls & bone physics

Skeletal characters can drive physics bodies from their bones, and hand control back and
forth. A skeleton asset defines **physics bones** (shape, size, offset, material, collision
group, self-collide flag, joint limits and motor torque, break force); the runtime turns
them into bodies in one of two regimes:

| Regime | Bodies | Purpose |
| ------ | ------ | ------- |
| **Bone colliders** (`Bone Colliders Enabled`) | **Kinematic** | The animation drives the bodies. Each frame the engine computes the bone's target world transform and sets the body's **velocity** to reach it in one step (snapping instead if it is far away or the frame delta is degenerate). Result: hitboxes that follow the animation exactly and can be hit by traces and projectiles, without disturbing the animation. |
| **Ragdoll** (`Ragdoll Enabled`) | **Dynamic** | Physics drives the bones. Bodies fall under gravity with the component's ragdoll gravity scale and angular damping. |

Between the two sits the **ragdoll blend** (0–1), which is what makes an *active* ragdoll:

* Bones are chained to their nearest physics-bone ancestor with **revolute joints** whose
  limits come from the asset and whose **motor torque is scaled by `(1 − blend)`** — at
  blend 0 the motors are at full strength and hold the animated pose, at blend 1 they are
  free and the character goes fully limp.
* While blended, each joint's motor is continuously driven toward the *animated* deviation
  of that bone, so the character keeps trying to reach the animation while still reacting
  to impacts.
* A physics bone marked **not self-colliding** is placed in a filter group shared by the
  whole skeleton and derived from its entity, using Box2D's "never collide with each other"
  convention — so limbs pass through each other while still colliding with the world. The
  owning entity's own controller collider is temporarily excluded the same way, and its
  original filter is restored when the ragdoll ends.
* Bones can be **severed** (dismemberment) — the joint is destroyed and that bone's body
  detaches from the chain.

Rigidbodies have their own, simpler ragdoll toggle: it remembers the body's original
**fixed rotation**, **gravity scale** and **angular damping**, replaces them with the
ragdoll values, and restores them exactly when the ragdoll is switched off.

Skeleton bone bodies are included in the body→entity map, so a bullet that hits a forearm
reports a hit on the character.

**Dynamic bones, hair and cloth** are a separate, lighter kind of simulation: they are not
Box2D bodies. Once a skeleton's pose is resolved — animation, layers, constraints, ragdoll —
the engine simulates them directly on that pose and adds the result to the same list of
parts as the rest of the rig. They are therefore lit, shadowed, culled and drawn like any
other part, and a script that draws the skeleton through `Draw.Skeleton` gets them too.

* The simulation runs in the skeleton's own space and is told how the entity moved,
  rotated, scaled or flipped since the previous frame; the **Inertia** setting decides how
  much of that motion an element feels. A jump of roughly 300 px or more within one frame
  counts as a **teleport** and is not felt at all, and a flip mirrors the state instead of
  swinging it across the character.
* A frame is split into at most four sub-steps of up to 20 ms, and frame times above 80 ms
  are clamped — a hitch slows hair down for a moment instead of making it explode.
* Gravity is the scene gravity. Wind is the **global wind** set from script, scaled by the
  component's **Global Wind Scale**, plus its **Local Wind**.
* Collisions use the skeleton's own **dynamics colliders** — a handful of circles and
  capsules. **Collide With World** additionally gathers the physics shapes around the
  element (colliders of other entities, tiles, bone bodies; never sensors and never the
  skeleton's own entity) and slides it along them. Nothing in the physics world is pushed
  back: bodies never feel hair or cloth.
* A skeleton that no camera has drawn for a few frames **freezes** its dynamics unless
  **Simulate Offscreen** is set. Frozen elements keep their shape and carry on when the
  skeleton is seen again.
* They are cosmetic: they are not replicated, so in multiplayer every machine simulates
  its own.

### 3.8 Interpolation, teleports & threading

The renderer draws bodies interpolated between the previous and current fixed steps
([Graphics → 13.1](Graphics-EN-DOC.md#131-the-simulation-loop)). Two details in that
mechanism matter in practice:

* **Teleport detection.** After each step, the distance a body actually moved is compared
  against what its velocity could plausibly have produced in one step (plus a one-metre
  slack). A body that moved further is treated as **teleported**: its previous transform is
  set equal to its new one, so it snaps instead of smearing across the screen.
* **Moves from scripts and the editor.** Setting a position or rotation — `SetPosition`,
  `TeleportTo`, `SetEntityPosition`, the hierarchy setters, a Python or plugin transform
  write, a gizmo drag or a Properties edit in Play — moves the body there directly and drops
  its interpolation state, so it is drawn at the new place from the next frame however short
  the move was. Its velocity is kept.
* **Body generation tracking.** Interpolation state is keyed by body index *and*
  generation. When a body is destroyed and its slot reused, the stale state is discarded
  instead of interpolating the new body from the old one's position.

**Threading.** Reading transforms back out of Box2D is parallelized across the
[job system](#25-the-job-system) at **64 or more rigidbodies** and runs serially below
that. The read-back is safe to parallelize because each entity writes only its own
transform. Everything else in the physics stage — event dispatch, part sync, joint checks —
runs on the main thread.

### 3.9 Live edits: collision groups, flipping & scale

Three kinds of change are applied to a *running* world instead of requiring a restart:

**Collision groups.** The collision-group manager carries a **generation counter**. When
you edit groups or the matrix in [Preferences → Collision](Editor-EN-DOC.md#103-collision),
the counter bumps, and on the next scene update every live shape — collider shapes, sprite
and flipbook polygon shapes, and skeleton bone shapes — has its category and mask bits
rewritten from the new configuration, and the colliders of every tilemap are rebuilt with
the new groups. Sprite and flipbook polygons keep the group and mode set for their whole
entity with `SetCollisionGroupByName` and `SetCollisionEnabled`.

**Flipping.** Flipping an entity horizontally mirrors its collision: the collider set is
rebuilt on the mirrored side, part bodies are moved and turned to the mirrored side, the
sides of one-way colliders swap (Left ↔ Right), and joint anchors and axes are mirrored to match. The body's mass is computed again from the mirrored shapes, so an
off-centre collider moves the centre of mass with it. The engine tracks the last flip sign
it built for, so this happens exactly once per flip rather than every frame. Hand-placed collider primitives and joints
follow this horizontal *facing* only; a vertical flip (Flip Y) mirrors the visuals and the
collision generated from them — sprite and flipbook polygons, tilemap tiles and skeleton
bone colliders, and the sides of their one-way shapes — but not the collider primitives.

**Scale.** Changing an entity's scale while the game runs — from a script, an animation, a
cinema, the editor, a plugin or the network — rebuilds its collision for the new size before
the next physics step: collider shapes are resized and moved, part bodies get their offsets
stretched and their shapes resized, joints on the entity are recreated, and the mass is
computed again from the new shapes (the density stays). A crouching body stays crouched. No
shape gets smaller than Box2D's linear slop (0.005 m): at a scale of 0 boxes, circles and
capsules shrink to that size, a capsule shorter than that becomes a circle, and a polygon or
chain that cannot be built that small keeps its previous shape until the scale grows back.
A tilemap is rebuilt for its new scale — a negative one mirrors it exactly like Flip — and
has no shapes while either axis of the scale is 0.

### 3.10 Physics quick reference

| Concept | Where it is configured | Notes |
| ------- | ---------------------- | ----- |
| Collision mode | Per collider / per sprite polygon / per tile | NoCollision, QueryOnly, PhysicsOnly, QueryAndPhysics ([3.2](#32-collision-modes-per-shape)) |
| Separate Body | Per collider instance | Own dynamic body; needs an active Rigidbody ([3.3](#33-separate-bodies--multi-body-entities)) |
| Attach To Collider | Per sprite/flipbook instance | Glues the visual to a named part body |
| Joint target | Per joint instance | Target Part → entity UUID → Target Entity Tag, in that order ([3.6](#36-joints-at-runtime-targets--breaking)) |
| Break Force / Break Torque | Per joint instance | `0` disables that test; raises a break event |
| Bone Colliders Enabled | Skeleton component | Kinematic hit bodies driven by animation |
| Ragdoll Enabled + blend | Skeleton component | Dynamic bodies; blend scales joint motor torque |
| Dynamics (dynamic bones, hair, cloth) | Skeleton asset + Skeleton component | Not physics bodies; cosmetic, frozen offscreen by default |
| Parallel transform read-back | Automatic | ≥ 64 rigidbodies |
| Teleport snap threshold | Automatic | Velocity × step × 4 + 1 metre |
| Scale in Play | Transform scale | Collision rebuilt for the new size; shapes no smaller than 0.005 m ([3.9](#39-live-edits-collision-groups-flipping--scale)) |

---

## 4. Local multiplayer & split-screen

Local multiplayer is **couch co-op**: up to **four** players on one machine, each with
their own input device, camera, UI and audio listener. It is entirely independent of
[online multiplayer](#5-online-multiplayer) — you can use either, both, or neither.

### 4.1 Local players & input devices

The **local player manager** owns four slots. Each slot is either inactive or bound to an
**input device**:

| Device type | Meaning |
| ----------- | ------- |
| **KeyboardMouse** | The keyboard and mouse. |
| **Gamepad** | A connected gamepad, by index. |

Registering a player activates a slot and records its device type and index;
unregistering clears it. A convenience call **auto-assigns** everything connected — it
clears all slots, optionally gives slot 0 to the keyboard, then hands each connected
gamepad the next free slot, always registers at least one player, and finally picks the
layout that matches the resulting player count.

Because a slot stores *which device* it owns, gameplay code asks "what is player 2's stick
doing" rather than "what is gamepad 1 doing", and a lookup in the other direction
(`device → player`) exists for join screens: poll for any button press on an unassigned
device and register it as the next player. The same lookup tells scripts whose gamepad came or
went: a player stays registered when their pad is unplugged, the gamepad events carry that
player's number, and a pad that takes the slot again brings the player back. The scripting API
for all of this is
[Lua API → LocalPlayer](LuaAPI-EN-DOC.md#55-localplayer--local-multiplayer-and-split-screen).

> **Slots are sparse, layout positions are not.** If players occupy slots 0 and 2, they
> take the *first two* layout positions — the manager maps a player index to its ordinal
> among the active slots, so an empty slot never leaves a blank quadrant on screen.

### 4.2 Layouts & viewport rectangles

The split-screen **layout** decides how the window is divided:

| Layout | Players | Division |
| ------ | ------- | -------- |
| **None** | 1 | Full window. |
| **Vertical2** | 2 | Side by side (left / right). |
| **Horizontal2** | 2 | Stacked (top / bottom). |
| **ThreeTop1Bottom2** | 3 | Full-width top, two halves below. |
| **ThreeLeft1Right2** | 3 | Full-height left, two halves on the right. |
| **ThreeHorizontal** | 3 | Three full-width bands. |
| **ThreeVertical** | 3 | Three full-height columns. |
| **Quad4** | 4 | Four quadrants (top-left, top-right, bottom-left, bottom-right). |
| **Auto** | any | Resolves by player count: 1 → None, 2 → the **two-player orientation** setting (Vertical by default, Horizontal optional), 3 → ThreeTop1Bottom2, 4+ → Quad4. |

Each layout maps a player position to a **normalized rectangle** `(x, y, width, height)`
in the window, with the origin at the bottom-left. Converting to pixels rounds to whole
pixels, clamps to the window, and then applies the **divider thickness**: each internal
edge is inset by half the divider, so the gap between two views is exactly the configured
number of pixels and outer edges stay flush with the window. The window is cleared to the
**divider colour** before any view is drawn, so the gaps show that colour.

Split-screen is considered active only when the effective layout is not *None* **and** more
than one player is registered — registering a single player is perfectly valid and simply
means "local multiplayer with one player".

### 4.3 Cameras, UI & audio per player

**Cameras.** Every Camera component has a **Player Index**. Each frame the engine collects
the views to render:

* The **primary** camera goes first. It takes its own player index if that slot is
  registered; otherwise it falls back to the first active slot.
* Then every non-primary camera whose player index is registered and not already taken
  claims its slot. At most four views exist.
* Views after the first are sorted by player slot, so the on-screen order is stable no
  matter what order the cameras appear in the scene.

Each view then renders the scene with its own camera position, zoom, background colour,
post-processor and widget-overlay framebuffer, scissored to its rectangle — described from
the renderer's side in [Graphics → 3.2](Graphics-EN-DOC.md#32-the-frame-step-by-step) and
[Graphics → 11](Graphics-EN-DOC.md#11-cameras--viewports). Camera **shake** is decayed
independently for the primary camera and for every player camera.

**UI.** A widget instance has its own **Player Index**: `-1` means "show in every view",
anything else restricts it to that player's view. Pointer input is routed by rectangle —
the engine finds the view under the cursor, converts the cursor into that view's local
space, filters widgets to that player, and passes the view's camera and zoom so world-space
UI hit-tests correctly. Two refinements make dragging work:

* Once a press starts inside a view, that view **captures** the pointer until the button is
  released, so dragging a slider across a seam does not hand the drag to the neighbour.
* A cursor in a divider gap (in no view at all) is pushed far off-screen and all buttons
  are treated as up, so nothing is hovered or clicked by accident.

**Audio.** In split-screen the audio engine is switched to **multiple listeners**: one
listener is placed at the primary camera, and one at each additional registered player
camera, up to however many listeners the audio engine supports. Spatial sounds are then
mixed for all of them, so a sound near player 2 is audible even when player 1 is far away.
Outside split-screen the engine falls back to a single listener at the primary camera.
While a cinema controls the camera, the primary listener moves with the cinema's frame
(blended by the cinema's camera weight) unless the cinema's **Audio Listener** is set to
**Gameplay Camera**, so 3D sounds are heard from what the shot shows. In the editor, while
the camera is [ejected](Editor-EN-DOC.md#45-play-pause--eject), all of this is replaced by a
single listener at the centre of the free camera's frame — 3D sounds, occlusion and audio
zones are heard from where you are looking — and **Inject** puts the listeners back.

### 4.4 What runs where

Split-screen is a **standalone-runtime feature**. In the editor, Play mode shows the
primary camera's view filling the Viewport, exactly as a single-player game would:

| Behaviour | Editor Play mode | Standalone build |
| --------- | ---------------- | ---------------- |
| Viewport split into per-player rectangles | — | ✔ |
| Per-view post-processing and widget overlays | — | ✔ |
| Widget input routed to the view under the cursor | — | ✔ |
| Widget **Player Index** filtering | — | ✔ |
| Multiple audio listeners | ✔ | ✔ |
| Per-player camera shake decay | ✔ | ✔ |
| Player registration, layouts, device queries | ✔ | ✔ |

This is not a limitation of the layout code — the manager works identically in both — but
of where the split-screen render and input paths are compiled in. Test the layout itself in
the editor; test what it actually looks like in a build.

### 4.5 Split-screen quick reference

| Item | Value |
| ---- | ----- |
| Maximum local players | 4 |
| Layouts | None, Vertical2, Horizontal2, ThreeTop1Bottom2, ThreeLeft1Right2, ThreeHorizontal, ThreeVertical, Quad4, Auto |
| Two-player orientation | Vertical (default) or Horizontal |
| Divider | Thickness in pixels + colour; window is cleared to the colour |
| Camera binding | `CameraComponent.PlayerIndex` |
| Widget binding | Widget instance `PlayerIndex` (`-1` = all views) |
| Audio | One listener per active player camera |
| Active when | Effective layout ≠ None **and** more than one player registered |

---

## 5. Online multiplayer

### 5.1 Architecture & transports

Online play is **client–server** with a **host-authoritative** default. One peer is the
server (a listen server that also plays, or a [dedicated](#512-dedicated-servers--web-clients)
one that does not); everyone else is a client. There is no separate server binary — the
same build serves both roles.

| Platform | Transport | Can host? |
| -------- | --------- | --------- |
| Windows, Linux, macOS, Android, iOS | **ENet** over UDP | Yes |
| Web (browser) | **WebSocket** (via Emscripten) | **No** — Web builds are clients only |

Native hosts can additionally open a **WebSocket bridge** so browser clients join the same
session ([5.12](#512-dedicated-servers--web-clients)).

Both transports carry the same wire format: a **one-byte message type** followed by the
payload, optionally encrypted. Native sessions also enable ENet's **range-coder
compression** on the whole host when packet compression is on (and log a warning and carry
on uncompressed if the range coder is unavailable). The network profiler instruments both
paths identically, which is why its per-message-type breakdown works on Web too. On native
builds it also reads ENet's own socket counters, so it can show what really went over the
wire after compression and protocol overhead
([Profiling → 5.4](Profiling-And-Building-EN-DOC.md#54-the-network-profiler)).

`Initialize()` sets up libsodium and ENet, and is called **lazily** — starting a server or
connecting initializes the subsystem if you did not do it yourself.

**Ways to join.** A client joins a host by **address** (IP and port — on the internet the
host must be reachable, which usually means a forwarded port), finds hosts on the same
network through **server discovery**, or joins an **online room** by its short **room code**:
the engine then finds the host and opens a direct path through both routers on its own, so
nobody forwards ports ([5.10](#510-server-discovery--nat-traversal)).

### 5.2 Session lifecycle

**Hosting.** Starting a server clamps **Max Players** into 2…256, creates the ENet host on
the configured port with four channels, enables compression, registers the host itself as
a local player, generates a **server secret** used for reconnect tokens, and — if a
**WebSocket Port** is configured — starts the bridge.

**Joining.** Connecting creates a client host and initiates the ENet connection. The
connect attempt is polled with a **timeout** taken from the config; failure raises a
connection-failed event rather than blocking. A join by room code first finds a path to the
host ([5.10](#510-server-discovery--nat-traversal)) and then connects over it the same way.

**The join handshake** is challenge–response, so a password never travels in a replayable
form:

1. The server accepts the raw peer connection and immediately sends an **auth challenge**
   containing a fresh random **nonce**, and records the peer as *pending authentication*.
2. The client answers with a **PlayerJoin** carrying its name and, if the server has a
   password, the hash of *password + nonce*.
3. The server recomputes the expected hash and compares it in **constant time**. A mismatch
   disconnects the peer.
4. On success the player is assigned an id, a **Welcome** is sent, the roster is
   broadcast, and the new player is announced to everyone.

Peers that never complete step 2 are **reaped after 10 seconds**, and the number of
simultaneously pending peers is capped, so an unauthenticated flood cannot exhaust the
server. Until a peer is authenticated, the server ignores every message from it except
*PlayerJoin* and *Reconnect*.

**Reconnect.** With reconnection enabled, losing the connection puts the client into a
*Reconnecting* state and it retries up to **Max Attempts** with an interval that grows by a
back-off multiplier up to a ceiling. Only a session that existed is restored this way: a first
connection attempt that fails is reported once and is not retried. The server hands out a **reconnect token** derived from
its secret so a returning player can be recognized as the same player rather than a new
one. A session joined by room code is re-joined **by the code**, so the host is found again
even if its address changed. A player who comes back before the server noticed the drop takes
over its old slot: the stale connection is closed and the player keeps its id. Kicking or banning
a player revokes its token, so it can only come back through a normal join, password included.

**Shutdown.** Stopping a server sends an explicit **shutdown notice** to every peer,
flushes, disconnects them, and clears all session state — so clients report *"server is
shutting down"* at once instead of timing out. A client disconnect is marked intentional so the
reconnect logic does not fight it.

**Nothing sent before a disconnect is lost.** Stopping a server, kicking or banning a player
and a client's own `Disconnect` all let the messages already sent to the other side arrive
first and only then close the connection, so a last word — the final score, the reason for a
kick, a goodbye — always gets through. Messages a kicked player sends after the kick are
ignored.

| State | Meaning |
| ----- | ------- |
| **Disconnected** | No session. |
| **Connecting** | Connection initiated, waiting for the handshake or the timeout. |
| **Connected** | In a session (as client or server). |
| **Reconnecting** | Connection lost, retrying. |
| **Failed** | The connection attempt failed. |

### 5.3 Channels & message types

Traffic is split across **four ENet channels** so a burst of one kind cannot delay another:

| Channel | Carries |
| ------- | ------- |
| **Control** | Join/leave, welcome, ping/pong, chat, RPCs, replication control, auth, shutdown. |
| **State** | Entity syncs, snapshots, delta snapshots, spawn/destroy, ownership. |
| **Input** | Client input frames and their acknowledgements, rollback input. |
| **Voice** | Voice frames. |

Message types are grouped by purpose — session (`PlayerJoin`, `PlayerLeave`, `Ping`,
`Pong`, `Welcome`), chat (`TextChat`, `PrivateChat`, `ChannelChat`, `ChannelJoin`,
`ChannelLeave`, `VoiceData`), world state (`EntitySync`, `EntitySpawn`, `EntityDestroy`,
`TransformUpdate`, `Snapshot`, `DeltaSnapshot`, `EntityOwnership`), input (`InputState`,
`InputAck`), `RemoteCall` for RPCs, `Reconnect`, and a control block (`RateExceeded`,
`ReplicationControl`, `AuthChallenge`, `ShutdownNotice`, `RollbackInput`, `RollbackSync`).
Two type ids are reserved for you — **`Custom`** and **`UserData`** — and are delivered to
your event callback untouched.

Each message can be sent **reliably** or **unreliably**. The engine picks sensibly on your
behalf: full keyframe snapshots and control messages are reliable; delta snapshots and
voice are not, because a lost one is superseded by the next. An unreliable message larger than
one packet travels as unreliable fragments: if any fragment is lost the whole message is
dropped, and it never holds up reliable traffic behind it — so a big state update sent many
times a second stays cheap on a lossy link.

### 5.4 Entity state & world snapshots

The server keeps an **entity state table**: one `EntitySnapshot` per registered network
entity. A snapshot is far more than a transform — besides position, rotation, velocity,
scale, flips, pivot, owner and arbitrary string properties, it carries the replicable
state of the sprite, flipbook, animator (including its parameter table), skeleton (with
per-bone transforms and velocities), audio, FX, rigidbody, point and spot lights, tilemap,
widget, destructible, AI and class-component settings.

Alongside it, a **dirty-flag mask** records which of those groups changed since the last
send, so a snapshot only re-serializes what actually moved.

**The tick.** Networking accumulates real time and only runs once per
**Tick Rate** interval (1–128 Hz, default 60). Inside a tick the server drains ENet events,
updates voice, broadcasts snapshots on their own **Snapshot Rate** accumulator (1–128,
default 20 Hz), records entity history for lag compensation, and reaps unauthenticated
peers. A client instead reads its round-trip time and runs time synchronization.

Clients keep the **last 128 snapshots** so they can interpolate; the server keeps a
per-entity **history** bounded both by a duration (**Max History Duration**, default 1 s)
and by an entry count (**Max Entity History Entries**, default 256).

Ownership is explicit: each entity has an **owner player id**, `0` meaning the server.
Ownership can be transferred at runtime and the change is propagated to clients.

### 5.5 Delta compression & area of interest

Two independent mechanisms keep bandwidth down.

**Delta compression** (on by default). Instead of the full world, the server sends only
what changed since the previous snapshot, using the dirty flags. Because a client that
joins mid-stream or drops a packet cannot rebuild state from deltas alone, the server
forces a **full keyframe** once per second (specifically, after as many delta snapshots as
the snapshot rate). Keyframes go out reliably, deltas unreliably.

**Area of interest** (off by default). When enabled, each player publishes an *interest
position* (normally their character), and the server builds a **per-player view** of the
snapshot containing only entities that are within the **AoI radius** of that player, owned
by that player, or explicitly marked **always relevant**. Each player then receives their
own filtered snapshot.

> AoI and delta compression are **mutually exclusive per send**: when AoI is on, each
> player gets a personalized *full* snapshot, because a delta against a per-player view is
> not meaningful. Turn AoI on for large worlds with many distant entities; leave it off for
> small arenas, where delta compression is the better trade.

### 5.6 Time sync, interpolation, prediction & lag compensation

**Time synchronization.** Once a second the client sends a ping stamped with its clock; the
server answers with its own. From the round trip the client derives its **ping** and a
**time-sync offset** (`serverTime − clientTime + RTT/2`), which is what lets client and
server talk about the same instant.

**Interpolation.** Clients do not render the newest snapshot; they render the world as it
was a short **interpolation delay** ago and interpolate between the two snapshots that
bracket that time, which hides jitter. The delay is **adaptive by default**: the engine
measures the actual spacing of arriving snapshots and uses twice that spacing, clamped to
between 20 ms and your configured delay — so a smooth connection gets a small delay
automatically. Setting the delay explicitly turns adaptation off and pins it.

**Client-side prediction** (off by default). With prediction on, the client applies input
locally at once and keeps every unacknowledged input frame in a queue (bounded at 128). The
server acknowledges input by sequence number; acknowledged frames are dropped. When a
server state arrives for a predicted entity, the client **reconciles**: it takes the
authoritative state and replays the still-pending inputs on top of it. Reconciliation is
smoothed rather than snapped — a configurable smoothing factor blends toward the corrected
position — up to a **snap distance**, above which the error is simply too large to hide and
the entity is teleported to the corrected position instead.

**Lag compensation** (off by default). The server records a short history of each
replicated entity's position and rotation, bounded by a configurable **window**. When a
client reports a hit, the server can **rewind** the world to the time that client actually
saw — derived from that player's round-trip time and the interpolation delay — run the hit
test, and then **restore** every rewound body. Rewinding backs up the current transforms
first, so restoration is exact. As a safety net, if a script leaves the world rewound, the
next server tick notices, warns, and restores it before simulating.

### 5.7 Automatic replication

Sending entity state by hand is optional. Adding a **Replication** component and ticking
**Replicate** hands the entity to the replication system, which does the rest. The
component is off by default, so a singleplayer project is completely unaffected.

| Setting | Effect |
| ------- | ------ |
| **Replicate** | Master switch. |
| **Owner** | **Server** (the host simulates it) or **Player** + an **Owner Player ID** (that client owns it — the setup for a predicted character). |
| **Transform / Velocity / Visuals / Full State** | Which groups are synchronized. Transform, velocity and visuals go every tick. Full state covers every other component setting — lights, tilemap, AI, the body's runtime physics settings, collider settings, the entities it ignores collisions with (when they are replicated too), and components removed on the host — and is compared periodically, so only what actually changed is sent. |
| **Full State Rate** | How often, in Hz, full state is re-checked (`0` = use the global rate, 8 Hz by default; the field is shown while **Full State** is ticked). |
| **Scripts On Replicas** | **Auto** (follow the global gating setting), **Always Run** or **Never Run** — whether Lua callbacks execute on clients for an entity somebody else owns. |
| **Relevancy** | **Area Of Interest** (sent only to nearby players) or **Always Relevant** (sent to everyone — bosses, objectives). Feeds directly into [5.5](#55-delta-compression--area-of-interest). |
| **Kinematic On Clients** | Make the replicated body kinematic on clients so local physics never fights the incoming position. |

**On the server**, each tick: newly-flagged entities are adopted and assigned a network id;
unflagged ones are dropped; owner changes are pushed through; each entity is announced with
a **spawn** message (including its prefab path and its UUID so clients can bind to an
entity that already exists in the level) and then pushed every tick; entities that vanished
are **despawned**; and, if it changed, the level's **world-settings override** is broadcast
so everyone simulates with the same gravity and physics settings. A client asks for the
world itself: when it joins, and again every time it finishes loading a level, it sends the
server a **state request**. The server answers **that player alone** with the current world
settings and every replicated entity with its full current state, followed by an
acknowledgement, so nobody else is re-sent anything. The client repeats the request until
that acknowledgement arrives, which makes the hand-over independent of timing: whichever
side finishes loading a level first, the client ends up with the complete world. Requests
are rate-limited per player. Animator **triggers** fired on the host travel as separate
reliable messages, so a trigger that lives for a single frame is never lost between two
snapshots.

**On clients**, each tick: pending spawns, despawns, state updates, animator triggers and
level changes are drained in exactly the order the server sent them (a spawn that binds to
a level entity which is not loaded yet is retried for up to 30 seconds instead of being
dropped, and everything addressed to that entity waits behind it), then every replicated
entity is either **reconciled** (if prediction is on and this client owns it) or **driven**
from the replicated state — its body made kinematic first, unless **Kinematic On Clients**
is off. State updates are applied in place, field by field, so a change to one component
never restarts a sound, particle system or widget that belongs to another. A spawn message
for an entity the client already tracks — the answer to a state request, for instance — only
refreshes that state: the replica is never re-created, and what a predicting owner simulates
locally is left alone. When the session
ends, replicas spawned from a prefab are removed and level entities are released back to
local simulation with their original body type.

Level changes are part of the protocol: the server can broadcast a **level change** and
clients load the named level through a callback, so the session stays together across
level transitions. Replication state is per level on both sides — the host re-announces its
entities when its new level starts, and each client re-requests the world when its own load
finishes — so the two sides may pass through loading screens of different length.

### 5.8 Rollback netcode

For fighting games and anything else that needs frame-perfect, latency-free input, the
engine ships a **deterministic rollback** implementation that is entirely separate from the
snapshot path above. It runs over the same transport (its packets use dedicated message
types on the input channel) but replaces state replication with **input** replication.

How it works: every peer simulates every player. Local input is sent to the others and
remote input is **predicted** until it arrives. When real input turns out to differ from
the prediction, the session **rolls back** to the first incorrect frame, restores the saved
world state and **re-simulates forward** to the present — all within one frame.

| Setting | Meaning |
| ------- | ------- |
| **Num Players** | Participants in the session. |
| **Input Size** | Bytes per player per frame (a bitmask is usually enough). |
| **Frame Delay** | Frames of deliberate local input delay; trades responsiveness for fewer rollbacks. |
| **Max Rollback Frames** | How far back the session will ever re-simulate. |
| **Include Random State** | Save and restore the [random service](#27-determinism--random-streams) with each frame, so randomness rolls back too. |

The session requires four callbacks from the game: **save state** (produce a byte buffer
plus a checksum), **load state**, **advance frame** (simulate exactly one fixed step from
the given inputs) and **event**. It maintains a ring of saved frames and a ring of inputs
and computes a **Fletcher-32** checksum of each saved state.

Every input packet repeats all inputs the other peers have not **acknowledged** yet and
carries this peer's own acknowledgements, so lost or late packets only cost a short stall —
the session always catches up once packets flow again. Peers also exchange the checksum of
their latest **confirmed** frame (all inputs known, state final) and report **desync
detected** when they disagree. The other events are synchronizing, synchronized, time sync
(this peer runs ahead and briefly stalls), **connection interrupted** (a player dropped out
of the network session), **resumed** (it came back; the inputs it missed are resent) and
**disconnected** (it stayed away for 10 seconds, or the initial handshake timed out).

**Time sync** keeps the peers on the same frame number. From the frame counters and
acknowledgements already present in the input packets, each peer works out how far it runs
ahead of every other peer *and* how far that peer runs ahead of it; half the difference is
the real frame offset, in which network latency cancels out. Only the peer that is really
ahead waits: when the offset averaged over about a second reaches two frames, it skips up
to nine frames, one at a time with a few frames between them, and re-evaluates no sooner
than 240 frames later. A session may be stopped or restarted from inside any of its
callbacks; the tick in progress ends at once.

Two session types exist: **P2P** for real play, and **SyncTest**, which runs locally and
deliberately rolls back every frame by a chosen distance and compares checksums — the
practical way to find non-determinism in your simulation before shipping.

Live statistics — current and confirmed frame, predicted frames, rollbacks per second,
average and maximum rollback depth, and frame advantage — are exposed to script and shown
in the editor's [Network Manager](Editor-EN-DOC.md#11-network-manager-enet) under
*Rollback Diagnostics*.

> **Rollback demands determinism.** The simulation must produce bit-identical results from
> identical inputs on every peer: fixed timestep only, no wall-clock reads, no unseeded
> randomness, no iteration over unordered containers. The engine gives you the fixed step
> and seeded random streams; the rest is your code's responsibility. The scripting contract
> is in [Lua API → Rollback](LuaAPI-EN-DOC.md#325-rollback--deterministic-rollback-netcode-rollback).

### 5.9 Chat & voice

**Text chat** has three scopes — **public**, **channel** (join/leave named channels; a
message goes to everyone in that channel) and **private** (direct to one player). Messages
are stored in a bounded history (default 200 entries) and delivered to your event callback.
Server-side moderation is described in [5.11](#511-security-validation--moderation).

**Voice chat** is off by default. Enabling it builds a full capture→encode→send→jitter→
decode→play chain:

1. **Capture** — the microphone records 48 kHz mono frames; on Android it opens through the
   voice-communication input, so the device's echo canceller and noise processing apply.
2. **Voice processing** — a high-pass filter, a spectral noise suppressor, automatic gain,
   voice detection (with pre-roll and hold) and a limiter clean and level every 20 ms frame;
   only frames while the player talks are sent, so silence costs nothing.
3. **Encode** — **Opus** at 48 kHz mono (40 kbit/s with in-band forward error correction by
   default) when the engine was compiled with Opus support; otherwise raw PCM is sent and a
   warning is logged at startup.
4. **Send** — each frame is stamped with a capture sequence number, sent unreliably on the
   voice channel and flushed at once instead of waiting for the next tick; ENet's packet
   throttle is off by default so no frame is dropped before it is sent.
5. **Relay** — the server forwards it to the other players, prefixing the original sender's
   id so clients know who is talking.
6. **Jitter buffer** — each speaker gets an adaptive playout buffer (40–300 ms, following the
   measured jitter) that reorders packets, rebuilds a lost frame from the next frame's error
   correction or conceals it, and drops what arrives too late.
7. **Decode & play** — frames are decoded and mixed per player, with a per-player volume, into
   one voice output that can lower a chosen sound group (music) while somebody is heard.

Every stage is tunable from Lua (`Network.SetVoiceSettings`), and `Network.GetVoiceStats` /
`Network.GetPlayerVoiceStats` report levels, gain, noise floor, delay, jitter and loss.

Three controls shape the relay:

* **Proximity voice** — when enabled, the server only relays a speaker to listeners whose
  replicated entity is within the **proximity range**, giving positional voice chat for
  free.
* **Max relayed voice players** — a cap on how many people can be relayed at once; beyond
  it, additional simultaneous speakers are dropped rather than multiplying bandwidth.
* **Per-player mute and volume**, plus a **transmitting** indicator that clears after the
  **voice activity timeout** so speaker indicators fall silent on their own.

### 5.10 Server discovery & NAT traversal

**Discovery** is a small UDP protocol (magic bytes `ICED`) with four message kinds —
*beacon*, *register*, *query*, *query response*:

* A server **advertises** by broadcasting a JSON beacon (name, port, players, max players,
  password flag, game mode) to the LAN broadcast address once per interval, and/or by
  sending the same payload as a **register** to a master server.
* A client **discovers** by listening for LAN beacons and/or periodically **querying** the
  master server. Discovered servers are keyed by address and **expire** after a timeout
  (default 6 s) if their beacon stops, so the browser list self-cleans. A server discovered
  on the machine's own address is rewritten to `127.0.0.1` so "host and join" works.
* The engine can also **be** the master server: it binds a UDP port, keeps a bounded
  registry of registered servers and answers queries from it.

**STUN.** A STUN client sends a binding request to a configurable STUN server (Google's
public one by default), parses the XOR-mapped address out of the response and reports your
**external IP and port**. It can run **asynchronously** so a menu does not block, with a
pending flag and a poll for the result. On its own it only tells a host which address to
share; hole punching and relaying are the job of online rooms.

**Online rooms (NAT traversal by room code).** The host opens a *room* on top of a normal
server session and receives a short **room code**; a player joins with that code from
anywhere and nobody forwards a port. Finding the host, opening the path and — with a server
— relaying happen inside the engine on the session's own UDP socket (signaling packets are
told apart from ENet traffic on it); a serverless join opens the path from extra sockets, and
the session then takes over the port of the one that got through. Either way the path that
gets opened is exactly the one the session then uses, and everything in this chapter works
over it unchanged.

Two interchangeable **backends** find the host:

| Backend | How the host is found | Adds |
| ------- | --------------------- | ---- |
| **P2P (serverless)** | The room code is hashed into keys of the public BitTorrent **Mainline DHT** — the code itself is never published. The host announces its public address under one key, the joiner under another, and each side looks the other up. The lookup only follows nodes whose id matches their address (BEP 42), so forged nodes cannot steer it, and the engine joins the DHT read-only (BEP 43) | Discovery on the local network with a broadcast on **UDP 7794**; a room list for the local network and the internet |
| **Rendezvous server** | A server you run — the same engine binary started with `--rendezvous-server` — registers rooms and introduces every joiner to the host | A **relay** when no direct path exists; **browser players** through its WebSocket gateway ([5.12](#512-dedicated-servers--web-clients)); a public room list over the internet |

The **Auto** setting (the default) uses the rendezvous server when one is configured and
serverless P2P otherwise.

**Opening the path.** Both sides send small *punch* packets to each other's candidate
addresses, which opens a mapping in both routers. A candidate becomes the session path only
after a full **round trip** — a punch answered by an acknowledgement from exactly that
address — so a path that works in one direction only is never used. Many home routers and
carrier NATs block an address for a long time after a single unexpected packet from it, so
with serverless P2P the side that is found first never knocks first: the joiner opens its
own routers from a ladder of extra UDP sockets whose packets expire after 2 to 16 router
hops (and one with the normal time-to-live), announces those sockets only after that, and
the host then contacts them; the socket whose packets stopped just before the host's router
receives the host and carries the session. For routers
that give every destination a new port, the engine predicts the next ports when they are
allocated sequentially, and hosts also ask the router to open the session port through
**UPnP IGD** or **NAT-PMP** (a double NAT, where a mapping cannot help, is detected and
reported; UPnP only ever talks to the device that answered the discovery, by its IP address). With a rendezvous server, a joiner whose punching fails falls back to the
server's **relay**. The **route** of every connection is reported to script: *local* (same
machine), *lan*, *direct* (peer-to-peer over the internet), *relay* or *web*.

**Limits of serverless P2P.** Without a server there is no relay: a joiner behind a
symmetric NAT with random ports reaches only a host that is directly reachable, and when
both players are behind such NATs, or behind the same carrier-grade NAT that cannot send
traffic back to its own address, the join ends with `direct_connection_failed`; a rendezvous
server removes that limit. The scripting contract with every state and error
code is in [Lua API → Online rooms](LuaAPI-EN-DOC.md#online-rooms-by-room-code-no-port-forwarding);
running a rendezvous server is covered in
[Profiling & Building → Rendezvous server](Profiling-And-Building-EN-DOC.md#rendezvous-server).

> **Matchmaking is a separate, script-side layer.** Discovery answers *"which servers
> exist"*; deciding *"which players belong in the same match"* is done by the engine's
> skill-based matchmaking module. It pools the players you register, filters them by skill
> window, region and custom attributes, widens that window as the search runs, and picks
> the closest-skilled candidates to fill the match. It has no transport of its own — you
> feed it the players you know about and connect the resulting match with the API above.
> See [Lua API → Matchmaking](LuaAPI-EN-DOC.md#59-matchmaking--player-matchmaking).

### 5.11 Security, validation & moderation

The server assumes clients may be hostile. What it enforces:

| Mechanism | Behaviour |
| --------- | --------- |
| **Trust model** | **Competitive (Authoritative)** runs every check below. **Co-op (Trusted Peers)** skips ownership and movement validation, for friendly games where the cost is not worth it. |
| **Pre-auth gate** | Messages other than *PlayerJoin* / *Reconnect* from an unauthenticated peer are dropped outright. |
| **Password** | Nonce-salted hash, compared in constant time ([5.2](#52-session-lifecycle)). |
| **Whitelist** | When enabled, only listed player names may join. Loadable and savable to a file. |
| **Bans** | By player id, by name or by address; ban lists persist to a file. Banned addresses are rejected at join. |
| **Ownership validation** | A client may only update entities it owns; violations are logged and dropped. |
| **Movement validation** | A position update is rejected if it is non-finite, or if the implied speed exceeds **Max Entity Speed** by more than the per-tick allowance — logged explicitly as a speed-hack detection. |
| **Rate limiting** | Per-peer packet and byte budgets per second. Exceeding one sends a *rate exceeded* notice and counts a violation; after **Max Rate-Limit Violations** the peer is disconnected. |
| **Message size checks** | Voice and RPC payloads are bounds-checked before they are parsed. |
| **Encryption** | Optional **XChaCha20-Poly1305** AEAD on the message payload, with a per-packet random nonce and a key derived from your passphrase by a keyed hash. A packet that fails authentication is discarded. |
| **Chat moderation** | An optional profanity filter with a custom word list, a per-player chat **cooldown**, a **burst limit** within a rate window, and per-player text mute. |

Non-finite coordinates are rejected **regardless** of trust model — that check is not
optional, because a NaN would poison the physics world.

### 5.12 Dedicated servers & web clients

**Dedicated servers.** A **Dedicated Server** flag in the config marks a session as
host-only. Combined with `--headless`, the same game build becomes a server with no window,
no GPU and no audio device — see
[Profiling & Building → Headless](Profiling-And-Building-EN-DOC.md#headless-dedicated-server).
Because only rendering is skipped, server-authoritative hit detection and lag compensation
behave exactly as they do on a listen server.

**Web clients.** Browsers cannot open UDP sockets, so a Web build connects over
**WebSocket** (`ws://`, or `wss://` when SSL is enabled) and can only be a **client** —
hosting from the browser is refused with an explicit warning. To let browser players join a
normal session, set a non-zero **WebSocket Port** on the host: the engine starts an
in-process **bridge** that accepts WebSocket connections and relays each one to a local
ENet peer connected to the server's own port. To the game logic, a web player is just
another peer.

Browser players can also join **online rooms** of the rendezvous backend: the Web build
connects to the rendezvous server's WebSocket gateway, which bridges it to the host, so the
host needs no open port either. Serverless P2P rooms are not available in the browser,
because they need UDP.

### 5.13 Network quick reference

| Setting | Default | Range / notes |
| ------- | ------- | ------------- |
| Port | 7777 | 1024–65535 |
| WebSocket Port | 0 (off) | Enables the browser bridge on a host |
| Max Players | 16 | Clamped to 2…256 |
| Tick Rate | 60 | 1–128 Hz |
| Snapshot Rate | 20 | 1–128 Hz (the Network Manager's live slider offers 1–60) |
| Interpolation Delay | 0.1 s | Adaptive by default; 20 ms floor |
| Timeout | 5000 ms | Connection attempt |
| Reconnect | off | Max attempts 5, interval 2 s, back-off to a ceiling |
| Delta Compression | on | Forced keyframe once per second |
| Area Of Interest | off | Radius 2000; mutually exclusive with delta per send |
| Prediction | off | Pending inputs bounded at 128 |
| Lag Compensation | off | Window default 1 s |
| Max Entity Speed | 1000 | Movement validation |
| Entity Validation | on | Ownership + speed checks |
| Trust Model | Competitive | Or Co-op (skips ownership/speed checks) |
| Max History Duration / Entries | 1 s / 256 | Lag-compensation history |
| Chat cooldown / burst / window | 0.5 s / 5 / 5 s | Per player |
| Max chat history | 200 | Messages retained |
| Voice | off | Opus 48 kHz mono when compiled in; proximity range 500; max 8 relayed speakers |
| Rate limit violations | 5 | Then disconnect |
| Channels | 4 | Control, State, Input, Voice |
| Online backend | Auto | Serverless P2P unless a rendezvous server is set |
| Room code | 8 characters (P2P), 6 (rendezvous) | 4–16 letters/digits when you choose it |
| Online join timeout | 30 s | 5–120 s (P2P); rendezvous: 4 s of punching, then the relay |
| LAN room discovery | on | Broadcast on UDP 7794 (P2P) |
| Router port mapping | on for online rooms, off for `StartServer` | UPnP IGD / NAT-PMP |
| Rendezvous server ports | UDP 7790–7792, TCP 7793 | Relays on UDP 7800–7899 |

The defaults above are the engine's built-in values — what a shipped game starts with.
[Preferences → Network](Editor-EN-DOC.md#109-network) keeps its own values in the project's
`Config/Engine.json` and applies them to the editor session (the
[Network Manager](Editor-EN-DOC.md#11-network-manager-enet) test harness and Play mode). A
game build drops that section, so a game that needs other values sets them from script —
`Network.StartServer(port, maxPlayers, …)`, `Network.SetTickRate`, `Network.SetSnapshotRate`
and the rest of [Lua API → Network](LuaAPI-EN-DOC.md#32-network--multiplayer-network).

---

## 6. The audio engine

Audio is a **miniaudio** mixer created once at startup, driving its own low-latency output
device. It plays the source formats the editor imports — `.wav`, `.ogg`, `.mp3`, `.flac` —
and the engine registers an additional **Opus** decoding backend so
[cooked Opus audio](Profiling-And-Building-EN-DOC.md#9-asset-cooking) plays back with no
special case. The file type is recognised from its contents, not its extension, so a cooked
file that keeps its original name decodes correctly. Sounds are registered by **name**,
which is the handle every later call uses; every play also returns a **voice id** that controls
just that play.

**Groups, buses and the mix.** Every sound belongs to a group — **Master**, **Music**, **SFX**,
**Voice**, **Ambient** or **UI** — and every group is a **mixing bus** with its own effect
chain; the Master bus carries the whole mix. A sound's audible level is its own volume × its
group's volume × the master volume × the global gain, shaped further by the active snapshot,
ducking and occlusion, and any group (or the master) can be muted independently. **Ducking**
lowers one group while another is audible (the music under dialogue) with attack, release and
threshold, or once on demand. **Snapshots** are named mixes — a volume and optional bus effects
for each group — that scripts apply by name and that **audio zones** (View assets with an Audio
Volume) apply while the listener is inside; changes blend over the snapshot's fade time or the
zone's blend radius. Video players and incoming voice chat follow the volume and mute of a
chosen group. The mixer is configured in [Preferences → Audio](Editor-EN-DOC.md#107-audio) and
can be watched live in the [Audio Mixer](Editor-EN-DOC.md#the-audio-mixer-panel).

**Voices.** A sound asset can play several copies at once (**Max Instances**, with a steal mode
for when all of them are busy), pick one of several files for every play (**Variations**:
random, random without repeat, sequence or shuffle) and ignore plays that come too quickly
(**Retrigger Cooldown**). A project-wide **voice limit** keeps the number of playing sounds under
control: the least important voice by **Priority** — then the oldest — makes room for a new one.
A single play can be delayed, scheduled on the audio clock to the exact sample, faded in, started
at a given time, placed in the world, looped or given its own volume, pitch and pan. Every copy of
a streamed sound gets its own stream.

**Sounds made in code.** A sound does not need a file: a script can hand the engine raw samples —
from the native `SoundBuffer` synthesizer, a `NumericArray`, a byte string or a table — and gets a
regular named sound with every feature on this page. The samples are converted to the output rate
once, when the sound is created, and stay in memory like any resident sound; when the output
device or the audio quality changes, the sound is rebuilt from the original samples. A **stream**
is a sound with a ring buffer instead of a clip: scripts push samples into it while it plays, the
audio thread reads them without ever waiting, and it plays silence when the buffer runs dry. Both
work the same in the editor and in built games, because nothing is cooked or read from disk. See
[Sounds made in code](LuaAPI-EN-DOC.md#sounds-made-in-code).

**The audio clock.** `Audio.GetTime()` counts output samples, so it is the time the listener
actually hears. A play scheduled with the `at` option starts exactly on that sample: the start time
is set on the voice itself, so the frame rate, a frame hitch or the moment in the frame when the
script asked do not move it. `delay`, by contrast, counts game frames. Pausing a waiting play keeps
the samples it still has to wait, and the music queue uses the same mechanism for its gapless
transitions.

**Game pause & time scale.** Each group can pause while the game is paused (`PauseGame()`, a
time scale of 0 or the editor's Pause button) and can follow the game time scale with its pitch,
so slow motion sounds slowed down; a sound asset can override both for one sound. Sounds started
during a pause play normally, so pause menus keep their music and clicks. Both switches are off
by default.

**Streaming vs. resident.** Nothing is ever decoded on the audio thread, which is what keeps
playback free of crackles on slow devices:

| Loaded as | Decoded audio up to 30 s (and 24 MB of samples) | Longer |
| --------- | ----------------------------------------------- | ------ |
| **Sound** | Decoded **once, when it is loaded**, into memory. Every sound loaded from the same file at the same settings shares that memory. | **Streamed** automatically on a background streaming thread with a ¾-second buffer. |
| **Music** | Always **streamed** (and defaults to the Music group and to looping). | Always streamed. |

A sound asset's **Load Mode** can force either way: **Decompress Into Memory** keeps even a long
sound (or music) in memory, up to 256 MB of samples, and **Stream** always streams it.

Loading a short sound therefore costs its decode time up front — load sounds with the
level or behind a loading screen rather than in the middle of a hot loop. A file whose sample
rate differs from the engine's is converted with a high-quality filter at that moment; a sound
loaded with **Loop** on is converted as a continuous loop, and streamed loops wrap without
resetting the converter, so the loop point stays seamless either way. A **loop region** (loop
start and end, or the loop points an audio editor stored in a WAV file) turns everything before
it into an intro that plays once. Assets that live inside a packed build are read through the
virtual file system and decoded from a memory buffer, so packing changes nothing about playback.
Editing a sound file or its `.ice_sound` while the editor runs reloads just that sound in place;
a playing sound continues from the same position.

**Spatial audio.** A sound can be 2D or **3D**, with position, velocity, direction, a
min/max distance pair, a rolloff, a Doppler factor and an optional **cone** (inner angle,
outer angle, outer volume). The engine supports **multiple listeners**, which is what
[split-screen](#43-cameras-ui--audio-per-player) uses; outside split-screen exactly one
listener is active and it follows the primary camera. Global defaults for distance, rolloff,
speed of sound and Doppler are engine-wide settings. Distances are in world units (pixels); the
speed of sound is given in meters per second and converted with the physics pixels-per-meter.
Velocities for the Doppler effect can be calculated automatically from movement (teleports are
ignored). **Panning Strength** narrows how far a 3D sound pans without changing its
attenuation, and **occlusion** casts rays against the physics colliders — optionally only
static ones and only chosen collision groups — to muffle and quieten 3D sounds behind walls,
smoothly and at a configurable rate. Entity sound sources follow their entity every frame, their
cone turns with the entity's rotation and horizontal flip, and a source can keep playing after
its entity is destroyed.

**Per-sound effects.** Each sound — and each group bus — can carry its own effect chain of
fourteen stages: **low-pass**, **high-pass** and **band-pass** filters (with resonance),
**low-shelf**, **peak** and **high-shelf** EQ, **distortion** (soft, hard, fuzz), a
**bitcrusher**, a **compressor**, **chorus / flanger**, **tremolo**, a **delay** (time, decay,
wet, dry), a **reverb** (decay, wet, room size, damping, pre-delay, width) and **stereo width**.
Changing a setting while the sound plays glides to the new value instead of jumping, switching
an effect on or off crossfades over about 10 ms, and the delay, reverb and modulation **tails
keep ringing** after the sound stops.
Cutoff frequencies are kept safely below the Nyquist limit of the current sample rate, and
a chain that ever produces invalid samples resets itself to silence instead of exploding.
Fades — fade to a target volume over a duration, fade in, fade out — are handled by the
engine rather than by your update loop.

**Click-free playback.** Every discontinuity is smoothed at the sample level: stopping,
pausing, resuming and seeking apply a 5–6 ms ramp (a sound started from its beginning keeps
its attack exactly as authored); playing a sound that is already playing restarts it with a
short **crossfade** (when its asset allows one instance); trimmed **Start Time / End Time** edges are
faded so a cut in the middle of a waveform does not click; volume and pan changes glide; and
3D sources that pass through the listener fade their left/right panning out inside the
**Min Distance** instead of flipping sides. Stopping a sound applies its asset's
**Fade Out** time.

**Output stage.** The final mix passes through a master stage before it reaches the device:
the accessibility **Force Mono** downmix, a smoothly ramped master gain (global gain × the
editor monitor volume) and a transparent **peak limiter** at about −0.5 dBFS with 1.5 ms of
look-ahead. Many loud sounds overlapping are held just under full scale instead of clipping
into distortion, and invalid samples are replaced with silence.

**Quality.** The **Sound Quality** preset selects the engine sample rate (from 8 kHz to
96 kHz). Changing it — or switching the output device — re-creates the audio engine and
**restores every loaded sound** —
including whether it was playing or paused, its cursor position, volume, pitch, pan, loop
flag, effects and 3D placement — so a settings menu can change audio quality without
interrupting the game.

**Devices & platforms.** The mixer renders whatever block size the platform asks for, so
it never has to produce oversized blocks at once. On **Android** it uses a low-latency
AAudio stream (OpenSL ES on older systems) and grows the output buffer automatically if the
system reports an underrun. On **iOS** the audio session category is chosen in
Preferences → Audio → Platform: *Playback* (the default — always audible, and Bluetooth
headphones keep their high-quality stereo profile), *Ambient* (mixes with other apps and follows
the silent switch) or *Solo Ambient*; playback restarts by itself after an interruption such as
a phone call. The editor picks its output device in the Audio Mixer and a game in its options
(`Settings.SetAudioOutputDevice`); when the saved device is missing, the system default is used. If the output device disappears or refuses to
start — headphones unplugged, a Bluetooth switch — the engine keeps retrying in the
background and resumes without any action from the game. On **Web**, browsers start audio
only after the first user interaction, and streamed music keeps being fed while the tab is in
the background (unless the game suspends itself when it loses focus).

**Suspend & the editor monitor.** Audio is suspended and resumed with the app
([2.6](#26-time-pause--suspend)); suspending fades the output to silence first and resuming
fades it back in, so neither makes a pop. In the editor, a separate **monitor volume and
mute** scale what *you* hear while editing — game audio in Play mode and every sound preview —
without touching project settings — the toolbar control described in
[Editor → 4.2](Editor-EN-DOC.md#42-editor-audio-monitor). The
[Audio Mixer](Editor-EN-DOC.md#the-audio-mixer-panel) adds per-group mute and solo for the
editor, live meters and the list of playing voices. Stopping Play stops every sound the game
started, music included, and resets the mixer to the project values; editor previews keep
playing. Editor builds can also tap the output for
[Remote Preview](Editor-EN-DOC.md#12-remote-preview) audio streaming.

The live state of the mixer — voices, delayed voices, streams, listeners, stolen and rejected
voices, and limiter activity — is published as
**Audio** counters in the profiler
([Profiling & Building → 2.3](Profiling-And-Building-EN-DOC.md#23-counters)).

The scripting API is [Lua API → Audio](LuaAPI-EN-DOC.md#12-audio--sound-and-music); sound
assets and their per-asset settings are in
[Assets → Source files & their sidecars](Assets-EN-DOC.md#41-source-files--their-sidecars).

---

## 7. The input stack

All input arrives through **SDL3** events, is accumulated into a single static state, and
is rolled over once per frame. That rollover is why the API can offer three tenses for
every button — *is pressed*, *just pressed*, *just released* — without you tracking previous
frames.

The engine keeps the edges and amounts twice: once for the frame and once for the fixed
physics step. Inside the step — `OnFixedUpdate` and the callbacks the step sends — *just
pressed*, *just released*, the mouse, scroll and touch deltas, pinch and swipes count since
the previous fixed step, so a frame with several steps reports a press on one of them and a
frame without steps loses nothing; everywhere else they count in this frame. While the game
is paused nothing is carried to the steps after the pause. The rules are in
[Lua API → Input in OnFixedUpdate](LuaAPI-EN-DOC.md#input-in-onfixedupdate).

| Device | What the engine tracks |
| ------ | ---------------------- |
| **Keyboard** | Full scancode state, plus text input with IME support: the system on-screen keyboard where the platform has one, and the engine's built-in on-screen keyboard — typed with a gamepad or touch — elsewhere ([Lua API → Screen keyboard](LuaAPI-EN-DOC.md#screen-keyboard)). The pad that types on the built-in keyboard is held back from the game while the keyboard is open and, after it closes, until all its buttons, sticks and triggers are let go. |
| **Mouse** | Buttons, position, per-frame delta, both scroll axes, a **relative mode** for FPS-style look, and **confinement** of the pointer to the game window. |
| **Gamepads** | Up to **4** pads: every standard button (including paddles, misc and touchpad), six axes with a configurable **deadzone**, rumble and trigger rumble, LED colour, power state, touchpad fingers, and motion **sensors** (accelerometer/gyroscope) where the pad has them. A pad keeps its slot while connected, a new one takes the lowest free slot and a fifth waits for one to free up; plugging and unplugging reach scripts as events. |
| **Joysticks** | Up to **8** raw HID devices — wheels, HOTAS, flight sticks, arcade sticks — with buttons, axes, hats, balls, rumble and LED, identified by name and GUID. |
| **Touch** | Up to **16** simultaneous fingers, each with an id of its own that follows it until it is lifted, with pressure and deltas, **pinch** (scale and rotation), and **swipe** recognition with configurable minimum distance and maximum duration. |
| **Pen / stylus** | Position, pressure, tilt, distance, rotation, eraser flag and barrel buttons. |
| **Device sensors** | Accelerometer and gyroscope, plus compass heading and barometric altitude on mobile. |
| **Haptics** | Simple rumble, plus full force-feedback effects (constant, sine, triangle, sawtooth, ramp, left/right) with duration, delay, magnitude envelope, period, direction, attack and fade — created, run, updated and destroyed as objects. |
| **Desktop integration** | File and text **drag-and-drop** onto the window, and clipboard (and X11 primary-selection) access. |

Two paths inject input that did not come from a local device:

* **Remote Preview** feeds touch, accelerometer and gyroscope events from a connected
  Android device straight into this state, so the game reacts exactly as it would on the
  phone — see [Editor → Remote Preview](Editor-EN-DOC.md#12-remote-preview).
* **Rollback and replay** drive gameplay from recorded inputs rather than the live device
  state.

Higher-level input concepts — action bindings, axis and 2D-axis actions, input contexts,
triggers, rebinding, virtual on-screen controls and the gamepad cursor — are built on top of
this layer and are documented in
[Lua API → Input](LuaAPI-EN-DOC.md#6-input--input-keyboard-mouse-gamepad-touch). Local
multiplayer's device→player binding is [4.1](#41-local-players--input-devices).

---

## 8. Other runtime services

Short notes on engine services that have no home in the other documents. Most of them also
have a scripting API in the [Lua API](LuaAPI-EN-DOC.md); this is what the engine does
underneath.

| Service | What it does |
| ------- | ------------ |
| **Async level loading** | Loads a level without stalling the frame: the level JSON is parsed on a **worker thread**, then its textures are preloaded on the main thread in phases (*Parsing → Preloading Assets → Ready → Complete*), each with a progress fraction and a status string you can drive a loading screen from. The finished level is applied either automatically or when you ask for it, so you control the exact frame the world swaps. |
| **Scene state snapshots** | Capture and restore the whole scene as data — the mechanism behind checkpoints, save-states and rollback's save/load callbacks. |
| **Game data files** | Scripts read the files a game ships with — JSON tables, texts, binary data — through the same virtual file system that loads assets ([Assets → 2.4](Assets-EN-DOC.md#24-the-virtual-file-system-icevfs)): loose files, the game's paks (encrypted ones too), the APK assets on Android and the page's file system on the Web. Reads run on the main thread, on the job system's worker pool or inside a Lua worker; listings merge disk and paks into one sorted list. Code is handed out from mod folders, the game's own code only when the project allows it and never from an encrypted pak; otherwise levels, classes, widgets and effects give their data without the code ([Lua API → Content](LuaAPI-EN-DOC.md#content--reading-the-games-own-files)). |
| **Replay system** | Two kinds of replay. The **state replay** samples tracked entities at a fixed rate of game time — transform, velocity, sprites, flipbooks, skeletons, animators, lights and FX components, and the entities created and destroyed meanwhile — together with loose particle effects, decals, tile edits, the main camera and named numbers and strings you record, storing only what changed. It records to a growing buffer you save to a compressed file, or to a **circular buffer** of the last N seconds that can be captured on demand — which is how killcams work. Playback runs on real time over the live scene with interpolation, looping, speed control and the recorded camera, recreates for display the entities that are gone, and returns the live world when it ends. The **video replay** keeps the last seconds of the picture the player sees, without the interface, in a ring of GPU frames that can be frozen into a clip, drawn and saved as PNG. |
| **Destruction** | Fractures sprites, flipbooks, skeletons and tiles into real physics debris — rectangles, triangles, shards or splinters — on impact, on damage or from script, and lets debris break into smaller debris for several generations; the fragment settings are in [Graphics → 13.7](Graphics-EN-DOC.md#137-joints-queries--destruction). The engine ages, fades and reaps debris in the `Update.Debris` stage and enforces the debris cap. |
| **Pixel picking** | Finds the entity drawn at a point by the pixels of its image ([Lua API → Picking by pixels](LuaAPI-EN-DOC.md#picking-by-pixels--sprites-flipbooks-and-skeletons-under-a-point)). It rebuilds the quads and meshes of sprites, flipbooks and skeletons the way the sprite shader places them — vertex effects included, with the time and camera of the last rendered frame — and reads the alpha of the texel under the point from a CPU copy of the image: an image file is decoded once, an atlas region is traced back to its file, and textures made in code use their own copy. The alpha copies are shared with destruction in one cache of up to 256 MB that is emptied when Play stops. Stencil masks written by sprites, flipbooks and skeletons are evaluated the way the draw passes write and test them — a masked entity is clipped by every such mask, whatever kind wrote it; masks written by tilemaps and particles are not taken into account. |
| **Navigation** | Nav grids are built from **view volumes** ([Assets → View](Assets-EN-DOC.md#414-view--post-process-volume-ice_view)): each volume owns its own grid with its own cell size, agent radius, diagonal flag and mode (top-view or side-view, the latter with jump/fall limits). Several grids can coexist; a path query picks the grid that contains the endpoints, runs A\* and can smooth the result. A level without volumes gets one grid from `Nav.RebuildGrid`, with cells as large as the level's tiles and every volume setting available as an option ([Lua API → Navigation](LuaAPI-EN-DOC.md#33-navigation--navigation-and-pathfinding)). Grids are built only from what stays in place; agents get around each other and around moving things with avoidance (RVO/ORCA) in the `Update.Avoidance` stage, and `Crowd` moves crowds without AI Brains the same way ([Lua API → Avoidance](LuaAPI-EN-DOC.md#avoidance-rvo--orca)). |
| **Behavior trees** | AI assets are ticked per entity in the `Update.BehaviorTree` stage, with blackboards, services and EQS queries; the node reference is in [Assets → AI](Assets-EN-DOC.md#416-ai--behavior-tree-ice_ai). The `Utility` node picks a child by score, and scripts score their own options with `UtilityAI` ([Lua API → Utility AI](LuaAPI-EN-DOC.md#utility-ai)). |
| **Command system & CVars** | Named commands and console variables — the engine's own plus those your scripts register from Lua — executed by the [developer console](Profiling-And-Building-EN-DOC.md#52-developer-console) or from script. |
| **Crash reporter** | Installed by every IceBoxEngine application; it records the active renderer, GPU and driver at startup so a crash report always names them. Reporting options are set per build in [Profiling & Building → Crash Reporter](Profiling-And-Building-EN-DOC.md#73-crash-reporter). Games add their own keys and breadcrumbs to the reports and write reports about errors they survive with [`CrashReport`](LuaAPI-EN-DOC.md#79-crashreport--crash-report-context-and-non-fatal-errors); those are sent only after the game allows it, and never from the editor. |
| **Rich text** | Text markup ([Lua API → RichText](LuaAPI-EN-DOC.md#83-richtext--text-markup)) is parsed once per distinct string and kept in a cache, and so is the layout of a string at a size, width and spacing: shaping, right-to-left runs and line breaks are worked out across the tags once, then reused every frame. Named icons and button glyphs are looked up again when the registry, the icon folder, the content or the active input device changes; the bold and italic files of a font are opened on first use. The typewriter of a widget advances only while its element is drawn, and text-to-speech reads the text without its tags. |
| **Game window** | Scripts set the title, position, state, always-on-top, minimum size and resizability of the window and can hold the pointer inside it. Positions count from the bottom-left corner of a monitor, like every engine coordinate. The starting values of a built game are in [Editor → Preferences → Engine](Editor-EN-DOC.md#101-engine), `Settings.Save` remembers where the player left the window, and during Play in the editor the functions act on the editor window, which gets everything back at Stop ([Lua API → System](LuaAPI-EN-DOC.md#77-system--operating-system-and-window)). |
| **Splash screen** | A game built with a splash screen ([Profiling & Building → Splash screen](Profiling-And-Building-EN-DOC.md#76-splash-screen)) shows it from its first frame while the engine starts, compiles shaders and loads the start level: one full-screen pass on the active renderer, inside the screen's safe area, encoded for HDR10 when that output is on. The image is decoded on a worker thread while the window and the renderer start. The first frames of the game then run under it, and once they come at a steady pace it dissolves in 0.4 s; player input is held back while it covers the game. On Android it is an overlay of the app's window driven by the engine, on the Web a layer of the game's page. Scripts hold it with `Splash.Hold()` and get `OnSplashFinished()` ([Lua API → Splash](LuaAPI-EN-DOC.md#84-splash--game-splash-screen)). A game without it starts exactly as before. |
| **System information & message boxes** | `System.GetInfo` reads the operating system, processor, memory, GPU, driver, renderer, device model and locale once, with fast system calls only. `System.ShowMessageBox` shows a native message box — an HTML dialog on the Web, the console's dialog on Xbox — and the game waits for the answer. |
| **Video playback** | An FFmpeg-based player (AVFoundation on iOS, the browser's `<video>` element on Web, Media Foundation on the Xbox consoles) that decodes video into a texture the game can draw and streams the audio track alongside it, keeping the picture in sync with the sound, with play/pause/resume/stop, a **skippable** flag, volume, looping of the whole video or of a chosen part, frame-accurate seeking, playback speed from 0.25× to 4× with or without pitch correction, progress and duration, and a completion event. Several videos play at once in named **channels**: the main channel is shown full screen, and every channel's texture (`video:<channel>`) can be put on sprites, `Draw` geometry, materials and decals, so a video can play on a TV in the world. The video asset's **Is Post Processed** and **Is Lit** settings decide whether the full-screen picture receives post-processing and scene lighting. |
| **Localization** | The editor UI and game text are separate: the editor reads `Config/Languages/*.json` ([Editor → 2.5](Editor-EN-DOC.md#25-language-fonts--rtl-layout)), while your game gets every `.ice_localization` table of `Content`, which the engine loads by itself when the game starts and at every Play in the editor, on every platform ([Assets → 4.18](Assets-EN-DOC.md#418-localization-ice_localization)); in the editor the tables hot-reload when they change on disk. |
| **Platform services** | Ads, in-app purchases, Play Games, saved games, analytics, notifications, consent, reviews, deep links, permissions, Bluetooth and Web3 are bridged per platform and exposed to script; see the [Lua API](LuaAPI-EN-DOC.md). |

---

## 9. Where everything is documented

| Topic | Document |
| ----- | -------- |
| Installing the engine, the launcher, the updater, creating projects | [Getting Started](Getting-Started-EN-DOC.md) |
| Every editor panel, menu, dialog, preference and shortcut; the Network Manager; Remote Preview | [Editor & Interface](Editor-EN-DOC.md) |
| Renderers, RHI, render graph, batching, lighting, 2D shadows, GI, post-processing, cameras, debug overlays, **physics fundamentals** | [Graphics, Rendering & Physics](Graphics-EN-DOC.md) |
| Asset types, sidecars, the Content Browser, every asset editor, importers, cooking | [Assets & Content Browser](Assets-EN-DOC.md) |
| Profilers, statistics, the developer console, building for seven platforms, installers, DLC, headless servers | [Profiling & Building Games](Profiling-And-Building-EN-DOC.md) |
| Native C++ plugins and Lua/content mods | [Plugins & Mods](Plugins-And-Mods-EN-DOC.md) |
| The complete gameplay scripting API | [Lua API](LuaAPI-EN-DOC.md) |
| Pixel worlds — falling sand, per-pixel light and destructible terrain | [Lua API → PixelWorld](LuaAPI-EN-DOC.md#78-pixelworld--cell-simulation-pixel-bodies-and-per-pixel-light), [Graphics → 6.6](Graphics-EN-DOC.md#66-per-pixel-light-of-pixel-worlds) and [13.9](Graphics-EN-DOC.md#139-pixel-worlds) |
| Editor automation and tooling | [Python API](PythonAPI-EN-DOC.md) |
| Runtime architecture, the frame loop, the job system, determinism, **multiplayer** (local and online), **advanced physics**, audio and input internals | **this document** |

---

## 10. FAQ & troubleshooting

**I registered two players but the screen isn't split.**
Check three things: more than one player is registered, the layout is not **None** (use
**Auto** if you want it chosen for you), and you are running a **standalone build** —
split-screen rendering is not compiled into the editor ([4.4](#44-what-runs-where)).

**Player 2's camera renders in the wrong place, or not at all.**
Each additional camera needs a **Player Index** matching a *registered* slot, and it must
not be the primary camera. Two cameras claiming the same slot are ignored after the first —
only one view per slot exists.

**A HUD element shows up in both players' views.**
A widget's **Player Index** of `-1` means "every view". Set it to the owning player's index.

**Clicking in player 2's half does nothing.**
Pointer routing is a standalone-build feature. Also remember the divider gap belongs to no
view: a click that lands exactly in the gap is discarded on purpose.

**Sounds near player 2 are inaudible.**
Multiple listeners only engage when split-screen is active. With a single player registered
the engine keeps one listener on the primary camera.

**Clients see other players stuttering.**
Raise the **Snapshot Rate** or leave the **Interpolation Delay** on its adaptive default,
which sizes itself from the measured snapshot spacing. A fixed delay that is smaller than
the real inter-snapshot gap always stutters.

**A client's own character feels laggy.**
Enable **Prediction** and make sure the entity's **Owner** is set to that **Player** in the
Replication component. Without ownership the client has nothing to predict
([5.7](#57-automatic-replication)).

**Clients get disconnected under load.**
That is the rate limiter. Reduce how often you send custom messages, or raise the packet and
byte budgets — repeated violations disconnect the peer by design
([5.11](#511-security-validation--moderation)).

**A client's movement is being rejected.**
Server validation refuses updates for entities the client does not own and movement faster
than **Max Entity Speed** allows per tick. Legitimate fast movement (dashes, teleports) needs
either a higher limit or a server-side move; alternatively switch the **Trust Model** to
**Co-op** for a friendly game.

**Players join but see an empty world.**
Entities only replicate when their **Replication** component has **Replicate** ticked. The
server sends the whole replicated world to every player who joins, so a genuinely empty world
means nothing is flagged.

**Bandwidth is fine locally but the server melts with many players.**
Turn on **Area Of Interest** and mark only genuinely global entities as **Always Relevant**.
Note that AoI replaces delta compression for that send ([5.5](#55-delta-compression--area-of-interest)).

**Web players cannot connect.**
Web builds are WebSocket clients only. The host must set a non-zero **WebSocket Port** to
start the bridge, and browsers on an HTTPS page require `wss://`
([5.12](#512-dedicated-servers--web-clients)).

**Rollback reports a desync.**
Something in the simulation is not deterministic. Run a **SyncTest** session, which rolls
back every frame and compares checksums locally, and audit for wall-clock reads, unseeded
randomness (use a [named random stream](#27-determinism--random-streams)), and iteration
over containers with unspecified order.

**A joint didn't get created.**
Read the Console — every skip is logged with the reason: the owner has no active body, the
named **part** does not exist or is not marked **Separate Body**, the target entity was not
found, or the target has no Rigidbody. A joint whose target simply does not exist *yet* is
retried when it appears ([3.6](#36-joints-at-runtime-targets--breaking)).

**My "Separate Body" colliders do nothing.**
The entity needs an **active Rigidbody**; without one the parts are not created and a
warning names the entity. Also check the collider's collision mode is not **NoCollision**.

**A trigger never fires.**
Check the collider's **Collision Enabled** mode: **PhysicsOnly** disables sensor events
entirely, and **NoCollision** never creates the shape. **QueryOnly** is the guaranteed
trigger setting ([3.2](#32-collision-modes-per-shape)).

**Collision-stay callbacks aren't firing.**
Stay events are only computed for entities whose script actually implements the callback —
if nothing wants them, the pass is skipped for performance. Implement the callback and they
appear.

**A moved object smears across the screen for a frame.**
It should not: teleports are detected and snapped ([3.8](#38-interpolation-teleports--threading)).
If you see smearing, the object is probably being moved a little every frame by something
other than the solver, which is indistinguishable from real motion.

**My ragdoll is stiff / floppy at the wrong time.**
The **ragdoll blend** scales joint motor torque by `(1 − blend)`. Blend 0 holds the animated
pose, blend 1 goes fully limp; anything between is an active ragdoll
([3.7](#37-ragdolls--bone-physics)).

**Hitboxes don't follow the animation.**
That is what **Bone Colliders** are for — kinematic bodies driven to the animated bone
transforms. They are separate from the ragdoll toggle and can be used without it.

**Changing collision groups at runtime did nothing.**
Group and matrix changes *are* applied live, on the next scene update. What is not live is
the **NoCollision** mode, because that shape was never created.

---

<sub>© IceBoxCrew Studio. All rights reserved. See [`LICENSE.txt`](../../LICENSE.txt) for full terms.</sub>
