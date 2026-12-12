# 🚀 IceBoxEngine — Profiling & Building Games

## Full documentation in English

### Actual for R-1.0.4 Version

> This document covers two production-critical workflows of **IceBoxEngine**:
>
> * **Profiling** — measuring and visualizing performance, both in the **editor**
>   (Statistics panel, Advanced Profiler, viewport debug draw) and at **runtime**
>   (on-screen debug, developer console, the in-game profiler and network-profiler
>   overlays, Tracy-instrumented builds).
> * **Building games** — packaging your project into a standalone, shippable
>   application for all **seven target platforms** (Windows, Linux, Android, Web, macOS,
>   iOS, Xbox), including asset **cooking**, content **packing** (IcePak), build
>   **manifests**, **installers**, **crash reporting** and **DLC** packaging.
>
> Scripting is out of scope; see [LuaAPI-EN-DOC.md](LuaAPI-EN-DOC.md) and
> [PythonAPI-EN-DOC.md](PythonAPI-EN-DOC.md). For the assets you build with, see
> [Assets & Content Browser](Assets-EN-DOC.md).

---

## 📑 Table of Contents

1. [Introduction](#1-introduction)

**Part I — Profiling**

2. [Profiling architecture](#2-profiling-architecture)
   - 2.1 [What the profiler measures](#21-what-the-profiler-measures)
   - 2.2 [Scopes, threads & render-pass timing](#22-scopes-threads--render-pass-timing)
   - 2.3 [Counters](#23-counters)
   - 2.4 [Script (Lua) profiling](#24-script-lua-profiling)
   - 2.5 [Hitch detection](#25-hitch-detection)
   - 2.6 [Frame budget](#26-frame-budget)
   - 2.7 [Tracy integration](#27-tracy-integration)
   - 2.8 [Temperature sensors](#28-temperature-sensors)
3. [The Statistics panel](#3-the-statistics-panel)
   - 3.1 [General](#31-general)
   - 3.2 [Texture Atlas](#32-texture-atlas)
   - 3.3 [Renderer](#33-renderer)
   - 3.4 [Debug visualization](#34-debug-visualization)
4. [The Advanced Profiler panel](#4-the-advanced-profiler-panel)
   - 4.1 [Recording traces](#41-recording-traces)
   - 4.2 [Overview tab](#42-overview-tab)
   - 4.3 [CPU tab](#43-cpu-tab)
   - 4.4 [Memory tab](#44-memory-tab)
   - 4.5 [GPU tab](#45-gpu-tab)
   - 4.6 [Engine tab](#46-engine-tab)
   - 4.7 [Render Passes tab](#47-render-passes-tab)
   - 4.8 [Trace History tab — timeline, frame diff, trace compare](#48-trace-history-tab--timeline-frame-diff-trace-compare)
   - 4.9 [Where traces live & Chrome-trace export](#49-where-traces-live--chrome-trace-export)
   - 4.10 [Scripts tab — per-script Lua profiling](#410-scripts-tab--per-script-lua-profiling)
   - 4.11 [Counters tab](#411-counters-tab)
   - 4.12 [Hitches tab](#412-hitches-tab)
   - 4.13 [Lua Functions tab — sampling function profiler](#413-lua-functions-tab--sampling-function-profiler)
5. [Runtime profiling & debugging](#5-runtime-profiling--debugging)
   - 5.1 [On-screen debug (DebugScreen)](#51-on-screen-debug-debugscreen)
   - 5.2 [Developer Console](#52-developer-console)
   - 5.3 [The runtime profiler overlay](#53-the-runtime-profiler-overlay)
   - 5.4 [The network profiler](#54-the-network-profiler)
   - 5.5 [Driving the profiler from Lua](#55-driving-the-profiler-from-lua)
   - 5.6 [Profiling a shipped build](#56-profiling-a-shipped-build)
   - 5.7 [The console & overlay font](#57-the-console--overlay-font)

**Part II — Building games**

6. [The build pipeline at a glance](#6-the-build-pipeline-at-a-glance)
7. [The Build Game dialog](#7-the-build-game-dialog)
   - 7.1 [Common settings](#71-common-settings)
   - 7.2 [Configuration: Debug vs Release](#72-configuration-debug-vs-release)
   - 7.3 [Crash Reporter](#73-crash-reporter)
   - 7.4 [Verbose start-up diagnostics](#74-verbose-start-up-diagnostics)
   - 7.5 [Where a shipped game keeps its player data](#75-where-a-shipped-game-keeps-its-player-data)
   - 7.6 [Splash screen](#76-splash-screen)
   - 7.7 [Game icon](#77-game-icon)
8. [Per-platform settings](#8-per-platform-settings)
   - 8.1 [Windows](#81-windows)
   - 8.2 [Linux](#82-linux)
   - 8.3 [Android](#83-android)
   - 8.4 [Web](#84-web)
   - 8.5 [macOS](#85-macos)
   - 8.6 [iOS](#86-ios)
   - 8.7 [Xbox (Microsoft GDK)](#87-xbox-microsoft-gdk)
   - 8.8 [Building on Android itself](#88-building-on-android-itself)
9. [Asset cooking](#9-asset-cooking)
10. [Distribution: manifest, packing & installers](#10-distribution-manifest-packing--installers)
    - 10.1 [Build manifest](#101-build-manifest)
    - 10.2 [Packing content (IcePak)](#102-packing-content-icepak)
    - 10.3 [Installers](#103-installers)
    - 10.4 [Uninstalling: what happens to player data](#104-uninstalling-what-happens-to-player-data)
11. [What happens when you click Build](#11-what-happens-when-you-click-build)
12. [Build scripts reference](#12-build-scripts-reference)
13. [Build output locations](#13-build-output-locations)
14. [Toolchain prerequisites](#14-toolchain-prerequisites)
   - 14.1 [Common tools: CMake, Ninja and vcpkg](#141-common-tools-cmake-ninja-and-vcpkg)
   - 14.2 [Windows host](#142-windows-host)
   - 14.3 [Linux host (and WSL2)](#143-linux-host-and-wsl2)
   - 14.4 [macOS host (macOS and iOS games)](#144-macos-host-macos-and-ios-games)
   - 14.5 [Android SDK, NDK and JDK](#145-android-sdk-ndk-and-jdk)
   - 14.6 [Emscripten (Web)](#146-emscripten-web)

**Part III — DLC**

15. [DLC packaging](#15-dlc-packaging)
    - 15.1 [The DLC list](#151-the-dlc-list)
    - 15.2 [Output and packaging](#152-output-and-packaging)
    - 15.3 [DLC content and the base game](#153-dlc-content-and-the-base-game)
    - 15.4 [At runtime](#154-at-runtime)
    - 15.5 [Testing in the editor](#155-testing-in-the-editor)

**Reference**

16. [Quick reference tables](#16-quick-reference-tables)
17. [FAQ & troubleshooting](#17-faq--troubleshooting)

**Appendix**

- [Headless (dedicated server)](#headless-dedicated-server)
- [Rendezvous server](#rendezvous-server)

---

## 1. Introduction

Two things stand between a working project and a polished, shippable game: knowing
*where the frame time goes* and being able to *package the project for every platform
you target*. IceBoxEngine provides first-class tooling for both, built into the editor and
the engine itself.

* **Profiling** runs in the same engine you ship — the profiler lives in the engine
  core, not the editor — so editor measurements reflect real engine behavior, and the
  same instrumentation feeds the external **Tracy** profiler in instrumented builds.
* **Building** is driven by a single **Build Game** dialog that writes a per-project
  configuration and invokes platform build scripts under
  `Tools/BuildSystem/BuildGame/`. The same flow handles cooking, packing, manifests and
  installers.

---

# Part I — Profiling

## 2. Profiling architecture

At the heart of profiling is the **engine profiler**. It runs in
both the editor and runtime, collects per-frame metrics, manages **scopes** and
**traces**, and is the data source for the editor's profiling panels.

### 2.1 What the profiler measures

Every frame the profiler can collect:

| Category | Metrics |
| -------- | ------- |
| **Frame** | Frame time (ms), FPS, GPU frame time (ms). |
| **CPU** | Process CPU usage (%, exponentially smoothed, sampled four times a second), physical core count, logical processor count, frequency (GHz). |
| **Memory** | RAM current / peak / total (MB, current and peak sampled four times a second), VRAM tracked / peak / total (MB, via the VRAM tracker), GPU allocation count. |
| **Thermals** | CPU & GPU temperature (°C), when a source is available, with the source name; on Android, iOS and macOS also the system thermal status, and on Android the thermal load (see [2.8](#28-temperature-sensors)). |
| **Scene counts** | Entities, sprites, draw calls, quads, physics bodies, active scripts, flipbooks, decals, audio, FX, lights, spot lights, cameras, widgets, tilemaps, animators, skeletons, colliders, AI agents, destructibles, joints. |
| **Counters** | An open-ended, grouped set of named values published every frame by the engine and by your own code — physics (Box2D bodies/shapes/contacts/joints/islands/tree height, step, collide, solve, worker count), per-component-type entity counts, per-type instance counts, renderer (draw calls, quads, vertices, indices, pass CPU/GPU, pass count), FX (particles, emitters), decals (active, budget, pool slots), audio (playing voices, listeners, mixer voices, streams, limiter reduction in dB), assets (atlas pages, packed textures, atlas occupancy, textures, shaders, VRAM, GPU allocations), shadows (active, casters, edges, shadow lights, map resolution), memory, network (ping, players, in/out KB/s and packets/s, totals) and Lua. See [2.3](#23-counters). |
| **Scripts** | Per-script, per-callback Lua timings, call counts, allocated memory, live instance counts and error counts; heap size, peak, allocation rate and per-frame allocations of both Lua VMs; sampled per-function Lua costs. See [2.4](#24-script-lua-profiling). |
| **Hitches** | Automatically captured stall frames with their full scope tree and, while Lua sampling is on, the Lua functions that ran. See [2.5](#25-hitch-detection). |

These feed both the [Statistics panel](#3-the-statistics-panel) and the
[Advanced Profiler](#4-the-advanced-profiler-panel), and every one of them is stored per
frame inside a recorded [trace](#41-recording-traces).

### 2.2 Scopes, threads & render-pass timing

Fine-grained CPU timing comes from **scopes** — named, timed blocks that nest by call
depth. The engine's own code is instrumented with them throughout (listed below), and your
Lua scripts add their own with `ProfileBegin` / `ProfileEnd` / `ProfileScope`
([5.5](#55-driving-the-profiler-from-lua)).

Scopes accumulate per-frame call counts, **inclusive** durations and **self** (exclusive)
time — inclusive minus the time spent in nested scopes, which is what tells you whether a
scope is slow *itself* or slow because of what it calls. They also produce a hierarchical
**event list** used to draw the CPU **flame timeline**.

Scope state is **per thread**: every thread that opens a scope gets its own stack, event
buffer and accumulators, so jobs running on worker threads are measured correctly and
never corrupt the main thread's tree. Each recorded event carries the thread it came from,
and both the live and the offline flame graph draw one **lane per thread** — *Main Thread*
for the main thread, *Thread N* for the others. Up to 64 threads are tracked individually;
anything beyond that shares an *Other Threads* lane.

Scopes are recorded every frame, not only while a trace is running — that is what makes
the live flame graph and automatic [hitch capture](#25-hitch-detection) possible. Per
thread and per frame, at most 8192 events and 256 nesting levels are recorded, so a
runaway loop cannot exhaust memory.

The engine is instrumented throughout: update, scene runtime, physics (step, shape sync,
collision-group refresh), scripts (systems, platform events, plugins, level, mods, entity
update/late-update/fixed-update), AI, animation (flipbooks, skeletons, animators), cinema,
video, audio, destruction, widgets (update, layout, animations, flipbooks, per-widget
script), rendering (sprites, tilemaps, flipbooks, skeletons, lighting, fog of war, FX,
post-process graph, widgets, editor UI, present), input, prewarm and texture streaming.

GPU work is timed per **render pass**: every pass is bracketed with triple-buffered GPU
timer queries that report **CPU and GPU** time per pass (e.g. shadows, lighting, post-process, UI). Passes
**nest** by call depth (indented in the panel): a parent's time is *inclusive* of its
children, and the **Total** row sums only top-level passes so nothing is double-counted.
Up to **64 passes per frame** are recorded, and results are read back **two frames** later
so the GPU is never stalled — which is why pass GPU times lag the CPU numbers slightly.
Pass capture can be switched off entirely from the [Render Passes tab](#47-render-passes-tab).

### 2.3 Counters

Beyond the fixed scene counts, the profiler carries an open-ended **counter registry**.
A counter has a **group** (`"Physics"`, `"Renderer"`, `"Components"`, `"Lua"`, …), a
**name**, a **value**, an optional **unit** (count, ms, B/KB/MB, %, /s) and an optional
**budget**. The engine's systems publish their own every frame, and your game publishes
one from Lua with a single call:

```lua
ProfilerSetCounter("Gameplay", "Alive Enemies", #enemies)
ProfilerSetCounter("Gameplay", "AI Think", thinkMs, "ms", 8.0)   -- unit + budget
```

`ProfilerSetCounter(group, name, value[, unit[, budget]])` takes `"ms"`, `"b"`, `"kb"`,
`"mb"`, `"%"` or `"/s"` as the unit (omit it for a plain count); see
[5.5](#55-driving-the-profiler-from-lua).

Counters need no registration, no header change and no UI work: they appear automatically
in the [Counters tab](#411-counters-tab) grouped by system, are colored against their
budget, are written into every frame of a recorded trace, are exported to the Chrome trace
as counter tracks, and become Tracy plots in instrumented builds. This is the mechanism to
use for any subsystem the engine does not know about yet — a custom material system, a
skeleton solver, a streaming manager, gameplay economy numbers — so a project gets full
profiler coverage of its own systems without touching the profiler.

Counters that stopped being updated are marked **stale** (greyed out) rather than silently
showing an old value.

**Audio counters.** The `Audio` group is the first place to look when sound misbehaves:

| Counter | Meaning |
| ------- | ------- |
| **Playing Voices** | Audio component instances that are currently playing. |
| **Listeners** | Active listeners out of the listener slots the audio engine provides (split-screen uses one per player). |
| **Mixer Voices** | Every voice the mixer is rendering right now — component sounds, sounds played from script, music, and sounds still fading out. |
| **Delayed Voices** | Plays that wait for their `delay` before they start. |
| **Streams** | Voices that stream on the background thread instead of being held in memory ([Engine → 6](Engine-EN-DOC.md#6-the-audio-engine)). |
| **Stolen Voices** | How many voices were stopped since start to make room for more important ones (the Max Instances steal mode or the project voice limit); in the editor the count restarts with every Play session. A fast-growing value means too many sounds compete — raise the limit or lower Priority on unimportant sounds. |
| **Rejected Voices** | How many plays did not start since start because of a limit (steal mode *Ignore New Play*, or a new sound less important than everything playing); counted per Play session in the editor, like Stolen Voices. |
| **Limiter Reduction (dB)** | How hard the output limiter pulled the mix down in the last audio block. Values that regularly exceed the 6 dB budget mean the mix itself is too loud — lower group or sound volumes rather than leaning on the limiter. |

**Network counters.** The `Network` group mirrors the [network profiler](#54-the-network-profiler) in the
editor and in Debug builds:

| Counter | Meaning |
| ------- | ------- |
| **Ping** | Round-trip time to the host on a client, the average round-trip time to the connected clients on a server (120 ms budget). |
| **Players** | Players in the session, the host included. |
| **Out Rate** / **In Rate** | Smoothed payload bandwidth in KB/s — what your messages weigh before packet compression. |
| **Packets Out** / **Packets In** | Smoothed messages per second. |
| **Total Sent** / **Total Received** | Payload bytes since start or the last profiler reset. |
| **Wire Out Rate** / **Wire In Rate** | Smoothed KB/s that ENet actually put on / took off the UDP socket — after packet compression, with protocol headers, acknowledgements and pings. Native builds only. |

### 2.4 Script (Lua) profiling

Every Lua entry point the engine calls is measured individually by the **script
profiler**, keyed by *script* × *callback*:

| Callback group | Covered entry points |
| -------------- | -------------------- |
| `OnUpdate` / `OnLateUpdate` / `OnFixedUpdate` | Per entity, every frame / fixed step. |
| `Collision` / `Sensor` | `OnCollisionEnter` / `Exit` / `Stay`, `OnSensorEnter` / `Exit` / `Stay`. |
| `OnHit`, `OnJointBreak`, `OnFracture` | Physics impact, joint-break and fracture callbacks. |
| `Lifecycle` | `CallEntityLifecycle` and broadcast lifecycle events. |
| `OnDestroy` | Entity teardown. |
| `BehaviorTree` | Lua nodes evaluated by AI behavior trees. |
| `Level` | `OnLevelUpdate`, `OnLevelLateUpdate`, `OnLevelFixedUpdate`, level lifecycle events. |
| `Mod` | Mod-script callbacks. |
| Widget scripts | A widget's `OnUpdate`, keyed by widget asset path. |

For each pair the profiler keeps **total**, **average**, **max** and **last-frame**
milliseconds, **call count**, **live instance count**, **error count** (a callback that
raised a Lua error is counted, so a spammy error is visible as cost *and* as a fault) and
the **memory the callback allocated** — kilobytes and number of allocations in the last
frame, and kilobytes since the start or the last reset. A callback that triggers another
measured callback includes the inner one's allocations, just as it includes its time.

The engine counts every allocation of both Lua VMs in its own allocator, so these numbers
are what the scripts really allocate, including memory that the collector frees again in
the same frame. On top of that the profiler reads both **Lua heaps** every frame (size and
peak), which is how you catch script memory churn before it turns into GC spikes.

**Lua counters.** The `Lua` group of the [Counters tab](#411-counters-tab):

| Counter | Meaning |
| ------- | ------- |
| **Script Time** | Lua time spent in engine-invoked callbacks during the frame (budget: 30 % of the frame). |
| **Calls** | Measured Lua callback invocations during the frame. |
| **Memory** / **Peak Memory** | Heap of the game Lua VM (entity, level and mod scripts) and its highest value. |
| **Alloc Rate** | Memory the game VM allocates per second, in KB/s, smoothed over about ten frames. Every allocation counts, also memory freed again in the same frame. Budget: 64 KB per frame at the target frame rate (3840 KB/s at 60 FPS). |
| **Frame Alloc** / **Frame Allocs** | Kilobytes and number of allocations of the game VM in the last frame (budget 64 KB). |
| **UI Memory** / **UI Peak Memory** | Heap of the UI Lua VM (widget scripts) and its highest value. |
| **UI Alloc Rate** / **UI Frame Alloc** / **UI Frame Allocs** | The same allocation numbers for the UI VM — the ones to watch for a game that runs its logic in widget scripts. |
| **GC Step** | Time the engine itself spent in the Lua garbage collector of both VMs in the frame (budget 1 ms): full collections on level load, `Settings.CollectLuaGarbage()` or **Collect Now**, plus idle-frame GC slices. Idle-frame GC runs after the frame's script work and is shown in the next frame. The small incremental steps that Lua makes on its own while scripts allocate are part of **Script Time** — Lua does not report their duration, so a low **GC Step** does not mean that the collector is cheap: watch **Alloc Rate** for that. |
| **Errors** | Lua errors raised by callbacks since start or the last profiler reset. |
| **Tracked Scripts** | Scripts the script profiler currently knows. |

The collector itself is configured in **Edit → Preferences → Optimization → Lua Garbage
Collector** ([Editor → 10.6](Editor-EN-DOC.md#106-optimization)).

The whole thing is a toggle: turn it off in the [Scripts tab](#410-scripts-tab--per-script-lua-profiling)
or with `SetScriptProfilerEnabled(false)` and the measurement cost disappears entirely.

**Per-function sampling.** The script profiler tells you which callback is expensive; the
**function profiler** tells you which Lua functions and lines inside it run the most. Every
*N* Lua VM instructions (10 000 by default) it takes a sample of the running Lua call stack,
in both VMs and in coroutines. It is off by default and slows Lua down while it runs — see
the [Lua Functions tab](#413-lua-functions-tab--sampling-function-profiler) and
[5.5](#55-driving-the-profiler-from-lua).

### 2.5 Hitch detection

The profiler watches frame time against a rolling average and, when a frame both exceeds
a **threshold** (50 ms by default) and takes more than twice the running average, it
**captures that frame** — the complete scope tree, the render-pass list, the GPU time and
the heaviest scope — into a hitch list (the 32 most recent). While the
[function profiler](#413-lua-functions-tab--sampling-function-profiler) is on, the capture
also keeps the Lua functions sampled in that frame, so a stall caused by a long Lua call
shows which function it was. Because scopes are always recorded, this works without a
trace running, in the editor and in an instrumented build.
Inspect them in the [Hitches tab](#412-hitches-tab); configure from Lua with
`SetProfilerHitchDetection` / `SetProfilerHitchThreshold`.

### 2.6 Frame budget

The profiler knows the project's **target frame rate** (the FPS limit set in the editor's
Preferences, or by `Settings.SetFPSLimit()` at runtime) and derives a **frame budget** in
milliseconds from it. Every color threshold in the panel — frame time, GPU time, scopes,
render passes, script time — is scaled against that budget instead of a hard-coded 60 FPS
assumption, so a 30 FPS console target or a 144 FPS PC target is judged on its own terms.
Counter budgets are independent and are set per counter.

### 2.7 Tracy integration

The engine integrates the **Tracy** frame profiler. When built with Tracy enabled, the
same scope and render-pass macros emit Tracy zones, so you can attach the external
**Tracy** application for nanosecond-level, multi-frame, multi-thread analysis. Mutexes
inside the profiler are Tracy-aware too, so lock contention shows up in the same capture.

Tracy is compiled in for:

* **Editor** builds (always), and
* **Debug** game builds.

Release game builds ship with Tracy **off** for zero overhead. Tracy is also **unavailable
on Web, Android and iOS** regardless of configuration; use it on Windows, Linux or macOS.
An instrumented build collects nothing until the Tracy application actually connects, so
leaving it compiled in costs you nothing while nothing is attached.

### 2.8 Temperature sensors

CPU/GPU temperatures come from a background sampler that polls roughly every **1.5
seconds** on its own low-priority thread, so reading them costs nothing on the frame
thread. Sources are tried in priority order and the first one that answers wins. A source
that stops answering is dropped, and one that appears later — for example a monitoring
tool you start while the editor is open — is picked up within seconds, without a restart.
The panel always shows *which* source answered and, when the source has named sensors,
which sensor: `LibreHardwareMonitor: CPU Package`, `hwmon: k10temp Tctl`,
`thermal_zone: cpu-1-2-usr`. When several sensors qualify — the cores of a CPU, the
zones of a phone SoC — the hottest one is reported.

GPU temperature is read for the GPU the editor actually renders on, detected from the
active graphics backend. A laptop that renders on its integrated GPU therefore never
wakes its sleeping dedicated GPU just to read a temperature. With a software renderer
there is no GPU temperature.

| Platform | CPU sources (in priority order) | GPU sources (in priority order) |
| -------- | ------------------------------- | ------------------------------- |
| **Windows** | `LibreHardwareMonitor` (WMI up to 0.9.4, built-in web server from 0.9.5) → `OpenHardwareMonitor` → `Core Temp` → `MSI Afterburner` → `ACPI` thermal zones | `NVML` → `NVAPI` → `D3DKMT` (the WDDM driver — the value Task Manager shows) → `LibreHardwareMonitor` → `OpenHardwareMonitor` → `MSI Afterburner` → `ACPI` |
| **Linux** | `hwmon` (`coretemp` package, `k10temp` / `zenpower` Tdie or Tctl…) → `thermal_zone` (`x86_pkg_temp`, `cpu-thermal`, SoC zones, then `acpitz`) | `NVML` → `hwmon` (`amdgpu` edge, `radeon`, `nouveau`, `xe`) → `thermal_zone` (GPU zones of ARM boards) |
| **macOS** | `SMC` (Intel: CPU die and core keys; Apple silicon: performance and efficiency core keys) → `IOHID` (Apple silicon) | `SMC` (Intel: the keys of the GPU in use, discrete or integrated; Apple silicon: GPU keys) → `IOHID` (Apple silicon) |
| **Android** | `thermal_zone` (CPU core and cluster zones of the SoC) | `kgsl` (Adreno) → `thermal_zone` (`gpu*`, `G3D`, `mali` zones) |

**Windows.** Windows gives programs no driver-free way to read the temperature of most
CPUs — every hardware monitor reads it through its own kernel driver. Out of the box the
CPU row therefore shows *N/A* unless the machine exposes ACPI thermal zones (common on
laptops and Windows on Arm devices; on desktops such a zone is often a motherboard value
rather than the CPU die). Start any of these tools and the temperature appears within
seconds:

* **LibreHardwareMonitor**, run as administrator. Up to 0.9.4 it is read over WMI with
  nothing to configure. Version 0.9.5 removed WMI, so there enable
  *Options → Remote Web Server → Run* (default port 8085, ports 8085–8088 are probed,
  leave authentication off); the engine then reads `http://127.0.0.1:<port>/data.json`.
* **Open Hardware Monitor**, **Core Temp** and **MSI Afterburner** are read while they
  run, with nothing to configure.

GPU temperature needs none of that on NVIDIA (NVML / NVAPI) and on AMD and Intel Arc
dedicated GPUs (the Windows driver). Integrated GPUs usually report no temperature.

**Linux.** Works without root once the CPU's hwmon driver is loaded — `coretemp` for
Intel, `k10temp` for AMD (`sensors-detect` from lm-sensors sets this up). GPU temperature
comes from the driver's hwmon (`amdgpu`, `radeon`, `nouveau`, `xe`) or from NVML with the
proprietary NVIDIA driver.

**macOS.** Read without administrator rights from the SMC on Intel Macs, and from the SMC
and the IOHID thermal sensors on Apple silicon.

**Android.** Read from the kernel's thermal zones (`/sys/class/thermal`) and, on Adreno
GPUs, from `kgsl`. Many recent devices block apps from these files with their SELinux
policy; on such a device no app can read CPU or GPU temperature without root.

**iOS.** iOS gives apps no access to the CPU and GPU temperature sensors, so both
temperatures stay unavailable in a game running on iOS; the thermal status below is
read there instead.

**Thermal status (Android, iOS and macOS).** Independently of the temperatures, the same
sampler asks the system how hard it is throttling the device to keep it cool — the
signal the system itself uses to protect the hardware. On Android it comes from the
Android thermal service and is available on every device whatever its SELinux policy;
on iOS and macOS it comes from the system thermal state, which needs no sensor access
either:

| Value | Meaning | Needs |
| ----- | ------- | ----- |
| **Thermal Status** | *None* → *Light* → *Moderate* → *Severe* → *Critical* → *Emergency* → *Shutdown*. Light and Moderate barely affect performance; from Severe on, the CPU and GPU are slowed down noticeably. iOS and macOS report four states, placed on the same scale: *Nominal* → None, *Fair* → Light, *Serious* → Severe, *Critical* → Critical. | Android 11 (API 30); always available on iOS and macOS |
| **Thermal Load** | Android's *thermal headroom*: how much of the thermal budget is in use. `1.00` means the device is throttled at the Severe level; higher values mean heavier throttling. | Android 12 (API 31); some devices do not report it. iOS and macOS have no such value |

Watch both while a frame-rate drop happens: a rising Thermal Load and a status of Severe
or worse mean the drop comes from overheating rather than from your content. Both are
also written into recorded traces. In the editor, the Advanced Profiler shows the Thermal
Status on Android and macOS and the Thermal Load on Android.

Your game can read the same two values from Lua and lower its own quality before the
device starts throttling — see
[Lua API → Thermal status](LuaAPI-EN-DOC.md#thermal-status-device-throttling).

Whenever a temperature is unavailable, hover its *N/A* in the panel for the explanation
for your platform. At startup the engine also logs one line per sensor naming the source
it uses, or why there is none.

---

## 3. The Statistics panel

**`Window → Stats`** opens the panel titled **Statistics** — a lightweight,
always-available readout of the current scene and renderer, organized into collapsible
sections.

### 3.1 General

* **FPS** (color-coded: green ≥ 60, yellow ≥ 30, red below) and **Frame Time** (ms),
  with a rolling **frame-time graph**.
* **Total Entities**, plus a live per-type breakdown: sprites, flipbooks, decals, audio,
  FX, lights, spot lights, cameras, widgets, tilemaps, animators, skeletons, rigidbodies,
  colliders, sprite collisions, scripts, AI, destructibles, joints, plugin components.
* For the **selected entity**: its tag and **UUID**.

> The breakdown counts *instances*, not entities: one entity with four sprite instances
> contributes four sprites. That is why the per-type numbers can exceed **Total Entities**.

### 3.2 Texture Atlas

* Atlas **pages**, page **size**, the effective **max sprite** size (never more than a page can
  hold), and **packed** texture count.
* **Pending decodes** — images still being decoded for the atlas on worker threads.
* **Atlas VRAM** used by all pages, and **dead space**: the share of page area still held by
  images removed after an asset refresh (`Atlas.Rebuild()` reclaims it).
* **Standalone textures** (not atlased).
* Per-page **occupancy** bars (color-coded: green < 50 %, yellow < 85 %, orange above)
  with the page's **filtering** and the **region count** packed into each page, so you can
  spot atlas pressure.
* **View Pages** draws every page as a thumbnail with the outline of each packed image;
  hover an image to see its path, size and position on the page.

### 3.3 Renderer

* **Draw calls**, **quad count**, derived **vertex/index** counts.
* **Active particles** and **active emitters**.
* **Active decals** — live runtime decals against the decal budget.
* **Active audio** voices currently playing.
* **Physics step (ms)** and, when a physics world exists, full **Box2D** counters
  (bodies, shapes, contacts, joints, islands, tree height), the number of physics
  **worker threads**, and the physics profile (step / collide / solve ms).
* **Lua script GC** size (KB) with a graph and an allocation-rate readout (KB/s,
  color-coded: green under 10 KB/s, yellow under 50, orange above) — invaluable for
  spotting script memory churn.
* **Shadow** stats: an **ON/OFF** state line (shadows count as on only when the shadow
  system is initialized, lighting is in *Lit* mode, shadows are enabled and at least one
  light casts them), shadow casters, edges, shadow-casting lights, directional shadow
  state, shadow map resolution, and — when **Show Shadow Maps** is ticked — a per-light
  **shadow map preview** strip (the directional slot is highlighted).

### 3.4 Debug visualization

The **Debug Visualization** section toggles in-viewport debug drawing (these are visualization aids,
not part of the game). The same flags are readable and writable from Lua by name — see
[5.5](#55-driving-the-profiler-from-lua):

* **Basic:** colliders, nav grid, entity markers, light radius, audio range, camera
  frustum, joints, physics contacts, sleeping bodies (with the sleeping areas of FX fluids),
  velocity vectors, tilemap grid, FX bounds, widget bounds, Z-depth color, wireframe mode,
  freeze culling.
* **Advanced:** shadow maps, shadow edges, light heatmap, nav-grid heatmap, AI state
  overlay, AI perception, AI paths, AI avoidance.

---

## 4. The Advanced Profiler panel

**`Tools → Profiler (Tracy)`** opens the panel titled **Profiler** (the "Advanced
Profiler"). This is the deep performance tool: tabbed views, recording, history, and
exports. Its **View** menu offers **Show Graphs**, **Show Engine Stats**,
**Live Flame Graph**, and the refresh controls **Pause Updates**, **Auto Refresh** and
**Step** described below.

Tabs: **Overview · CPU · Memory · GPU · Scripts · Lua Functions · Counters · Engine ·
Render Passes · Hitches · Trace History.** The **Engine** tab is only present while *Show Engine Stats* is
enabled. **Live Flame Graph** shows the current frame's scope tree in the CPU tab.

The trace controls sit above the tabs and stay visible on every tab. Next to the
recording state they show the active **frame budget** (target FPS and the derived
milliseconds), the live trace's frame count and memory use, and two export buttons:

* **Snapshot** — writes the last frame (all threads' scopes, render passes and counters)
  as a Chrome Trace file.
* **Export Chrome Trace** — writes the most recent recorded trace as a Chrome Trace file.
  (Per-trace export buttons live in the [Trace History tab](#48-trace-history-tab--timeline-frame-diff-trace-compare).)

**Refresh row.** Directly under the trace controls, a **Refresh:** row governs how often
the panel samples the engine. Everything the panel shows — every number, graph, flame
graph, thread/scope/counter/script/render-pass table and the hitch list — is rendered from
one snapshot captured at a single frame, so the whole panel is always internally
consistent.

* **Auto** (on by default) — capture a new snapshot every frame.
* **Every N frames** — with *Auto* off, type how many rendered frames to wait between
  snapshots (1 to 10000). Higher values slow the panel down so the values stop flickering
  and stay readable; the status text next to the controls shows the resulting rate
  (`~N updates/sec`). The rolling graphs receive one sample per snapshot, so a large
  interval also stretches the window of history they cover.
* **Pause** — freeze the whole panel on the last captured snapshot. The window title gains
  a `[Paused]` marker and the row shows how long ago the frozen data was captured. Pause
  overrides *Auto*.
* **Step** — capture exactly one more snapshot without resuming automatic refresh; enabled
  whenever the refresh is not continuous (i.e. while paused or on an interval).

Refresh settings only affect what the panel *displays*. The engine, the scope collectors,
hitch detection and trace recording all keep running at full speed, so a trace recorded
while the panel is paused is complete. The trace controls themselves (recording state,
live frame count, frame budget) stay live too, and **Snapshot** / **Export Chrome Trace**
always export the engine's real last frame and recorded traces — never the frozen view.
Clearing hitches or resetting the script profiler forces one snapshot so a frozen table
reflects the action.

**Everything you set in this panel is remembered.** The **View** menu toggles, the refresh
mode and its interval, *Group by script* on the Scripts tab, *Bar chart* on the Render
Passes tab, *Instructions per sample* on the Lua Functions tab, and the *Script profiling* /
*Render pass profiling* / *Hitch detection* switches together with the hitch threshold are
written to `Config/Editor.json` under `ProfilerSettings` when the editor closes, and
restored on the next start. Transient state — filters, zoom levels, the selected
trace/frame/hitch and the typed trace name — is not persisted. Lua function sampling is not
remembered either: it slows Lua down, so it is always off when the editor starts.

### 4.1 Recording traces

A **trace** is a captured run of many frames you can analyze offline.

* Enter a **trace name** and click **Start Trace**; a red **[REC]** indicator and a live
  frame count appear. Click **Stop Trace** to finish. Leave the name empty and the trace
  is called `Trace_YYYYMMDD_HHMMSS`; characters illegal in filenames are replaced with
  `_`, and a numeric suffix is appended if that name is already taken.
* On stop the trace is summarized (average/min/max frame time, **P95/P99** percentiles,
  average FPS/CPU/GPU, average & peak RAM, average VRAM, per-scope statistics including
  self time, per-script statistics, the thread table, the counter key table, spike
  frames), **written to disk automatically**, and kept in the **Trace History** (the 20
  most recent).
* Every frame of a trace stores the full scope event list (with the thread each scope ran
  on), the render-pass list, every counter value and all scene counters — that is what
  makes the offline timeline and frame diff possible.
* Recording is bounded by a **memory budget** (512 MB by default). When a long trace
  reaches it, recording stops, the trace stays valid and complete up to that point, and
  both the log and the Trace History mark it as truncated — a long session can never take
  the editor down with it.
* Traces can also be started and stopped from gameplay code; see
  [5.5](#55-driving-the-profiler-from-lua).

### 4.2 Overview tab

A live dashboard: an overall **Performance** rating (Excellent ≥ 60 FPS / Good 30–60 /
Poor < 30) plus **FPS**, **Frame Time**, **CPU Usage**, **GPU Frame Time**,
**RAM Usage** (current / total, with peak), **VRAM Usage** (tracked / total, with peak),
**CPU/GPU Temperature** with their sensor sources (hover an *N/A* temperature to see why
it is unavailable on your platform), the **Thermal Status** on Android and macOS and the
**Thermal Load** on Android ([2.8](#28-temperature-sensors)), and headline render counts
(draw calls, quads, entities). Every value is color-coded against a budget.

With **Show Graphs** on it also draws the rolling frame-time graph (overlaid with the
current FPS/ms) and, when GPU timing is available, a GPU-time graph.

Below the graphs the Overview repeats the two things you usually want at a glance:

* **CPU Scope Breakdown** — the **8 hottest scopes** of the last frame as colored bars
  with time and call count.
* **Render Passes** — the last frame's passes as stacked CPU (blue) / GPU (orange) bars,
  with the CPU and GPU totals in the header.

### 4.3 CPU tab

* **Cores** — physical / logical processor count and, when readable, clock frequency in
  GHz.
* **CPU Usage** (%) and **CPU Temperature** with its source name; on Android and macOS
  also the **Thermal Status**, and on Android the **Thermal Load**.
* With **Show Graphs**: a CPU-usage graph (0–100 %) and, when a sensor is available, a
  CPU-temperature graph; on Android also a thermal-load graph.
* **Live Flame Graph** — the last frame's scope tree, live, with one lane per thread, a
  millisecond ruler, a green marker at the frame budget, a zoom slider and a scope filter.
  Hovering a block shows its time, share of the frame, depth and thread. This is the same
  widget the trace timeline uses, so you get flame-graph analysis without recording
  anything.
* **Threads** — every thread that produced scopes last frame, with its scope count and
  busy milliseconds.
* **CPU Scope Breakdown** — a table of the last frame's scopes with **time**, **self
  time** and **call count**, color-coded against the frame budget.

The offline analysis — trace timeline, scope statistics across many frames, spikes and
frame diff — lives in the
[Trace History tab](#48-trace-history-tab--timeline-frame-diff-trace-compare), because it
needs a recorded trace.

### 4.4 Memory tab

System **RAM** (current / total, peak, with a progress bar and a graph) and
**Video RAM (VRAM)** (tracked / total, peak, with a progress bar and a graph), plus the
running **GPU allocation count** — so you can watch for leaks and growth over a session
or trace. A **Lua Memory** block closes the tab with one part per script VM — the game VM
and the UI VM: current heap, peak heap, the allocation rate and the memory allocated in the
last frame (kilobytes and number of allocations), both colored against the 64 KB-per-frame
budget of [2.4](#24-script-lua-profiling), and a heap graph.

VRAM numbers come from the engine's own **VRAM tracker** (every texture, buffer and
render target the RHI allocates), not from the driver, so they measure *your* usage
rather than the whole system's.

### 4.5 GPU tab

* A status line naming the **active backend's GPU timer** (e.g. OpenGL timer queries,
  Vulkan timestamps, Direct3D 12 timestamp queries, Metal counter sampling) and whether
  it is available.
* **GPU frame time** with the equivalent GPU-bound FPS, plus **draw calls** and **quads**.
* **GPU temperature** with its source and, with graphs on, a temperature graph.
* A **VRAM** block (tracked / total, peak, allocation count) with a progress bar.
* With **Show Graphs**: GPU-time, draw-call and VRAM graphs.

GPU timing relies on driver timer queries; when they are unavailable the panel says so
and the value shows as `N/A` — CPU scopes, memory and counters keep working. On Android,
OpenGL ES timer queries (`GL_EXT_disjoint_timer_query`) run in the editor and in Debug game
builds; Release game builds leave them off to spare the per-frame query cost, so there the
GPU time on OpenGL ES stays `N/A`. Vulkan timestamps work in every build the device
supports them in.

### 4.6 Engine tab

Engine-level counts surfaced from the profiler's scene metrics (entities, sprites,
draw calls, quads, physics bodies, active scripts, and the per-component breakdown), plus
a **Resource Manager** block: loaded **texture** and **shader** counts, tracked VRAM,
peak VRAM and GPU allocation count. It complements the Statistics panel with a single
profiling-focused view.

### 4.7 Render Passes tab

Per-render-pass timing:

* **Enabled** — turns pass capture (and its GPU queries) on or off.
* **Bar Chart** — toggles the graphical CPU/GPU bars above the table.
* Totals for **CPU** and **GPU** across all top-level passes.
* A bar chart of every pass (CPU in blue, GPU in orange) with a legend, indented by
  nesting depth.
* **Render Graph Metrics** — one row per render graph built this frame (the engine builds
  a *scene* graph and a *post-process* graph; see
  [Graphics → The render graph](Graphics-EN-DOC.md#3-the-render-graph)) with **Compile**
  and **Execute** milliseconds, **Passes**, **Skipped** passes, **Reordered** passes and a
  **Validation** column (green `OK`, or the error count — flagged as *strict* when the
  graph runs in strict validation mode). This is where you notice that a pass is being
  skipped or reordered when you did not expect it.
* A precise **table** of every pass with CPU and GPU milliseconds (three decimals) and a
  **Total** row.

This is the fastest way to find which rendering stage is expensive. Passes that never
issue GPU work show `---` in the GPU column.

### 4.8 Trace History tab — timeline, frame diff, trace compare

Lists recorded traces with their summaries, and hosts all offline analysis.

**Compare Traces.** Pick trace **A** and trace **B** from the two dropdowns at the top and
get a side-by-side table of **Avg Frame Time**, **Avg FPS**, **Avg CPU**, **Avg GPU Time**,
**Avg RAM** and **Avg VRAM**, with a percentage **Diff** column colored by whether the
change is an improvement or a regression. This is the fastest before/after check for an
optimization.

**Per-trace details.** Expand a trace to see average/min/max frame time, P95/P99, average
FPS/CPU/GPU, average and peak RAM, average VRAM, the number of detected spike frames, and
the path of the file it was saved to. Two buttons follow: **View in Timeline** (expands
the analysis below) and **Delete Trace** (removes it from the history *and* deletes its
file on disk).

Opening a trace in the timeline gives you:

* **Scope filter** — type a substring; matching blocks in the flame graph are outlined in
  yellow and everything else is dimmed. A small **X** clears it.
* **Frame bar** — every frame of the trace as a colored bar, colored against the frame
  budget, with reference lines at the target frame rate and at half of it. Hover for that frame's
  time and FPS, click to select it, or step with the **←/→** arrow keys. The selected
  frame is highlighted.
* **Frame header** — `Frame n / total | ms | FPS`, plus a red **[SPIKE]** tag when the
  frame took more than twice the trace average.
* **Timeline (flame graph)** — the selected frame's nested scope events on a millisecond
  ruler, **one lane per thread**, with a green marker at the frame budget. Hover a block
  for its **time**, **% of frame**, **depth** and **thread**. Zoom with the mouse wheel
  (0.5×–20×) or the **Zoom** slider (0.5×–10×), and **Reset** to go back to 1×. When the
  frame has a GPU time it is drawn as a green bar in its own lane under the CPU lanes.
* **Counters** — a collapsible table of every counter value recorded on the selected
  frame, so you can correlate a slow frame with, say, a contact-count explosion.
* **Render Passes** — the selected frame's pass table (CPU / GPU ms, indented by depth)
  with a **Total** row that sums only top-level passes.
* **Frame Comparison (Frame Diff)** — click **A** and **B** to pin the currently selected
  frame into either slot, then compare scope times side by side with a **Diff** column
  (red = slower, green = faster), with the frame time itself as the first row. **Clear**
  resets both slots.
* **Scope Statistics** — **Avg / Self / Min / Max / Total** time, call count and **spike**
  count per scope, sortable by any column. **Self** is the average exclusive time, so a
  parent scope with a large Avg but a tiny Self is simply a container for slow children.
  A **spike** for a scope means a frame in which *that scope* exceeded twice its own
  average — which is deliberately different from a *frame* spike (a frame over twice the
  average **frame** time). The header shows how many frame spikes the trace contains and
  offers **Go to spike**, which jumps the timeline to the next one.
* **Scripts** — a collapsible table of the per-script Lua statistics captured with the
  trace (script, callback, average, max, calls).

### 4.9 Where traces live & Chrome-trace export

Stopped traces are written as JSON to **`Tools/Helpers/Profiler/`** under the engine's
writable path — that is your project folder when it is writable (the normal editor case),
otherwise the per-user data directory (`%APPDATA%\IceBoxEngine\game` on Windows,
`~/Library/Application Support/IceBoxEngine/game` on macOS, `~/.local/share/IceBoxEngine/game`
on Linux). A shipped game uses its own writable folder instead
([7.5](#75-where-a-shipped-game-keeps-its-player-data)). One file per trace, named after the
trace.

On startup the profiler **loads the traces back from that folder** — the 20 most recent by
modification time — so the Trace History survives editor restarts. Deleting a trace in the
panel deletes its file too.

A saved trace file contains the summary, the per-scope statistics (including self time),
the per-script statistics, the counter key table, the thread table, the spike frame
indices, and every captured frame (frame/GPU time, FPS, CPU, temperatures, the thermal
status and load, RAM/VRAM, the scope event tree with thread ids, the render-pass
list, every counter value and all scene counters). Files are written compactly, and on load only the header and summary are parsed
— the (potentially very large) frame array is read lazily the first time you open that
trace in the timeline, so the editor starts instantly no matter how much you have
recorded.

**Chrome-trace export** produces a Chrome Trace Event JSON (`chrome://tracing`,
Perfetto-, Firefox-Profiler- and speedscope-compatible) with **one track per CPU thread**,
a **GPU** track, **counter tracks** for both the built-in metrics (temperatures and the
thermal status and load included, whenever they were available) and every custom
counter, frame markers with their stats, spike instants, and engine metadata. Three ways
to produce one:

* **Snapshot** in the trace controls — the last frame only.
* **Export Chrome Trace** in the trace controls (latest trace) or the per-trace
  **Export Chrome Trace** button in the [Trace History tab](#48-trace-history-tab--timeline-frame-diff-trace-compare).
* `SaveChromeTrace()` from Lua (see [5.5](#55-driving-the-profiler-from-lua)).

With no filename it writes into the same profiler folder, and on Web it additionally
triggers a browser download.

### 4.10 Scripts tab — per-script Lua profiling

The Lua view described in [2.4](#24-script-lua-profiling).

* **Enabled** turns the whole measurement on or off; **Reset** clears the accumulated
  numbers without restarting the game; **Group by script** switches between one row per
  script and one row per *script × callback*; the filter box narrows by script name or
  path.
* A header line gives the frame's **total script time** (colored against 30 % of the frame
  budget), the **call count**, the **Lua heap** and its **allocation rate**, the heap and
  allocation rate of the **UI VM** once widget scripts run, plus a red error count when any
  callback has faulted.
* A graph plots script time per frame.
* The table lists **Frame ms**, **Avg ms**, **Max ms**, **Total ms**, **Calls**,
  **Frame KB** and **Frame allocs** (memory the script allocated in the last frame),
  **Total KB** (allocated since the start or the last reset) and **Instances** (and
  **Callback** when not grouping), sortable by any column, with the full asset path in a
  tooltip. Instances is how many live entities currently run that script, which is what
  turns "this script costs 4 ms" into "this script costs 4 ms across 120 entities".

The level script appears as `<Level Script>`, mods as `<Mods>`, and widget scripts under
their widget asset path.

### 4.11 Counters tab

Every counter published this frame ([2.3](#23-counters)), grouped by system into
collapsible sections, with a filter box that matches both group and counter names. Each
row shows the value formatted for its unit and, when one is set, the **budget** — the
value is colored against it. Rows that stopped updating are greyed out and say so on
hover, so a system that went idle is never mistaken for a live measurement.

### 4.12 Hitches tab

The automatic stall capture described in [2.5](#25-hitch-detection).

* **Detect hitches** toggles capture; **Threshold** sets the absolute millisecond trigger
  (5–500 ms); **Clear** empties the list.
* The table lists each hitch with the time it happened (seconds since the profiler
  started), the **frame** time, the running **average** at that moment, and the
  **heaviest scope** in that frame with its duration.
* Selecting a row opens the captured frame's **flame graph** (all threads) and its
  **render-pass table** — the same analysis you would get from a recorded trace, except
  you did not have to be recording when it happened.
* Below them, **Lua functions in this frame** lists up to 16 Lua functions sampled in that
  frame — the busiest by total and by self samples — with their share of the frame's
  samples. It needs the [function profiler](#413-lua-functions-tab--sampling-function-profiler)
  to be on when the hitch happens; otherwise the section says how to turn it on.

### 4.13 Lua Functions tab — sampling function profiler

The [Scripts tab](#410-scripts-tab--per-script-lua-profiling) measures whole callbacks.
This tab shows **which Lua functions and lines** take the work inside them, in the game VM
and the UI VM, coroutines included.

**How it measures.** While sampling is on, a Lua hook counts VM instructions and, every
*N* instructions, records the running Lua call stack: one **sample**. A function that runs
twice as many instructions gets about twice as many samples. Two things follow from that:

* Time spent inside **engine functions called from Lua** — a raycast, `Draw.Text`, a file
  read — runs no Lua instructions and is not sampled. The calling function looks cheaper
  than it is; the [CPU tab](#43-cpu-tab) and the Scripts tab show that time.
* A sample in a coroutine shows the coroutine's own stack, not the code that resumed it.

**Cost.** While the hook is installed, every Lua instruction passes through it, so Lua runs
noticeably slower; the stack walk of each sample adds a little more, less with a larger *N*.
Sampling is therefore **off by default**, is never remembered between editor starts, and
should be switched off before you measure frame times.

**Controls.**

* **Sample Lua functions** turns sampling on or off. When a play session starts in the
  editor, the collected data is cleared; level changes keep it.
* **Instructions per sample** — *N*, from 1000 to 1000000 (10 000 by default). Smaller
  values give more samples per frame and cost more.
* **Reset** clears all samples; **Export Chrome Trace** writes them as a timeline (below);
  the filter box narrows the views by function name or source.
* A status line shows the number of samples, the samples of the last frame and a warning
  when call stacks deeper than 128 levels, more than 65 536 functions or more than 262 144
  distinct call paths had to be cut short.

**Three views.**

* **Functions** — one row per function: **Self %** / **Self** (samples where the function
  itself was running), **Total %** / **Total** (samples where it was anywhere on the stack,
  counted once per sample even when it recurses), **Alloc KB** and **Hot line** (the line
  with the most self samples). Sortable by every column; sorted by Self % by default.
  Functions without a name — engine callbacks such as `OnUpdate` are called from C++ and
  Lua cannot tell their name — show as `<source:line>`, native functions as `[C]` or their
  name at the call site. **Alloc KB** is an estimate: the memory a VM allocated since its
  previous sample is charged to the function the new sample lands in.
* **Call Tree** — the same samples as a tree of call paths from the outermost function
  down, with total and self shares per node. Nodes that hold at least a quarter of all
  samples open by default.
* **Frames** — samples per frame for the last 600 frames as a histogram and a table with the
  hottest function of each frame. Select a frame to see its functions with their share of
  that frame's samples.

**Chrome Trace export.** **Export Chrome Trace** (or `SaveFunctionProfile()` from Lua)
writes the last 262 144 samples as a Chrome Trace Event JSON into the profiler folder of
[4.9](#49-where-traces-live--chrome-trace-export) as `LuaFunctions_<date>_<time>_chrome.json`
(on Web the browser also offers it as a download). Consecutive samples are merged into a
flame chart of Lua functions on a *Lua functions* track, with a *Frames* track for frame
boundaries. Where no samples were taken — engine code, long native calls, the time between
frames — the chart has a gap. Open it in `chrome://tracing`, ui.perfetto.dev,
profiler.firefox.com or speedscope.app.

**Tracy.** In builds with Tracy, every frame with samples sends a message to the Tracy
timeline with the frame's sample count and its three hottest functions, so a frame you
inspect in Tracy also tells you where its Lua time went.

---

## 5. Runtime profiling & debugging

Profiling isn't limited to the editor — the engine ships the same facilities into the
game so you can diagnose performance on real devices and in shipped builds.

### 5.1 On-screen debug (DebugScreen)

**`DebugScreen`** is the engine's runtime on-screen text system (think "print to
screen"). From gameplay code you can:

* **Print** transient or persistent messages to the screen (with color, duration, scale,
  and an optional integer key so a message updates in place rather than stacking) —
  `PrintScreen` / `PrintScreenEx`, removed with `RemoveScreenMessage` /
  `ClearScreenMessages`.
* **Print world-space** text anchored at a world position (great for labeling entities,
  showing AI state, hit numbers, etc.) — `DrawWorldText` / `DrawWorldTextEx`, removed with
  `RemoveWorldText` / `ClearWorldText`. World text outside the visible viewport is culled.

Lifetime is driven by the duration argument: a **positive** duration expires after that
many seconds, fading out over the last half-second; **`0`** means *this frame only* (call
it every frame for a live readout — which is why `DrawWorldText` defaults to `0`); and a
**negative** duration makes the message persistent until you remove it by key or clear it.
The whole system can be switched off globally with `SetScreenEnabled(false)`
(`IsScreenEnabled()` reads it back). Text is drawn **both in the editor viewport and in
the standalone runtime**, so what you see while testing is what players see — only the
font differs: the editor uses its own, a game build the [system font](#57-the-console--overlay-font).

This is the primary way to surface live values (FPS, counters, state) inside a running
build. (The scripting entry points are in the [Lua API](LuaAPI-EN-DOC.md).)

### 5.2 Developer Console

The engine includes a drop-down **Developer Console** available at
runtime and in the editor:

* Toggle with a configurable key — **`` ` ``** (backquote/tilde) by default; it slides in
  over the game.
* Command **auto-completion** (Tab), input **history** (↑/↓), scrollback, text selection
  and color-coded output (info / warning / error / success / command).
* Executes registered **commands** and **CVars** for live inspection and tweaking while the
  game runs; the engine registers its own, and your scripts add theirs from Lua. See
  [Lua API → Console](LuaAPI-EN-DOC.md#60-console--developer-console--command-system).

### 5.3 The runtime profiler overlay

Standalone **Debug** game builds carry a built-in text overlay that renders the profiler
straight onto the screen — no editor, no external tool. It is drawn top-left and shows:

* The state of the collider / entity-marker / nav-grid debug draws and whether a trace is
  recording.
* **FPS** and frame time (color-coded), **CPU %**, **RAM** (current + peak), **VRAM**, and
  **GPU** time when a GPU timer exists.
* **Engine Stats** — entities, sprites, draw calls, quads, physics bodies, scripts,
  tilemaps, lights, spot lights, FX, audio, widgets, cameras, flipbooks, animators,
  colliders, AI, destructibles, joints.
* **Lua** — the last frame's total script time and call count, the game VM heap and its
  allocation rate (the line turns amber past 30 % of the frame budget), and a second line
  with the UI VM heap and allocation rate once widget scripts run.
* **Hitches** — how many stalls were captured and the last one's frame time and heaviest
  scope, shown only once something has been captured.
* **Hot Scopes** — the 8 most expensive scopes of the last frame with time and call count.
* **Render Passes** — the first 6 passes with CPU (and GPU) milliseconds.
* A `[TRACING: n frames]` line while a trace is being recorded.

The overlay is **off by default** and has **no built-in hotkey** — bind one yourself and
call `ToggleDebugProfiler()`. It exists only in builds compiled as **Debug** *without* the
editor; in Release the toggle is a harmless no-op.

### 5.4 The network profiler

A second overlay, drawn on the right-hand side of the same screen, covers multiplayer
traffic. The engine instruments every send/receive path (ENet on desktop, WebSocket on
Web) and aggregates per message type. The overlay shows:

* **State** (Offline / Server / Client-Connected / Connecting / Reconnecting) and the
  player count.
* **Ping** (color-coded: green < 80 ms, yellow < 200 ms, red above) — the round-trip time to
  the host on a client, the average round-trip time to the connected clients on a server.
* **Bandwidth per second** — TX/RX in KB/s and packets/s, plus a **Wire** line on native
  builds.
* **Totals** — bytes and packets sent/received, human-readable, and the wire totals.
* A per-**message-type** breakdown sorted by total traffic, so an unexpectedly chatty
  message type is immediately visible.
* A `[TRACING: name, n s]` line while a network trace is recording.

**Payload and wire.** The message counters measure your *payload* — the one-byte message type
plus its data, before ENet's packet compression; that is what your code controls. The
**wire** counters measure what ENet actually put on and took off the UDP socket — after
compression, including its protocol headers, acknowledgements and pings; that is what the
network pays, and the only place where the effect of packet compression shows up. Their ratio
tells you whether compression pays off (below 1) or whether many small messages drown in
protocol overhead (above 1). Web builds have no wire counters. Each message type also records
its **largest message**: anything above the ENet MTU (about 1400 bytes) is split into
fragments, and losing one fragment loses the whole message.

**Network traces.** Like the frame profiler, the network profiler records **traces**: from
start to stop it keeps one sample per second, the per-type and per-channel traffic and the
wire counters, independently of a counter reset. When it stops it computes the average, peak
and P95 bandwidth, packet rates, the ping and player ranges and the **spike** seconds (traffic
above twice the trace average, seconds under 1 KB excluded), stores the network settings and
the peer list of that moment, and writes everything as JSON to
**`Tools/Helpers/NetworkProfiler/<name>.json`** in the engine's writable folder (the project
folder in the editor; in a game build the same place as the frame profiler's traces — see
[4.9](#49-where-traces-live--chrome-trace-export)). `SaveReport` writes its
snapshot reports (`network_profile_<date>_<time>.json`) into the same folder. Traces are
started and stopped from the editor's Network Profiler tab, from Lua
(`NetworkProfiler.StartTrace` / `StopTrace`, which is how you profile on a phone or a
dedicated server) and from Python.

Like the profiler overlay it is Debug-runtime only and has no default key — toggle it with
`NetworkProfiler.Toggle()`. The same counters are readable from Lua at any time (with a
120-second rolling history and a `SaveReport` call). In the editor the profiler is always on:
the **Network Manager** panel's **Network Profiler** tab shows it as live graphs, a sortable
message-type table, channels, per-peer quality and trace controls, and the Python `engine`
module drives it from scripts (`engine.network_stats()`, `engine.network_message_types()`,
`engine.network_start_trace()`, `engine.network_load_trace()` for before/after comparisons,
…) — see [Editor → Network Manager](Editor-EN-DOC.md#11-network-manager-enet),
[Lua API → Network](LuaAPI-EN-DOC.md#32-network--multiplayer-network) and
[Python API → Network profiler](PythonAPI-EN-DOC.md#78-network-profiler).

### 5.5 Driving the profiler from Lua

Everything the editor's trace controls do is available to gameplay code, which is how you
profile on a phone or in a shipped build:

| Call | What it does |
| ---- | ------------ |
| `StartProfilerTrace([name])` → `bool` | Start recording a trace. Returns `false` if one is already running. |
| `StopProfilerTrace()` | Stop and summarize the current trace (and write it to disk). |
| `IsProfilerTracing()` → `bool` | Whether a trace is recording. |
| `SaveChromeTrace([filename])` → `bool` | Export the latest finished trace — or the live one, or a single-frame snapshot if there is none — as Chrome Trace Event JSON. A `filename` must stay inside the project folder or the game's data folders. |
| `ProfileBegin(name)` / `ProfileEnd(name)` | Open and close a custom CPU scope by name. |
| `ProfileScope(name, fn)` → `any` | Run `fn` inside a scope and return its result. The scope is closed even if `fn` raises an error, and the error then reaches the calling code. |
| `ProfilerSetCounter(group, name, value[, unit[, budget]])` | Publish a custom counter. `unit` is one of `"ms"`, `"b"`, `"kb"`, `"mb"`, `"%"`, `"/s"`; omit it for a plain count. |
| `ProfilerAddCounter(group, name, delta)` | Accumulate into a counter for the current frame (it resets on the next frame). |
| `ProfilerGetCounter(group, name)` → `number` | Read a counter back (engine counters included). |
| `GetProfilerFrameBudgetMs()` → `number` | The frame budget derived from the target frame rate. |
| `SetProfilerHitchDetection(on)` / `SetProfilerHitchThreshold(ms)` | Configure automatic hitch capture. |
| `GetProfilerHitchCount()` → `number` / `ClearProfilerHitches()` | Read / clear the captured hitch list. |
| `SetScriptProfilerEnabled(on)` / `IsScriptProfilerEnabled()` → `bool` | Turn per-script Lua measurement on or off. |
| `ResetScriptProfiler()` | Clear accumulated per-script statistics. |
| `GetScriptProfilerTimeMs()` → `number` / `GetScriptProfilerCalls()` → `number` | Last frame's total Lua time and call count. |
| `GetLuaMemoryKB()` → `number` / `GetLuaAllocRateKBps()` → `number` | Heap size of the game VM and the memory it allocates per second (smoothed). Both VMs: `Settings.GetLuaGCStats()`. |
| `GetScriptProfilerRows()` → `table` | Array of per-script rows: `script`, `path`, `frameMs`, `avgMs`, `maxMs`, `totalMs`, `calls`, `instances`, `errors`, `frameAllocKB`, `frameAllocs`, `totalAllocKB`. |
| `SetFunctionProfilerEnabled(on)` / `IsFunctionProfilerEnabled()` → `bool` | Turn Lua function sampling ([4.13](#413-lua-functions-tab--sampling-function-profiler)) on or off. It slows Lua down while it runs. |
| `SetFunctionProfilerInterval(instructions)` / `GetFunctionProfilerInterval()` → `number` | Lua VM instructions between two samples (1000 – 1000000, default 10000). |
| `ResetFunctionProfiler()` / `GetFunctionProfilerSamples()` → `number` | Clear the samples / read how many were taken. |
| `GetFunctionProfilerRows([limit])` → `table` | The busiest functions by self samples (50 by default): `name`, `source`, `line`, `native`, `selfSamples`, `totalSamples`, `selfPercent`, `totalPercent`, `allocKB`, `hotLine`. |
| `SaveFunctionProfile([filename])` → `bool` | Export the samples as a Chrome Trace timeline. A `filename` must stay inside the project folder or the game's data folders. |
| `ToggleDebugProfiler()` / `GetDebugProfilerVisible()` | Flip / read the [runtime profiler overlay](#53-the-runtime-profiler-overlay). |
| `NetworkProfiler.Toggle()` / `NetworkProfiler.IsVisible()` | Flip / read the [network overlay](#54-the-network-profiler). |
| `NetworkProfiler.StartTrace([name])` → `bool` / `NetworkProfiler.StopTrace()` → `string` / `NetworkProfiler.IsTracing()` → `bool` | Record a [network trace](#54-the-network-profiler); `StopTrace` returns the path of the written JSON file. |
| `GetDebugFlag(name)` / `SetDebugFlag(name, v)` / `ToggleDebugFlag(name)` | Read/write any viewport debug flag by name (`"ShowColliders"`, `"WireframeMode"`, …). |
| `GetDebugFlagNames()` / `ClearDebugFlags()` | List every valid flag name / reset them all. |
| `IsDebugBuild()` → `bool` | Whether this binary was compiled as Debug. |

Custom scopes appear in the CPU breakdown, the flame timeline and Tracy exactly like
engine scopes. Full signatures and examples are in
[Lua API → Debug](LuaAPI-EN-DOC.md#29-debug--debugging).

### 5.6 Profiling a shipped build

* **Debug** desktop game builds include **Tracy** instrumentation — connect the external
  Tracy app to profile the actual shipped binary on the target machine. (Tracy is not
  available on Web/Android/iOS; use the overlays and traces there.)
* Debug builds also carry the [profiler](#53-the-runtime-profiler-overlay) and
  [network](#54-the-network-profiler) overlays, and can record traces and export Chrome
  traces from Lua — that is the practical way to profile on a phone.
* The **Statistics**/**Profiler** systems are part of the engine core, so the same
  metrics are computable at runtime and can be surfaced via `DebugScreen` or custom UI.
* **Release** builds disable Tracy and both overlays for zero overhead; use
  `DebugScreen`/console and your own in-game readouts for lightweight runtime checks.

### 5.7 The console & overlay font

The developer console, the `DebugScreen` text and both profiler overlays have no font
asset of their own — they draw with the engine's **system font**, the same font that widget
text, tooltips, dropdowns and `Draw.Text` fall back to when they have no font.

* **By default** it is the operating system's UI font, found at runtime (Segoe UI on
  Windows, San Francisco on macOS/iOS, Roboto on Android, DejaVu/Liberation/Noto on Linux),
  so nothing has to ship for it.
* **Web** has no OS font at all — a browser never exposes font files — and an **Xbox**
  console gives a game none to read, so there this text stays blank on its own. The
  start-up log says so: `No OS system font found; ...`.
* **Assign a font asset** from the Content Browser to fix it everywhere and get the same
  look on every platform:

  ```lua
  function OnLevelStart()
      SystemFont.Set("Content/Fonts/F_Console.ttf")
  end
  ```

  Leave it out and the OS font is used. A path that
  cannot be loaded returns `false`, logs a warning and keeps the current font.
* With **Cook Assets** and Font Mode **Auto-subset**, tick **Keep Ranges in Auto-subset** for
  that font in the Font Editor and make sure its ranges cover every script your console and
  logs print — strings made at runtime are invisible to the cooker (see [9](#9-asset-cooking)).

The full API — `Set`, `Get`, `Clear`, `IsLoaded`, `GetSource`, `GetFile`, `HasOSFont` —
and the exact order in which the font is chosen are in
[Lua API → SystemFont](LuaAPI-EN-DOC.md#66-systemfont--font-for-the-console-debug-overlays-and-font-less-text).

---

# Part II — Building games

## 6. The build pipeline at a glance

Building turns your project (engine runtime + your `Content/`) into a standalone app for
a chosen platform. The high-level flow:

```
Build Game dialog (settings)
        │
        ▼
[optional] Cook assets ──► Saved/Cooked/<tag>/Content   (mobile/web)
        │
        ▼
Consolidate redirectors
        │
        ▼
Invoke platform build script  (Tools/BuildSystem/BuildGame/build_<platform>.bat|.sh)
        │   → CMake + toolchain compile IceBoxEngineRuntime with your Content embedded/referenced
        ▼
Collect output → your chosen output folder
        │
        ├─ copy runtime/bundle, game.json, LICENSE, THIRD_PARTY_NOTICES, ThirdPartyLicenses/
        ├─ copy Content/ (cooked on desktop), enabled Plugins/ and Mods/ (per Packages)
        ├─ copy + patch Config/Engine.json, Plugins.json, Mods.json, CollisionGroups.json
        ├─ [optional] Pack Content → Content.icepak (zstd, optionally split)
        │     └─ [optional] Protect Content → Lua compiled to bytecode, paks encrypted
        ├─ [macOS] re-codesign, then .dmg / .pkg / notarize
        ├─ [Xbox] write MicrosoftGame.config + store art, then [optional] MakePkg
        ├─ [optional] Generate game_manifest.json (SHA-256 of every file)
        └─ [optional] Create installer (NSIS .exe / .msi / .deb)
```

The dialog itself does not compile code — it gathers settings, runs the appropriate
**build script** asynchronously (so the editor stays responsive, with an animated progress
bar and a **Stop** button), then performs the post-build packaging steps. Script output is
streamed line by line into the editor log with a `[build]` prefix.

Python starts the same build: `project.build_game()` waits for its end and
`project.start_build()` runs it in the background
([Python API → Build settings and game builds](PythonAPI-EN-DOC.md#114-build-settings-and-game-builds)).
It takes the dialog's settings and does exactly what the **Build** button does.

## 7. The Build Game dialog

Open it from **`Tools → Build Game…`**; it shows the **Build Game Settings** modal. The
dialog adapts to the selected **Target Platform**, showing only the relevant sections, and
every setting is remembered in the editor config between sessions (passwords excepted).

### 7.1 Common settings

| Setting | Meaning |
| ------- | ------- |
| **Target Platform** | Windows, Linux, Android, Web, macOS, iOS, Xbox. The rest of the dialog changes to match. |
| **Configuration** | **Debug** or **Release** (see [7.2](#72-configuration-debug-vs-release)). |
| **Game Name** | The product name; used for the executable/bundle name, installer metadata and the name of the player's data folder ([7.5](#75-where-a-shipped-game-keeps-its-player-data)). |
| **Icon** | The picture every icon of the game is made from, its background color, the size on mobile and an optional monochrome icon for Android, with a live preview — see [7.7](#77-game-icon). |
| **Output Path** | Folder to place the finished build — a per-build subfolder is created and **wiped** at the start of each build. It is named after the build itself, `<GameName>-<version>-<Config>-<Platform>-<arch>`, on **all seven platforms**, so builds that differ in version, configuration, architecture or memory model sit side by side instead of overwriting each other. A **…** button opens a native folder picker. |
| **Version Name / Version Code** | Human version string (e.g. `1.2.0`) and integer build number (minimum 1). |
| **Publisher** | Studio/publisher name, used in installers and metadata, and as the parent folder of the player's data folder ([7.5](#75-where-a-shipped-game-keeps-its-player-data)). |
| **Include Plugins** | *(Packages)* Ship the plugins ticked in `Tools → Plugins & Mods`. On by default; applies to all seven platforms. Plugins marked `"EditorOnly": true` are never shipped, whatever this is set to. |
| **Include Mods** | *(Packages)* Ship the mods ticked in `Tools → Plugins & Mods`. On by default; applies to all seven platforms. |

When the project has DLC marked **Exclude from the base game build** in the
[DLC Packager](#15-dlc-packaging), the **Packages** section also shows *DLC content left out
of this build* with the number of folders: the game ships without those `Content/` folders
on every platform ([15.3](#153-dlc-content-and-the-base-game)). Hover the line to see them.

**Start level.** The built game starts on the project's start level, set in
[Editor → Preferences → Engine](Editor-EN-DOC.md#101-engine). By default it is the level you
have open when you press **Build**; with **Use Current Level** off it is the level picked
there, whatever level you are editing. It is resolved once, when the build starts, and ends
up as `StartScene` in the game's `game.json` (on Web, Android and iOS through the build
script's `--start-scene`); the log names it as *Start level: …*.

The dialog refuses to start with an empty **Game Name** or **Output Path**, or when a picked
start level is not chosen or its file is missing. While a build runs every setting is
locked, the **Build** button becomes **Stop**, and cancelling wipes the half-written output
folder. **Esc** closes the dialog when nothing is running. **Close** hides the dialog without
stopping the build: the build runs to its end, and the dialog shows it again when you reopen it.
Closing the editor itself — the window, **File → Exit** or `editor.quit()` — stops a running build
the way **Stop** does: the build script is stopped, the half-written output folder is removed, and
the build's temporary files (keystore passwords, the content key, the icon files) are deleted.

> A cross-platform note: on a Linux host, selecting **Windows** triggers a MinGW
> cross-compile, and on a Windows host **Linux** builds inside WSL2; a macOS host builds
> neither. **macOS/iOS** can only be built on a macOS host (the Windows `.bat`
> stubs for those platforms tell you to run the `.sh` on a Mac), and **Xbox** is the
> mirror image — it needs a Windows host with the Microsoft GDK, so `build_xbox.sh`
> is the stub that sends you back to Windows. The full host matrix and the toolchains
> each target needs are in [Section 14](#14-toolchain-prerequisites).

### 7.2 Configuration: Debug vs Release

| You choose | What the game gets |
| ---------- | ------------------ |
| **Release** | Optimised, no debug tooling — Tracy and the debug overlays are compiled out. Ship this. |
| **Debug** | Optimised **and** fully instrumented: **Tracy** (desktop — see [2.7](#27-tracy-integration)), the [runtime profiler overlay](#53-the-runtime-profiler-overlay), the [network profiler overlay](#54-the-network-profiler), `IsDebugBuild()` returning `true`, plus full debug symbols and an unstripped binary. Best for diagnosing crashes and performance on the target. |

The engine ships no engine sources, so a game build links a pre-built engine core, and Build
Game picks the matching one for the configuration you choose. That is why a **Debug** build
keeps the engine's own code optimised — there is nothing in it for you to step through, and
your game logic lives in Lua/Python either way — while you still get every debug facility and
full symbols for your own build.

### 7.3 Crash Reporter

Every platform section exposes a **Crash Report URL** field. When a shipped game crashes,
the engine writes a full report (stack, system info, graphics info and the tail of the log)
to `Saved/CrashReports/` on the player's machine and shows a crash dialog. If you fill in
an `http://` or `https://` endpoint you control, that dialog can upload the report in one
click.

* The value is validated: anything that is not an `http(s)` URL is ignored with a warning
  in the build log.
* It is written into the build's **`game.json`** as `CrashReportUrl`. On **iOS** the field
  is passed to the build script instead (`--crash-report-url`) and CMake bakes it into the
  `game.json` inside the signed `.app`.
* Leave it empty and the packaged game uploads nothing — reports stay on the player's disk.

> **What the endpoint has to do.** Any HTTPS address you control works — a small
> serverless function is enough. The engine POSTs the report as a JSON body (`app`,
> `version`, `engine`, `platform`, `signal`, `time`, `report`) and treats the upload as
> delivered only when the reply has a 2xx/3xx status **and** its body contains
> `"ok":true`. Anything else — a login page, a captive-portal redirect, a quota error —
> counts as a failure, and the report stays queued and is retried on the next launch.
>
> **No server at all?** Add `"CrashReportEmail": "support@yourgame.com"` to the packaged
> `game.json`. With no URL set, the crash dialog then offers to compose an email to that
> address instead of only naming the file it wrote: on **desktop** through MAPI /
> `xdg-email` / `mailto:`, on the **Web** through a *Send via Email* button, and on
> **Android** through a mail-app intent that already carries the head of the report. On
> **iOS** the same mail offer appears on the next launch rather than at crash time.

> **When the dialog appears.** Windows, Linux, macOS, Android and Web show it *at crash
> time*, right after the report file has been written, so the player can send in one tap
> and close the app. **iOS** is the one exception: presenting a modal from a crashed main
> thread is not safe there, so the report and a `.pending` marker are written at crash
> time and the "Send the crash report?" prompt appears on the next launch. On **Android**
> the dialog is skipped in one case too — a crash on the Android UI thread itself, where
> blocking that thread would freeze the dialog — and the same next-launch prompt takes
> over. Either way the report file is always written first, so nothing is ever lost.

> **Game context and error reports.** Scripts can add keys and breadcrumbs to every crash report — a **GAME
> CONTEXT** section — and write reports about errors the game survived, with
> [`CrashReport`](LuaAPI-EN-DOC.md#79-crashreport--crash-report-context-and-non-fatal-errors). An error report is
> written to `Saved/CrashReports/` as `...-ErrorReport-<time>-<number>.txt` without any dialog, and reaches the
> endpoint only after the game called `CrashReport.SetUploadAllowed(true)`: the same JSON body with `signal` set to
> `"Non-fatal error"`, queued and retried on the next launch like a crash report. The editor never uploads them.

### 7.4 Verbose start-up diagnostics

The engine logs its start-up diagnostics — graphics device, shading language version, GPU
family, VRAM, ray-tracing and timestamp-counter support, swapchain and MSAA configuration —
through a dedicated channel (`ICE_LOG_INIT`). Those lines are **always** written into the
crash report's *Session log*, so a report coming from a player's machine carries the full
renderer bring-up, yet they stay **off the console** so ordinary runs are not noisy.

Set the `ICE_LOG_VERBOSITY` environment variable to route them to the console — and to the
editor's Console panel — as well:

| Value | Console output |
|---|---|
| `fatal`, `error`, `warning` (or `0`–`2`) | Quieter than the default: only that severity and above |
| `display`, `log` (or `3`–`4`) | Default: every ordinary log line, no start-up diagnostics |
| `verbose`, `veryverbose` (or `5`–`6`) | Everything, plus the start-up diagnostics |

Names are case-insensitive and may contain `_` or `-`. The variable is read once at start-up
and works on every platform: export it in a terminal, set it in the Xcode scheme for
macOS/iOS, or pass it through the launch environment on Android.

### 7.5 Where a shipped game keeps its player data

Everything a game writes while it runs — saves (`Saves/`, screenshots and replays
included), the player's settings and key bindings (`Config/`), installed mods (`Mods/`),
player plugins (`Plugins/`), downloaded DLC (`DLC/`), shader caches and crash reports
(`Saved/`) — goes to the game's **writable folder**. Which folder that is depends on where
the game runs:

| Where the game runs | Writable folder |
| --- | --- |
| Editor (Play) | The project folder |
| Windows, Linux: a folder the player can write to (a plain build folder, a game store's library folder, or a folder the player chose in the installer instead of the default one) | The game folder itself, next to the executable — unless the game was built with **Keep Player Data in the User Folder** (below) |
| Windows: a folder the player cannot write to (`%ProgramFiles%`, where the `.exe` and the `.msi` install by default) | `%APPDATA%\<Publisher>\<Game Name>\` |
| Linux: `.deb` (`/opt`) and `.AppImage` (mounted read-only) | `~/.local/share/<Publisher>/<Game Name>/`, or `$XDG_DATA_HOME/<Publisher>/<Game Name>/` when that variable is set |
| macOS | `~/Library/Application Support/<Publisher>/<Game Name>/`, never inside the signed `.app` (a sandboxed Mac App Store build gets the same path inside its container) |
| Xbox on PC (`Gaming.Desktop.x64`) | `%APPDATA%\<Publisher>\<Game Name>\`; the game never writes into its install folder |
| Xbox consoles | The title's persistent local storage (`T:\`) |
| Android, iOS | The app's private storage, separate for every app |
| Web | `/persistent/<Publisher>/<Game Name>/` in the browser's IndexedDB storage of the site; a site that hosts several games keeps them in one database, each in its own folder |

**Keep Player Data in the User Folder** (Windows and Linux, in the **Distribution** section of the Build Game
dialog; `BuildSettings.PlayerDataInUserFolder`) makes the game use its per-user folder —
`%APPDATA%\<Publisher>\<Game Name>\` or `~/.local/share/<Publisher>/<Game Name>/` — even when it could write next to
the executable, so saves, settings, key bindings, the player's mods and their choice of enabled mods and plugins never
live in the install folder. Turn it on for a store build: a game store's library folder is writable, and removing or
reinstalling the game there deletes everything inside it. The build writes `"PlayerDataInUserFolder": true` into
`game.json`. A game built with the option whose per-user folder is still empty copies `Saves/`,
`Config/GameSettings.json` and `Config/InputBindings.json` from its own folder into it once, keeping the file dates,
so an update that turns the option on loses no saves; mods the player dropped into the game's own `Mods/` keep
loading from there.

Uninstalling keeps player data by default, wherever it lives: in `%APPDATA%`, or next to the
executable when the player picked a folder they can write to. The uninstaller of the `.exe`
installer has a **Player data** option that deletes it from both places, and removing a
`.deb` asks whether to delete it from `~/.local/share/`; the `.msi`, an `.AppImage` and
macOS have no such choice and keep it ([10.4](#104-uninstalling-what-happens-to-player-data)).

`<Publisher>` and `<Game Name>` are the **Publisher** and **Game Name** of the Build Game
dialog ([7.1](#71-common-settings)); the build writes them into `game.json`
(`GamePublisher`, `GameName`). Every game therefore has a folder of its own, and two games,
even from the same studio, never read each other's saves, settings, mods or DLC. With an
empty **Publisher** the folder is `<Game Name>` straight in the base folder
(`%APPDATA%\<Game Name>\` and so on).

The names are made safe for every file system: `\ / : * ? " < > |` and control characters
become `_`, leading and trailing spaces and dots are dropped, Windows device names such as
`CON` or `COM1` get a leading `_`, and each name is cut to 64 bytes of UTF-8 (never in the
middle of a letter), so the paths stay well inside the Windows limit of 260 characters.

> **Keep Game Name and Publisher once the game is out.** They name the folder, so a build
> with a new name starts with an empty folder, and the players' saves stay behind under the
> old name.

**Games built with an older engine version.** Earlier versions gave every game without a
writable game folder the same folder: `%APPDATA%\IceBoxEngine\game\`,
`~/Library/Application Support/IceBoxEngine/game/` or `~/.local/share/IceBoxEngine/game/`,
and `/persistent/` on the web. Games installed side by side could therefore see and
overwrite each other's saves, settings, mods and DLC. A game built with this version that
starts with its own folder still empty copies `Saves/`, `Config/`, `Mods/`, `Plugins/` and
`DLC/` from that shared folder into its own folder, keeping the file dates, so the update
loses nothing. Because the old folder was shared, the copy can also bring files that other
games left there, exactly as the game saw them before. Caches and crash reports are not
copied: they rebuild themselves. The shared
folder itself stays as it is, so games that still use it keep working and copy their data
when they are updated. The copy happens once: a game whose folder already holds data never
copies again. The engine's own tools (the launcher and the updater) keep writing their
crash reports to `IceBoxEngine/game/`.

### 7.6 Splash screen

The first launch of a game is its slowest: the renderer starts, the shaders compile — on Direct3D 12, Metal, Vulkan
and WebGPU this takes a noticeable moment, later launches read them from the shader cache — and the start level
loads. A **splash screen** shows your image during that time instead of a black window. It is off by default: a game
built without it starts exactly as before.

| Setting | Meaning |
| ------- | ------- |
| **Show a splash screen while the game loads** | Turns the splash screen on for the build, on all seven platforms. |
| **Splash Image** | A `.png`, `.jpg` or `.jpeg` from the project's `Content/` folder. It ships with the game's content and is never stretched. |
| **Fit** | How the image fills screens of another shape. **Smart** (default): the whole image, with a blurred, darker copy of it filling the margins and a soft shadow around it. **Fill**: the image covers the whole screen and its edges are cropped. **Fit**: the whole image on the background color. |
| **Background Color** | Behind transparent parts of the image and in the margins of **Fit**; also the background of the system launch screens (below). |
| **Loading Bar** | A thin animated bar near the bottom of the screen that follows the loading. On by default. |
| **Preview** | A live thumbnail of the splash screen on a 16:9, 21:9 or 4:3 screen or on a phone held upright or sideways, with the bar animated. The phones have a safe area, so the preview shows how the image and the bar keep clear of a notch. |

How it behaves in the game:

* It appears with the game's first frame and stays while the engine starts and loads the start level; the bar
  follows the stages (renderer, shaders, systems, level, start). The game then runs its first frames underneath, and as
  soon as they come at a steady pace the bar finishes and the splash screen dissolves into the game in 0.4 s. It adds
  no wait of its own: a game that loads in half a second shows it for about half a second.
* While it covers the game, the player's keys, mouse, touches, gamepads and pens are ignored, so nothing is pressed by
  accident during loading; input works again from the moment the dissolve begins. Closing, minimizing and resizing
  the window always work.
* The image is fitted inside the screen's safe area (notches, rounded corners); with **Fill** it covers the whole
  screen. With HDR10 output on, its colors are encoded for the HDR display like the rest of the frame.
* Scripts can keep it on while the game prepares something of its own with `Splash.Hold()` / `Splash.Release()`, and
  start the title music or the intro in `OnSplashFinished()` ([Lua API → Splash](LuaAPI-EN-DOC.md#84-splash--game-splash-screen)).

| Platform | What the player sees |
| -------- | -------------------- |
| Windows, Linux, macOS | The splash screen from the window's first frame, drawn by the engine on every graphics API. |
| Android | The start window takes the **Background Color**, and from the app's first frame the splash screen is drawn over the game's surface. On Android 12 and newer the system launch screen with the app icon uses the same color. A game built on the Android device itself ([8.8](#88-building-on-android-itself)) keeps the default start-window color. |
| iOS | The launch screen shows the splash image on the background color — for **Smart** over a blurred, darker copy — and hands over to the engine's splash screen without a gap. A custom **Launch Screen** storyboard from the iOS settings is kept as it is; the splash screen then appears once the engine starts. iOS caches launch screens: after changing the image, delete the app from the device before installing the new build. |
| Web | The game's page shows the splash screen at once, while the game downloads — the bar follows the download — and while WebAssembly starts, then hands over to the engine. The image is copied next to the page as `splash.png` or `splash.jpg`. |
| Xbox | `Images/SplashScreenImage.png` of the package is rendered from the splash image with the same **Fit** instead of the icon on a dark background, and `MicrosoftGame.config` gets the **Background Color**, so the console shows the same picture before the game starts. |

The build does not start, and the dialog says why, when the splash screen is on and its image is not chosen, not
found, not a PNG or JPG, not inside `Content/`, inside a DLC folder left out of the base game
([15.3](#153-dlc-content-and-the-base-game)), or cannot be read. The settings are part of `BuildSettings` in
`Config/Editor.json` (`SplashScreen`, `SplashImagePath`, `SplashFit`, `SplashBackground`, `SplashProgressBar` —
[Python API → 11.4](PythonAPI-EN-DOC.md#114-build-settings-and-game-builds)), and the build writes them into the
game's `game.json`:

```json
"SplashScreen": {
    "Image": "Content/UI/Splash.png",
    "Fit": "Smart",
    "Background": "#101820",
    "ProgressBar": true
}
```

A `game.json` without this object starts the game without a splash screen. With **Protect Content** the image is read
from the encrypted pack like the rest of the content; the copies made for the launch screens of iOS, the Web and Xbox
are plain image files, as launch screens need them.

### 7.7 Game icon

One picture gives the game every icon it has: the window, title bar and taskbar icon, the shortcuts and installers,
the phone home screen, the browser tab and the console tiles. When the build starts, the editor makes all of them
from that picture itself, drawing every size straight from the original, so a 16×16 taskbar icon is as sharp as the
1024×1024 store icon. The build scripts receive finished files: no ImageMagick or other tool is needed.

| Setting | Meaning |
| ------- | ------- |
| **Icon Path** | The picture: `.png`, `.ico`, `.jpg`, `.jpeg` or `.bmp`, ideally square and 1024×1024; from an `.ico` its largest image is taken. Empty: the engine logo. |
| **Background Color** | Fills the transparent parts where a platform needs an opaque icon: the background layer of the Android icon, the iOS icon, the web game's home screen and app icons (and the color of the installed web app), the Xbox tiles. `#1A1A2E` by default. |
| **Mobile Icon Scale** | How large the picture is inside the shapes of mobile icons: **Standard**, **Fill Mask** or **With Margins** (below). |
| **Monochrome Icon** | Optional, for Android: a `.png` silhouette for themed icons (Android 13+) and the notification icon. Only its shape counts: transparent parts stay empty and colors are ignored; a picture without transparency is read as white on black. |

Under the settings a live **preview** shows what the build makes: the desktop icon at 16, 24, 32, 48 and 64 px as
title bars and taskbars draw it, the Android icon cut as a circle, a squircle and a rounded square, the iOS icon, the
themed icon and the notification icon when a monochrome icon is set, and a browser tab with the favicon. It follows
every change of the settings and of the picture on disk. Notes under the fields say when the picture is pixel art,
smaller than 512×512 (large icons made from it are blurry) or not square (it is fitted into a square and centered).

**Mobile Icon Scale.** An Android launcher cuts the icon into its own shape, iOS rounds its corners, and an installed
web app can be cut into any shape:

| Mode | Android adaptive icon | iOS icon, web home screen icon | Web maskable icon |
| ---- | --------------------- | ------------------------------ | ----------------- |
| **Standard** (default) | 66 of its 108 dp: the safe zone that no launcher shape cuts | The whole tile | 73 % of the canvas, inside the safe zone |
| **Fill Mask** | 72 dp: the whole visible area; the shape cuts off the corners of the picture | The whole tile | 80 %: the whole safe zone |
| **With Margins** | 54 dp, with free space around the picture | 75 % of the tile | 60 % of the canvas |

**How the icons are drawn.** Every size is rendered from the original picture with a sharp Catmull-Rom filter, and
transparent edges stay clean on any background. **Pixel art is recognized automatically** — a picture made of square
one-color blocks (a 32×32 sprite saved at 1024×1024, for example), or a picture of up to 64×64 with hard edges and at
most 256 colors — and is enlarged by whole pixels and reduced by averaging whole blocks, so it stays crisp at every
size.

**What each platform gets:**

| Platform | Icons |
| -------- | ----- |
| Windows | `game_icon.ico` with 15 sizes from 16 to 256 px — every size Windows asks for at any display scale — built into the `.exe`, so the window, the title bar, the taskbar, Alt+Tab, Explorer and the shortcuts pick the right size themselves. The same file lies next to the executable for the installer. |
| Linux | `icon.png` (256×256) next to the executable, named by `IconPath` in `game.json`: the game gives its window every size from 16 to 256 px. The `.deb` and the `.AppImage` put the icon at 16–512 px into the `hicolor` theme for the menu entry ([10.3](#103-installers)). |
| macOS | `AppIcon.icns` with every size from 16 to 1024 px, Retina included, inside the `.app`: Finder, the Dock, Launchpad and the `.pkg` installer use it. |
| iOS | An opaque 1024×1024 app icon on the **Background Color**; Xcode makes the smaller sizes from it. **App Icon** in the iOS settings replaces the picture for iOS only ([8.6](#86-ios)). |
| Android | Launcher icons for all five densities: the adaptive icon (the picture over a **Background Color** layer), the legacy and round icons for Android 7 and, with a **Monochrome Icon**, the themed icon layer and the notification icon. Without a monochrome icon notifications show the app icon, which Android may draw as a plain white shape. |
| Web | `favicon.ico` (16, 32 and 48 px) and `favicon.png` for the browser tab, an opaque `apple-touch-icon.png` (180 px) for the home screen of an iPhone or iPad, and `icon-192.png`, `icon-512.png` and `icon-maskable-512.png` with `manifest.webmanifest` for installing the game as an app; the page links all of them. |
| Xbox | `game_icon.ico` built into the `.exe`, and the store art made from the icon: `Square150x150Logo.png`, `Square44x44Logo.png` and `StoreLogo.png` with a transparent background that the console fills with the background color of `MicrosoftGame.config`, and, without a splash screen, `SplashScreenImage.png` with the icon on that color. The config gets the **Background Color** of the icon, or the splash screen's when a splash screen is on: it has one color for both ([8.7](#87-xbox-microsoft-gdk)). |

The build does not start, and the dialog says why, when the picture or the monochrome icon is not found or cannot be
read. The settings are part of `BuildSettings` in `Config/Editor.json` (`BuildIconPath`, `BuildIconBackground`,
`BuildIconMobileScale`, `BuildIconMonochromePath` —
[Python API → 11.4](PythonAPI-EN-DOC.md#114-build-settings-and-game-builds)). A game can still change its window icon
while it runs with [`Screen.SetWindowIcon`](LuaAPI-EN-DOC.md#65-screen--window-size-and-device-orientation).

---

## 8. Per-platform settings

Each platform exposes its own section in addition to the common settings. The graphics
backend chosen here is written into the build's `Config/Engine.json` and selected at
runtime (with fallbacks).

### 8.1 Windows

* **Output:** `.exe` executable with DLLs.
* **Graphics API:** **OpenGL 4.6** (default), **OpenGL 3.3** (compatible with GPUs from
  ~2010+), **Vulkan** (falls back to OpenGL 4.6/3.3 if unavailable), or **Direct3D 12**
  (Windows-only; falls back to Vulkan, then OpenGL 4.6, then OpenGL 3.3 if unavailable).
  Direct3D 12 supports the same high-end features as Vulkan — ray-traced GI (DXR 1.1),
  FSR/NIS upscaling and a real HDR10 swapchain.
* **Architecture:** **x64** (default), **x86** (32-bit, for maximum compatibility with
  older systems) or **arm64** (Windows on ARM). A 64-bit editor builds all three; a 32-bit
  editor is locked to **x86** and the selector is disabled, because a 32-bit toolchain
  cannot emit 64-bit binaries. The arm64 build uses the MSVC ARM64 cross toolset
  (`vcvarsall amd64_arm64`) and the `arm64-windows` vcpkg triplet, so an ordinary x64
  machine produces it; a Windows on ARM device is only needed to run the result. KTX2
  texture cooking is unavailable for arm64 (no Basis Universal port) and falls back to
  WebP automatically.
* Supports the **Distribution** options (manifest, pack content, player data in the user
  folder, installer), including an **NSIS `.exe`** installer and an **`.msi`** Windows
  Installer package — see [Section 10](#10-distribution-manifest-packing--installers).

### 8.2 Linux

* **Output:** Linux ELF executable.
* **Graphics API:** OpenGL 4.6 / OpenGL 3.3 / Vulkan (same as Windows).
* **Architecture:** x64 / x86 / arm64 — same host rule as Windows: 64-bit editor builds
  all three, 32-bit editor builds x86 only. The x86 build needs the 32-bit multilib
  toolchain (`gcc-multilib` / `g++-multilib`) and the `x86-linux` vcpkg triplet. The arm64
  build uses the `arm64-linux` triplet; on a non-AArch64 host it picks up the
  `aarch64-linux-gnu` cross toolchain (`crossbuild-essential-arm64`) automatically, and on
  a native arm64 machine it builds without any cross setup. KTX2 texture cooking is
  unavailable for arm64 (no Basis Universal port) and falls back to WebP automatically.
  The system packages each architecture needs are listed in
  [14.3](#143-linux-host-and-wsl2).
* Supports **Distribution** options, including **Keep Player Data in the User Folder** and a
  **.deb** installer.
* **Web requests.** The `Http` module runs on libcurl with OpenSSL, built into the game, so players
  need no extra package. It takes the certificates from the player's system: the first CA bundle
  found in the usual places (`/etc/ssl/certs/ca-certificates.crt`, `/etc/pki/tls/certs/ca-bundle.crt`
  and others), else `/etc/ssl/certs`; `SSL_CERT_FILE` and `SSL_CERT_DIR` point it elsewhere. See
  [Lua API → Http](LuaAPI-EN-DOC.md#81-http--web-requests-and-rest-apis).

### 8.3 Android

Everything below describes a build started from a **desktop** install (Windows, Linux or
macOS). The engine also ships an Android APK that carries the editor itself; building a game
**on the phone** is the same dialog with a smaller set of options, and
[8.8](#88-building-on-android-itself) lists exactly what differs.

* **Output:** `.apk` package, or `.aab` **App Bundle** for Google Play.
* **ABI:** `arm64-v8a` (default, 64-bit ARM), `armeabi-v7a` (32-bit ARM, older devices),
  `x86_64` (64-bit emulators), or `x86` (32-bit legacy emulators).
* **Graphics API:** **OpenGL ES 3.2** or **Vulkan** (falls back to GLES 3.2/3.0).
* **Orientation:** Landscape / Portrait / Auto.
* **Package Name** (e.g. `com.studio.game`), **Min SDK** / **Target SDK** (24–37; Min is
  clamped so it never exceeds Target), **Version Code** / **Version Name**, **Publisher**.
  API 37 is Android 17, the newest level the engine ships support for; the build scripts
  reject anything outside that range so a typo fails immediately instead of half-way through
  Gradle. `compileSdk` follows Target SDK automatically and never drops below 37.
* **Services** (toggles, wired into the Android template): **Ads** (AdMob App ID),
  **In-App Purchases**, **Play Games** (App ID), **Consent**, **In-App Review**,
  **Notifications**, **Bluetooth**, **Local Network (LAN)**, **Firebase**, **Saved Games**.
  **Local Network (LAN)** declares `ACCESS_LOCAL_NETWORK`. From **Target SDK 37** on Android
  blocks LAN sockets without it, so `Network.DiscoverServers()`, the LAN beacon and every
  connection to a LAN address stop working — internet and loopback traffic are unaffected.
  Leave it off for a game that only talks to the internet; turn it on for LAN multiplayer and
  request it at runtime with `Permissions.Request(Permissions.ACCESS_LOCAL_NETWORK)`.
  Enabling **Ads** without a valid AdMob App ID (`ca-app-pub-…~…`) fails the build on
  purpose — the SDK reads it from the manifest at process start and serves nothing without
  it, so the APK would build clean and never show an ad. **Play Games** fails the same way
  without its numeric App ID, because `PlayGamesSdk.initialize()` reads
  `com.google.android.gms.games.APP_ID` from the manifest and gives up when it is a
  placeholder. **Saved Games** implies **Play Games** — Saved Games are Play Games
  Snapshots, so the SDK has to be initialised and the player signed in before a slot can
  reach the cloud; ticking it turns Play Games on for you.
* **Plain `http://`:** Android blocks unencrypted traffic, and the build writes
  `android:usesCleartextTraffic` into the manifest from **Edit → Preferences → Engine → Network →
  Allow Plain HTTP** — `false` while it is off, `true` when it is on, so the `Http` module can reach
  `http://` addresses such as a test server on the local network (which with Target SDK 37 also
  needs **Local Network (LAN)**). The build log shows which one the package got in its
  `[config] Allow Plain HTTP:` line. See [Lua API → Plain HTTP](LuaAPI-EN-DOC.md#plain-http).
* **Firebase config (`google-services.json`):** required whenever **Firebase** is on. The
  build reads the file, matches the client whose `package_name` equals your **Package
  Name**, and emits the `google_app_id`, `gcm_defaultSenderId`, `project_id`,
  `google_api_key` (and friends) string resources that `FirebaseApp` looks up at process
  start, plus a `res/raw/keep.xml` so resource shrinking cannot strip them. A missing file,
  malformed JSON or a package-name mismatch fails the build with an explicit message —
  without those resources `Firebase.LogEvent()` is silently dropped and
  `Notifications.GetToken()` never returns an FCM token.
* **Deep Link URL Scheme:** custom scheme (without `://`) written into the launcher
  activity's intent filter and delivered to the `DeepLinks` Lua API. Left empty it falls
  back to the **Package Name**, so every build registers a scheme unique to that app
  instead of a shared placeholder.
* **Extra Permissions:** the Android permissions your game requests that no service toggle
  declares, separated by commas or spaces — `RECORD_AUDIO, CAMERA` or `RECORD_AUDIO CAMERA`
  (CLI: `--permissions "RECORD_AUDIO CAMERA"`). A short name gets the `android.permission.`
  prefix, a name with a dot (`com.example.permission.X`) is used as is. Each one becomes a
  `<uses-permission>` in the manifest; a permission that a toggle or the template already
  declares is written only once. The build log lists everything it declared as
  `[permission] android.permission.…` lines right after *Injecting conditional permissions into
  AndroidManifest.xml...*. Declaring is only half of it: a dangerous permission (microphone,
  camera, location, …) still has to be requested in the game with `Permissions.Request()`. The
  other half is just as strict — Android denies a permission the manifest does not declare at
  once, without showing a dialog, and the app's page in the system settings says it needs no
  permissions.
* **Signing:** keystore path, keystore password, key alias, key password (for release
  signing; unsigned/debug-signed otherwise). Passwords are **never stored in the editor
  config** — re-enter them each session — and they are handed to the build script through
  short-lived temp files (`--keystore-pass-file` / `--key-pass-file`, deleted when the
  build ends, is stopped or the editor closes) rather than on the command line, so they
  do not leak into process listings. The **Generate keystore…** button creates a new
  release keystore for you with
  `keytool` (JDK) — fill in a keystore password (6+ chars) first; the key alias defaults to
  the game name and the file defaults to `<project>/Keystore/<GameName>.jks`, the
  certificate name comes from **Publisher** (or the game name), and generation is refused
  if the file already exists so an existing key can never be overwritten. A release key is
  required to publish on Google Play and to ship consistent updates; it does **not** remove
  the "install from unknown sources" prompt shown when sideloading any APK. Keep the
  generated keystore and its password backed up — the same key must sign every future
  update.

### 8.4 Web

* **Output:** `.html` + `.wasm` + data files (Emscripten).
* **Renderer:** **WebGPU** (Chrome/Edge 113+, Safari 18+), which falls back to WebGL 2.0
  on its own when the browser has no WebGPU, or **WebGL 2.0** (start there straight away,
  maximum compatibility). Both backends are compiled into every web build - the choice only
  decides which one the page tries first, and it costs no extra pre-built core. Shaders are
  translated to **WGSL** in the browser at load time.
* **Memory model:** **wasm32** (default, 32-bit pointers, runs everywhere, heap capped at
  the 2 GB Emscripten defaults `MAXIMUM_MEMORY` to) or **wasm64** (Emscripten `-sMEMORY64`,
  64-bit pointers, 4 GB heap ceiling for large worlds — raise it with
  `-DICE_WEB_MEMORY64_MAX_HEAP=8GB`; Chrome/Edge cap Wasm64 memory at 16 GB). wasm64 runs
  **only in Chrome/Edge 133+ and Firefox 134+** — no released Safari implements Memory64,
  so a wasm64 build does not start on iPhone or iPad and Safari users on macOS need the
  wasm32 build. It produces a slightly larger and slower module (raising the heap ceiling
  past 2 GB also turns off Emscripten's garbage-free WebGL2 upload path), builds into
  `out/build/Web-wasm64`, uses the `wasm64-emscripten` vcpkg triplet and links pre-built
  cores from `lib/IceBoxCore/Web/wasm64/`. The two memory models are separate ABIs down to
  every object file, so a wasm32 core can never link a wasm64 game.
* **wasm64 build-host requirement: Node.js 24 or newer.** Emscripten emits MEMORY64 output
  that refuses to start on older Node, and emsdk still bundles Node 22, so every `configure`
  check that runs a compiled program fails — vcpkg's `libsodium` is the first casualty, with
  `cannot run C compiled programs` and configure exit code 77. The Web build scripts
  (`build_web.bat` / `build_web.sh`) call
  `Tools/BuildSystem/Utilities/resolve_web_node.bat` / `.sh`, which looks for a newer Node
  (PATH, the standard install dirs, nvm, Volta, fnm, asdf, Homebrew, snap), hands it to
  Emscripten through `EM_NODE_JS`, prepends it to `PATH` so the `#!/usr/bin/env node`
  shebang in Emscripten's own output resolves to it, and warns when none is installed. An
  `EM_NODE_JS` you set yourself is always respected. The wasm64 triplets also pass
  `--host=wasm64-unknown-emscripten` to autotools ports so they cross-compile instead of
  trying to execute what they just built. wasm32 is unaffected end to end: the helper is a
  no-op for it and its output runs on Node 22.
* **Web options:** **Web3** support, **main-loop** mode, **pthreads** (multithreading,
  needs cross-origin isolation).
* Version Name / Version Code / Publisher.
* The project's start level ([7.1](#71-common-settings)) is passed as the **start scene**;
  content is embedded into the Emscripten `.data` (so `Engine.json`/`Plugins.json`/`Mods.json`
  are preloaded, not copied loose), and so are the enabled mods.
* The packaging step also copies the generated companion files next to the `.html`
  (`.js`, `.wasm`, `.data`) plus the page's icons — `favicon.ico`, `favicon.png`,
  `apple-touch-icon.png`, `icon-192.png`, `icon-512.png`, `icon-maskable-512.png` — and
  `manifest.webmanifest`, which lets Chrome, Edge and Android install the game as an app
  ([7.7](#77-game-icon)). The manifest starts the game page in full screen, under the
  **Game Name**, with the icon's **Background Color** as its color.
* **Fonts.** A browser exposes no OS font, so the developer console, `DebugScreen` text,
  the profiler overlays and widget / `Draw.Text` text without a font stay blank until the
  game assigns a font asset with `SystemFont.Set` — see
  [5.7](#57-the-console--overlay-font).
* **Web requests and the page.** `Http` goes through the browser: a server on another site answers
  the game only when it allows the game's page with CORS headers, and a page served over `https://`
  cannot reach `http://` addresses ([Lua API → HTTP on the Web](LuaAPI-EN-DOC.md#http-on-the-web)).
  The page defines `window.IceBox` before the game loads, so its own scripts and a portal's code can
  exchange events with the [`Web`](LuaAPI-EN-DOC.md#82-web--javascript-bridge-for-web-builds) module
  from the start, and a script file you copy next to the `.html` loads with `Web.LoadScript`.

### 8.5 macOS

* **Output:** `.app` bundle (built on a Mac with Xcode).
* **Graphics API:** **Metal** (the native Metal renderer — the default), **Metal via
  ANGLE** (OpenGL ES 3.0 translated to Metal) or **Metal via MoltenVK** (Vulkan on
  Metal). Native Metal supports the same high-end features as Vulkan and Direct3D 12 —
  ray-traced GI, FSR/NIS upscaling and a real HDR10 (EDR) layer — and falls back to
  MoltenVK and then ANGLE if the device or the layer cannot be created.
* **Architecture:** **x86_64** (Intel) or **arm64** (Apple Silicon).
* **Deployment Target** (clamped to the engine minimum), **Bundle ID**, app **Category**.
* **Signing:** codesign identity, **Hardened Runtime**, **Notarize** (+ keychain notary
  profile).
* **Distribution:** an optional drag-install **`.dmg`** and an optional real **`.pkg`
  installer** (with its own **Installer Signing Identity**, plus **Homepage** and
  **Contact Email**) — see [10.3](#103-installers).
* Everything the game needs (`game.json`, `Content/`, `Config/`, `Plugins/`, `Mods/`,
  `LICENSE.txt`, `THIRD_PARTY_NOTICES.txt`, `ThirdPartyLicenses/`) is staged into
  `Contents/Resources/` inside the bundle. Because staging invalidates the build-time
  signature, the editor **re-signs the finished bundle** afterwards — with your identity
  (adding a secure timestamp and, with Hardened Runtime, the default entitlements) or
  ad-hoc when no identity is set.
* **Plain `http://`:** with **Edit → Preferences → Engine → Network → Allow Plain HTTP** on, the
  bundle's `Info.plist` gets `NSAppTransportSecurity` → `NSAllowsArbitraryLoads`, without which macOS
  refuses unencrypted connections; App Store review asks you to justify it. See
  [Lua API → Plain HTTP](LuaAPI-EN-DOC.md#plain-http).

### 8.6 iOS

* **Output:** signed **`.ipa`** (via Xcode) or unsigned `.app` bundle.
* **Graphics API:** **Metal** (the native Metal renderer — the default) or **Metal via
  MoltenVK** (Vulkan on Metal). Native Metal falls back to MoltenVK if the device
  cannot be created.
* **Bundle ID**, **Development Team**, **Code-Sign Identity**, **Provisioning Profile**,
  **Deployment Target** (clamped to the engine minimum).
* **Destination:** Device (`iphoneos`) or Simulator (`iphonesimulator`).
* **Orientation:** Landscape / Portrait / All; **Requires Fullscreen**.
* **Export method** (when creating an IPA): development / ad-hoc / app-store / enterprise.
  Selecting the Simulator destination forces `--no-ipa` — simulator builds cannot be
  packaged as an IPA.
* Optional **Entitlements**, **App Icon** (`.png`/`.appiconset`), **Launch Screen**
  (`.storyboard`) assets. **App Icon** replaces the picture of the **Icon** section
  ([7.7](#77-game-icon)) for iOS only: a `.png` gets the icon's **Background Color** and
  **Mobile Icon Scale** like the main picture, and the preview shows it while iOS is the
  target; a ready `.appiconset` folder is used as it is.
* **Capabilities:** Game Center, In-App Purchases, CloudKit, Push Notifications and
  **Multicast Networking**. Each enabled capability is merged into the `.entitlements`
  file used for signing. Multicast Networking is what lets the engine's UDP-broadcast
  LAN game discovery work on iOS 14+, and Apple must approve that entitlement for your
  Team ID before a matching provisioning profile can be issued.
* **Info.plist / Privacy:** **Deep Link URL Scheme** (registered in `CFBundleURLTypes`,
  delivered to the `DeepLinks` Lua API), **AdMob App ID** (`GADApplicationIdentifier`),
  **Local Network Purpose String** (always written — LAN multiplayer needs it on
  iOS 14+), free-form **Extra Usage Descriptions** (`NSCameraUsageDescription=Reason`,
  one per line) and **Uses Non-Exempt Encryption** (`ITSAppUsesNonExemptEncryption`).
  `NSUserTrackingUsageDescription`, `NSMotionUsageDescription`,
  `NSPhotoLibraryAddUsageDescription` and the Local Network string are declared
  automatically; naming one of them in **Extra Usage Descriptions** replaces the default
  text instead of duplicating the key. These strings are not optional — iOS terminates an
  app that asks for tracking, motion data or adding photos without them:
  `Consent.ShowForm()` and `Permissions.Request("TRACKING")` ask for tracking,
  `SetDeviceSensorEnabled("stepcounter", true)` for motion data, and
  `FileDialog.SaveToGallery`, `Permissions.Request("PHOTO_LIBRARY_ADD")` and the Save Image
  action of the share sheet for adding photos.
* **Plain `http://`:** with **Edit → Preferences → Engine → Network → Allow Plain HTTP** on,
  `Info.plist` also gets `NSAppTransportSecurity` → `NSAllowsArbitraryLoads`, without which iOS
  refuses unencrypted connections; App Store review asks you to justify it. See
  [Lua API → Plain HTTP](LuaAPI-EN-DOC.md#plain-http).
* **Privacy manifest:** every `.app` gets a `PrivacyInfo.xcprivacy` declaring the
  required-reason APIs the runtime touches (file timestamps, disk space, system boot
  time, `NSUserDefaults`). Without it App Store Connect rejects the upload with
  ITMS-91053. With **Ads & Attribution** on, the engine ships the tracking-aware variant
  instead: `NSPrivacyTracking` is `true` and the advertising identifier is declared as
  data collected for third-party advertising, which is what Apple expects from a build
  that calls `requestTrackingAuthorization` and reads the IDFA. Drop your own
  `PrivacyInfo.xcprivacy` next to the project's `Content/` to override either default —
  the project copy always wins, so extend it rather than fight it when you add an SDK
  that collects data.
* **Ads on iOS:** the Google Mobile Ads SDK is not redistributed with the engine — Google
  licenses it to you directly. Turning on **Ads & Attribution** makes `build_ios.sh` fetch
  it for you the same way it fetches MoltenVK: when
  `Tools/BuildSystem/Vendor/GoogleMobileAds/GoogleMobileAds.xcframework` is missing it runs
  `fetch_googlemobileads.sh` and **fails the build** if the download does not succeed,
  rather than quietly producing a game whose `Ads.*` calls are no-op stubs. On a read-only
  install the fetcher vendors into `~/.cache/IceBoxEngine/Vendor/GoogleMobileAds/` instead,
  and the build searches the engine tree first and that cache second. You can still vendor
  the framework by hand into either folder. The fetcher also installs
  `UserMessagingPlatform.xcframework` next to it, and when that framework is present the
  `Consent` Lua API stops being ATT-only and runs the real Google UMP flow (the UMP form
  first, the ATT prompt after) — which is what Google requires before serving ads to EEA/UK
  users. CMake warns if it is missing. With the SDK in place the build links it and `Ads.*`
  goes live. An empty AdMob App ID combined with a linked SDK fails configure on
  purpose, because the SDK aborts at launch when `GADApplicationIdentifier` is absent.
  `fetch_googlemobileads.sh` vendors SDK 13.7.0 by default, and that line needs **Xcode
  26.2**; the engine itself still builds on Xcode 15+, so the higher floor only applies
  when the ads SDK is linked. `--version=X.Y.Z` (or `ICE_ADMOB_VERSION`) vendors an older
  SDK — 11.x is the last line that builds on Xcode 15.
* **SKAdNetwork IDs:** Apple attributes an install only to ad networks the app declares in
  `SKAdNetworkItems`. Google's own network (`cstr6suwn9.skadnetwork`) is always written when
  the ads SDK is linked; paste the ids your **mediation partners** publish into the
  **SKAdNetwork IDs** box (one per line or comma separated) and they are merged in,
  de-duplicated and lower-cased. Entries that are not of the form `<networkid>.skadnetwork`
  are skipped with a warning instead of silently corrupting the plist.
* The `.app` bundle is fully self-contained: `game.json` (start scene, name, version,
  orientation, crash-report URL), `Content/`, `Config/` (with the render backend pinned to
  the one chosen for the build — native Metal, or MoltenVK when you picked it), enabled
  `Plugins/` and `Mods/` are staged **before** code signing, so the
  packaged `.ipa` needs no post-processing — and the editor deliberately skips its own
  sidecar copies on iOS for the same reason.

### 8.7 Xbox (Microsoft GDK)

Xbox builds go through the **Microsoft GDK** (Game Development Kit), and they are produced
on a **Windows host only** — the GDK, its MSVC integration and `MakePkg` exist for Windows
alone, and no cross compiler targets `Gaming.Desktop.x64` or `Gaming.Xbox.*`. On Linux and
macOS the platform still appears in the dialog, and `build_xbox.sh` stops with a message
telling you to run `build_xbox.bat` on Windows — exactly the way `build_macos.bat` behaves
on a Windows host.

* **Output:** an **Xbox game layout** — the game folder plus `MicrosoftGame.config` and an
  `Images/` set of store art — and, when **Create installable package** is ticked, an
  `.msixvc` (PC) or `.xvc` (console) written one level up. The layout is always kept:
  it is what `wdapp register` and a devkit deploy consume.
* **Graphics API:** **Direct3D 12**, fixed. There is no selector, because Direct3D 12 is
  the only graphics API an Xbox title may present with. CMake forces
  `ICE_RENDER_BACKEND=D3D12` for every GDK configuration and the build pins
  `Rendering.RenderBackend` in `Config/Engine.json` to it, so the runtime never tries the
  OpenGL or Vulkan fallbacks. Everything the Direct3D 12 backend does on Windows applies
  here: DXR 1.1 ray-traced GI, FSR/NIS upscaling and a real HDR10 swapchain.
* **Architecture:** **x64**, fixed — every Xbox device family is x64.

**Device family** picks which GDK target is compiled and packaged:

| Device family | GDK target | What it is | What it needs |
| ------------- | ---------- | ---------- | ------------- |
| **PC** | `Gaming.Desktop.x64` | An Xbox title that runs on Windows and ships through the Microsoft Store and the Xbox app | The public [Microsoft GDK](https://github.com/microsoft/GDK/releases) |
| **Xbox One** | `Gaming.Xbox.XboxOne.x64` | Xbox One / One S / One X console title | The private **GDKX** plus a devkit |
| **Xbox Series X\|S** | `Gaming.Xbox.Scarlett.x64` | Xbox Series X and Series S console title | The private **GDKX** plus a devkit |

> **Which half of the GDK you have.** Microsoft publishes the GDK on GitHub, and that
> public release carries the **GRDK** — the `Gaming.Desktop.x64` half. The console half,
> the **GDKX**, is handed out through Partner Center to registered **ID@Xbox** and Xbox
> Managed partners under NDA, together with the devkit needed to run the result. The
> engine treats that split honestly: the PC family builds and runs end to end on any
> Windows machine with the public GDK, and selecting a console family without the GDKX
> stops immediately with a message naming exactly what is missing instead of failing
> half-way through a compile.

> **Where each family stands today.** **PC** (`Gaming.Desktop.x64`) is complete: it
> compiles, packages, installs and runs with the public GDK on the engine's Direct3D 12
> renderer. The two **console** families are wired end to end — GDK toolchain, vcpkg
> triplet, `MicrosoftGame.config` with the right `TargetDeviceFamily`, `MakePkg` packaging,
> `T:\` save storage, the Lua platform API, and a renderer that presents through the
> console's own Direct3D 12.X with the suspend/resume lifecycle Xbox certification
> requires — but they have not been brought up on a devkit yet, so frame pacing, memory
> budgets, the ENet transport over the console sockets and certification still need real
> hardware. On a console the crash reporter and the hardware sensors step aside (the
> console operating system captures crashes itself and delivers them through Partner
> Center), and video plays through the console's Media Foundation instead of FFmpeg —
> H.264 or HEVC in MP4 with AAC-LC or AC-3 audio, from loose files and from
> `Content.icepak` alike, with the same `Video.*` API as every other platform.
>
> A console build also needs two things only your GDKX can provide. **SDL3:** vcpkg cannot
> build SDL for `Gaming.Xbox.*` — build its SDL3 target for the console platform from SDL's
> own `VisualC-GDK/SDL.sln` and point the `ICE_XBOX_SDL3_ROOT` cache variable (below) at
> it. **Shaders:** a console title has no run-time shader compiler, so the renderer reads a
> pre-baked cache from a `ShaderCache` folder shipped next to the executable — bake it with
> the GDKX shader compiler, which the toolchain already locates (`ICE_XBOX_DXC` /
> `GDK_DXCTool`). Configuring a console family prints all of this as a CMake warning, so it
> is never a surprise half-way through a build. Everything above the renderer — including
> the whole `Xbox.*` / `XboxStore.*` / `XboxMultiplayer.*` ecosystem layer — is
> device-family agnostic.

**Store identity** — these fields go straight into `MicrosoftGame.config`:

| Setting | Meaning |
| ------- | ------- |
| **Package Identity** | The package identity name reserved for the product in Partner Center, e.g. `MyStudio.MyGame`. A package whose identity does not match the product is rejected on submission. |
| **Publisher ID** | The publisher identity in X.500 form, e.g. `CN=1234ABCD-5678-90EF-…`. Copy it from Partner Center → *Product identity*; a mismatch fails package validation. |
| **Title ID** | The eight hexadecimal digits assigned to the title. Leave it empty for a local test build; it is required for anything that talks to Xbox network services. |
| **Store ID** | The product's Store ID (for example `9NBLGGH4R315`). Optional for local builds. |
| **Service Configuration ID** | The title's SCID from Partner Center, a GUID. It is what turns on achievements, stats, leaderboards, presence, friends and Multiplayer Activity at run time; the build writes it into the packaged `Config/Engine.json`. Leave it empty and those stay unavailable — the rest of the Xbox build is unaffected. |
| **Requires Xbox network** | Declares that the title signs in to Xbox network services, and reveals the **MSA App ID** field. Turn it on only once the title has both a Title ID and an MSA App ID — without them the game refuses to start on a console. |
| **Create installable package** | Runs `MakePkg` from the GDK over the built layout. Off by default, because the loose layout alone is what you deploy while iterating. |

`MicrosoftGame.config` and the four required store images —
`Square150x150Logo.png`, `Square44x44Logo.png`, `StoreLogo.png` and
`SplashScreenImage.png` — are generated into the build folder from the game icon
([7.7](#77-game-icon)), scaled to fit rather than stretched. The logos keep a transparent
background, which the console fills with the config's background color: the icon's
**Background Color**. With a splash screen on, `SplashScreenImage.png` is rendered from the
splash image instead and the config's background color is the splash screen's
([7.6](#76-splash-screen)). Edit the generated config by hand afterwards
if you need something the dialog does not expose; the next build overwrites it, so keep a
copy of anything you customise.

**Version.** `MicrosoftGame.config` wants a four-part version whose last component is `0`,
so the **Version Name** you enter (`1.4.2`) is written as `1.4.2.0`.

**Running what you built:**

```bat
:: PC (Gaming.Desktop.x64) - register the loose layout with the Xbox app
wdapp register "<output>\<Base>\MicrosoftGame.config"
wdapp launch <PackageFamilyName>

:: PC - install the packaged build instead
wdapp install "<output>\<Base>.msixvc"

:: Console - deploy the layout or the package to a devkit
xbapp deploy "<output>\<Base>"
xbapp install "<output>\<Base>.xvc"
```

**Runtime differences to know about:**

* **Saved data.** On a console the writable root is the title's persistent local storage
  (`T:\`), so `Saves/`, `Config/` and the crash reports live there. On the PC family the
  game never writes into its own install folder — even a loose layout you registered
  yourself — and uses its per-user application-data folder instead
  (`%APPDATA%\<Publisher>\<Game Name>\`, see [7.5](#75-where-a-shipped-game-keeps-its-player-data)),
  so saves survive a package update.
* **Lua.** `Settings.GetPlatform()` returns `"Xbox"` for every GDK build, and
  `Settings.GetXboxDeviceFamily()` tells the three apart (`"Desktop"`, `"XboxOne"`,
  `"Scarlett"`). `Settings.IsXbox()` is true for all of them, `Settings.IsConsole()` only
  for the two console families. `Settings.IsWindows()` stays true on the PC family,
  because that build really does run on Windows.
* **Fonts.** A console title cannot read the system's font files, so the developer
  console, `DebugScreen` text, the profiler overlays and widget / `Draw.Text` text without
  a font stay blank until the game assigns a font asset with `SystemFont.Set` — see
  [5.7](#57-the-console--overlay-font). The PC family runs on Windows and falls back to
  Segoe UI like any Windows build.
* **Microsoft ecosystem.** The `Xbox.*`, `XboxStore.*` and `XboxMultiplayer.*` tables expose
  the Microsoft GDK itself to Lua on all three device families: sign-in and the gamertag, age
  group and privileges, the system achievements panel, message dialogs and the on-screen
  keyboard, connected-storage cloud saves, the game licence and trial countdown, Store products
  with localized prices, the purchase and rate-and-review overlays, add-on licences and
  consumables, installed DLC packages with mounting, and mandatory package updates. With a
  **Service Configuration ID** filled in, the Xbox Services API (XSAPI) comes along on top:
  unlocking achievements and reporting progress, title-managed stats and the leaderboards they
  feed, rich presence, the player profile and the friends list, and Multiplayer Activity —
  joinable activities carrying your own connection string, invites, join-from-guide and Recent
  Players, all of it cross-platform. See
  [Lua API → Xbox](LuaAPI-EN-DOC.md#63-xbox--microsoft-ecosystem-xbox-network-and-microsoft-store).
  Everything is a safe no-op off the GDK, so the same script also runs on the other six
  platforms.
* **Xbox Services redistributables.** When XSAPI is linked in, the build stages
  `libHttpClient.GDK.dll` and `XCurl.dll` next to the executable and they travel into the game
  layout with the rest of the DLLs. `ICE_GDK_XBOX_SERVICES=OFF` leaves them out; the pre-built
  core and the game build have to agree on that switch.
* **Web requests.** The `Http` module runs on WinHTTP on the PC family, as on Windows, and on XCurl
  from the GDKX on the consoles; configure reports which one a build got, and a console core built
  without XCurl answers `Http.IsSupported()` with `false`. On the consoles at most 8 requests run at
  once, as Microsoft recommends, and when the console suspends the game, requests still running end with a
  `suspended:` error. See [Lua API → Http](LuaAPI-EN-DOC.md#81-http--web-requests-and-rest-apis).
* **Xbox game runtime.** The runtime calls `XGameRuntimeInitialize()` at start-up and
  `XGameRuntimeUninitialize()` on exit. On a console a failure there is fatal — nothing can
  run without it. On PC it is only logged, so a loose build you launched directly (without
  registering it first) still starts, with Xbox services unavailable for that session.
* **Plugins and mods** are packaged exactly like the desktop targets, and asset cooking
  offers the same formats as Windows x64, KTX2 included. A plugin that ships without
  sources needs its GDK build for the device family — `Tools\PluginBuilder\build_plugins_xbox.bat`
  files it under the plugin's `Binaries/Xbox/<family>/`, and the build packages it in place
  of the plugin's Windows DLL.

**Toolchain and triplets.** The Xbox targets are wired the same way as every other
platform in the engine. `Gaming.Desktop.x64` is a normal Windows x64 build with the GDK
headers and `xgameruntime.lib` added, so it reuses the `x64-windows` triplet and shares its
compiled dependencies with the Windows target — no second copy of FFmpeg, SDL3 or the rest.
The two console families get their own triplets and GDK toolchains, all shipped with the
engine:

| File | What it is |
| ---- | ---------- |
| `Tools/BuildSystem/Utilities/vcpkg-triplets/x64-xbox-scarlett.cmake` | vcpkg triplet for Xbox Series X\|S — static CRT and libraries, chainloads the toolchain below |
| `Tools/BuildSystem/Utilities/vcpkg-triplets/x64-xbox-xboxone.cmake` | vcpkg triplet for Xbox One |
| `Tools/BuildSystem/Utilities/Toolchains/Xbox-Scarlett.cmake` | Selects the Scarlett console target, then includes the shared GDK toolchain |
| `Tools/BuildSystem/Utilities/Toolchains/Xbox-XboxOne.cmake` | Same for Xbox One |
| `Tools/BuildSystem/Utilities/Toolchains/xbox-gdk-toolchain.cmake` | The shared implementation: finds the GXDK, adds its `gameKit`/`toolKit` include and library directories **and the console platform half under `<edition>/xbox` — `include`, `include/gen8` or `include/gen9`, `lib/x64` and `lib/gen8` or `lib/gen9`, where `gxdk.h`, `d3d12_x.h` / `d3d12_xs.h` and the console Direct3D libraries live** — defines `_GAMING_XBOX` and the per-console macro, sets `/favor:AMD64` with `/arch:AVX2` (Scarlett) or `/arch:AVX` (Xbox One), links `xgameplatform.lib` and `xgameruntime.lib`, picks the CRT that matches the triplet's `VCPKG_CRT_LINKAGE`, applies the GDK `/NODEFAULTLIB` set, and locates the console shader compiler as `ICE_XBOX_DXC` / `GDK_DXCTool` |

Three cache variables exist for the cases where a GDKX install does not sit where the
toolchain expects, or where a dependency has to come from outside vcpkg:

| Variable | What it does |
| -------- | ------------ |
| `ICE_XBOX_PLATFORM_ROOT` | Path to the GDKX `xbox` folder, when the Direct3D 12.X headers are not found automatically. Configuring without it prints a warning naming every directory that was searched |
| `ICE_XBOX_SDL3_ROOT` | Folder holding an SDL3 built for `Gaming.Xbox.*` out of SDL's own `VisualC-GDK/SDL.sln` — it must contain `include/SDL3/SDL.h` and `SDL3.lib`. vcpkg cannot build SDL3 for the console, so a console configure without this fails with those instructions |
| `ICE_GDK_XBOX_SERVICES` | On by default. Links the Xbox Services API. On a console it comes from the GDKX's own `Microsoft.Xbox.Services.<toolset>.C.lib` and `libHttpClient.lib` and needs no redistributable DLLs; on `Gaming.Desktop.x64` it comes from the GDK's `ExtensionLibraries` and stages two DLLs next to the executable |

Both the game's own targets and every vcpkg port it needs go through the same toolchain:
`build_xbox.bat` hands the toolchain file to CMake as well as to vcpkg (a vcpkg triplet alone
only governs how the *dependencies* are built — without it the game's own translation units
would compile as a plain desktop Windows build, with no `_GAMING_XBOX` and no GDK include or
library paths), and it passes the engine's overlay triplet directory to every Xbox configure,
so these files win over anything a vcpkg checkout might carry under the same name.

**Pre-built cores.** Every device family is a separate target and links its own pre-built
engine core, under `lib/IceBoxCore/Xbox/<Desktop|XboxOne|Scarlett>/`; your installation's
`lib/IceBoxCore/Xbox/` folder shows which families it carries. The **Xbox One** and **Xbox
Series** cores are built against the private GDKX, so they are only included in engine
packages issued to licensed Xbox developers. Without the core for the family you picked,
the build stops at configure time with a message naming the missing library.

### 8.8 Building on Android itself

The Android APK of the engine is a full development install: launcher, editor and runtime in
one app. Its **Build Game** dialog is the same one, with the target platform locked to
Android, because cross-compiling a Windows, Linux, macOS, iOS, Web or Xbox binary needs
toolchains that do not exist on a phone.

**How an on-device build works.** There is no NDK, no CMake and no Gradle on the device, so
nothing is compiled there. The editor APK ships a **runtime template APK** — the ordinary
Android game runtime for this ABI, ready-built. Pressing **Build**:

1. cooks the project's content if **Cook Assets** is on, exactly as on desktop;
2. stages `Content/`, `Config/` (with the editor and network sections stripped and the render
   backend pinned), the enabled `Plugins/` and `Mods/`, the `.iceproject`, `LICENSE.txt`, the
   third-party notices and a generated `game.json` into an assets folder;
3. repacks the runtime template: the staged assets replace `assets/`, the launcher icons are
   replaced by the ones the editor made from your icon ([7.7](#77-game-icon)) at every density —
   with a **Monochrome Icon** also the themed icon and the notification icon — and the binary `AndroidManifest.xml` is
   rewritten with your package name, version code and name, min/target SDK, screen
   orientation, application label, deep-link scheme and `usesCleartextTraffic` from
   **Allow Plain HTTP**. The content-provider authorities (among them the file provider that
   `FileDialog.Share` hands files out through) and
   the package-scoped permission the runtime declares follow the new package name too, so two
   games built on the same phone install side by side instead of blocking each other;
4. signs the result with your keystore using APK Signature Scheme v1 + v2 + v3 and writes it
   to the output folder.

A cold build is typically 20–60 seconds on a modern phone — it is a repack and a signature,
not a compile.

**Settings that behave differently:**

| Setting | On the Android editor |
|---------|----------------------|
| **Target platform** | Locked to Android |
| **Target ABI** | Locked to the ABI of the device — the template is the runtime this app was installed with |
| **Output** | `.apk` only; an `.aab` bundle is produced by Gradle and needs a desktop install |
| **Services** (Ads, IAP, Play Games, Consent, Review, Notifications, Bluetooth, Firebase, Saved Games, LAN) | Not offered — each one adds a Play/Firebase dependency and manifest entries that only the Gradle build can produce. Build the game once from a desktop install when you need them |
| **Extra Permissions** | Not offered, for the same reason |
| **Signing** | Automatic, and checked before the build starts. If no keystore is set when you press **Build**, the editor creates a development one (PKCS#12, RSA-2048, 30 years) in `IceBoxKeystores/`, fills the Signing fields with it and keeps building — the same thing a desktop build does with the debug key, so an APK is always installable. Passwords are never written to disk, so the password box is empty again in the next session: a keystore the editor created itself is reopened on its own, while a keystore whose password you chose wants that password typed again before the build. **Generate keystore…** makes one up front, and a keystore made by `keytool` on a PC works too, as long as it is PKCS#12 — JDK 9+ writes that by default; the old JKS format cannot be read on Android at all, so convert it first with `keytool -importkeystore -srckeystore key.jks -destkeystore key.jks -deststoretype pkcs12`. If the keystore cannot be opened the build stops right there and the log names the reason, instead of failing minutes later at the signing step. Use your own keystore for anything you publish |
| **Deep Link URL Scheme** | Works; left empty it falls back to the package name, as on desktop |
| **Everything else** | Identical: game name, icon, version, orientation, min/target SDK, publisher, cook settings, plugins and mods |

**Where builds land.** `/storage/emulated/0/IceBoxEngine/IceBoxBuilds/<Name>-<version>-<Config>-Android-<abi>/`
by default — a folder any file manager opens. The **Output Path** field takes any folder, and the
`…` button next to it opens the system folder picker.
After a successful build the dialog shows two extra buttons:

* **Install APK** — hands the file to the system installer. Android asks once for permission
  to install apps from IceBoxEngine; this is the ordinary "unknown sources" prompt every
  sideloaded APK gets.
* **Share APK** — sends it to any other app: a messenger, a cloud drive, or your PC over a
  cable or Wi-Fi share.

**Moving a project between the phone and a PC.** The same dialog carries a **Project Export**
section that does not depend on a build and is available at any time:

* **Export Project (.zip)** packs the whole project you have open — scenes, assets, scripts,
  `Config/`, the project's `Plugins/` and `Mods/`, the `.iceproject` and everything else in the
  folder — into the folder shown in **Export Folder** (`IceBoxExports/` by default; the `…`
  button picks any other one) as `<Project>-<date>.zip`, and drops a second copy into the
  phone's **Downloads** folder.
  Only regenerable clutter is left out: `.git`, `.svn`, `.hg`, `.vs`, `.gradle`, `.cache`,
  `__pycache__`, `node_modules` and `*.pyc` / `*.pyo`. Nothing else is filtered, and the
  archive holds one top-level folder named after the project.
* **Share Project .zip** sends that archive straight to a messenger, a cloud drive or your PC.

On Android 10 and newer the Downloads copy needs no permission at all. On Android 8 and 9 the
app asks for storage access the first time; until you grant it the archive still lands in
`IceBoxExports/` and **Share Project .zip** still works.

Unpack it anywhere on the PC and add the folder from the desktop launcher — it is an ordinary
project folder. Coming back the other way, zip the project folder on the PC, copy the `.zip` to
the phone, and use **Import Project (.zip)…** on the launcher's *My Projects* tab: it unpacks
into `IceBoxProjects/`, refuses an archive that holds no `.iceproject`, never writes outside the
destination folder, and adds the result to the project list ready to open. If a folder of that
name already exists the import lands beside it as `<Name>-2`, so nothing is ever overwritten.
The archive is read straight from wherever you picked it — nothing is copied first — and the
launcher stays responsive while it unpacks. Archives made by the macOS Finder are fine too: its
`__MACOSX` folder and `.DS_Store` files are left out.

**Plugins with native code.** An on-device build packages every enabled plugin's assets,
scripts and descriptors, but it cannot compile a plugin's native library — there is no
compiler on the device. What it can do is ship a library that was built beforehand: the
`.so` files under a plugin's `Binaries/Android/<ABI>/`, which the desktop Plugin Builder
(`Tools/PluginBuilder/build_plugins_android`) produces, go into the APK for every ABI the
runtime template carries. When an enabled plugin has native sources but no such library, the
build log says so by name and carries on; build the plugin's Android library on a desktop, or
build that game from a desktop install.

**Where your files live.** Everything you work with sits in ordinary shared storage, so a file
manager on the phone and a PC over USB both reach it without special tools:

```
/storage/emulated/0/IceBoxEngine/
├── IceBoxProjects/      # your projects — the launcher's default location
├── IceBoxBuilds/        # built APKs
├── IceBoxKeystores/     # signing keystores generated on the device
├── IceBoxExports/       # screenshots, console logs and exported project archives
├── UserData/            # launcher project list, editor preferences and a copy of the activation
└── Saved/CrashReports/  # crash reports of the editor itself, newest 15 kept

Android/data/com.iceboxengine.editor/files/
└── Engine/              # engine data unpacked from the APK on first run (Config, Content, Documentation, Plugins, Mods, the runtime template)
```

**If the editor itself crashes.** The report is written to
`IceBoxEngine/Saved/CrashReports/` first, then a dialog names that exact file and offers to
send it to the engine developers in one tap. Decline and nothing leaves the device — the
`.txt` stays there for you to read or forward yourself. It is a plain folder in shared
storage, so any file manager opens it.

The shared folder needs **All Files Access**, which the app asks for on first start — the
launcher opens once you have answered — and the launcher keeps an **Allow All Files Access…**
button on its *My Projects* tab while the permission is missing. Without it everything falls
back into `Android/data/com.iceboxengine.editor/files/` (`UserData/` included), and the launcher
also lists the projects stored there, so nothing is lost either way. Granting the permission
later switches over as soon as you come back: the launcher reloads itself on the shared folder
and moves the project list and preferences over from `Android/data/…/UserData/`.

`Engine/` is re-unpacked whenever the app is updated, so nothing inside it is yours to keep:
your editor preferences - language, font, theme and the renderer that was picked - live in
`UserData/Config/Engine.json` beside the launcher's project list, and survive every update and
an uninstall as well. Everything outside `Engine/` is yours and is never touched.

---

## 9. Asset cooking

Enable **Cook Assets** to convert raw media into compact, runtime-friendly forms before
packaging — dramatically reducing build size while runtime loaders stay unchanged. The
cook settings appear in the dialog when enabled.

| Media | Options |
| ----- | ------- |
| **Texture Format** | **PassThrough** (copy raw PNG/JPG), **WebP** (lossy, ~80% smaller), **KTX2 UASTC** (GPU-compressed, high quality), **KTX2 ETC1S** (GPU-compressed, small), **WebP Lossless**. The lossy formats share a **Quality** 1–100 (default 80). |
| **Audio Format** | **PassThrough**, **Ogg Vorbis**, or **Opus**, with a **Bitrate** 32–320 kbps for the lossy options (96 good for SFX, 128–192 for music). A sound asset can override both for its own file. |
| **Video Format** | **PassThrough** or **VP9 (WebM)** at a chosen **CRF** (18 = high quality … 32 = smaller), with optional **max resolution** (Source/1080p/720p/480p), **max FPS** (Source/30/60), **strip audio**, and audio bitrate 64–320 kbps. |
| **Font Mode** | **PassThrough**, **Subset** (only glyphs declared in font sidecars), or **Auto-subset** (only printable ASCII and the glyphs the project's text actually uses — see **Font cooking** below). |
| **JSON Mode** | **PassThrough** or **Minify** (strip whitespace from `.json` and `.ice_*` sidecars). |

**Lossless guard:** with a lossy texture format selected, the cooker encodes each texture,
decodes the result back and compares it against the source. When the difference would be
visible — which is what lossy WebP and GPU block compression do to hard-edged pixel art —
that texture is stored losslessly instead, so cooked builds match uncooked ones pixel for
pixel. The summary line reports how many textures were **kept lossless**, and each one is
logged with its measured error. Override per texture with **Compression** in the texture
sidecar (`Lossless` to never compress, `Always Compressed` to skip the check).

**Audio cooking** keeps every file's name, so paths in sidecars, components and scripts stay
valid — the runtime recognises cooked Vorbis or Opus data by its contents, not by the
extension. Both encoders end the clip where the source ends instead of padding the last block
with silence, so a cooked loop does not gain a gap. Opus always stores 48 kHz audio: sources at
other rates are resampled with a high-quality filter at cook time, and a 48 kHz output
device (the default **Sound Quality**) plays it with no resampling at all. Opus is encoded
with unconstrained VBR at the highest encoder complexity, so the selected bitrate is an
average and transients get the bits they need. Whatever the format, short sounds are decoded
into memory when they load and long ones are streamed, unless the sound asset's **Load Mode**
says otherwise ([Engine → 6](Engine-EN-DOC.md#6-the-audio-engine)).
Audio cooked by an earlier engine version is re-encoded once, on the next cook.

**Per-sound overrides.** **Cook Format** and **Cook Bitrate** in a sound asset's
*Loading & Cooking* section (Sound Settings or the Property Matrix) replace the build's audio
format and bitrate for that one file — keep a short UI click as a lossless original, or give the
music a higher bitrate. The files listed as **Variations** of a sound are cooked with that
sound's override, and changing an override re-cooks the file on the next build.

**Font cooking.** **Subset** keeps the glyphs of the ranges declared in each font's
`.ice_font` (Char Range plus Additional Ranges). **Auto-subset** keeps only printable ASCII,
the "…" that ends text cut by an **Ellipsis** overflow and the characters the project's text uses
(markup tags are plain ASCII): the cooker reads every string in localization
tables, widgets, views, cinemas, classes, levels, behavior trees and `.json` files, the
string literals of Lua — `.lua` scripts and the scripts stored in classes, widgets and
levels (comments are skipped, escapes such as `\u{…}` are decoded) — and `.txt` and `.csv`
files. Text that only exists while the game runs — console output, player names, chat — is
invisible to that scan: tick **Keep Ranges in Auto-subset** in the Font Editor of the font
that shows it, and that font keeps its declared ranges on top of the used characters.
Editing a font sidecar re-cooks that font; with Auto-subset, text that brings new
characters re-cooks every font on the next build.

**Platform restrictions:** WebP textures are not available on the **iOS** and **Web**
runtimes, and VP9 video is not available on **iOS** (AVFoundation decodes H.264/HEVC only)
or on the **Xbox consoles** — the **Xbox One** and **Xbox Series X|S** device families, whose
runtime plays video through Media Foundation (H.264/HEVC in MP4 with AAC-LC or AC-3 audio);
those are forced to PassThrough, so ship MP4 videos for those targets. The **PC** device
family of an Xbox build (`Gaming.Desktop.x64`) decodes through FFmpeg like Windows and keeps
VP9. **KTX2** requires a desktop x86/x64 runtime
(Windows/Linux, or macOS Intel) because it needs the Basis Universal transcoder, which has
no arm64 vcpkg port, so arm64 desktop targets are excluded too — on other
targets it falls back to WebP, or to PassThrough where WebP is unavailable too. The dialog
enforces all of this automatically: unsupported entries are hidden or disabled, an orange
note explains the substitution, and **your stored preference is kept** so switching back to
a capable platform restores it. A Web build with PassThrough video also gets an
informational note: H.264/MP4 sources will not play in Chromium builds without proprietary
codecs (most Linux browsers), so pick VP9 for portable Web video.

The cooker is **cache-aware** — the per-build cache lives in
`Saved/CookCache/<GameName>_<Platform>.json`, so only changed inputs are re-cooked — runs
across **parallel workers** (as many as the machine has hardware threads by default), and
mirrors deletions: files that disappeared from the source are removed from the cooked
directory. The final log line reports cooked / pass-through / cached / kept-lossless /
failed counts and the total byte savings; **any failure aborts the build**. The inputs to
cooking are the **sidecars** you author in the Content Browser (texture sRGB/max-size,
font glyph ranges, etc.) — see [Assets & Content Browser](Assets-EN-DOC.md).

> For **mobile/web** builds, cooking runs *before* the build script and the cooked
> `Saved/Cooked/<tag>/Content` directory is fed into the build (so cooked assets are
> embedded). Because those targets embed the whole project root, the cooker also stages
> `Config/`, `Plugins/`, `Mods/`, `LICENSE.txt` and the `.iceproject` file next to the
> cooked content. For **desktop**, cooking runs during the packaging step instead, and the
> cooked tree is what gets copied (and packed) into the output.

> Folders of DLC marked **Exclude from the base game build** are skipped by the game's cook
> on every platform; the DLC Packager cooks them itself
> ([15.2](#152-output-and-packaging)).

---

## 10. Distribution: manifest, packing & installers

For **Windows / Linux / macOS**, a **Distribution** section provides the final packaging
options. On Windows and Linux it also holds **Keep Player Data in the User Folder**
([7.5](#75-where-a-shipped-game-keeps-its-player-data)), and on Windows, Linux and macOS
**Protect Content** sits under **Pack Content** ([10.2](#protect-content)).

### 10.1 Build manifest

**Generate Manifest** writes `game_manifest.json` next to the build, containing the game
name, version, build date, config, platform, whether the content is packed, and an entry
for **every file** with its **SHA-256 hash** and size (plus totals). Useful for store
deployment, patching, and integrity checks. It is generated *after* packing, so it
describes what actually ships.

### 10.2 Packing content (IcePak)

**Pack Content** packs the entire `Content/` tree into a single **`Content.icepak`**
archive, reducing file clutter and protecting assets from casual modification. The
runtime mounts the pak through the [IceVFS](Assets-EN-DOC.md#24-the-virtual-file-system-icevfs)
so loaders are unchanged.

| Option | Meaning |
| ------ | ------ |
| **Max Pak Size (MB)** | Split into `Content_0.icepak`, `Content_1.icepak`, … when the total exceeds this. `0` = single file. |
| **IcePak Compression Level** | **zstd** level **1–22**: 1 = fastest, 3 = default (balanced), 19 = high (~10–15% smaller, slow), 22 = maximum (very slow). |

Before packing, the editor **resolves asset redirectors**: every reference in the staged
content is rewritten to the final path (following redirect chains), so nothing in the
shipped pak depends on the redirectors. After the pak is written successfully the **loose
`Content/` folder is removed** — if packing fails the loose files are kept, so a failed pak
never produces a contentless build. On macOS the pak lands inside `Contents/Resources/`.

**IcePak format:** a simple indexed archive (magic `ICEPAK01`, version 1) with per-entry
path, offset, original & compressed sizes, and a compressed flag (zstd); a file that does
not compress is stored raw. Paks can be mounted in layers, so patch/DLC paks override base
content. A pak written with **Protect Content** is version 2, described below.

#### Protect Content

**Protect Content** (Windows, Linux and macOS; `BuildSettings.ProtectContent`) hides the game's
assets and code from standard tools. It needs **Pack Content** — without it the checkbox is greyed
out — and does three things:

* **Encrypts the paks.** `Content.icepak` and every `Content_N.icepak` part are written as IcePak
  version 2: the table of contents (paths, offsets, sizes) and the data of every file are encrypted
  with XChaCha20-Poly1305 (libsodium) under the game's content key, the data in authenticated
  chunks of 256 KiB. Neither the files nor their names can be read, and any change to the archive
  is detected. The encryption is deterministic: a file whose content did not change gets the same
  bytes in the next build, so a store patch carries only what really changed.
* **Compiles Lua to bytecode.** Every `.lua` file of `Content/`, scripts and data tables alike, is
  compiled to bytecode by the engine's own Lua 5.5 and packed under the same path. The bytecode
  keeps its debug information, so errors and tracebacks still name the file and the line
  (`Content/Scripts/Game/App.lua:42: …`). A file that does not compile stops the build, and the log
  lists every such file. With **Auto-subset** fonts the glyphs are collected from the Lua sources
  before they are compiled ([Section 9](#9-asset-cooking)). Lua embedded in assets (class, widget,
  level and FX scripts) stays source text inside the encrypted pak.
* **Compiles the key into the game.** The build hands the key to the build script, which compiles
  it into the executable split into several masked parts rather than stored in one place. A build
  from the engine sources and a build with the installed engine's prebuilt cores do it the same way.

**The content key.** Ticking **Protect Content** creates the key once: 256 random bits in
`Config/ContentKey.json` of the project (`project.set_build_settings({'ProtectContent': True})`
does the same). The ID of the key is shown under the checkbox, written to the build log and into
the manifests of protected DLC; the key itself never is. The file never ships: from `Config/` a
build takes only `Engine.json`, `Plugins.json`, `Mods.json` and `CollisionGroups.json`. Keep it with
the project in git — a private repository: everyone who can read the key can decrypt the game — and
back it up. Scripts cannot touch it: during Play in the editor every function that takes a file path
from a script, `Content` included, refuses to read or write it, so a script or a mod being tested
can neither copy nor replace the key.

* **The key must not change once the game is out.** Every byte of a pak depends on it: with a new
  key every update downloads in full, and DLC packed with the old key no longer loads.
* **Without the file** a protected build or DLC packaging stops with an error instead of quietly
  making a new key, and the panel says so under the checkbox. Restore the file from git or a backup.
  Only before the release, when a new key costs nothing, untick and tick **Protect Content** to
  create one.

**At runtime** a protected game mounts only the paks packed with its key: an unencrypted `.icepak`,
or one packed with another key, placed next to it is skipped with a line in the log, so nobody
overrides the game's files with a pak of their own. Bytecode is accepted only from those paks —
by `require`, `loadfile`, `dofile` and worker modules, whatever mode a script passes, so scripts
need no changes; loose files, mods and saves stay Lua source, and scripts have no `string.dump`
([Lua API → Standard libraries](LuaAPI-EN-DOC.md#standard-libraries)). Scripts read the game's data
files from the encrypted pak with [`Content`](LuaAPI-EN-DOC.md#content--reading-the-games-own-files),
which never returns the pak's code, not even with **Content Reads Game Scripts** on: its `.lua` files
are refused, and `ReadJson` gives the data of its classes, widgets, levels and effects with the code
taken out, so no script, a mod included, can copy the game's code out of the pak. If the protected pak cannot
be written, the build stops and removes the loose `Content/` folder of its output, so no unprotected
content stays behind. Play in the editor works with the loose project files as before. Packed DLC
is protected with the same key while Windows, Linux or macOS is the target platform
([15.2](#152-output-and-packaging)).

> **What it protects against.** Protect Content keeps ordinary players and standard archive and
> text tools away from the game's files and code. It does not stop a determined attacker: the key
> is inside the executable, and the decrypted code lives in memory while the game runs.

### 10.3 Installers

**Create Installer** (Windows/Linux) produces a proper installer with uninstaller and
system registration, using **Homepage** and **Contact Email** metadata. The game icon
([7.7](#77-game-icon)) and the project's `LICENSE.txt` are passed to the script
automatically: the Windows installers get `game_icon.ico` with all of its sizes for the
setup wizard, the uninstaller, the shortcuts and the entry in Add/Remove Programs, and the
Linux packages get the whole `hicolor` set from 16 to 512 px for the menu entry, the
`.AppImage` file and its desktop integration:

* **Windows** — an **NSIS `.exe`** installer, an **`.msi`** Windows Installer package, or
  **both**, picked with the **Windows Package Format** dropdown that appears under the
  checkbox. Either way it invokes `create_game_installer_windows.bat` (`.sh` on non-Windows
  hosts).
* **Linux** — a **`.deb`** package, an **`.AppImage`**, or **both**, picked with the
  **Linux Package Format** dropdown that appears under the checkbox. Either way it invokes
  `create_game_installer_linux.*` (on Windows hosts that runs through WSL).

**Windows Package Format** is remembered in `Config/Editor.json` as
`BuildSettings.WindowsPackageFormat` (`0` = `.exe`, `1` = `.msi`, `2` = both) and reaches
the script as `--format exe|msi|both`.

* **`.exe`** (needs NSIS, with CPack's NSIS generator as a fallback) — the classic setup
  wizard: welcome, license, destination folder, a component list (core files, desktop
  shortcut, Start-menu shortcuts), progress, and a *Launch* checkbox at the end that starts
  the game without administrator rights. It elevates itself through UAC, installs
  **per-machine** into `%ProgramFiles%\<Game Name>` (`%ProgramFiles(x86)%` for an x86
  build), puts the shortcuts on the desktop and in the Start menu of every user, and writes
  `HKLM\Software\<Game Name>` plus an Add/Remove Programs entry. Its uninstaller removes
  exactly the files it installed: the build script lists the game folder when it packs the
  installer, so files a player created next to the game survive unless the player asks for
  the player data to go too ([10.4](#104-uninstalling-what-happens-to-player-data)), and the
  folder itself goes only once it is empty. Installers from earlier engine versions put the
  game into `C:\Games\<Game Name>`, a folder the player can write to, so the game kept its
  saves next to itself; a new installer of that game offers the same folder again, and an
  update keeps those saves in place.
* **`.msi`** (needs the **WiX Toolset**) — a real Windows Installer package, the format
  managed deployment expects: `msiexec /i <package> /qn` installs it unattended,
  Group Policy and other management tools can push it, `winget` can wrap it, and Windows
  itself provides repair, modify and rollback. It installs **per-machine** into
  `%ProgramFiles%\<Game Name>` (`%ProgramFiles(x86)%` for an x86 build), offers the same
  three feature checkboxes, writes the same `HKLM\Software\<Game Name>` values the NSIS
  installer does, and registers an Add/Remove Programs entry carrying your icon, publisher,
  homepage and contact. Its dialogs come from WiX's *Mondo* dialog set (welcome, license,
  setup type, feature tree with a folder browser, progress, finish with a *Launch*
  checkbox), and it elevates itself through UAC, so it never has to be started "as
  administrator".

**What is worth knowing about the `.msi`:**

* Its **UpgradeCode** is derived from the game name and the target architecture, so a new
  build of the same game **upgrades** the previous install in place instead of stacking a
  second copy — while the x86, x64 and arm64 builds of the same game stay independent
  products that can live side by side. Re-installing the *same* version upgrades cleanly
  too, so repeated test installs never pile up.
* The **product version** Windows Installer compares is the first three numbers of your
  **Version Name** (`v1.2.3-beta` becomes `1.2.3`), clamped to MSI's own
  `255.255.65535` ceiling. A fourth field is ignored by MSI, so bump one of the first three
  for an upgrade to be recognised.
* **Empty folders** in the build output are recreated by the installer, and uninstall
  removes exactly what was installed — files a player created next to the game (saves,
  screenshots) survive, as they do with the `.exe` by default; the `.msi` never deletes
  them ([10.4](#104-uninstalling-what-happens-to-player-data)).
* Its component GUIDs are **deterministic**, derived from the same UpgradeCode, so two
  builds of the same game produce packages Windows Installer can reason about instead of
  a fresh set of unrelated components every time.
* Its **code page** follows the product name. A name that fits Latin-1 keeps the usual
  `1252`; anything else — Cyrillic, Greek, Polish, Japanese — makes the step pick the ANSI
  code page that can carry it, because Windows Installer summary information cannot be
  stored as UTF-8. The log names the code page whenever it is not `1252`.
* The two shortcut components deliberately key off `HKLM`, because a per-machine install
  puts its shortcuts on the **All Users** desktop and Start menu. `ICE38`, `ICE43` and
  `ICE57` flag that pattern anyway — they assume those folders are per-user — so the WiX 3
  path suppresses exactly those three, together with `ICE61`, which only fires because
  re-installing the same version is deliberately allowed.

**The MSI step finds its own toolchain.** It looks for WiX in this order: `$ICE_WIX`, `wix`
on `PATH`, the per-user .NET tools folder, the engine's own cache, and finally a **WiX 3**
installation (`%WIX%`, `PATH`, `C:\Program Files (x86)\WiX Toolset v3.*` — that path uses
`heat` to harvest and `candle`/`light` to build). If none of them is there and the .NET SDK
is installed, **WiX 5** is fetched once into `%LOCALAPPDATA%\IceBoxEngine\wix`
(`~/.cache/IceBoxEngine/wix` on Unix) and reused by every later build. WiX 6 and newer are
used when they are **already** installed and their Open Source Maintenance Fee EULA has been
accepted; the engine never installs those itself, and it skips a WiX 6/7 whose EULA is still
unaccepted rather than failing deep inside the build. WiX's UI and utility extensions are
added to the per-user extension cache the same way — if they cannot be fetched, the package
still builds, it just falls back to the plain Windows Installer progress UI and drops the
*Launch* checkbox.

| Variable | Effect |
| -------- | ------ |
| `ICE_WIX` | Path to `wix.exe` (WiX 4+) or to a WiX 3 `bin` folder, used instead of searching. |
| `ICE_WIX_NO_DOWNLOAD=1` | Never download anything. Packaging then needs a WiX already on the machine. |
| `ICE_STAGING_ROOT` | Where WiX stages its intermediates and cabinets, for when `%TEMP%` is too small. |

**Linux Package Format** is remembered in `Config/Editor.json` as
`BuildSettings.LinuxPackageFormat` (`0` = `.deb`, `1` = `.AppImage`, `2` = both) and reaches
the script as `--format deb|appimage|both`.

* **`.deb`** (needs `dpkg-deb`, with CPack's DEB generator as a fallback) — the game lands
  in `/opt/<Game Name>`, with a launcher on `PATH` as `/usr/bin/<package-name>`, a menu
  entry in `/usr/share/applications`, the icon at every size from 16 to 512 px in the hicolor theme and the license
  as `/usr/share/doc/<package-name>/copyright`. The package name is the game name reduced
  to a Debian-legal form (lowercase, `a-z0-9+.-`), and the control version is the build
  version with any leading `v` stripped. Removing the package also clears `/opt/<Game Name>`.
  The player cannot write there, so the game keeps saves, config and mods in
  `~/.local/share/<Publisher>/<Game Name>/` ([7.5](#75-where-a-shipped-game-keeps-its-player-data)),
  and they survive an uninstall unless the player answers *Yes* when the removal asks about
  them ([10.4](#104-uninstalling-what-happens-to-player-data)).
* **`.AppImage`** — one portable, self-contained file that runs on any reasonably modern
  distribution without being installed: the player only has to make it executable. Inside
  it is an AppDir whose `AppRun` `cd`s into the payload and starts the game exactly the way
  the `.deb` launcher does, next to a `.desktop` entry and the icon — every size from 16 to
  512 px in its `hicolor` folder, 256×256 as the AppImage's own icon — so desktop
  integration tools can add a menu entry. An AppImage is mounted **read-only**, so the
  runtime falls back to `~/.local/share/<Publisher>/<Game Name>/` for saves, config and the
  player's `Mods/` folder — the same place a `.deb` installed under `/opt` uses
  ([7.5](#75-where-a-shipped-game-keeps-its-player-data)).
  An icon is mandatory for an AppImage, so a build without one gets the engine's default
  logo instead of failing.

The package is written **next to** the output folder — the output folder's own name plus
`-Setup.exe`, `-Setup.msi`, `-Setup.deb` or `.AppImage`:

```text
<Output>/<Name>-<version>-<Config>-Windows-<arch>-Setup.exe
<Output>/<Name>-<version>-<Config>-Windows-<arch>-Setup.msi
<Output>/<Name>-<version>-<Config>-Linux-<arch>-Setup.deb
<Output>/<Name>-<version>-<Config>-Linux-<arch>.AppImage
```

Once **every** requested package exists, the staged build folder is **deleted**, because the
packages now contain everything. If any of them fails — including one half of *both* — the
loose build is kept, the log names the file that was not produced, and whatever did get
built stays where it is.

**Size limits are checked before packing.** A **Windows** installer — `.exe` and `.msi`
alike — cannot exceed **2 GB**, and no single file inside it may reach 2 GB either. The
script measures your game folder first, picks the compression mode that fits, and — if no
mode could work — refuses up front and names the file that is too large, instead of failing
deep inside the packing step.

**Linux packages** have no such ceiling, but both formats are staged through a temporary
copy, so the script checks that the staging filesystem has room: `/tmp` is a RAM-backed
`tmpfs` on many distributions and is easy to fill with a large game. Set
**`ICE_STAGING_ROOT`** to point staging somewhere else. When you package **from a Windows
host** (through WSL), staging deliberately lands on the WSL filesystem rather than on `C:`,
because a mounted Windows drive cannot carry the POSIX permission bits a package needs — so
`ICE_STAGING_ROOT` must name a Linux-native directory in that case, not a path under
`/mnt/`:

```bash
export ICE_STAGING_ROOT=$HOME/.cache/icebox-stage
```

Either way the staged tree is given package-correct ownership and permissions, so a package
built from Windows is as correct as one built on Linux. Choosing **both** stages the payload
twice, one format after the other, and frees each staging tree as soon as its package is
written, so peak disk use stays at roughly one copy.

**AppImage packing needs a packer, and finds one on its own.** The script looks for
`appimagetool` in this order: `$ICE_APPIMAGETOOL`, `appimagetool` on `PATH`,
`Tools/BuildSystem/BuildGame/Templates/Linux/appimagetool-<host-arch>.AppImage`, then the
per-user cache. If none is there it packs with **`mksquashfs`** (`squashfs-tools`) plus an
AppImage type-2 runtime resolved the same way — `$ICE_APPIMAGE_RUNTIME`, the
`Templates/Linux/runtime-<target-arch>` file, then the cache. Anything still missing is
downloaded once into `~/.cache/IceBoxEngine/appimage/` and reused by every later build, and
if one packer fails the other is tried before the step gives up:

| Variable | Effect |
| -------- | ------ |
| `ICE_APPIMAGETOOL` | Absolute path to an `appimagetool` binary or AppImage to use instead of searching. |
| `ICE_APPIMAGE_RUNTIME` | Absolute path to an AppImage type-2 runtime for the **target** architecture. |
| `ICE_APPIMAGE_NO_DOWNLOAD=1` | Never download anything. Packaging then works fully offline, provided the tools sit in `Templates/Linux/`, in the cache, or on `PATH`. |
| `ICE_APPIMAGE_COMP` | squashfs compression (`gzip`, `zstd`, `xz`, `lzo`, `lz4`). Left unset, `appimagetool` keeps its own default and the `mksquashfs` path uses `gzip`, which every AppImage runtime ever shipped can read; `zstd` is smaller and faster to decompress where the tooling supports it. Ignored when the chosen packer cannot do it, in which case the first supported compressor is used. |

Cross-architecture packing works too: `appimagetool` runs as a host binary while the
runtime that gets embedded is the one for the **target** arch (`x86_64`, `i686`, `aarch64`),
so an x64 machine can produce an arm64 `.AppImage`.

**macOS** has its own two options in the macOS section, applied after the bundle is
re-signed:

* **Create .dmg** — a drag-install disk image built with `hdiutil` containing the `.app`
  and an `/Applications` symlink, signed with your identity when one is set.
* **Create .pkg Installer** — a real installer produced by `create_game_installer_macos.sh`
  (needs the Xcode Command Line Tools: `pkgbuild`/`productbuild`) that installs into
  `/Applications`, shows your license and adds a Desktop shortcut. It is written as
  `<Name>-<version>-<Config>-macOS-<arch>-Installer.pkg` and can be signed with the
  **Installer Signing Identity**.
* **Notarize** submits **each** artifact that was produced (the `.dmg`, the `.pkg`, or the
  `.app` when neither was requested) to `notarytool --wait` using your keychain notary
  profile, and staples the ticket on success.

### 10.4 Uninstalling: what happens to player data

What a game writes while it runs — saves, settings, mods, DLC, caches and crash reports
([7.5](#75-where-a-shipped-game-keeps-its-player-data)) — belongs to the player, so every
package keeps it by default and only the player can choose to delete it:

| Package | When the game is removed |
| ------- | ------------------------ |
| `.exe` | The uninstaller has a component list of its own, like the installer: the game itself (required, shown under its name) and **Player data**, which is unticked. Ticking **Player data** deletes the player data too. |
| `.deb` | Removing the package asks *Also delete the player data of …?* — the same kind of question the engine's own package asks — and the answer starts at *No*. *Yes* deletes the player data of the user who removes the package (with `sudo`, that is you). A removal that cannot ask — from a software center, or with `DEBIAN_FRONTEND=noninteractive` — keeps it. |
| `.msi` | Always keeps it. Windows removes an `.msi` from *Settings → Apps* without showing any page of the package itself, so there is nowhere to offer the choice. |
| `.AppImage` | Always keeps it. There is nothing to uninstall: deleting the file removes the game. |
| macOS (`.pkg`, `.dmg`) | Always keeps it. macOS has no uninstaller; the game goes by moving its `.app` to the Trash. |

Deleting player data removes exactly what the game creates: `Saves/`, `Saved/`, `Config/`,
`Mods/`, `Plugins/`, `DLC/`, `README.txt` and the profiler traces in `Tools/Helpers/`, then
every folder that became empty — the game's own folder, and its publisher folder unless
another game still keeps data there. The `.exe` clears both places the game can write to,
`%APPDATA%\<Publisher>\<Game Name>\` and the install folder; the `.deb` clears
`~/.local/share/<Publisher>/<Game Name>/`. Anything else in those folders — a file one of
the game's scripts wrote next to them — stays, and keeps its folder in place. A link inside
them (a junction or a symbolic link) is removed as a link, without touching what it points
to, and a folder that is itself a link is left alone. A silent uninstall
(`Uninstall.exe /S`) never deletes player data.

The packaging step finds the folder exactly the way the game does: it reads **Game Name**
and **Publisher** from the build's `game.json`, applies the same file-system rules
([7.5](#75-where-a-shipped-game-keeps-its-player-data)) and names the result in the log as
*Player data folder*. Where packaging runs in bash — on Linux, on macOS, and in WSL when a
`.deb` is made on Windows — it reads the file with `python3`; without it, only a `game.json`
in the layout the editor writes can be read, and if the name cannot be read the `.exe`
option clears only the install folder and the `.deb` is built without the question — the
log warns about it either way. A game whose name gives no folder name keeps
its data in the folder it shares with games built by older engine versions, and no
uninstaller deletes that one. An `.exe` built by CPack's NSIS generator — the fallback when
`makensis` is missing — has no component list on its uninstaller and keeps player data.

---

## 11. What happens when you click Build

1. **Validation** — game name and output path must be set, and the start level is resolved
   ([7.1](#71-common-settings)): a fixed start level that is not chosen or whose file is
   missing stops the build here. The build's own folder, `<Output Path>/<Base>`
   ([13](#13-build-output-locations)), is cleaned and recreated.
2. **Script & artifact names** are chosen for the platform (e.g. `build_windows.bat`,
   runtime `IceBoxEngineRuntime.exe`, game file `<Name>.exe`).
3. **Argument assembly** — all dialog settings become command-line flags (see
   [Section 12](#12-build-scripts-reference)); keystore passwords go through temp files, and so
   does the content key of a build with **Protect Content**, whose `Config/ContentKey.json` is checked
   before the output folder is touched ([10.2](#protect-content)). The game icon is made here
   ([7.7](#77-game-icon)): the editor renders the platform's icon files into a temporary folder,
   passes them to the script and deletes the folder when the build ends; an icon that cannot be
   read stops the build.
4. **Pre-cook** (mobile/web, if Cook Assets is on) → cooked content directory; on failure
   the build aborts. Folders of DLC excluded from the base game
   ([15.3](#153-dlc-content-and-the-base-game)) are left out; when such folders exist and
   Cook Assets is off, a filtered copy of the content (`Saved/Staged/<tag>/Content`) is
   embedded instead of the project's own folder.
5. **Consolidate redirectors** so references resolve cleanly in the build.
6. **Run the build script** asynchronously — CMake configures and builds `IceBoxEngineRuntime`
   with your content; the dialog shows a live progress bar and a **Stop** button, and
   streams script output to the log.
7. **Collect output** — locate the built runtime (in `out/gamebuild/…`, or the per-user
   **GameBuilds** cache fallback) and copy it to your output folder as `<GameName>`
   (file or bundle, preserving symlinks for Apple bundles).
8. **Copy legal files** — the project's `LICENSE.txt`, plus the engine's
   `THIRD_PARTY_NOTICES.txt` and `ThirdPartyLicenses/` (also into `Contents/Resources/`
   for macOS).
9. **Stage content** — copy `Content/` (cooking it here on desktop), skipping the folders
   of DLC excluded from the base game.
10. **Write `game.json`** — game name, publisher, version, start scene, build config, build
    platform, the crash-report URL, the splash screen ([7.6](#76-splash-screen)) and, on Linux,
    the window icon's file name (`IconPath`). Skipped on iOS, where CMake writes it inside the
    signed bundle.
11. **Copy sidecar config** — `Config/Engine.json` plus `Plugins.json` / `Mods.json` /
    `CollisionGroups.json` (skipped where they are embedded instead: Web, Android, iOS;
    `Plugins.json` / `Mods.json` are also skipped when the matching **Include** option is
    off).
12. **Stage plugins & mods** — only the entries marked enabled in `Plugins.json` /
    `Mods.json` are copied, build junk (`Source/`, `build/`, `out/`, `.git/`, `*.obj`,
    `*.pdb`, `CMakeLists.txt`, …) is filtered out, and the freshly built plugin binaries
    (`.dll`/`.so`/`.dylib` + `plugin.json`) are overlaid on top. A plugin's `Binaries/`
    folder of game-platform libraries is not copied; on **Xbox**, the DLLs under
    `Binaries/Xbox/<family>/` of the device family being built replace the Windows DLLs of
    every plugin the build did not compile itself, and an Xbox One / Xbox Series build
    leaves out Windows DLLs it has no console build for. A plugin's editor-only data — its
    `Documentation/` folder and its `Config/Languages/` translations — is left out on every
    platform. Skipped entirely when
    **Include Plugins** / **Include Mods** is off, and for any plugin whose `plugin.json`
    declares `"EditorOnly": true`. Also skipped on the platforms whose build packages them
    itself: Web (plugins linked statically, plugin data and mods embedded into the `.data`),
    iOS (staged into the `.app`) and Android (bundled by Gradle).
13. **Patch `Config/Engine.json`** — set `Rendering.RenderBackend` for the chosen API and
    strip the `Editor` and `Network` sections, which are editor-only.
14. **Copy runtime dependencies** — Windows `.dll`s / Linux `.so`s from the build output
    (Python and pybind libraries excluded), and the icon: `game_icon.ico` on Windows,
    `icon.png` on Linux.
15. **Pack / codesign / manifest / installer** — per the Distribution options and, on
    macOS, the bundle re-sign followed by `.dmg` / `.pkg` / notarization. With **Protect Content**
    the Lua files of the staged `Content/` are compiled to bytecode before packing, and every pak
    written is opened again with the content key before the loose folder is removed.
16. **Finish** — report success (or clean up on cancel/failure).

## 12. Build scripts reference

The dialog invokes scripts in `Tools/BuildSystem/BuildGame/`. Each platform has a
`.bat` (Windows host) and `.sh` (Unix host) variant; `build_macos.bat` and
`build_ios.bat` are stubs that direct you to build on a Mac, and `build_xbox.sh` is the
stub in the other direction — Xbox is Windows-only.

| Script | Platform |
| ------ | -------- |
| `build_windows.bat` / `.sh` | Windows (`.sh` cross-compiles via MinGW) |
| `build_linux.bat` / `.sh` | Linux |
| `build_android.bat` / `.sh` | Android |
| `build_web.bat` / `.sh` | Web (Emscripten) |
| `build_macos.bat`* / `.sh` | macOS (*`.bat` is a stub) |
| `build_ios.bat`* / `.sh` | iOS (*`.bat` is a stub) |
| `build_xbox.bat` / `.sh`* | Xbox via the Microsoft GDK (*`.sh` is a stub) |
| `create_game_installer_windows.*` | NSIS `.exe` installer and/or `.msi` package |
| `create_game_installer_linux.*` | `.deb` package and/or `.AppImage` |
| `create_game_installer_macos.sh` | macOS `.pkg` installer |
| `create_game_package_xbox.bat` / `.sh`* | `MicrosoftGame.config`, store art and the `.msixvc` / `.xvc` package (*`.sh` is a stub) |
| `generate_keystore.bat` / `.sh` | Android release keystore (`keytool`) |

The scripts accept a consistent flag set assembled by the dialog. Common flags:

| Flag | Meaning |
| ---- | ------- |
| `--debug` / `--release` | Build configuration. |
| `--game-name "<name>"` | Product name. |
| `--icon "<path>"` | The icon. The editor passes the finished file of the platform ([7.7](#77-game-icon)): `game_icon.ico` (Windows, Xbox), `icon.png` (Linux), `AppIcon.icns` (macOS). Run by hand, the scripts also take any picture and convert it themselves — with ImageMagick, PowerShell or Python's Pillow on Windows, Linux and the Web, and with `sips` and `iconutil` on a Mac; Android and the Web make their whole icon set from it. Without the flag the engine logo is used. |
| `--backend <api>` | `OpenGL46`, `OpenGL33`, `Vulkan`, `D3D12` (Windows), `OpenGLES32`, `WebGL2`, `Metal` (macOS / iOS), `MetalANGLE` (macOS), `MetalMoltenVK`. |
| `--arch <arch>` | `x64`/`x86`/`arm64` (Windows, Linux), `x86_64`/`arm64` (macOS), or `wasm32`/`wasm64` (Web). |
| `--wasm64` / `--no-wasm64` | Web only: switch the memory model between Wasm64 (`-sMEMORY64`) and the default Wasm32. Same effect as `--arch wasm64` / `--arch wasm32`. |
| `--version "<v>"` / `--version-code <n>` | Version string / integer. |
| `--publisher "<name>"` | Publisher. |
| `--content-dir "<path>"` | Content to embed (raw or cooked). |
| `--content-key-source "<path>"` | Windows, Linux and macOS scripts: a C++ file with the game's content key, which the editor writes to a temporary file for a build with **Protect Content** ([10.2](#protect-content)) and deletes after the build. CMake copies it into the build tree as `IceContentKey.cpp` and compiles it into the executable (`-DICE_CONTENT_KEY_SOURCE`); without the flag the game gets no key and that copy is removed. |
| `--start-scene "<path>"` | Initial scene (Web/Android/iOS). |
| `--splash-path "<Content/...>"`, `--splash-image "<path>"`, `--splash-fit smart\|fill\|fit`, `--splash-background "#RRGGBB"`, `--no-splash-progress-bar` | The splash screen ([7.6](#76-splash-screen)) for the scripts that write `game.json` themselves. Android takes all but `--splash-image` (it reads the image from the packaged content), Web and iOS take all five, and the Xbox packaging script takes `--splash-image`, `--splash-fit` and `--splash-background` for `SplashScreenImage.png`. Without `--splash-path` the game has no splash screen. |
| `--clean` | Wipe the intermediate build directory first. |
| `--jobs <n>` | Parallel compile jobs. Defaults to an automatic value — see below. |
| `--target <name>` / `--with-editor` | Build a different CMake target / include the editor (desktop and Apple scripts). |
| `--no-plugins` / `--include-plugins` | Exclude / include `Plugins/` in the build. Forwarded to CMake as `-DICE_INCLUDE_PLUGINS=OFF\|ON`. Accepted by all seven platform scripts. |
| `--no-mods` / `--include-mods` | Exclude / include `Mods/` in the build. Forwarded to CMake as `-DICE_INCLUDE_MODS=OFF\|ON`. Accepted by all seven platform scripts. |

Plus platform-specific flags:

* **Android** — `--abi`, `--aab`, `--package-name`, `--orientation`, `--min-sdk`,
  `--target-sdk`, `--version-name`, `--permissions`, `--deep-link-scheme`,
  `--enable-ads`/`--admob-app-id`, `--enable-iap`, `--enable-play-games`/`--play-games-app-id`,
  `--enable-consent`, `--enable-review`, `--enable-notifications`, `--enable-bluetooth`,
  `--enable-local-network`, `--enable-firebase`, `--enable-saved-games`, `--keystore`,
  `--key-alias`,
  `--keystore-password`/`--keystore-pass-file`, `--key-password`/`--key-pass-file`,
  `--icon-res "<dir>"` (the launcher icons the editor made, as `mipmap-*` and `drawable-*`
  folders of an Android `res` tree; used instead of `--icon`) and `--notification-icon` (the
  `--icon-res` set has a notification icon: `game.json` gets `"NotificationIcon": true` and
  notifications show it).
* **Web** — `--renderer` (`webgpu`/`webgl2`), `--web3`/`--no-web3`,
  `--main-loop`/`--no-main-loop`, `--pthreads`/`--no-pthreads`, `--icon-dir "<dir>"` (the
  page's icons and `manifest.webmanifest` made by the editor, copied next to the page instead
  of being made from `--icon`).
* **macOS** — `--deployment-target`, `--bundle-id`, `--category`, `--codesign-identity`,
  `--hardened-runtime`, `--entitlements`, `--notarize`, `--notary-profile`, `--dmg`.
* **Xbox** — `--device-family desktop|xboxone|scarlett` on `build_xbox.bat`. The packaging
  script `create_game_package_xbox.bat` additionally takes `--game-dir`, `--game-name`,
  `--game-exe`, `--version`, `--device-family`, `--identity-name`, `--publisher-id`,
  `--publisher`, `--title-id`, `--store-id`, `--msa-app-id`, `--requires-live`, `--icon`,
  `--icon-background "#RRGGBB"` (the background color of the tiles in `MicrosoftGame.config`
  and behind the icon in `SplashScreenImage.png`; `#101418` when not given),
  `--splash-image`/`--splash-fit`/`--splash-background`,
  `--format layout|msixvc` and `--skip-art` (reuse the `Images/` set already in the layout
  instead of regenerating it). The editor calls it twice: once with `--format layout`
  before the build manifest is hashed, so `MicrosoftGame.config` and `Images/` are covered
  by it, and once with `--format msixvc --skip-art` afterwards when a package was asked
  for.
* **Installer scripts** — `--game-dir`, `--game-name`, `--game-exe`, `--version`, `--arch`,
  `--config`, `--publisher`, `--homepage`, `--contact-email`, `--icon`, `--license`, plus
  `--format exe|msi|both` on `create_game_installer_windows.*` and
  `--format deb|appimage|both` and `--icon-dir "<dir>"` (a `hicolor` set as `<size>.png`
  files, installed at every size it has instead of one 256×256 icon made from `--icon`) on
  `create_game_installer_linux.*`.
* **iOS** — `--bundle-id`, `--team`, `--code-sign-identity`, `--provisioning-profile`,
  `--deployment-target`, `--destination`, `--export-method`, `--no-ipa`, `--orientation`,
  `--requires-fullscreen`, `--entitlements`, `--app-icon`, `--launch-screen`,
  `--enable-game-center`, `--enable-iap`, `--enable-cloudkit`, `--enable-push`,
  `--enable-multicast`, `--enable-ads`/`--admob-app-id`, `--uses-non-exempt-encryption`,
  `--deep-link-scheme`, `--local-network-usage`, `--usage-descriptions`,
  `--crash-report-url`.

### Parallel compile jobs

Every build script picks its own job count at startup, so a 24-core workstation is not
throttled and a small laptop is not driven into swap. The value is resolved in this order:

1. An explicit `--jobs <n>` on the command line.
2. The standard `CMAKE_BUILD_PARALLEL_LEVEL` environment variable, if it holds a positive
   integer. Useful for CI, where the runner already knows its own budget.
3. Automatic: `min(logical cores, total RAM in MB / 1536)`, never below `1`.

The RAM term is what protects small machines: compiling is memory-hungry, so a
machine with many cores but little memory would otherwise thrash. Detection works on
Windows, Linux and macOS and honours container CPU/memory limits; if nothing can be
detected, the scripts fall back to `4` jobs.

Set `ICE_BUILD_MB_PER_JOB` to change the memory budget per job (default `1536`, minimum
`256`) — lower it to use more cores, raise it if a build ever runs out of memory.

Driving CMake yourself rather than through the scripts (Visual Studio, VS Code CMake
Tools, a hand-written `cmake --build`) uses the generator's own default instead; export
`CMAKE_BUILD_PARALLEL_LEVEL` to pin it. An installed engine carries no `CMakePresets.json`
— the presets describe how the engine itself is built from source, which an installed
engine cannot do, so the Build Game scripts are the supported path.

**What a build script does** (Windows example): initializes the MSVC environment
(`vcvarsall`), locates **vcpkg**, requires **CMake** + **Ninja**, configures the engine
with `ICE_RUNTIME_BUILD=ON` (editor and Python off), Tracy on for Debug / off for Release,
and your content/version/backend options, builds the `IceBoxEngineRuntime` target, and writes
the result to `out/gamebuild/Windows-<arch>-<config>/bin/Windows/IceBoxEngineRuntime.exe`.

The render backend is patched into the build's `Config/Engine.json` as
`Rendering.RenderBackend`:

| Value | Backend | Written for |
| ----- | ------- | ----------- |
| `0` | OpenGL 4.6 | Windows / Linux (default) |
| `1` | WebGL 2.0 | Web (embedded, not patched) |
| `2` | OpenGL ES 3.2 | Android (embedded, not patched) |
| `3` | OpenGL 3.3 | Windows / Linux |
| `4` | Metal via ANGLE | macOS |
| `5` | Vulkan | Windows / Linux / Android |
| `6` | Metal via MoltenVK | macOS / iOS |
| `9` | Direct3D 12 | Windows |
| `10` | Metal (native) | macOS / iOS |

> The build scripts can also be run **manually** from a terminal with these flags, which
> is handy for CI. If the engine root is read-only, builds fall back to a per-user cache
> (`%LOCALAPPDATA%\IceBoxEngine\GameBuilds` / `~/.cache/IceBoxEngine/GameBuilds`), and the
> editor looks there too when collecting the output.

## 13. Build output locations

The intermediate build trees live in `out/` under the engine folder — or, when the engine
folder is read-only (a system-wide install), in the per-user cache
(`%LOCALAPPDATA%\IceBoxEngine\GameBuilds\` on Windows, `~/.cache/IceBoxEngine/GameBuilds/`
elsewhere) under the same sub-folders. You never need to open them: the editor collects the
result into your **Output Path**.

| Platform | Built runtime location (intermediate) |
| -------- | ------------------------------------- |
| Windows | `out/gamebuild/Windows-<arch>-<config>/bin/Windows/IceBoxEngineRuntime.exe` |
| Linux | `out/gamebuild/Linux-<arch>-<config>/bin/Linux/IceBoxEngineRuntime` |
| macOS | `out/gamebuild/macOS-<arch>-<config>/bin/macOS/IceBoxEngineRuntime.app` |
| iOS | `out/gamebuild/iOS-arm64-<sdk>-<config>/bin/iOS/…` (`<sdk>` = `iphoneos` or `iphonesimulator`) |
| Web | `out/build/Web/bin/Web/<Name>-<version>-<config>-Web-wasm32.html` (wasm64: `out/build/Web-wasm64/bin/Web/…-Web-wasm64.html`) |
| Android | `out/gamebuild/Android/project/app/build/outputs/apk(\|bundle)/<config>/app-<config>.apk\|.aab` |
| Xbox | `out/gamebuild/Xbox-<family>-<config>/bin/Xbox/IceBoxEngineRuntime.exe` (`<family>` = `Desktop`, `XboxOne` or `Scarlett`) |

The finished product is copied into a subfolder of **your chosen Output Path**, alongside
`game.json`, `LICENSE.txt`, `THIRD_PARTY_NOTICES.txt`, `ThirdPartyLicenses/`, `Config/`,
`Content/` (or `Content.icepak`), the enabled `Plugins/`, `Mods/`, and
`game_manifest.json` as applicable. Both the folder and the artifacts are named on the way,
and the folder name — written `<Base>` below — is the same on every platform:

`<Base>` = `<GameName>-<version>-<Config>-<Platform>-<arch>`

| Platform | Output subfolder | What lands inside |
| -------- | ---------------- | ----------------- |
| Windows | `<GameName>-<version>-<Config>-Windows-<arch>` | `<GameName>.exe` (installer `<Base>-Setup.exe` and/or `<Base>-Setup.msi` goes one level up) |
| Linux | `<GameName>-<version>-<Config>-Linux-<arch>` | `<GameName>` (installer `<Base>-Setup.deb` goes one level up) |
| macOS | `<GameName>-<version>-<Config>-macOS-<arch>` | `<GameName>.app`, plus `<Base>.dmg` and `<Base>-Installer.pkg` |
| iOS | `<GameName>-<version>-<Config>-iOS-arm64` (`…-iOS-Simulator-arm64` for the simulator) | `<Base>.app`, or `<Base>.ipa` when creating an IPA |
| Android | `<GameName>-<version>-<Config>-Android-<abi>` | `<Base>.apk` (or `<Base>.aab`) |
| Web | `<GameName>-<version>-<Config>-Web-<mem>` (`<mem>` = `wasm32` or `wasm64`) | `<Base>.html` + `<Base>.js` / `.wasm` / `.data` |
| Xbox | `<GameName>-<version>-<Config>-Xbox-<family>` | `<GameName>.exe`, `MicrosoftGame.config`, `Images/` (package `<Base>.msixvc` or `<Base>.xvc` goes one level up) |

So the folder name is the build's full identity — game, version, configuration, platform
and architecture — and **every distributable inside it repeats that name**: the Android
`.apk`/`.aab`, the iOS `.app`/`.ipa`, the whole Web file set, the macOS `.dmg`/`.pkg` and
the Windows/Linux installer written one level up. Nothing can be confused with a build
from another version, configuration, ABI or memory model, and none of them overwrite each
other.

The only names deliberately kept clean are the ones a **player** launches after
installing — `<GameName>.exe`, the Linux binary and `<GameName>.app`. Those become the
installed program: their names end up in Start-menu shortcuts, the `.deb` launcher,
`/Applications` and the window title, so they carry the product name and nothing else.

The [DLC Packager](#15-dlc-packaging) writes into the same build folder by default —
`<Base>/DLC/` — so a DLC lands next to the game it was made for. Keep in mind that the next
game build wipes that folder.

If the intermediate isn't found in `out/`, the per-user **GameBuilds** cache is checked.
Installers are written one level up, next to the build folder — see
[10.3](#103-installers).

## 14. Toolchain prerequisites

**Build Game** compiles the game on your own machine: the platform's build script links your
content, scripts and plugins against the prebuilt engine cores with that platform's native
toolchain. The toolchains do not ship with the engine — install them once on every machine you
build on, and only for the targets you actually build. The Android editor needs none of this:
it repacks the runtime template that ships inside its APK
([8.8](#88-building-on-android-itself)).

Which host builds which target:

| Target | Windows host | Linux host | macOS host |
| ------ | :----------: | :--------: | :--------: |
| **Windows** | ✅ MSVC | ✅ MinGW-w64 cross-compile | ❌ |
| **Linux** | ✅ inside WSL2 | ✅ | ❌ |
| **Android** | ✅ | ✅ | ✅ |
| **Web** | ✅ | ✅ | ✅ |
| **macOS / iOS** | ❌ | ❌ | ✅ |
| **Xbox** | ✅ | ❌ | ❌ |

What each target needs on top of the common tools of [14.1](#141-common-tools-cmake-ninja-and-vcpkg):

| Platform | Required tools |
| -------- | -------------- |
| **Windows** | **Visual Studio 2026** (MSVC v145) or newer with the **Desktop development with C++** workload — the engine cores are built with it, and an older linker cannot link them. arm64 games also need the **MSVC v145 - VS 2026 C++ ARM64/ARM64EC build tools** component. ImageMagick optional (better PNG→ICO). **NSIS** for `.exe` installers and the **WiX Toolset** for `.msi` packages — a missing WiX is downloaded and cached automatically unless `ICE_WIX_NO_DOWNLOAD=1`. **From a Linux host** the same target is a MinGW-w64 cross-compile instead ([14.3](#143-linux-host-and-wsl2)). |
| **Linux** | GCC/Clang plus the system development libraries of [14.3](#143-linux-host-and-wsl2). `dpkg-deb` for `.deb` packages; `appimagetool` or `squashfs-tools` for `.AppImage` — whichever is missing is downloaded and cached automatically unless `ICE_APPIMAGE_NO_DOWNLOAD=1`. **From a Windows host** the build runs inside a **WSL2** distribution, which needs the same setup as a Linux machine. |
| **Android** | **Android SDK** (platform 37, build-tools, platform-tools), **NDK 29**, **JDK 25** — see [14.5](#145-android-sdk-ndk-and-jdk). Gradle 9.7.0 is downloaded automatically. |
| **Web** | **Emscripten SDK**; a **wasm64** build also needs **Node.js 24+** — see [14.6](#146-emscripten-web). |
| **macOS / iOS** | A **macOS** host with **Xcode 15+** (and its command-line tools — `pkgbuild`/`productbuild` for `.pkg`, `notarytool` for notarization). iOS additionally needs a development team / signing assets for device builds & IPAs — see [14.4](#144-macos-host-macos-and-ios-games). |
| **Xbox** | A **Windows** host with Visual Studio (C++ workload), the **Windows 11 SDK** (Direct3D 12 + DirectX Shader Compiler), vcpkg, CMake 4.3+, Ninja and the **[Microsoft GDK](https://github.com/microsoft/GDK/releases)** — its installer sets `GameDK`, `GameDKLatest` and `GRDKLatest`, which the build reads. The **Xbox One / Xbox Series** families additionally need the private **GDKX** from Partner Center (which sets `GXDKLatest`) and a devkit to run on. Their vcpkg triplets and GDK toolchain files ship with the engine, so nothing has to be added to vcpkg by hand ([8.7](#87-xbox-microsoft-gdk)). |

The first build of a configuration also builds third-party dependencies through vcpkg,
so expect it to take longer than subsequent incremental builds.

> **Restart after installing.** The build scripts run with the **environment the editor was started with**. After installing
> a toolchain or changing an environment variable, close the Launcher and the editor and start
> them again. An editor started from the desktop or the application menu does not read
> `~/.bashrc` or `~/.zprofile`, so on Linux and macOS prefer the default install locations
> below — the scripts look there on their own and need no variables at all.

### 14.1 Common tools: CMake, Ninja and vcpkg

Every desktop target needs **CMake 4.3 or newer**, **Ninja** and **vcpkg**.

* **CMake / Ninja.** The scripts take the newest CMake they can find that is at least 4.3 —
  `PATH`, the standard install folders (`%ProgramFiles%\CMake`, `/opt/cmake-*`,
  `~/.local/bin`, `/snap/bin`, Homebrew, `CMake.app`) and the copy a vcpkg bootstrap
  downloads — and stop with install instructions when there is none. Ninja is looked up the
  same way, including the one bundled with Visual Studio. Install them with
  `winget install --id Kitware.CMake` and `winget install --id Ninja-build.Ninja` (Windows)
  or `brew install cmake ninja` (macOS); for Linux see [14.3](#143-linux-host-and-wsl2).
* **vcpkg.** Clone it **in full** — a `--depth 1` clone cannot resolve the `builtin-baseline`
  commit pinned in the engine's `vcpkg.json` — and bootstrap it once:

```bash
# Windows (cmd)
git clone https://github.com/microsoft/vcpkg C:\dev\vcpkg
C:\dev\vcpkg\bootstrap-vcpkg.bat

# Linux / macOS
git clone https://github.com/microsoft/vcpkg ~/vcpkg
~/vcpkg/bootstrap-vcpkg.sh
```

The scripts find vcpkg through `VCPKG_ROOT` or in its default folders — `C:\dev\vcpkg`,
`C:\vcpkg`, `%USERPROFILE%\vcpkg` and `%LOCALAPPDATA%\vcpkg` on Windows, `/opt/vcpkg`,
`~/vcpkg`, `/usr/local/vcpkg` and `~/.vcpkg` on Linux and macOS — so keep a single clone,
ideally in one of those folders. An older
clone that predates the pinned baseline needs a `git pull` **and** a new run of
`bootstrap-vcpkg` — pulling alone keeps the old `vcpkg` binary, which then fails with
`document schema version 2 is not supported`.

### 14.2 Windows host

1. Install **Visual Studio 2026** with the **Desktop development with C++** workload (add the
   ARM64 build tools component for arm64 games). No Developer Command Prompt is needed: the
   build finds Visual Studio with `vswhere` and initialises the right compiler for the target
   architecture itself — the 64-bit hosted x86 cross compiler for x86 games, the ARM64 cross
   toolset for arm64 games.
2. Install CMake, Ninja and vcpkg ([14.1](#141-common-tools-cmake-ninja-and-vcpkg)).
3. For `.exe` installers install [NSIS](https://nsis.sourceforge.io/); it is found on `PATH` or
   in its default folder. The WiX Toolset for `.msi` packages is fetched automatically.
4. For **Linux** games install WSL2 with an Ubuntu distribution (`wsl --install -d Ubuntu`) and
   set it up inside WSL exactly as in [14.3](#143-linux-host-and-wsl2). For Android, Web and Xbox
   see [14.5](#145-android-sdk-ndk-and-jdk), [14.6](#146-emscripten-web) and
   [8.7](#87-xbox-microsoft-gdk).

### 14.3 Linux host (and WSL2)

The game links SDL3 against the system audio and display stack (X11, Wayland, EGL,
PulseAudio, ALSA, xkbcommon, libdecor), which vcpkg does not ship, so those development
packages come from the distribution. On Debian / Ubuntu (WSL2 included) one command installs
everything the Linux build, the Windows cross-build and the installers need:

```bash
sudo apt update && sudo apt install -y \
    build-essential ninja-build git curl zip unzip tar pkg-config nasm xdg-utils squashfs-tools \
    autoconf autoconf-archive automake libtool \
    python3-dev python3-venv \
    rsync nsis imagemagick \
    libx11-dev libxft-dev libxext-dev libxrandr-dev libxcursor-dev libxi-dev libxfixes-dev libxss-dev libxtst-dev \
    libxkbcommon-dev libwayland-dev wayland-protocols libdecor-0-dev \
    libibus-1.0-dev \
    libgl1-mesa-dev libegl1-mesa-dev libgles2-mesa-dev \
    libasound2-dev libpulse-dev \
    libdbus-1-dev \
    libssl-dev zenity libespeak-ng-dev \
    mingw-w64 g++-mingw-w64 binutils-mingw-w64
```

The CMake in the Debian / Ubuntu repositories is normally older than 4.3. Unpack the official
build into `/opt` — the scripts find `/opt/cmake-*` on their own (use the `linux-aarch64`
archive on an arm64 machine):

```bash
ICE_CMAKE_VERSION=4.4.2
curl -fsSLO https://github.com/Kitware/CMake/releases/download/v$ICE_CMAKE_VERSION/cmake-$ICE_CMAKE_VERSION-linux-x86_64.tar.gz
sudo tar -xzf cmake-$ICE_CMAKE_VERSION-linux-x86_64.tar.gz -C /opt
```

`pipx install cmake`, `snap install cmake --classic` or the Kitware APT repository work as well.
Then install vcpkg into `~/vcpkg` ([14.1](#141-common-tools-cmake-ninja-and-vcpkg)).

**32-bit (x86) games** are compiled with `-m32` and need the i386 multiarch, the multilib
toolchain and i386 copies of the development libraries:

```bash
sudo dpkg --add-architecture i386
sudo apt update
sudo apt install --no-remove \
    gcc-multilib g++-multilib \
    libx11-dev:i386 libxft-dev:i386 libxext-dev:i386 libxrandr-dev:i386 libxcursor-dev:i386 libxi-dev:i386 libxfixes-dev:i386 libxss-dev:i386 libxtst-dev:i386 \
    libxkbcommon-dev:i386 libwayland-dev:i386 libdecor-0-dev:i386 \
    libibus-1.0-dev:i386 \
    libgl1-mesa-dev:i386 libegl1-mesa-dev:i386 libgles2-mesa-dev:i386 \
    libasound2-dev:i386 libpulse-dev:i386 \
    libdbus-1-dev:i386 \
    libssl-dev:i386 libespeak-ng-dev:i386
```

**arm64 games** need nothing extra on a native AArch64 machine. Cross-building them from an
x86_64 host needs the AArch64 toolchain and arm64 copies of the same libraries — without them
the link reaches into `/usr/lib/x86_64-linux-gnu` and fails with `file in wrong format`:

```bash
sudo dpkg --add-architecture arm64
sudo apt update
sudo apt install crossbuild-essential-arm64
sudo apt install --no-remove \
    libx11-dev:arm64 libxft-dev:arm64 libxext-dev:arm64 libxrandr-dev:arm64 libxcursor-dev:arm64 libxi-dev:arm64 libxfixes-dev:arm64 libxss-dev:arm64 libxtst-dev:arm64 \
    libxkbcommon-dev:arm64 libwayland-dev:arm64 libdecor-0-dev:arm64 \
    libibus-1.0-dev:arm64 \
    libgl1-mesa-dev:arm64 libegl1-mesa-dev:arm64 libgles2-mesa-dev:arm64 \
    libasound2-dev:arm64 libpulse-dev:arm64 \
    libdbus-1-dev:arm64 \
    libssl-dev:arm64 libespeak-ng-dev:arm64
```

> `crossbuild-essential-arm64` **removes** `gcc-multilib` / `g++-multilib` — the multilib
> `/usr/include/asm` symlink is wrong for every cross compiler, so apt refuses to keep both.
> One host therefore cross-builds either x86 or arm64, not both: swap the packages between
> runs, or use two machines.

On an **arm64 host**, x64 and x86 games are cross builds that need `clang` and `lld`
(`sudo apt install clang lld`) plus the `amd64` / `i386` development libraries; the build
script names the exact packages when they are missing.

**Windows games from Linux** use MinGW-w64: the packages above cover **x64 and x86**. No
distribution packages an `aarch64-w64-mingw32` compiler, so **arm64** needs
[llvm-mingw](https://github.com/mstorsjo/llvm-mingw/releases) (the `ucrt-ubuntu-*-x86_64`
build). Unpacked into `~/llvm-mingw`, `/opt/llvm-mingw` or `/usr/local/llvm-mingw` it is found
on its own; anywhere else point `ICE_LLVM_MINGW_ROOT` at it. Keep it **off** `PATH` — its own
`x86_64-` and `i686-w64-mingw32` drivers would shadow the GNU ones, and cores built with one
cannot be linked by a game built with the other.

### 14.4 macOS host (macOS and iOS games)

```bash
# 1. Xcode (the full IDE from the Mac App Store): accept the license, run the first-launch setup
sudo xcodebuild -license accept
sudo xcodebuild -runFirstLaunch

# 2. iOS games only: the iOS platform support. Without it ibtool cannot compile the launch
#    screen ("iOS <version> Platform Not Installed"). It also installs the iOS Simulator.
xcodebuild -downloadPlatform iOS

# 3. Command-line tools
brew install cmake ninja pkg-config autoconf automake libtool autoconf-archive nasm python@3.13 imagemagick

# 4. vcpkg - a full clone, see 14.1
git clone https://github.com/microsoft/vcpkg ~/vcpkg
~/vcpkg/bootstrap-vcpkg.sh
```

An editor started from Finder does not see your shell profile; the build scripts add the
Homebrew and `/usr/local` folders to `PATH` themselves, and vcpkg in `~/vcpkg` is found
without `VCPKG_ROOT`. **MoltenVK** needs no manual step: the first macOS or iOS build
downloads it from its official release (so that build needs internet access) into
`Tools/BuildSystem/Vendor/MoltenVK`, or into `~/.cache/IceBoxEngine/Vendor/MoltenVK` when the
engine folder is read-only. An Apple Developer account is needed only to sign — for device
builds, IPAs and notarization; compiling and the Simulator need none. Linking the Google
Mobile Ads SDK raises the Xcode floor ([8.6](#86-ios)).

### 14.5 Android SDK, NDK and JDK

The Android build needs the **Android SDK** (Android SDK Platform 37, Build-Tools,
Platform-Tools), the **NDK 29** and **JDK 25** — Java 25 is what the Gradle project compiles
for. The simplest route is **Android Studio**: its SDK Manager installs the SDK and the NDK
(*SDK Tools → NDK (Side by side)*), and its bundled JBR is picked up automatically. Without
Android Studio, on Linux:

```bash
sudo apt install openjdk-25-jdk
mkdir -p ~/Android/Sdk/cmdline-tools && cd ~/Android/Sdk/cmdline-tools
curl -fL -o tools.zip https://dl.google.com/android/repository/commandlinetools-linux-15859902_latest.zip
unzip -q tools.zip && mv cmdline-tools latest && rm tools.zip
export ANDROID_HOME=~/Android/Sdk
yes | $ANDROID_HOME/cmdline-tools/latest/bin/sdkmanager --licenses
$ANDROID_HOME/cmdline-tools/latest/bin/sdkmanager "platform-tools" "platforms;android-37.0" "build-tools;37.0.0" "ndk;29.0.14206865"
```

On macOS take the JDK from Homebrew with `brew install openjdk@25` — exactly 25: the newer
`openjdk` formula breaks the Android Gradle Plugin's `jlink` step — and the command-line tools
with `brew install --cask android-commandlinetools`.

How the scripts find everything:

* **SDK** — `ANDROID_HOME` or `ANDROID_SDK_ROOT`, otherwise the default folders:
  `%LOCALAPPDATA%\Android\Sdk` (Windows), `~/Android/Sdk` (Linux),
  `~/Library/Android/sdk` (macOS).
* **NDK** — `ANDROID_NDK_ROOT`, otherwise the newest `29.*` folder under `<SDK>/ndk`
  (or the newest NDK there when no 29 is installed).
* **JDK** — `JAVA_HOME`, otherwise Android Studio's JBR, then the usual JDK folders
  (`/usr/lib/jvm/java-25-openjdk*`, Homebrew `openjdk`, Eclipse Adoptium / Microsoft /
  Oracle JDKs on Windows).
* **Gradle** — a `gradle` on `PATH` is used as is; without one, Gradle 9.7.0 is downloaded
  into the build folder. An old distribution `gradle` on `PATH` (Debian's package is years
  behind) breaks the build — remove it, or put Gradle 9.7+ first.

### 14.6 Emscripten (Web)

```bash
# Linux / macOS (on Windows: C:\dev\emsdk, then emsdk install latest / emsdk activate latest)
git clone https://github.com/emscripten-core/emsdk.git ~/emsdk
cd ~/emsdk
./emsdk install latest
./emsdk activate latest
```

The scripts use `EMSDK` when it is set and otherwise look in `~/emsdk`, `/opt/emsdk`,
`/usr/local/emsdk`, `~/.emsdk` and `~/dev/emsdk` (Linux / macOS) or `C:\dev\emsdk`, `C:\emsdk`,
`%USERPROFILE%\emsdk`, `%LOCALAPPDATA%\emsdk`, `%ProgramFiles%\emsdk` and `<drive>:\emsdk` /
`<drive>:\dev\emsdk` (Windows), and activate it themselves — nothing has to be added to a
shell profile. On macOS emsdk needs Python 3.10+, newer than the system one, so run it with
the Homebrew Python:

```bash
export EMSDK_PYTHON="$(brew --prefix python@3.13)/bin/python3.13"
"$EMSDK_PYTHON" emsdk.py install latest
"$EMSDK_PYTHON" emsdk.py activate latest
```

**wasm64** builds additionally need **Node.js 24 or newer** anywhere on the machine — see
[8.4](#84-web).

---

# Part III — DLC

## 15. DLC packaging

The **DLC Packager** (**`Tools → DLC Packager`**, its own dialog) creates downloadable
content that mounts on top of a base game at runtime: for every DLC of the project, a
manifest plus `.icepak` archives — or loose files. DLC is supported on **Windows, Linux,
macOS, Android, iOS and Xbox**; a Web build cannot load it.

### 15.1 The DLC list

A project can have any number of DLC. The **DLC** drop-down at the top of the dialog selects
one, **New DLC** adds an entry and **Remove** takes the selected one off the list — its
content folder and already packaged files are left alone. The list and every field are saved
in the editor config together with the Build Game settings.

| Field | Meaning |
| ----- | ------ |
| **DLC ID** | Unique identifier (e.g. `expansion01`): Latin letters, digits, `_` and `-`, up to 64 characters. Required — it names every produced file and is what scripts pass to `DLC.IsInstalled()`. |
| **DLC Name** | Display name. Required. |
| **DLC Version** | Version of this DLC. |
| **Min Game Version** | Oldest base-game version the DLC works with. A game with a lower version does not load the DLC and reports it as incompatible. The line under the field shows the version currently entered in Build Game. |
| **Content Folder** | The `Content/` subfolder that holds the DLC's assets. The files keep their paths, so the folder becomes the content **prefix** of the DLC; the file count and total size are shown under the picker. Two DLC cannot share a folder or nest one inside the other. |
| **Exclude from the base game build** | On by default. Build Game leaves this folder out of the game on every platform — see [15.3](#153-dlc-content-and-the-base-game). |
| **Installed in editor Play mode** | On by default. Whether `DLC.IsInstalled()` reports this DLC while you play in the editor — see [15.5](#155-testing-in-the-editor). |
| **Pack as .icepak** | On by default: package as compressed `.icepak` archives, with **Max DLC Pak Size** splitting and the same **zstd** compression level 1–22 as the base game. Off: ship **loose** files, which have to be placed inside the game folder (Windows, Linux, macOS). With **Protect Content** on and Windows, Linux or macOS as the **Target Platform** of Build Game, the archives are encrypted with the game's content key and the DLC's Lua files are compiled to bytecode, exactly as in the game ([10.2](#protect-content)); the line under the checkbox says so. Only the protected build of the game loads such a DLC — for Android, iOS or Xbox package it again with that platform selected. Loose files are never protected. |

A message under the fields names the first problem of the selected DLC — an invalid or
duplicate ID, an empty name, a folder that is missing, is `Content/` itself or overlaps
another DLC — and **Package DLC** stays disabled until it is fixed.

### 15.2 Output and packaging

The **Output** section is shared by all DLC of the project.

| Setting | Meaning |
| ------- | ------- |
| **Cook Assets** | Runs the DLC's assets through the cooker with the **Cooking** settings and the **Target Platform** chosen in Build Game ([Section 9](#9-asset-cooking)), so the DLC matches a cooked game build. A cooked DLC loads only on that platform; without cooking, one DLC works on every supported platform. With the **Auto-subset** font mode the glyph scan covers the whole project, as in a game build. Each DLC has its own cook cache, `Saved/CookCache/DLC_<DLC ID>_<Platform>.json`. While the target platform is **Web** a cooked DLC cannot be packaged: the dialog says so until another platform is chosen or the option is turned off. |
| **Output folder** | Defaults to the build folder of Build Game's current settings, `<Output Path>/<Base>` — see [13](#13-build-output-locations) — so the DLC lands next to the game it belongs to. **Browse Output…** picks another folder and **Use Default** returns to the default one. The folder may not overlap the project's `Content/`. With no **Output Path** in Build Game and no folder chosen here, the dialog asks for one and packaging stays disabled. |

**Package DLC** packages the selected DLC, **Package All** every DLC of the list one after
another — if one of them has a problem, nothing is packaged and that DLC is selected so you
can fix it. Packaging runs in the background: the dialog shows the current DLC, the stage
(collecting files, cooking, checksums, writing, verifying) and a progress bar, and **Cancel**
stops it. Build Game is locked while a DLC is being packaged, and the packager while a game
build is running.

Asset redirectors are resolved first, the way a game build does it. Then, for every DLC, the
packager:

1. Cooks the content folder when **Cook Assets** is on.
2. Calculates the SHA-256 checksum of every file. A protected DLC compiles its Lua files to
   bytecode instead: its manifest lists no files, so it needs no checksum per file, and a Lua file
   that does not compile stops the packaging with the file and the line in the message.
3. Writes the archives (or copies the loose files) into a temporary folder.
4. **Verifies** the result — every archive is opened again, with the content key for a protected
   DLC, and compared with the list of source files.
5. Replaces the previous files of this DLC with the new ones.

With **Protect Content** on, packaging starts only when the project's `Config/ContentKey.json` can be
read; otherwise the dialog says why and nothing is packaged.

The DLC in the output folder is replaced only after the new files have passed verification,
and files of an earlier version that are no longer needed — extra archive parts, removed
loose files — are deleted, so an old package never mixes with a new one. A run that is
cancelled, or fails before that point, leaves the previous package untouched. On success
**Open Output Folder** shows the result.

Packaging writes into a **`DLC/`** subfolder of the output folder:

| File | Contents |
| ---- | -------- |
| `DLC/<DLC ID>.json` | The manifest: id, name, version, min game version, content prefix, packed and cooked flags, platform, file count, total size, the archives, and every file with its size and SHA-256. A protected DLC lists no files: its manifest holds `"protected": true` and `contentKeyId`, the ID of the content key it was packed with. |
| `DLC/<DLC ID>.icepak` | The content archive. With a size limit it is split into `<DLC ID>.0.icepak`, `<DLC ID>.1.icepak`, … |
| `<content prefix>/…` | Loose mode only: the files themselves, under the same `Content/…` path they have in the project. |

> Build Game **wipes** `<Output Path>/<Base>` at the start of every build, and a DLC packaged
> into the default folder goes with it. Package the DLC after building the game, or choose a
> separate output folder. For a store, upload the base game and each DLC as separate depots —
> leave `DLC/` out of the base game's depot.

### 15.3 DLC content and the base game

A DLC's folder is part of `Content/`, so an ordinary build would ship it with the game. With
**Exclude from the base game build** on, Build Game leaves the folder out on **all seven
platforms**: it is not copied, cooked or packed into `Content.icepak`, and it is not embedded
into the Android, iOS and Web packages. The **Packages** section of the Build Game dialog
shows *DLC content left out of this build* with the number of folders — hover the line for
the list — and every excluded folder is written to the build log.

Turn the option off for content that belongs to the base game as well. A Web build cannot
load DLC at all, so there the excluded content is simply absent: turn the option off before a
Web build if the Web version should contain it.

### 15.4 At runtime

At startup the game reads the manifests from its DLC folders: `DLC/` next to the executable
(next to the `.app` on macOS), the user DLC folder in the game's writable storage — which is
where DLC goes on Android and iOS — and any folder the game adds from Lua. Each DLC is then
checked against the game. One that needs a newer game version, or was cooked for another
platform, is **incompatible** and is not loaded, and so is one whose protection does not match
the game: a protected DLC in a game built without **Protect Content** or with another content key,
or an unprotected packed DLC in a protected game ([10.2](#protect-content)); the log names the
reason. One whose archives are absent, incomplete or of the wrong size is **missing** or
**corrupted**. The archives of every other DLC are mounted
**after** the base paks. Because
[IceVFS](Assets-EN-DOC.md#24-the-virtual-file-system-icevfs) resolves later mounts first,
DLC content is added to — or can override — the base game's. Only archives listed in a
manifest are mounted.

Scripts query all of this through
[`DLC.*`](LuaAPI-EN-DOC.md#42-dlc--downloadable-content), which also covers rescanning while
the game runs (`DLC.Refresh()`), extra search folders and integrity checks.

### 15.5 Testing in the editor

Nothing has to be packaged to test DLC logic. In Play mode `DLC.*` reports the DLC of the
packager's list: a DLC is installed when **Installed in editor Play mode** is ticked, and its
**Min Game Version** is compared with the version entered in Build Game. Untick the option to
play the game the way someone without the DLC would.

---

## 16. Quick reference tables

### Platforms, outputs & renderers

| Platform | Output | Renderer options | Architectures |
| -------- | ------ | ---------------- | ------------- |
| **Windows** | `.exe` + DLLs | OpenGL 4.6 / 3.3 / Vulkan / Direct3D 12 | x64, x86, arm64 |
| **Linux** | ELF binary | OpenGL 4.6 / 3.3 / Vulkan | x64, x86, arm64 |
| **Android** | `.apk` / `.aab` | OpenGL ES 3.2 / Vulkan | arm64-v8a, armeabi-v7a, x86_64, x86 |
| **Web** | `.html`+`.wasm`+data | WebGPU (WebGL 2.0 fallback) / WebGL 2.0 | wasm32, wasm64 |
| **macOS** | `.app` (+`.dmg`, `.pkg`) | Metal / Metal (ANGLE) / Metal (MoltenVK) | x86_64, arm64 |
| **iOS** | `.ipa` / `.app` | Metal / Metal (MoltenVK) | arm64 |
| **Xbox** | game layout + `.msixvc` / `.xvc` | Direct3D 12 | x64 |

### Cook formats

| Media | Formats | Not available on |
| ----- | ------- | ---------------- |
| Texture | PassThrough · WebP · WebP Lossless · KTX2 UASTC · KTX2 ETC1S | WebP: iOS, Web · KTX2: everything except desktop x86/x64 (not arm64) |
| Audio | PassThrough · Ogg Vorbis · Opus | — |
| Video | PassThrough · VP9 (WebM) | VP9: iOS, Xbox consoles (Xbox One and Xbox Series X\|S device families) |
| Font | PassThrough · Subset · Auto-subset | — |
| JSON | PassThrough · Minify | — |

### Distribution options (desktop)

| Option | Output |
| ------ | ------ |
| Generate Manifest | `game_manifest.json` (SHA-256 per file) |
| Pack Content | `Content.icepak` (zstd 1–22, optional split) |
| Protect Content | *(Windows, Linux, macOS; needs Pack Content)* `Content.icepak` encrypted with the game's content key (IcePak version 2), the Lua of `Content/` compiled to bytecode, the key compiled into the executable ([10.2](#protect-content)) |
| Keep Player Data in the User Folder | *(Windows, Linux)* `"PlayerDataInUserFolder": true` in `game.json`: player data always in the per-user folder ([7.5](#75-where-a-shipped-game-keeps-its-player-data)) |
| Create Installer | NSIS `.exe`, `.msi` or both (Win) / `.deb`, `.AppImage` or both (Linux) |
| Include Plugins / Include Mods | *(all platforms)* Whether enabled `Plugins/` and `Mods/` are packaged at all |
| macOS distribution | `.dmg` (drag-install) and/or `.pkg` installer, optionally notarized |
| Xbox packaging | `MicrosoftGame.config` + store art always; `.msixvc` (PC) or `.xvc` (console) via `MakePkg` when asked |

### Profiler surfaces

| Surface | Where | Purpose |
| ------- | ----- | ------- |
| **Statistics** | Editor — `Window → Stats` | Live scene/renderer counts, atlas, physics, shadows, debug-draw toggles. |
| **Profiler** (Advanced) | Editor — `Tools → Profiler (Tracy)` | Traces, CPU scopes & flame timeline, frame diff, trace compare, memory/GPU graphs, render passes & render-graph metrics, per-script and per-function Lua costs. |
| **Profiler overlay** | Debug runtime | On-screen FPS/CPU/RAM/VRAM/GPU, engine stats, hot scopes, render passes. |
| **Network profiler** | Debug runtime + editor Network Manager + Python `engine.network_*()` | Ping, payload and wire bandwidth, packet counts, per-message-type and per-channel breakdown, per-peer quality, network traces. |
| **DebugScreen** | Editor + runtime | On-screen & world-space debug text in the running game. |
| **Developer Console** | Editor + runtime | Live command/CVar console with completion & history. |
| **Tracy** | Desktop Editor + Debug runtime | External nanosecond-level, multi-thread frame profiler. |

---

## 17. FAQ & troubleshooting

**The Build dialog says the build script wasn't found.**
Build scripts live in `Tools/BuildSystem/BuildGame/` inside the engine folder (the dialog
locates it automatically). If that folder is missing, the installation is incomplete —
reinstall the engine.

**macOS/iOS build does nothing on Windows.**
By design — the `.bat` scripts are stubs. Apple platforms require a macOS host with Xcode;
run the `.sh` scripts there.

**My first build is very slow.**
The first configuration builds all third-party libraries via vcpkg. Subsequent builds are
incremental and much faster.

**Where did my build go?**
Into `<Output Path>/<Base>/`, where `<Base>` is
`<GameName>-<version>-<Config>-<Platform>-<arch>` ([13](#13-build-output-locations)). The
intermediate build is under the engine folder's `out/` (or the per-user `GameBuilds` cache if
the engine folder is read-only). If you enabled
**Create Installer**, that folder is gone on purpose — the `.exe`, `.msi`, `.deb` or
`.AppImage` sits one level up.

**The MSI step says it cannot find a WiX toolset.**
It needs the WiX Toolset, and installs **WiX 5** into a per-user cache on its own unless
`ICE_WIX_NO_DOWNLOAD=1` is set or the .NET SDK is missing.
`dotnet tool install --global wix --version 5.*` covers it, and so does a WiX 3.14
installation. Point `ICE_WIX` at a `wix.exe` or at a WiX 3 `bin` folder to use one that
lives somewhere else. A WiX 6 or 7 already on the machine is only used once its Open Source
Maintenance Fee EULA has been accepted — until then the step skips it and looks further.

**The AppImage step says it cannot find a packer.**
It needs `appimagetool` or `mksquashfs`, and downloads whichever is missing unless
`ICE_APPIMAGE_NO_DOWNLOAD=1` is set. `sudo apt install squashfs-tools` is enough, and so is
`sudo apt install curl` on its own — that lets the build fetch `appimagetool` itself. On a
Windows host install it **inside the WSL distribution**, not on Windows.

**WebP/KTX2/VP9 options are greyed out or forced to PassThrough.**
Those formats aren't supported by every runtime: WebP is unavailable on iOS/Web, VP9 on
iOS and the Xbox consoles, and KTX2 needs a desktop x86/x64 runtime - not arm64 (it uses the Basis Universal
transcoder, which has no arm64 port). The
dialog enforces valid combinations per platform but keeps your preference for targets that
do support it.

**How do I make a smaller build?**
Enable **Cook Assets** (WebP/KTX2 textures, Vorbis/Opus audio, VP9 video, font
subsetting, JSON minify) and **Pack Content** with a higher zstd level. Author good
sidecar inputs (texture max size, font glyph ranges).

**The game does not see my DLC.**
Read the game's log output (start the game from a terminal): every manifest it found is
listed at startup with its status, and a manifest it skipped is named with the reason. The
usual causes: the files are not in a folder the game scans ([15.4](#154-at-runtime)); the
manifest was renamed (it must stay `<DLC ID>.json`); the DLC needs a newer game than the
**Version** set in Build Game; a cooked DLC was packaged for another platform; the protection
of the DLC does not match the game's ([10.2](#protect-content)); an archive was not copied
completely. Scripts get the same verdict from `DLC.GetStatus()`.

**A build with Protect Content stops before it starts.**
The project's `Config/ContentKey.json` is missing or damaged, and the Build Game panel says so under
the checkbox. Restore the file from git or a backup: every protected build and DLC of the game must
use the same key. Only before the game is released, untick and tick **Protect Content** to create a
new key ([10.2](#protect-content)). When the build stops later, at packing, the log lists the Lua
files that do not compile.

**DLC content ended up inside the base game.**
A DLC's folder ships with the game unless **Exclude from the base game build** is ticked
for it in the DLC Packager ([15.3](#153-dlc-content-and-the-base-game)). The **Packages**
section of Build Game lists what the next build leaves out.

**GPU times show as unavailable.**
GPU timing needs driver timer-query support. The GPU tab names the backend timer it tried
to use. CPU scopes, memory and counts still work.

**CPU temperature shows "unavailable" on Windows.**
Windows exposes no driver-free CPU thermal interface for most CPUs. Start
LibreHardwareMonitor (as administrator; from 0.9.5 also enable
*Options → Remote Web Server*), Open Hardware Monitor, Core Temp or MSI Afterburner —
the editor picks it up within seconds, no restart needed. See
[2.8](#28-temperature-sensors).

**CPU or GPU temperature shows "unavailable" on Android.**
The device's SELinux policy blocks apps from its thermal sensors; no app can read them
without root. See [2.8](#28-temperature-sensors).

**My traces disappeared / I want to archive them.**
They are plain JSON files in `Tools/Helpers/Profiler/` under the engine's writable path.
The panel keeps the 20 most recent; copy older ones out of that folder before they age out,
and remember that **Delete Trace** deletes the file too.

**How do I get a Chrome trace out of the Profiler panel?**
Use **Snapshot** (the last frame) or **Export Chrome Trace** (the latest recorded trace) in
the trace controls above the tabs, or the per-trace **Export Chrome Trace** button in the
Trace History tab. From gameplay code, `SaveChromeTrace()` does the same; see
[4.9](#49-where-traces-live--chrome-trace-export).

**The developer console, `PrintScreen` text or the profiler overlay is blank on Web or Xbox.**
They draw with the system font, which by default comes from the operating system — and
there is none there. Assign a font asset once at start-up with
`SystemFont.Set("Content/Fonts/...")`; see [5.7](#57-the-console--overlay-font).

**How do I profile the actual shipped game?**
Build **Debug**. On desktop attach the external **Tracy** app. On any platform you can
toggle the built-in [profiler overlay](#53-the-runtime-profiler-overlay), record traces
from Lua and export a Chrome trace, and/or surface metrics via **DebugScreen**.

**Can I run builds from CI / the command line?**
Yes — call the `build_<platform>` scripts directly with the flags in
[Section 12](#12-build-scripts-reference); `--jobs` and `--clean` are useful there.

**Can folder and file names use non-Latin letters (Cyrillic, Chinese, Arabic…)?**
Yes. The editor, the launcher, the game runtime and the build scripts handle paths as UTF-8
and accept any letters in project and output folders, in asset file names and in the game
name. On Windows this needs Windows 10 version 1903 or newer; older versions
only handle the letters of the system's *Language for non-Unicode programs*. One limit comes
from the JDK rather than the engine: on Windows, Gradle and the Java tools read their own
command line in that same legacy code page, so for **Android** builds the folder Gradle runs
from — the engine folder, or `%LOCALAPPDATA%\IceBoxEngine\GameBuilds` when the engine
folder is read-only — and the Gradle cache (`%USERPROFILE%\.gradle`) may only use letters
of that code page (Cyrillic is fine on a Russian-language Windows, Chinese on a Chinese
one). If your Windows user name does not fit, set the `GRADLE_USER_HOME` environment
variable to a folder such as `C:\GradleHome` and install the engine into a writable folder
such as `C:\IceBoxEngine`. The game name, the keystore path and the keystore passwords are
not affected by this limit.

---

## Headless (dedicated server)

Any normal desktop game build doubles as a dedicated server. Start the game's executable —
the one Build Game produced, named after your game — with `--headless` (`-headless` also
works):

```bash
./MyGame --headless          # Linux
MyGame.exe --headless        # Windows
```

No window is created, no graphics context is made, and the audio device is never opened.
The engine selects the **Null render backend**: every RHI call becomes a no-op and resources
get placeholder handles, so nothing in the engine needs a special code path. `Render()` is
skipped entirely; everything else — scripts, physics, animation, skeletons and ragdoll bone
bodies, AI, networking — runs exactly as it does with a window. Server-authoritative hit
detection and lag compensation therefore behave identically to a listen server.

What this means in practice:

- The process never suspends on focus loss, so a server can run unattended indefinitely.
- Particle systems still advance, so FX lifetimes expire instead of accumulating. FX
  components get their emitters and follow their entities as in a drawn game, so the FX
  features gameplay can use — sensor overlaps, fluid contacts, fluids pushing bodies,
  `IsFXFinished` — behave the same on the server.
- The frame limiter still applies: with no target FPS configured a headless process runs at
  60 frames per second and sleeps between frames instead of spinning, so the server paces
  itself instead of burning a core.
- Scripts can tell they run headless and read their own command-line options —
  `Settings.IsHeadless()`, `Settings.HasLaunchOption("server")`,
  `Settings.GetLaunchOption("port", "7777")`; see
  [Lua API → Launch options and headless mode](LuaAPI-EN-DOC.md#launch-options-and-headless-mode).
- Deterministic UUIDs and the shared RNG make rollback sessions reproducible on the server.
- CPU scopes, RAM and the scene counters keep being collected, so traces and the
  `NetworkProfiler` still work; only GPU timing has nothing to measure.

Requirements: none beyond the normal build — no GPU, no display server, no X11/Wayland
session on Linux. It runs in a container.

## Rendezvous server

The rendezvous server is the optional backend of **online rooms**
([Lua API → Online rooms by room code](LuaAPI-EN-DOC.md#online-rooms-by-room-code-no-port-forwarding)).
Games that use the serverless `"p2p"` backend do not need one. Run a rendezvous server when you
want what only a server can give:

- a **relay** for players whose networks cannot open a direct path (both behind symmetric or
  carrier-grade NAT);
- **browser players** (Web builds) joining native hosts through the WebSocket gateway;
- a **public room list** across the internet.

The server never runs game logic: it registers rooms, introduces players to hosts, measures NAT
types, relays traffic when a direct path is impossible and bridges browsers to hosts. It is the
same binary as the game — the standalone runtime (or the editor executable) started with
`--rendezvous-server` loads no game, runs only the server and stops on Ctrl+C / SIGTERM.

```bash
./MyGame --rendezvous-server
./MyGame --rendezvous-server --rv-public-ip 203.0.113.10 --rv-app-id MyGame-1
./MyGame --rendezvous-server --rv-help        # prints every option
```

`MyGame` stands for your game's executable (`MyGame.exe` on Windows).

| Option | Default | Meaning |
|---|---|---|
| `--rv-bind <ip>` | `0.0.0.0` | Local address to bind |
| `--rv-public-ip <ip>` | the address clients used | Public address announced for relays and the web gateway; set it when the server sits behind NAT or has several addresses |
| `--rv-port <port>` | `7790` | UDP: rooms, joins and hole-punch introductions |
| `--rv-alt-port <port\|0>` | `7791` | UDP: second port for NAT type detection (`0` disables it) |
| `--rv-gateway-port <port\|0>` | `7792` | UDP: hosts connect here to reach browser players (`0` disables the web gateway) |
| `--rv-ws-port <port\|0>` | `7793` | TCP: WebSocket port for browser players (`0` disables the web gateway) |
| `--rv-relay-ports <a-b\|0>` | `7800-7899` | UDP range, one port per relayed connection (`0` disables relaying) |
| `--rv-max-rooms <n>` | `10000` | Rooms registered at once |
| `--rv-max-rooms-per-ip <n>` | `16` | Rooms one public IP may register; raise it when many players share one mobile-carrier address |
| `--rv-max-relays <n>` | `100` | Relayed connections at once |
| `--rv-max-relays-per-ip <n>` | `8` | Relayed connections one public IP may open |
| `--rv-relay-kbps <n>` | `512` | Relay bandwidth cap per direction per connection, KB/s |
| `--rv-max-web <n>` | `256` | Browser players at once |
| `--rv-app-id <id>` | any game | Accept only this game id; repeat the option for several games |
| `--rv-stats <seconds>` | `300` | Print statistics every N seconds (`0` = never) |

Options accept both `--rv-port 7790` and `--rv-port=7790`. An unknown option or an invalid value
prints the help and exits with code 2; a port that cannot be opened exits with code 1. The relay
range must not contain the other UDP ports — the server refuses such a configuration.

**Firewall.** Allow inbound UDP 7790, 7791, 7792 and 7800-7899 and TCP 7793, or whatever you
configured. Nothing else is needed: players never open ports, only the server does.

**What it costs.** Registrations and introductions are a handful of small packets per join; only
relayed sessions carry real traffic, and each is capped by `--rv-relay-kbps`. A small VPS or a
free-tier cloud instance (for example Oracle Cloud Always Free) handles thousands of rooms. The
server keeps nothing on disk: after a restart the live hosts re-register on their own within
seconds.

**Security.** Registrations use address-bound cookies that rotate every minute, so spoofed source
addresses are rejected. Every room has a secret host token, so nobody else can update or close it.
Each public IP is rate-limited and capped (rooms, relays), a relay forwards only between the two
endpoints that bound it, and `--rv-app-id` makes the server refuse every other game.

### Running it permanently (Linux, systemd)

Copy the game's Linux build (or its runtime folder) to the server, then create a service:

```ini
# /etc/systemd/system/mygame-rendezvous.service
[Unit]
Description=MyGame rendezvous server
After=network-online.target
Wants=network-online.target

[Service]
WorkingDirectory=/opt/mygame
ExecStart=/opt/mygame/MyGame --rendezvous-server --rv-app-id MyGame-1
Restart=always
RestartSec=3
User=mygame

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl enable --now mygame-rendezvous
journalctl -u mygame-rendezvous -f      # room log and periodic statistics
```

On Windows run the same command from a console, or register it as a service with any service
wrapper; there is nothing Windows-specific in the server.

### Pointing the game at it

```lua
Network.SetAppId("MyGame-1")                 -- must match --rv-app-id when you use it
Network.SetRendezvousServer("rv.mygame.com") -- host[:port], the port defaults to 7790
-- The "auto" backend (default) now uses the server; set "rendezvous" to require it.
```

Web builds connect to `ws://<server>:7793`. A page served over HTTPS must use a secure socket:
put a TLS reverse proxy in front of port 7793 and pass its address as the third
argument, for example `Network.SetRendezvousServer("rv.mygame.com", 7790, "wss://rv.mygame.com/rooms")`.
The gateway reads the room code from the last path segment, so any path prefix works behind a
proxy.

For tests on one machine or a LAN you do not need a deployment: start the **Local Rendezvous
Server** in the editor's [Network Manager](Editor-EN-DOC.md#11-network-manager-enet), or call
`Network.StartRendezvousServer()` from Lua, and point the game at `127.0.0.1`.

---

<sub>© IceBoxCrew Studio. All rights reserved. See [`LICENSE.txt`](../../LICENSE.txt) for full terms.</sub>
