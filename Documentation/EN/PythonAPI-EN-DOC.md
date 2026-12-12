# 🐍 IceBoxEngine — Python API

## Full documentation in English

### Actual for R-1.0.4 Version

> **IceBoxEngine** integrates **Python** via **pybind11** for editor scripting.
> The Python API lets you automate work in the editor, manage scenes, entities,
> components, project files, panels, and much more — right from the built-in Python console.
>
> This documentation describes **all** available Python functions with examples.

---

## 📑 Table of Contents

1. [Introduction and architecture](#1-introduction-and-architecture)
2. [Quick start](#2-quick-start)
   - [Opening the "Run Python Script" window](#opening-the-run-python-script-window)
   - [First commands](#first-commands)
   - [Core concepts](#core-concepts)
3. [Python basics — Guide for beginners](#3-python-basics--guide-for-beginners)
   - 3.1 [Variables and data types](#31-variables-and-data-types)
   - 3.2 [Arithmetic operations](#32-arithmetic-operations)
   - 3.3 [Comparison operations and logical operators](#33-comparison-operations-and-logical-operators)
   - 3.4 [Strings (str)](#34-strings-str)
   - 3.5 [Lists (list)](#35-lists-list)
   - 3.6 [Tuples (tuple)](#36-tuples-tuple)
   - 3.7 [Dictionaries (dict)](#37-dictionaries-dict)
   - 3.8 [Conditional statements (if / elif / else)](#38-conditional-statements-if--elif--else)
   - 3.9 [Loops (for / while)](#39-loops-for--while)
   - 3.10 [Functions (def)](#310-functions-def)
   - 3.11 [Importing modules](#311-importing-modules)
   - 3.12 [Error handling (try / except)](#312-error-handling-try--except)
   - 3.13 [Python built-in functions](#313-python-built-in-functions)
   - 3.14 [List and dictionary comprehensions](#314-list-and-dictionary-comprehensions)
   - 3.15 [Helpful techniques](#315-helpful-techniques)
4. [API modules — overview](#4-api-modules--overview)
5. [`editor` module — Working with the editor](#5-editor-module--working-with-the-editor)
   - 5.1 [Entities (Entity)](#51-entities-entity)
   - 5.2 [Selection](#52-selection)
   - 5.3 [Transforms (Transform)](#53-transforms-transform)
   - 5.4 [Components](#54-components)
   - 5.4.1 [Individual colliders](#541-individual-colliders)
   - 5.5 [Sprites (Sprite)](#55-sprites-sprite)
   - 5.6 [Folders](#56-folders)
   - 5.7 [Batch operations](#57-batch-operations)
   - 5.8 [Camera & viewport](#58-camera--viewport)
   - 5.9 [Editor panels](#59-editor-panels)
   - 5.10 [Play mode](#510-play-mode)
   - 5.11 [Undo / Redo](#511-undo--redo)
   - 5.12 [Clipboard](#512-clipboard)
   - 5.13 [Multi-instance components](#513-multi-instance-components)
   - 5.14 [World physics settings](#514-world-physics-settings)
   - 5.14.1 [Level world overrides](#5141-level-world-overrides)
   - 5.14.2 [Level world assets](#5142-level-world-assets)
   - 5.14.3 [Level script](#5143-level-script)
   - 5.15 [Editor settings](#515-editor-settings)
   - 5.16 [Localization](#516-localization)
   - 5.17 [Spatial queries](#517-spatial-queries)
   - 5.18 [Classes & export](#518-classes--export)
   - 5.19 [Events](#519-events)
   - 5.20 [Timers](#520-timers)
   - 5.21 [Logging](#521-logging)
   - 5.22 [User scripts & script execution](#522-user-scripts--script-execution)
   - 5.23 [Entity state, transform & layout](#523-entity-state-transform--layout)
   - 5.24 [Levels](#524-levels)
   - 5.25 [Gizmo & outliner](#525-gizmo--outliner)
   - 5.26 [Editor application & window](#526-editor-application--window)
   - 5.27 [Screenshots](#527-screenshots)
   - 5.28 [Python runtime control](#528-python-runtime-control)
   - 5.29 [API self-documentation](#529-api-self-documentation)
   - 5.30 [Viewport debug overlays](#530-viewport-debug-overlays)
6. [`scene` module — Working with scenes](#6-scene-module--working-with-scenes)
   - 6.1 [Level state and reloading](#61-level-state-and-reloading)
   - 6.2 [Statistics and validation](#62-statistics-and-validation)
7. [`engine` module — Engine information](#7-engine-module--engine-information)
   - 7.1 [General info](#71-general-info)
   - 7.2 [Performance and statistics](#72-performance-and-statistics)
   - 7.3 [Resources](#73-resources)
   - 7.4 [Audio](#74-audio)
   - 7.5 [Platform, build and rendering backend](#75-platform-build-and-rendering-backend)
   - 7.6 [Editor window and application](#76-editor-window-and-application)
   - 7.7 [Resource inventory](#77-resource-inventory)
   - 7.8 [Network profiler](#78-network-profiler)
8. [`browser` module — Content browser](#8-browser-module--content-browser)
   - 8.1 [Navigation](#81-navigation)
   - 8.2 [Files and folders](#82-files-and-folders)
   - 8.3 [Reading and writing files](#83-reading-and-writing-files)
   - 8.4 [Assets](#84-assets)
   - 8.5 [Browser selection](#85-browser-selection)
   - 8.6 [Panel state, search and refresh](#86-panel-state-search-and-refresh)
   - 8.7 [Browser clipboard](#87-browser-clipboard)
   - 8.8 [Path utilities](#88-path-utilities)
   - 8.9 [Batch file operations](#89-batch-file-operations)
   - 8.10 [JSON, metadata and checksums](#810-json-metadata-and-checksums)
   - 8.11 [Folder trees and file creation](#811-folder-trees-and-file-creation)
   - 8.12 [Opening assets from the browser](#812-opening-assets-from-the-browser)
9. [`console` module — Editor console and logs](#9-console-module--editor-console-and-logs)
   - 9.1 [Reading the log](#91-reading-the-log)
   - 9.2 [Counting and summarising](#92-counting-and-summarising)
   - 9.3 [Writing to the console](#93-writing-to-the-console)
   - 9.4 [Managing the buffer and the panel](#94-managing-the-buffer-and-the-panel)
   - 9.5 [A typical health check](#95-a-typical-health-check)
10. [`lua` module — Bridge into the game Lua VM](#10-lua-module--bridge-into-the-game-lua-vm)
   - 10.1 [Running and evaluating](#101-running-and-evaluating)
   - 10.2 [Compile checking](#102-compile-checking)
   - 10.3 [The level script](#103-the-level-script)
   - 10.4 [Scripts, modules and events](#104-scripts-modules-and-events)
   - 10.5 [Inspecting the VM](#105-inspecting-the-vm)
   - 10.6 [A project-wide script check](#106-a-project-wide-script-check)
11. [`project` module — Project, configuration, plugins and mods](#11-project-module--project-configuration-plugins-and-mods)
   - 11.1 [Layout](#111-layout)
   - 11.2 [Configuration files](#112-configuration-files)
   - 11.3 [Plugins and mods](#113-plugins-and-mods)
   - 11.4 [Build settings and game builds](#114-build-settings-and-game-builds)
12. [`assets` module — Creating, inspecting and validating assets](#12-assets-module--creating-inspecting-and-validating-assets)
   - 12.1 [Types](#121-types)
   - 12.2 [Creating assets](#122-creating-assets)
   - 12.3 [Browsing and statistics](#123-browsing-and-statistics)
   - 12.4 [The dependency graph](#124-the-dependency-graph)
   - 12.5 [Health checks](#125-health-checks)
   - 12.6 [A full content audit](#126-a-full-content-audit)
13. [`packages` module — Installing Python libraries (pip)](#13-packages-module--installing-python-libraries-pip)
   - 13.1 [Availability](#131-availability)
   - 13.2 [Installing and removing](#132-installing-and-removing)
   - 13.3 [Where packages go](#133-where-packages-go)
   - 13.4 [Long installs without freezing the editor](#134-long-installs-without-freezing-the-editor)
   - 13.5 [Querying what is installed](#135-querying-what-is-installed)
   - 13.6 [Importing what you just installed](#136-importing-what-you-just-installed)
   - 13.7 [Raw pip access](#137-raw-pip-access)
   - 13.8 [Things worth knowing](#138-things-worth-knowing)
14. [`inputsim` module — Simulated input for the running game](#14-inputsim-module--simulated-input-for-the-running-game)
   - 14.1 [Availability and timing](#141-availability-and-timing)
   - 14.2 [Keyboard and text](#142-keyboard-and-text)
   - 14.3 [Mouse](#143-mouse)
   - 14.4 [Gamepads](#144-gamepads)
   - 14.5 [Touch](#145-touch)
   - 14.6 [Actions](#146-actions)
   - 14.7 [What the editor does with simulated input](#147-what-the-editor-does-with-simulated-input)
15. [`icebox.log` module — System logging](#15-iceboxlog-module--system-logging)
16. [Component types — Full reference](#16-component-types--full-reference)
17. [Supported asset types](#17-supported-asset-types)
18. [Command line & automation](#18-command-line--automation)
   - 18.1 [Flags](#181-flags)
   - 18.2 [Exit code](#182-exit-code)
   - 18.3 [Examples](#183-examples)
   - 18.4 [Startup scripts vs. the command line](#184-startup-scripts-vs-the-command-line)
   - 18.5 [Safety notes](#185-safety-notes)
19. [Practical examples](#19-practical-examples)
20. [FAQ and troubleshooting](#20-faq-and-troubleshooting)

---

## 1. Introduction and architecture

### What is the Python API in IceBoxEngine?

**Python API** is a scripting interface for the **IceBoxEngine editor**. Unlike the Lua API, which is used for game logic (object scripts, widgets, cinematics), the Python API is designed for:

- **Automating routine tasks** in the editor
- **Batch operations** on entities (bulk rename, move, delete)
- **Scene management** (create, save, load)
- **Working with project files** (content browser)
- **Getting diagnostic information** (FPS, memory, resources, CPU and network profiling)
- **Extending editor functionality** without rebuilding the engine

### How does it work?

```
┌─────────────────────────────────────────────┐
│             IceBoxEngineEditor              │
│                                             │
│  ┌──────────────────────────────────────┐   │
│  │         Python Console               │   │
│  │  >>> editor.create_entity('Player')  │   │
│  │  >>> engine.fps()                    │   │
│  └──────────────────────────────────────┘   │
│                    │                         │
│                    ▼                         │
│  ┌──────────────────────────────────────┐   │
│  │            Python Runtime            │   │
│  │  • Python initialization (pybind11)  │   │
│  │  • stdout/stderr capture             │   │
│  │  • Module management                 │   │
│  │  • Event system                      │   │
│  │  • Timer system                      │   │
│  └──────────────────────────────────────┘   │
│                    │                         │
│       ┌────────────┼────────────┐            │
│       ▼            ▼            ▼            │
│  ┌────────┐  ┌──────────┐  ┌─────────┐      │
│  │ editor │  │  engine   │  │ browser │      │
│  │ scene  │  │  console  │  │ assets  │      │
│  │ lua    │  │  project  │  │ packages│      │
│  │        │  │           │  │ inputsim│      │
│  └────────┘  └──────────┘  └─────────┘      │
│   Entities    Engine       Files            │
│   Components  Resources    Assets           │
│   Folders     Audio        Navigation       │
│   Panels      Stats        References       │
│   Levels      Console log  Validation       │
│   Lua bridge  Config       Creation         │
│   Undo/Redo   Window       pip packages     │
│                            Game input       │
└─────────────────────────────────────────────┘
```

The same API is reachable without the UI: `IceBoxEngine --python script.py --quit-after-python`
runs a script after the editor is up and exits with a meaningful status code — see
[18. Command line & automation](#18-command-line--automation).

### Key technologies

| Technology | Description |
|-----------|-------------|
| **pybind11** | C++ ↔ Python bindings that allow calling C++ functions from Python |
| **Modular system** | API split into modules: `editor`, `scene`, `engine`, `browser`, `console`, `lua`, `project`, `assets`, `packages`, `inputsim` |
| **Full CPython 3.12** | The complete standard library ships with the editor — `socket`, `ssl`, `ctypes`, `sqlite3`, `zlib` — so pip and any PyPI package work |
| **ECS (EnTT)** | Entity Component System — entity data stored in components |

### Python API vs Lua API

| Feature | Python API | Lua API |
|---------|-----------|---------|
| **Purpose** | Editor automation | Game logic |
| **When it works** | Editor only | Play mode |
| **Access to** | Scene, editor, files | Physics, input, camera, AI |
| **Undo/Redo** | ✅ Supported | No |
| **File operations** | ✅ Full access | Limited |
| **Batch operations** | ✅ Batch functions | No |
| **Reads the editor log** | ✅ `console` module | No |
| **Drives the other language** | ✅ `lua` module runs Lua | No |
| **Plays the game for a test** | ✅ `inputsim` presses keys, buttons and touches in Play | ✅ `InputSim` |
| **Runs unattended** | ✅ Command line + exit code | No |
| **Third-party libraries** | ✅ pip / PyPI via `packages` | No |

---

## 2. Quick start

### Opening the "Run Python Script" window

All Python tooling lives in a single dockable panel. Open it from the main menu:

> **`Tools → Run Python Script`**

This opens the panel titled **Python Console** — the central surface for everything in this guide. From here you write and run Python, pull in ready-made snippets, save and load script files, and read the built-in API reference. In practice, almost all day-to-day Python work in IceBoxEngine happens in this one window.

#### Window layout

The panel is split into four areas, top to bottom:

| Area | What it is |
|------|-----------|
| **Menu bar** | Four menus: *Run Python Script*, *Show Console*, *Snippets*, *Help* (detailed below). |
| **Script editor** | A multi-line code editor with Python syntax highlighting, a small toolbar, and optional live error markers. Executed with the **Run Script** button. |
| **Quick command** | A single-line input for one-off commands, with Tab-completion and Up/Down history. Executed with **Execute** or `Enter`. |
| **Status bar** | The last execution status, plus a reminder of the available modules and `help()`. |

When a file is loaded, its name is shown in parentheses next to the **Script Editor:** label.

#### Menu bar reference

**`Run Python Script`** — manage script files and the on-disk tool scripts:

| Item | Action |
|------|--------|
| **Save Script…** (`Ctrl+S`) | Save the editor contents. Prompts for a path the first time, then overwrites it. |
| **Save Script As…** (`Ctrl+Shift+S`) | Save the editor contents to a new file. |
| **Load Script…** (`Ctrl+O`) | Load a `.py` file into the editor. |
| **Export History…** | Write the quick-command history to `Tools/PythonScripts/history.txt`. |
| *(discovered scripts)* | Every `.py` file under `Tools/PythonScripts/` is listed here, grouped into submenus by folder. Click one to run it; hover to see its full path. |
| **Run Python Script…** | Pick one or more `.py` files from disk and run them right away. |
| **Reload Scripts** | Re-scan `Tools/PythonScripts/` after you add, rename, or delete files. |
| **Reload API Autocomplete** | Rebuild the editor's completion index (e.g. after new imports or bindings). |
| **Run Startup Scripts** | Run everything in `Tools/PythonScripts/Startup/` again. |
| **Open Scripts Folder** | Open `Tools/PythonScripts/` in the OS file browser. |

> If no scripts are found, the menu shows *"No scripts found. Drop .py files in Tools/PythonScripts"*.

**`Show Console`** — actions on the interactive console environment:

| Item | Action |
|------|--------|
| **Reset Environment** | Wipe everything you defined in the interactive console (variables, functions, imports) and recreate a clean namespace with `help()`. |
| **Clear History** | Clear the quick-command history. |

**`Snippets`** — one-click code templates grouped by topic: entities, content browser, diagnostics (FPS / memory / render / network stats / a 30-second network trace), components, batch operations, camera & scene, and events & timers. Picking a snippet loads it into either the quick-command field or the script editor, ready to run or edit.

**`Help`** — print API references straight into the log:

| Item | Action |
|------|--------|
| **Show API Reference** | Run `help()` — the full module overview. |
| **Show Editor API** | List every `editor` function, grouped by category. |
| **Show Browser API** | List every `browser` function. |
| **Show Scene API** | List every `scene` function. |
| **Engine API** | List every `engine` function. |
| **Show Console API** | List every `console` function. |
| **Show Lua API** | List every `lua` function. |
| **Show Project API** | List every `project` function. |
| **Show Assets API** | List every `assets` function. |
| **Show Packages API** | List every `packages` function. |

#### The script editor

The editor is a real code editor, not just a text box. Its toolbar (above the editor) and the shortcuts that work while editing:

| Button | Shortcut | Action |
|--------|----------|--------|
| **Un** / **Re** | — | Undo / redo edits. |
| **Se** | `Ctrl+F` | Find. `Ctrl+H` opens find **and** replace. `Aa` toggles case sensitivity; `<` / `>` step through matches. |
| **Ln** | `Ctrl+G` | Go to a line number. |
| **fn** | — | Function navigator — jump to any `def` / `class` in the script (callbacks are highlighted). |
| **+T** | — | Insert a code template (control flow, functions, classes, editor loops, events…). |
| **Auto** | — | Auto-compile: while ticked, the script is syntax-checked ~0.6 s after you stop typing and the offending line is flagged. |

**Autocomplete** pops up under the cursor once you have typed two or more characters. It draws from the built-in API, live runtime bindings, and the functions you have defined in the current script, and shows the selected entry's signature below the list. Use `↑` / `↓` to choose, `Tab` or `Enter` to accept, `Esc` to dismiss. It stays closed inside comments and strings.

Press **Run Script** to execute the whole editor, or **Clear** to reset it to an empty buffer.

#### Quick command field

For quick one-liners, use the **Quick Command** input at the bottom: type a command and press `Enter` (or click **Execute**). `Tab` completes the current word; `↑` / `↓` walk through your last 100 commands.

#### Console vs. global execution scope

There are two namespaces, and it is worth knowing which one your code lands in:

- The **interactive console** — the **Run Script** button *and* the **Quick Command** field — runs in a **persistent console namespace** that is seeded from the global one at startup. Variables, functions, and imports you create there stay available for later commands until you choose **Console → Reset Environment** (or call `editor.reset_console_environment()`), which wipes the namespace and re-seeds it from the global scope. From a script you can reach that namespace with `editor.execute_in_console()`.
- **Script files** — discovered tool scripts, **Run Python Script…**, **Run Startup Scripts**, `editor.execute_file()`, `editor.execute_string()` and everything started from the command line — run in the main (`__main__`) namespace. While a file runs, `__file__` is set to its path and `sys.argv` starts with that path.
- The console behaves like a **REPL**: type an expression and its value is echoed, exactly as in `python` itself. `editor.execute_in_console()` returns that value in its `result` field.
- Either way, each run is wrapped as **one undo step**: a single `editor.undo()` reverts everything the script changed. **Events and timers** registered from any scope persist (they are owned by the engine), so a `Startup` script can install handlers that keep working for the whole session.

#### Tool script folders

Two editor-only folders back this window. They are tooling, **not** game content, and are never shipped with the game:

- `Tools/PythonScripts/` — your tool scripts. Each subfolder becomes a category submenu.
- `Tools/PythonScripts/Startup/` — scripts that run once automatically when the editor starts.
- `Tools/PythonScripts/Lib/` and `Tools/PythonScripts/Modules/` — importable helper modules. Both are on `sys.path` from startup, so `import my_helpers` just works.

Every engine module — `editor`, `lua`, `engine`, `console`, `browser` and the rest — is a global of every script and can be imported by name as well, so a helper module begins with `import editor, lua` like any other Python module instead of reaching through `__main__`.

See [5.22 User scripts & script execution](#522-user-scripts--script-execution) for the matching API (`run_user_script`, `rediscover_user_scripts`, `execute_file`, …).

### First commands

```python
# Show help
help

# Get FPS
engine.fps()

# Create an entity
uuid = editor.create_entity('MyEntity')
print(f'Created entity with UUID: {uuid}')

# Move the entity
editor.set_position(uuid, 100, 200)

# Get a list of all entities
names = editor.get_entity_names()
print(names)
```

### Core concepts

- **UUID** — unique 64-bit entity identifier (`uint64`). Each entity has its own UUID.
- **Component** — a data block attached to an entity (Transform, SpriteRenderer, Rigidbody, etc.)
- **Instance** — an instance of a multi-instance component (for example, SpriteRenderer can have multiple sprites).
- **Module** — group of related functions (`editor`, `scene`, `engine`, `browser`).

---

## 3. Python basics — Guide for beginners

> This section is a short but complete reference of basic Python. If you already know Python — feel free to jump to [section 4](#4-api-modules--overview). If not — read this section, and you will be able to confidently write scripts in the IceBoxEngine Python console.

---

### 3.1 Variables and data types

In Python you do not need to declare a variable type — it is inferred automatically from the assigned value.

```python
# Integer (int)
health = 100
score = 0
entity_count = 42

# Floating point number (float)
speed = 3.5
zoom = 1.0
pi = 3.14159

# String (str) — text in quotes
name = 'Player'
path = "Content/Textures/hero.png"
greeting = "Hello, world!"

# Boolean value (bool) — True or False
is_alive = True
is_paused = False

# Empty value (None) — means "nothing"
result = None
```

#### Type check

```python
x = 42
print(type(x))     # <class 'int'>

y = 3.14
print(type(y))     # <class 'float'>

name = 'Player'
print(type(name))  # <class 'str'>
```

#### Type conversion

```python
# String → number
x = int('42')       # 42
y = float('3.14')   # 3.14

# Number → string
s = str(100)         # '100'
s = str(3.14)        # '3.14'

# Float → int (drops the fractional part)
n = int(3.7)         # 3

# Int → float
f = float(5)         # 5.0

# Anything → boolean
bool(0)       # False
bool(1)       # True
bool('')      # False  (empty string)
bool('hello') # True   (non-empty string)
bool([])      # False  (empty list)
bool([1, 2])  # True   (non-empty list)
```

---

### 3.2 Arithmetic operations

```python
a = 10
b = 3

a + b     # 13    — addition
a - b     # 7     — subtraction
a * b     # 30    — multiplication
a / b     # 3.333 — division (always returns float)
a // b    # 3     — integer division (drops remainder)
a % b     # 1     — modulo
a ** b    # 1000  — exponentiation (10³)
```

#### Shorthand notation

```python
x = 10
x += 5    # x = x + 5 → 15
x -= 3    # x = x - 3 → 12
x *= 2    # x = x * 2 → 24
x /= 4    # x = x / 4 → 6.0
```

---

### 3.3 Comparison operations and logical operators

#### Comparison

```python
a = 10
b = 20

a == b    # False — equal
a != b    # True  — not equal
a > b     # False — greater than
a < b     # True  — less than
a >= b    # False — greater or equal
a <= b    # True  — less or equal
```

#### Logical operators

```python
x = True
y = False

x and y   # False — AND (both must be True)
x or y    # True  — OR (at least one True)
not x     # False — NOT (invert)

# Combinations
a = 5
(a > 0) and (a < 10)   # True — a in range (0, 10)
(a == 5) or (a == 10)  # True — a equals 5 or 10
not (a > 100)          # True — a is NOT greater than 100
```

---

### 3.4 Strings (str)

Strings are one of the most used types. In the IceBoxEngine console you constantly work with strings (entity names, file paths, components).

#### Creating strings

```python
s1 = 'Single quotes'
s2 = "Double quotes"
s3 = '''Multiline
string'''
```

#### Basic operations

```python
name = 'Player'

len(name)              # 6 — string length
name.upper()           # 'PLAYER' — uppercase
name.lower()           # 'player' — lowercase
name.startswith('P')   # True
name.endswith('er')    # True
name.replace('Player', 'Enemy')  # 'Enemy'

# Concatenation
first = 'Player'
second = 'One'
full = first + second       # 'PlayerOne'
full = first + ' ' + second # 'Player One'

# Repetition
line = '-' * 20   # '--------------------'
```

#### String formatting (f-strings)

F-strings are the most convenient way to insert values into text. Put `f` before quotes and use `{}` to insert expressions.

```python
name = 'Player'
health = 100
x, y = 150.5, 200.3

# Simple insertion
print(f'Name: {name}')               # Name: Player
print(f'Health: {health}')           # Health: 100

# Expressions inside {}
print(f'Sum: {2 + 3}')               # Sum: 5
print(f'Position: ({x}, {y})')       # Position: (150.5, 200.3)

# Number formatting
pi = 3.14159
print(f'Pi = {pi:.2f}')              # Pi = 3.14 (2 digits after the dot)

fps = 59.7
print(f'FPS: {fps:.0f}')             # FPS: 60 (no decimals)

size = 15667.2
print(f'Size: {size/1024:.1f} KB')   # Size: 15.3 KB
```

#### Indexing and slicing

```python
s = 'Hello World'

s[0]      # 'H'     — first character (0-based)
s[1]      # 'e'     — second character
s[-1]     # 'd'     — last character
s[-2]     # 'l'     — second to last

s[0:5]    # 'Hello' — slice from 0 to 5 (excluding 5)
s[6:]     # 'World' — from 6 to end
s[:5]     # 'Hello' — from start to 5
```

#### Splitting and joining

```python
path = 'Content/Textures/player.png'

parts = path.split('/')   # ['Content', 'Textures', 'player.png']
folder = parts[0]          # 'Content'
filename = parts[-1]       # 'player.png'

# Reverse operation — join
'/'.join(['Content', 'Textures', 'hero.png'])
# 'Content/Textures/hero.png'

# Membership check
'player' in path   # True
'enemy' in path    # False
```

---

### 3.5 Lists (list)

List is an ordered collection of elements. Elements can be added, removed, and modified.

#### Creation and basic operations

```python
# Creation
enemies = ['Slime', 'Bat', 'Skeleton']
numbers = [1, 2, 3, 4, 5]
empty = []

# Length
len(enemies)         # 3

# Access by index (0-based)
enemies[0]           # 'Slime'
enemies[1]           # 'Bat'
enemies[-1]          # 'Skeleton' (last)

# Modify an element
enemies[0] = 'BigSlime'

# Membership check
'Bat' in enemies     # True
'Dragon' in enemies  # False
```

#### Adding and removing

```python
fruits = ['apple', 'banana']

fruits.append('cherry')     # Add to end → ['apple', 'banana', 'cherry']
fruits.insert(0, 'mango')   # Insert at index → ['mango', 'apple', 'banana', 'cherry']

fruits.remove('banana')     # Remove by value
fruits.pop()                # Remove and return last item
fruits.pop(0)               # Remove and return item by index

fruits.clear()              # Clear the list
```

#### List slices

```python
numbers = [0, 1, 2, 3, 4, 5, 6, 7, 8, 9]

numbers[2:5]    # [2, 3, 4]
numbers[:3]     # [0, 1, 2]
numbers[7:]     # [7, 8, 9]
numbers[::2]    # [0, 2, 4, 6, 8] — every second
```

#### Useful methods

```python
numbers = [3, 1, 4, 1, 5, 9]

sorted(numbers)          # [1, 1, 3, 4, 5, 9] — new sorted list
numbers.sort()           # Sorts the list in place
numbers.reverse()        # Reverses the list
numbers.count(1)         # 2 — how many times 1 appears
numbers.index(4)         # 2 — index of first 4

# Min, max, sum
min(numbers)   # 1
max(numbers)   # 9
sum(numbers)   # 23
```

#### Joining lists

```python
a = [1, 2, 3]
b = [4, 5, 6]
c = a + b          # [1, 2, 3, 4, 5, 6]
a.extend(b)        # a is now [1, 2, 3, 4, 5, 6]
```

---

### 3.6 Tuples (tuple)

Tuple is like a list, but **immutable**. Many IceBoxEngine API functions return tuples (for example, position `(x, y, z)`).

```python
# Creation
pos = (100.0, 200.0, 0.0)
size = (1920, 1080)

# Access by index
pos[0]    # 100.0
pos[1]    # 200.0

# Unpacking — the most convenient way
x, y, z = pos         # x=100.0, y=200.0, z=0.0
width, height = size  # width=1920, height=1080

# Unpacking from IceBoxEngine API functions
x, y, z = editor.get_position(uuid)
sx, sy = editor.get_scale(uuid)
cam_x, cam_y = editor.get_camera_position()
```

> ⚠️ Tuples **cannot be modified** after creation. If you need to change them — create a new tuple or use a list.

---

### 3.7 Dictionaries (dict)

Dictionary is a collection of key-value pairs. IceBoxEngine API uses dictionaries heavily for component data.

#### Creation and access

```python
# Creation
player = {
    'name': 'Hero',
    'health': 100,
    'position': (0, 0, 0),
    'alive': True
}

# Access by key
player['name']       # 'Hero'
player['health']     # 100

# Safe access (won't fail if key is missing)
player.get('score', 0)    # 0 (key 'score' not found, returns default)

# Modification
player['health'] = 80

# Add new key
player['score'] = 500

# Deletion
del player['alive']
```

#### Checking and iteration

```python
settings = {'show_grid': True, 'snap_to_grid': False, 'grid_size': 32}

# Key check
'show_grid' in settings    # True
'theme' in settings        # False

# Iterate keys
for key in settings:
    print(key)

# Iterate key-value pairs
for key, value in settings.items():
    print(f'{key} = {value}')

# All keys and values
settings.keys()     # dict_keys(['show_grid', 'snap_to_grid', 'grid_size'])
settings.values()   # dict_values([True, False, 32])
```

#### Using with IceBoxEngine API

```python
# Get component data (returns a dict)
data = editor.get_component(uuid, 'Rigidbody')
print(data['body_type'])       # 0 (Static, the default)
print(data['gravity_scale'])   # 1.0

# Set component data (pass a dict)
editor.set_component(uuid, 'Camera', {
    'ortho_width': 1920.0,
    'background_color': (0.1, 0.1, 0.2)
})

# Entity info is also a dict
info = editor.get_entity_info(uuid)
print(info['name'])
print(info['components'])
```

---

### 3.8 Conditional statements (if / elif / else)

Conditions let you execute different code depending on the situation.

> ⚠️ **Important**: in Python blocks are defined by **indentation** (4 spaces). Incorrect indentation is an error.

```python
# Simple condition
health = 50

if health <= 0:
    print('Player is dead')

# Condition with alternative
if health > 50:
    print('Health is fine')
else:
    print('Health is low')

# Multiple conditions
if health > 75:
    print('Excellent health')
elif health > 25:
    print('Average health')
elif health > 0:
    print('Critical health!')
else:
    print('Player is dead')
```

#### Practical examples with IceBoxEngine

```python
# Check if entity exists before working with it
uuid = editor.find_entity('Player')
if uuid:
    x, y, z = editor.get_position(uuid)
    print(f'Player at ({x}, {y})')
else:
    print('Player not found in the scene')

# Check play mode
if editor.is_play_mode():
    print('Game is running')
    if editor.is_paused():
        print('(paused)')
else:
    print('Editor mode')

# Check component before modifying
if editor.has_component(uuid, 'Rigidbody'):
    editor.set_component(uuid, 'Rigidbody', {'gravity_scale': 0})
else:
    editor.add_component(uuid, 'Rigidbody')
    print('Rigidbody added')
```

---

### 3.9 Loops (for / while)

#### `for` loop — iterating elements

```python
# Iterate a list
fruits = ['apple', 'banana', 'cherry']
for fruit in fruits:
    print(fruit)

# Iterate with index
for i, fruit in enumerate(fruits):
    print(f'{i}: {fruit}')
# 0: apple
# 1: banana
# 2: cherry

# Iterate a range of numbers
for i in range(5):        # 0, 1, 2, 3, 4
    print(i)

for i in range(2, 8):     # 2, 3, 4, 5, 6, 7
    print(i)

for i in range(0, 20, 5): # 0, 5, 10, 15 (step 5)
    print(i)
```

#### Practical examples with IceBoxEngine

```python
# Iterate all entities
names = editor.get_entity_names()
for name in names:
    print(name)

# Iterate and search
uuids = editor.get_entity_uuids()
for uuid in uuids:
    if editor.has_component(uuid, 'Rigidbody'):
        name = editor.get_entity_name(uuid)
        print(f'{name} — has physics')

# Create entities in a loop
for i in range(10):
    uuid = editor.create_entity(f'Enemy_{i}')
    editor.set_position(uuid, i * 100, 0)

# Iterate folders
for folder in editor.get_folders():
    entities = editor.get_entities_in_folder(folder)
    print(f'📁 {folder}: {len(entities)} entities')
```

#### `while` loop — repeat while condition is true

```python
# Simple while loop
count = 0
while count < 5:
    print(count)
    count += 1
# 0, 1, 2, 3, 4
```

#### `break` and `continue`

```python
# break — stop the loop
for name in editor.get_entity_names():
    if name == 'Player':
        print('Player found!')
        break   # Stop searching

# continue — skip iteration
uuids = editor.get_entity_uuids()
for uuid in uuids:
    if not editor.has_component(uuid, 'SpriteRenderer'):
        continue   # Skip entities without a sprite
    path = editor.get_sprite(uuid)
    print(f'{editor.get_entity_name(uuid)}: {path}')
```

---

### 3.10 Functions (def)

Functions are blocks of code that can be called multiple times.

#### Definition and call

```python
# Simple function
def greet():
    print('Hello!')

greet()   # Hello!

# Function with parameters
def greet_player(name):
    print(f'Hello, {name}!')

greet_player('Alex')   # Hello, Alex!

# Function with return value
def add(a, b):
    return a + b

result = add(3, 5)   # 8

# Default parameters
def create_enemy(name='Slime', health=100):
    print(f'Created {name} with HP={health}')

create_enemy()                    # Created Slime with HP=100
create_enemy('Dragon', 500)       # Created Dragon with HP=500
create_enemy(health=200)          # Created Slime with HP=200
```

#### Practical functions for IceBoxEngine

```python
# Function to create a configured entity
def spawn_enemy(name, x, y, sprite_path):
    uuid = editor.create_entity(name)
    editor.set_position(uuid, x, y)
    editor.set_sprite(uuid, sprite_path)
    editor.add_component(uuid, 'Rigidbody')
    editor.add_component(uuid, 'Collider')
    return uuid

enemy1 = spawn_enemy('Slime', 100, 0, 'Content/Textures/slime.png')
enemy2 = spawn_enemy('Bat', 300, 0, 'Content/Textures/bat.png')

# Function for a report
def scene_report():
    names = editor.get_entity_names()
    print(f'Entities: {len(names)}')
    print(f'FPS: {engine.fps():.0f}')
    print(f'Scene: {scene.get_path()}')

scene_report()
```

#### Lambda functions

Lambda is a one-line function. Often used for timers and events.

```python
# Regular function
def square(x):
    return x * x

# Equivalent lambda
square = lambda x: x * x

print(square(5))   # 25

# Use with IceBoxEngine timers
editor.set_timer(3.0, lambda: print('3 seconds passed!'))
editor.set_timer(5.0, lambda: editor.log_info('Timer fired'))
```

---

### 3.11 Importing modules

Python has a rich standard library. The most useful modules for IceBoxEngine:

```python
# Math
import math

math.pi                  # 3.14159...
math.sqrt(16)            # 4.0
math.sin(math.pi / 2)   # 1.0
math.cos(0)              # 1.0
math.degrees(math.pi)   # 180.0
math.radians(90)         # 1.5707...
math.ceil(3.2)           # 4
math.floor(3.8)          # 3

# Random numbers
import random

random.randint(1, 100)                       # Random integer from 1 to 100
random.uniform(0.5, 2.0)                     # Random float from 0.5 to 2.0
random.choice(['red', 'blue', 'green'])      # Random element from a list
random.shuffle(my_list)                      # Shuffle list in place

# Working with JSON
import json

data = {'name': 'Player', 'health': 100}
text = json.dumps(data)      # Dict → JSON string
back = json.loads(text)      # JSON string → dict

# Time
import time

time.time()       # Current time (Unix timestamp)

# Regular expressions
import re

matches = re.findall(r'\d+', 'Tree_01 and Tree_02')  # ['01', '02']
```

#### Example: random entity placement

```python
import random

for i in range(20):
    uuid = editor.create_entity(f'Star_{i}')
    x = random.uniform(-500, 500)
    y = random.uniform(-500, 500)
    editor.set_position(uuid, x, y)
    editor.set_rotation(uuid, random.uniform(0, 360))
    scale = random.uniform(0.5, 1.5)
    editor.set_scale(uuid, scale, scale)
```

---

### 3.12 Error handling (try / except)

If code can fail, wrap it in `try/except` to handle errors gracefully.

```python
# Basic syntax
try:
    result = 10 / 0
except ZeroDivisionError:
    print('Division by zero!')

# Catch any error
try:
    uuid = editor.find_entity('Player')
    x, y, z = editor.get_position(uuid)
except Exception as e:
    print(f'Error: {e}')

# try / except / finally
try:
    data = editor.get_component(uuid, 'Camera')
    print(data['ortho_width'])
except Exception as e:
    editor.log_error(f'Failed to get component: {e}')
finally:
    print('This code runs always')
```

---

### 3.13 Python built-in functions

The most useful built-in functions that are **always available** without imports:

| Function | Description | Example |
|---------|----------|--------|
| `print(x)` | Output to console | `print('Hello')` |
| `len(x)` | Length (string, list, dict) | `len([1, 2, 3])` → `3` |
| `type(x)` | Object type | `type(42)` → `<class 'int'>` |
| `int(x)` | Convert to integer | `int('42')` → `42` |
| `float(x)` | Convert to float | `float('3.14')` → `3.14` |
| `str(x)` | Convert to string | `str(100)` → `'100'` |
| `bool(x)` | Convert to boolean | `bool(0)` → `False` |
| `abs(x)` | Absolute value | `abs(-5)` → `5` |
| `round(x, n)` | Round to n digits | `round(3.14159, 2)` → `3.14` |
| `min(...)` | Minimum | `min(3, 1, 4)` → `1` |
| `max(...)` | Maximum | `max(3, 1, 4)` → `4` |
| `sum(list)` | Sum of elements | `sum([1, 2, 3])` → `6` |
| `range(n)` | Sequence of numbers | `list(range(5))` → `[0,1,2,3,4]` |
| `enumerate(list)` | Elements with indices | `list(enumerate(['a','b']))` → `[(0,'a'),(1,'b')]` |
| `zip(a, b)` | Pairing | `list(zip([1,2], ['a','b']))` → `[(1,'a'),(2,'b')]` |
| `sorted(list)` | Sorted copy | `sorted([3,1,2])` → `[1,2,3]` |
| `reversed(list)` | Reversed order | `list(reversed([1,2,3]))` → `[3,2,1]` |
| `isinstance(x, T)` | Type check | `isinstance(42, int)` → `True` |
| `any(list)` | Any True? | `any([False, True, False])` → `True` |
| `all(list)` | All True? | `all([True, True, False])` → `False` |

---

### 3.14 List and dictionary comprehensions

Compact way to build lists and dicts from loops.

#### List comprehension

```python
# Classic way
squares = []
for i in range(10):
    squares.append(i ** 2)

# List comprehension — same, but one line
squares = [i ** 2 for i in range(10)]
# [0, 1, 4, 9, 16, 25, 36, 49, 64, 81]

# With condition (filtering)
even = [i for i in range(20) if i % 2 == 0]
# [0, 2, 4, 6, 8, 10, 12, 14, 16, 18]
```

#### Using with IceBoxEngine

```python
# Get names of all entities with physics
physics_uuids = editor.find_entities_by_component('Rigidbody')
physics_names = [editor.get_entity_name(u) for u in physics_uuids]
print(physics_names)

# Filter entities by position (only those to the right of x=0)
uuids = editor.get_entity_uuids()
right_side = [u for u in uuids if editor.get_position(u)[0] > 0]
print(f'To the right of center: {len(right_side)} entities')

# Dict: name → position for all entities
positions = {
    editor.get_entity_name(u): editor.get_position(u)
    for u in editor.get_entity_uuids()
}
print(positions)
```

---

### 3.15 Helpful techniques

#### Multiple assignment

```python
x, y, z = 100, 200, 0
a = b = c = 0
```

#### Ternary operator

```python
status = 'alive' if health > 0 else 'dead'
label = f'Player ({status})'
```

#### Unpacking collections

```python
first, *rest = [1, 2, 3, 4, 5]
# first = 1, rest = [2, 3, 4, 5]

head, *middle, tail = [1, 2, 3, 4, 5]
# head = 1, middle = [2, 3, 4], tail = 5
```

#### Check for None

```python
result = editor.find_entity('Boss')

if result is None:
    print('Not found')

# Or shorter (0 and None are both "false")
if not result:
    print('Not found')
```

#### Call chaining

```python
# Find and act immediately
uuid = editor.find_entity('Player')
if uuid:
    editor.set_position(uuid, 0, 0)
```

#### Final cheat sheet

```
Types:       int, float, str, bool, None, list, tuple, dict
Operators:   + - * / // % **  ==  !=  > < >= <=  and or not  in
Control:     if / elif / else / for / while / break / continue
Functions:   def name(parameters): ... return value
Lambda:      lambda x: expression
Import:      import module
Errors:      try: ... except: ... finally: ...
f-strings:   f'text {variable} text {expression:.2f}'
Lists:       [item for item in iterable if condition]
```

---

## 4. API modules — overview

| Module | Description | Example |
|--------|----------|--------|
| `editor` | Entities, components, transforms, panels, camera, levels, events, Python runtime | `editor.create_entity('Box')` |
| `scene` | Saving/loading scenes, statistics, validation, exporting/importing entities | `scene.save('Content/level.icemap')` |
| `engine` | Engine version, FPS, memory, CPU/GPU/Lua and network profilers, resources, audio, window, platform | `engine.fps()` |
| `browser` | Content browser, files, folders, JSON, checksums | `browser.list_files()` |
| `console` | Editor console log — read, search, filter, save, write | `console.get_errors()` |
| `lua` | Bridge into the game Lua VM — run, evaluate, compile-check | `lua.compile_all()` |
| `project` | Config files, plugins, mods, build settings and game builds, project layout | `project.get_config('Engine')` |
| `assets` | Asset creation, dependency graph, validation | `assets.find_missing()` |
| `packages` | Install third-party Python libraries with pip | `packages.install('requests')` |
| `inputsim` | Simulated keys, text, mouse, gamepads, touches and actions for the game in Play | `inputsim.key('space')` |
| `icebox.log` | System logging to engine console | `icebox.log.info('Hello')` |

Every module also answers for itself: `editor.api()`, `scene.api()`, `engine.api()`, `browser.api()`,
`console.api()`, `lua.api()`, `project.api()`, `assets.api()`, `packages.api()` and `inputsim.api()` each print a grouped
listing of that module's functions, always matching the build you are running.

---

## 5. `editor` module — Working with the editor

The largest and most important module. Provides full control over the scene, entities, and the editor.

---

### 5.1 Entities (Entity)

#### `editor.create_entity(name='Entity')` → `int`

Creates a new empty entity with the specified name. Returns UUID.

```python
uuid = editor.create_entity('Player')
print(f'Created entity: {uuid}')

# Without name — will be "Entity"
uuid2 = editor.create_entity()
```

> ✅ Automatically records state for Undo.
> 🔔 Generates `entity_created` event.

#### `editor.delete_entity(uuid)` → `bool`

Deletes an entity by UUID. Returns `True` on success.

```python
success = editor.delete_entity(uuid)
if success:
    print('Entity deleted')
```

> 🔔 Generates `entity_deleted` event.

#### `editor.delete_entity_by_name(name)` → `bool`

Deletes the first found entity with the specified name.

```python
editor.delete_entity_by_name('TempEntity')
```

#### `editor.duplicate_entity(uuid)` → `int`

Duplicates an entity with all components. The copy is offset 50 pixels to the right. Returns UUID of the copy.

```python
copy_uuid = editor.duplicate_entity(original_uuid)
editor.set_entity_name(copy_uuid, 'Player_Copy')
```

#### `editor.instantiate(class_path, x=0, y=0, z=0)` → `int`

Creates an entity from a class file (`.ice_class`) at the specified position. Returns UUID.

```python
enemy = editor.instantiate('Content/Enemies/Slime.ice_class', 500, 300)
```

#### `editor.get_entity_names()` → `list[str]`

Returns list of names of all entities in the current scene.

```python
names = editor.get_entity_names()
for name in names:
    print(name)
```

#### `editor.get_entity_uuids()` → `list[int]`

Returns list of UUIDs of all entities.

```python
uuids = editor.get_entity_uuids()
print(f'Total entities: {len(uuids)}')
```

#### `editor.find_entity(name)` → `int`

Finds entity UUID by exact name. Returns `0` if not found.

```python
uuid = editor.find_entity('Player')
if uuid != 0:
    print(f'Found Player: {uuid}')
else:
    print('Player not found')
```

#### `editor.find_entities(pattern)` → `list[int]`

Finds all entities whose names match a regular expression (regex). Case-insensitive.

```python
# Find all entities starting with "Enemy"
enemies = editor.find_entities('^Enemy')

# Find entities containing "wall" (any case)
walls = editor.find_entities('wall')

# Find entities like "Tree_01", "Tree_02", ...
trees = editor.find_entities(r'Tree_\d+')
```

#### `editor.entity_exists(uuid)` → `bool`

Checks if an entity with the given UUID exists.

```python
if editor.entity_exists(uuid):
    print('Entity exists')
```

#### `editor.get_entity_name(uuid)` → `str`

Returns entity name by UUID. Empty string if not found.

```python
name = editor.get_entity_name(uuid)
```

#### `editor.set_entity_name(uuid, name)` → `bool`

Sets a new name for the entity.

```python
editor.set_entity_name(uuid, 'NewName')
```

#### `editor.get_entity_info(uuid)` → `dict`

Returns full info about an entity: name, position, scale, rotation, folder, component list.

```python
info = editor.get_entity_info(uuid)
# Result:
# {
#     'uuid': 123456789,
#     'name': 'Player',
#     'position': (100.0, 200.0, 0.0),
#     'scale': (1.0, 1.0),
#     'rotation': 0.0,
#     'folder': 'Characters',
#     'components': ['Transform', 'SpriteRenderer', 'Rigidbody', 'Script']
# }
```

#### `editor.get_entity_components(uuid)` → `list[str]`

Returns list of component names attached to the entity.

```python
comps = editor.get_entity_components(uuid)
print(comps)  # ['Transform', 'SpriteRenderer', 'Rigidbody']
```

#### `editor.get_component_types()` → `list[str]`

Returns list of **all** supported component types in the engine.

```python
types = editor.get_component_types()
# ['Transform', 'SpriteRenderer', 'Camera', 'Rigidbody', 'Collider',
#  'Flipbook', 'Audio', 'Animator', 'Skeleton', 'Tilemap', 'FX',
#  'Widget', 'PointLight', 'SpotLight', 'PointMarker', 'Decal', 'Script', 'AI', 'Joint',
#  'Destructible', 'ClassComponent', 'Stencil', 'GameplayTag', 'Interface',
#  'Replication', 'Hierarchy']
```

> 26 built-in types, followed by the component types of the loaded native plugins, such as `'MyPlugin.Spinner'` (see [Plugin components](#plugin-components)). See [Component kinds](#component-kinds) for which of them can be added or removed — `editor.describe_components()` returns the same table as data.

---

### 5.2 Selection

#### `editor.select_entity(name)` → `bool`

Selects an entity by name in the Level Outliner.

```python
editor.select_entity('Player')
```

> 🔔 Generates `selection_changed` event.

#### `editor.select_entity_by_uuid(uuid)` → `bool`

Selects an entity by UUID.

```python
editor.select_entity_by_uuid(uuid)
```

#### `editor.select_entities(uuids)` → `bool`

Selects multiple entities by UUID list (previous selection cleared).

```python
editor.select_entities([uuid1, uuid2, uuid3])
```

#### `editor.select_all()` → `bool`

Selects all entities in the scene.

```python
editor.select_all()
```

#### `editor.clear_selection()`

Clears current selection.

```python
editor.clear_selection()
```

> 🔔 Generates `selection_changed` event.

#### `editor.get_selected()` → `list[str]`

Returns names of all selected entities.

```python
selected = editor.get_selected()
print(f'Selected: {selected}')
```

#### `editor.get_selected_uuids()` → `list[int]`

Returns UUIDs of all selected entities.

```python
selected_uuids = editor.get_selected_uuids()
```

---

### 5.3 Transforms (Transform)

Each entity has a `Transform` component with position, scale, and rotation.

#### `editor.get_position(uuid)` → `tuple(x, y, z)`

Returns entity position as `(x, y, z)`.

```python
x, y, z = editor.get_position(uuid)
print(f'Position: ({x}, {y}, {z})')
```

#### `editor.set_position(uuid, x, y, z=0)` → `bool`

Sets absolute entity position.

```python
editor.set_position(uuid, 100, 200)       # z defaults to 0
editor.set_position(uuid, 100, 200, 5)    # with z (layer)
```

#### `editor.translate(uuid, dx, dy, dz=0)` → `bool`

Moves entity by the specified delta (relative move).

```python
# Move right by 50 pixels
editor.translate(uuid, 50, 0)

# Move up and raise layer
editor.translate(uuid, 0, 100, 1)
```

#### `editor.get_scale(uuid)` → `tuple(x, y)`

Returns entity scale as `(x, y)`.

```python
sx, sy = editor.get_scale(uuid)
```

#### `editor.set_scale(uuid, x, y)` → `bool`

Sets entity scale.

```python
editor.set_scale(uuid, 2.0, 2.0)  # Scale up 2x
editor.set_scale(uuid, -1, 1)     # Flip horizontally
```

#### `editor.get_rotation(uuid)` → `float`

Returns entity rotation in **degrees**.

```python
angle = editor.get_rotation(uuid)
```

#### `editor.set_rotation(uuid, rotation)` → `bool`

Sets rotation in degrees.

```python
editor.set_rotation(uuid, 45.0)   # Rotate 45°
editor.set_rotation(uuid, 0.0)    # Reset rotation
```

> **In Play.** `set_position`, `translate`, `set_scale`, `set_rotation`, their `batch_*` versions,
> `set_transform`, `set_component(uuid, 'Transform', ...)`, `align_entities`, `distribute_entities` and
> `snap_entities_to_grid` move the entity's physics body with it, together with its separate collider bodies and
> without the smoothing of physics interpolation, and a new scale rebuilds its colliders — the same as the Lua
> setters ([Lua API → Transform and physics bodies](LuaAPI-EN-DOC.md#transform-and-physics-bodies)).

---

### 5.4 Components

#### `editor.has_component(uuid, component_type)` → `bool`

Checks if the entity has a component of the given type.

```python
if editor.has_component(uuid, 'Rigidbody'):
    print('Has physics body')
```

**Supported types**: `Transform`, `SpriteRenderer`, `Camera`, `Rigidbody`, `Collider`, `Flipbook`, `Audio`, `Animator`, `Skeleton`, `Tilemap`, `FX`, `Widget`, `PointLight`, `SpotLight`, `PointMarker`, `Decal`, `Script`, `AI`, `Joint`, `Destructible`, `ClassComponent`, `Stencil`, `GameplayTag`, `Interface`, `Replication`, `Hierarchy`, and the type names of [plugin components](#plugin-components)

> ℹ️ `PointLight` and `SpotLight` are two faces of one underlying light component, so an entity carrying either will report `True` for `has_component` on both. Use `get_instance_count(uuid, 'PointLight')` / `get_instance_count(uuid, 'SpotLight')` to tell which kind of lights it actually holds.

#### `editor.add_component(uuid, component_type)` → `bool`

Adds a component to the entity. Returns `False` if already present.

```python
editor.add_component(uuid, 'Rigidbody')
editor.add_component(uuid, 'Collider')
editor.add_component(uuid, 'SpriteRenderer')
```

#### `editor.remove_component(uuid, component_type)` → `bool`

Removes a component from the entity.

```python
editor.remove_component(uuid, 'Rigidbody')
```

#### Component kinds

Every component falls into one of five kinds, and the API tells you which:

| Kind | `add_component` | `remove_component` | Types |
|------|:---:|:---:|-------|
| **core** | ❌ | ❌ | `Transform`, `Tag`, `ID`, `Stencil`, `Replication` — every entity always has them |
| **managed** | ❌ | ❌ | `Hierarchy` — created and destroyed by `set_parent` / `clear_parent` |
| **instanced** | ✅ | ✅ | `SpriteRenderer`, `Flipbook`, `Audio`, `FX`, `Tilemap`, `Widget`, `PointLight`, `SpotLight`, `PointMarker`, `Decal`, `Joint`, `ClassComponent` |
| **single** | ✅ | ✅ | `Camera`, `Rigidbody`, `Collider`, `Animator`, `Skeleton`, `Script`, `AI`, `Destructible`, `GameplayTag`, `Interface` |
| **plugin** | ✅ | ✅ | Every type a loaded native plugin registers — see [Plugin components](#plugin-components) |

`add_component` returns `False` when the component is already present or when the type cannot be added.
`remove_component` returns `False` for core and managed types and logs a warning explaining why.

> `describe_components()` lists 28 built-in rows while `get_component_types()` returns 26 built-in types:
> the two identity components `Tag` and `ID` are readable with `get_component()` but are not offered as
> addable types. Both then add one entry per plugin component type.

> **Adding an instanced component also creates its first instance**, exactly like the editor's own
> *Add Component* menu — so `add_component(uuid, 'PointLight')` gives you a light you can see, not an
> empty holder. Use `editor.add_instance()` for further instances.
>
> `PointLight` and `SpotLight` share one storage component, so an entity can hold both. Removing one
> leaves the other untouched.

#### `editor.describe_components()` → `list[dict]`

The whole table above as data — `type`, `kind`, `addable`, `removable`, `multi_instance`, `notes`.
Plugin component types follow the built-in ones with the kind `'plugin'`, their tooltip (or display
name) as `notes` and one more key, `plugin` — the name of the plugin that registered them.

```python
for c in editor.describe_components():
    flag = '+' if c['addable'] else ' '
    print(f"{flag} {c['type']:<16} {c['kind']:<10} {c['notes']}")
```

#### `editor.describe_component(component_type)` → `dict`

One row of it, or an empty dict when the name is unknown.

```python
info = editor.describe_component('SpriteRenderer')
print(info['kind'], info['multi_instance'])   # instanced True
```

#### `editor.get_addable_component_types()` → `list[str]`

Only the types `add_component()` accepts.

#### `editor.get_multi_instance_component_types()` → `list[str]`

Only the types that hold several instances — the ones `add_instance()` / `get_instance_count()` work with.

```python
# Add every renderable component a tool needs, skipping the ones that cannot be added
for kind in editor.get_addable_component_types():
    print(kind)
```

#### `editor.get_component(uuid, component_type)` → `dict`

Returns component data as a Python dictionary.

**Example for Transform:**
```python
data = editor.get_component(uuid, 'Transform')
# {
#     'position': (100.0, 200.0, 0.0),
#     'scale': (1.0, 1.0),
#     'rotation': 0.0,
#     'enabled': True,          # its own Enabled flag: the whole entity is on
#     'visible': True,          # drawn in the editor viewport
#     'render_in_game': True    # drawn in play mode / the shipped game
# }
```

> All six fields are writable. `enabled` is the master switch for the whole entity — and, through it, for its children
> ([Lua API → Disabling an entity](LuaAPI-EN-DOC.md#disabling-an-entity)); `visible` and `render_in_game` control
> editor and game rendering independently.

```python
# Hide an entity in the editor but keep it in the game
editor.set_component(uuid, 'Transform', {'visible': False, 'render_in_game': True})
```

**Example for Camera:**
```python
cam = editor.get_component(uuid, 'Camera')
# {
#     'primary': True,
#     'ortho_width': 1.0,               # zoom: world units per screen pixel, larger = more of the world
#     'offset': (0.0, 0.0),
#     'background_color': (0.1, 0.1, 0.15),
#     'near_plane': -1.0,
#     'far_plane': 1.0,
#     'player_index': -1,              # -1 = all players, 0..3 = split-screen slot
#     'viewport_rect': (0.0, 0.0, 1.0, 1.0),   # x, y, width, height in 0..1
#     'shake_intensity': 0.0,
#     'shake_duration': 0.0,
#     'render_layers': 4294967295,      # layers this camera draws (all by default)
#     'render_target': '',              # texture name to render into ('' = the screen)
#     'target_size': (256, 256),        # texture size in pixels
#     'target_filter': 0,               # 0 Linear, 1 Nearest
#     'background_alpha': 1.0,
#     'update_rate': 0.0,               # redraws per second, 0 = every frame
#     'manual_update': False,           # draw only when a script asks
#     'render_order': 0,                # lower orders draw first
#     'lighting': True,
#     'post_process': False
# }
```

> All of the above are writable. Writing `shake_intensity` + `shake_duration` arms a camera shake; `player_index` is clamped to `-1..3`. `target_size` is clamped to `1..8192` per side, `target_filter` and `background_alpha` to `0..1`, and `update_rate` cannot go below `0`. A camera with a `render_target` draws into that texture in Play instead of on the screen (Lua API → Camera → *Render layers and render to texture*).

> **`render_layers`** — of a camera and of every sprite, flipbook, skeleton, tilemap, FX, widget, decal and light (component and instance) — is a mask: bit N is layer N, `1` = `Default` only. Writing it accepts a mask, a layer name or a list of layer names and indices (names ignore letter case and are the ones set in Preferences → Rendering); an unknown name or an index outside `0..31` raises `ValueError`.

**Example for Rigidbody:**
```python
rb = editor.get_component(uuid, 'Rigidbody')
# {
#     'body_type': 0,         # 0 = Static, 1 = Dynamic, 2 = Kinematic
#     'fixed_rotation': False,
#     'gravity_scale': 1.0,
#     'linear_damping': 0.0,
#     'angular_damping': 0.01,
#     'is_bullet': False,
#     'allow_sleep': True,
#     'ragdoll_enabled': False,
#     'ragdoll_gravity_scale': 1.0,
#     'ragdoll_angular_damping': 0.5
# }
```

**Example for Collider:**
```python
col = editor.get_component(uuid, 'Collider')
# {
#     'box_count': 1,
#     'sphere_count': 0,
#     'capsule_count': 1,
#     'polygon_count': 1,
#     'chain_count': 0,
#     'boxes':    [ { ...shared fields..., 'size': (50.0, 50.0) } ],
#     'spheres':  [ ],
#     'capsules': [ { ...shared fields..., 'radius': 10.0, 'length': 40.0 } ],
#     'polygons': [ { ...shared fields..., 'points': [(0.0, 0.0), (1.0, 0.0), (0.5, 1.0)] } ],
#     'chains':   [ ]
# }
```

Every entry in `boxes` / `spheres` / `capsules` / `polygons` / `chains` carries the same **shared field set**, plus its shape-specific fields:

| Field | Type | Description |
|-------|------|-------------|
| `name` | `str` | Collider name |
| `density` | `float` | Mass density — not on chains |
| `friction` | `float` | Surface friction |
| `restitution` | `float` | Bounciness |
| `is_sensor` | `bool` | Sensor (no collision response, still reports overlap) — not on chains |
| `is_one_way` | `bool` | One-way platform behaviour |
| `one_way_dir` | `int` | `0` None, `1` Up, `2` Down, `3` Left, `4` Right |
| `enable_contact_events` | `bool` | Report begin/end contact |
| `enable_sensor_events` | `bool` | Report sensor overlap |
| `enable_hit_events` | `bool` | Report hard hits |
| `enable_presolve_events` | `bool` | Report pre-solve callbacks |
| `cast_shadow` | `bool` | Collider casts a shadow |
| `shadow_origin` | `int` | Shadow origin mode — not on chains |
| `shadow_edge_fade` | `float` | Shadow edge fade |
| `shadow_z_order` | `float` | Shadow Z order |
| `dont_block_shadows` | `bool` | Do not occlude other shadows |
| `collision_group` | `int` | Collision group index |
| `collision_enabled` | `int` | Collision mask bits, `0..3` |
| `separate_body` | `bool` | Give this collider its own physics body — not on chains |
| `position` | `(x, y, z)` | Local offset from the entity |
| `scale` | `(x, y)` | Local scale |
| `rotation` | `float` | Local rotation in degrees |
| `size` | `(w, h)` | **box only** — width and height in sprite units (1 = 64 px); the box grows right and up from `position`, its bottom-left corner |
| `radius` | `float` | **sphere and capsule only** — in sprite units (1 = 64 px) |
| `length` | `float` | **capsule only** — the straight section in sprite units (1 = 64 px) |
| `points` | `[(x, y), ...]` | **polygon and chain only** — the outline in sprite units (1 = 64 px) around `position`; at least 3 points for a polygon and 2 for a chain, up to 4096. A list that is not pairs of finite numbers, or is shorter or longer, is skipped with a warning |
| `loop` | `bool` | **chain only** — the last point connects back to the first |
| `reverse_side` | `bool` | **chain only** — collide from the other side (an open chain normally collides from the left of its drawing direction, a loop from outside) |

```python
# Read one box collider in full
box = editor.get_component(uuid, 'Collider')['boxes'][0]
print(box['is_one_way'], box['collision_group'])
```

> ℹ️ `set_component(uuid, 'Collider', {...})` edits colliders **already present**, matching list entries by index — it never creates or deletes them. To change the collider count use `add_collider` / `remove_collider` (see [5.4.1](#541-individual-colliders)).

**Example for SpriteRenderer:**
```python
sr = editor.get_component(uuid, 'SpriteRenderer')
# {
#     'instance_count': 1,
#     'sprite_path': 'Content/Textures/player.png',
#     'attach_to_collider': '',   # name of the collider this sprite follows ('' = none)
#     'attach_to_socket': '',     # name of the socket this sprite follows ('' = none)
#     'color': (1.0, 1.0, 1.0, 1.0),
#     'flip_x': False,
#     'flip_y': False,
#     'ysort': False,
#     'ysort_bias': 0.0,
#     'visible': True,
#     'render_in_game': True,
#     'texture': '',                    # texture by name instead of the sprite ('' = the sprite)
#     'render_layers': 1,               # render layers mask, 1 = Default
#     'draw_mode': 0,              # 0 Simple, 1 Sliced (9-slice), 2 Tiled
#     'draw_size': (0.0, 0.0),     # pixels before scale, 0 = region size on that axis
#     'tile_mode': 0               # 0 Continuous, 1 Adaptive
# }
```

**Example for Audio:**
```python
audio = editor.get_component(uuid, 'Audio')
# {
#     'instance_count': 1,
#     'sound_path': 'Content/Sounds/jump.wav',
#     'group': -1,
#     'volume': -1.0,
#     'pitch': -1.0,
#     'loop': False,
#     'play_on_wake': False,
#     'spatial': False,
#     'min_distance': 1.0,
#     'max_distance': 100.0,
#     'stop_on_destroy': True
# }
```

`sound_path` is the audio file (`.wav`, `.mp3`, `.ogg`, `.flac`); its sound asset settings come
from the `.ice_sound` file next to it. `group` `-1`, `volume` `-1` and `pitch` `-1` mean "use the
value of the sound asset".

**Example for Flipbook:**
```python
fb = editor.get_component(uuid, 'Flipbook')
# {
#     'instance_count': 1,
#     'flipbook_path': 'Content/Flipbooks/run.ice_flipbook',
#     'playing': True,
#     'speed': 1.0,
#     'color': (1.0, 1.0, 1.0, 1.0),
#     'flip_x': False,
#     'flip_y': False,
#     'ysort': False,
#     'ysort_bias': 0.0,
#     'visible': True,
#     'render_layers': 1,               # render layers mask, 1 = Default
#     'draw_mode': 0,
#     'draw_size': (0.0, 0.0),
#     'tile_mode': 0
# }
```

**Example for Animator:**
```python
anim = editor.get_component(uuid, 'Animator')
# {
#     'animation_path': 'Content/Animations/player.ice_animation',
#     'target_sprite_name': '',     # which SpriteRenderer instance the animator drives
#     'current_state': 'Idle',
#     'state_time': 0.5,
#     'current_frame': 3,
#     'is_transitioning': False
# }
```

> ℹ️ `set_component` accepts `animation_path` and `target_sprite_name` for `Animator` — `current_state`, `state_time`, `current_frame`, and `is_transitioning` are runtime playback state and are read-only.

**Example for Skeleton:**
```python
sk = editor.get_component(uuid, 'Skeleton')
# {
#     'skeleton_path': 'Content/Skeletons/hero.ice_skeleton',
#     'current_animation': 'run',
#     'current_skin': 'default',
#     'playing': True,
#     'loop': True,
#     'speed': 1.0,
#     'color': (1.0, 1.0, 1.0, 1.0),
#     'flip_x': False,
#     'flip_y': False,
#     'visible': True,
#     'render_in_game': True,
#     'render_layers': 1,               # render layers mask, 1 = Default
#     'cast_shadow': False,
#     'dont_block_shadows': False,
#     'cast_shadow_mode': 0,          # 0 Colliders, 1 Contour
#     'shadow_origin': 0,             # 0 Bottom, 1 Center, 2 Top
#     'shadow_edge_fade': 0.0,
#     'shadow_z_order': 0.0,
#     'shading_mode': 1,              # 0 Lit, 1 Unlit
#     'blend_mode': 0,                # 0 Masked, 1 Additive, 2 Translucent, 3 Opaque
#     'alpha_clip_threshold': 0.5,
#     'material_path': '',
#     'ragdoll_enabled': False,
#     'ragdoll_auto_on_start': False,
#     'ragdoll_angular_damping': 0.5,
#     'ragdoll_gravity_scale': 1.0,
#     'bone_colliders_enabled': True,
#     'dynamics_enabled': True,       # simulate dynamic bones, hair and cloth
#     'dynamics_offscreen': False,    # keep simulating outside every camera
#     'dynamics_wind': (0.0, 0.0),    # local wind, px/s² (X right, Y up)
#     'dynamics_wind_scale': 1.0,     # share of the global wind
#     'dynamics_gravity_scale': 1.0
# }
```

> Every Skeleton field above is writable via `set_component`. `cast_shadow_mode` and `shading_mode` are clamped to `0..1`, `shadow_origin` to `0..2`, `blend_mode` to `0..3`; `dynamics_wind` takes a 2-tuple and `dynamics_wind_scale` cannot go below `0`.

**Example for PointLight:**
```python
light = editor.get_component(uuid, 'PointLight')
# {
#     'instance_count': 1,
#     'color': (1.0, 0.9, 0.7),
#     'intensity': 1.0,
#     'radius': 300.0,
#     'falloff': 2.0,
#     'cast_shadows': True,
#     'enabled': True,
#     'render_layers': 1               # render layers mask, 1 = Default
# }
```

**Example for SpotLight:**
```python
spot = editor.get_component(uuid, 'SpotLight')
# {
#     'instance_count': 1,
#     'color': (1.0, 1.0, 1.0),
#     'intensity': 1.0,
#     'radius': 500.0,
#     'falloff': 2.0,
#     'direction': (0.0, -1.0),
#     'inner_angle': 15.0,
#     'outer_angle': 30.0,
#     'cast_shadows': True,
#     'enabled': True,
#     'render_layers': 1               # render layers mask, 1 = Default
# }
```

**Example for Script:**
```python
sc = editor.get_component(uuid, 'Script')
# {
#     'file_name': 'CL_Player',
#     'class_path': 'Content/Classes/CL_Player.ice_class',
#     'override_class_defaults': False,
#     'override_lua_script': False,
#     'lua_script_override': '',
#     'visual_graph_override': '',
#     'instance_variables': ''
# }
```

> All seven fields are writable.

`instance_variables` holds the entity's [instance variable](Editor-EN-DOC.md#76-instance-variables)
values as a JSON object string — an empty string means "no overrides". Each key is a
variable name; each value records the variable's type and value:

```python
import json
values = {
    "Speed":  {"type": "Float", "value": 250.0},
    "Mode":   {"type": "Enum<EMode>", "value": "Patrol"},
    "Door":   {"type": "Entity", "value": door_uuid},          # UUID of another entity in the level
    "Points": {"type": "Array<Vec2>", "value": [[0, 0], [64, 32]]},
    "Loot":   {"type": "Map<String,Int>", "value": [["gold", 5], ["gem", 1]]}
}
editor.set_component(uuid, 'Script', {'instance_variables': json.dumps(values)})
```

The `type` must match the variable's type in the class graph (as written in the graph
editor: `Float`, `Array<Vec2>`, `Map<String,Int>`, `Enum<Name>`, …), otherwise the value is
ignored when the game starts. Vectors are `[x, y]` / `[x, y, z]`, colors `[r, g, b, a]`, sets
are lists and maps are lists of `[key, value]` pairs. A string that is not a JSON object is
rejected (`set_component` returns `False`).

**Example for AI:**
```python
ai = editor.get_component(uuid, 'AI')
# {
#     'ai_asset_path': 'Content/AI/enemy_ai.ice_ai',
#     'move_speed': 100.0,
#     'detection_radius': 200.0,
#     'attack_radius': 50.0,
#     'movement_mode': 0,              # 0 = Auto, 1 = Transform, 2 = Physics
#     'physics_arrival_radius': 6.0,
#     'perception_enabled': False,
#     'perception_sight_radius': 300.0,
#     'perception_sight_angle': 120.0,
#     'perception_hearing_radius': 500.0,
#     'perception_require_los': False,
#     'perception_forget_time': 5.0,
#     'perception_awareness_radius': 0.0,
#     'perception_use_facing_x': False,
#     'facing_x': 1.0,
#     'avoidance_enabled': False,
#     'avoidance_radius': 32.0,
#     'avoidance_priority': 1.0,
#     'avoidance_neighbor_distance': 200.0,
#     'avoidance_max_neighbors': 10,
#     'avoidance_time_horizon': 1.0,
#     'avoidance_obstacle_time_horizon': 0.5,
#     'perception_target_tags': ['Player'],
#     'patrol_points': [(100.0, 200.0), (300.0, 200.0)],
#     'current_patrol_index': 0
# }
```

Everything except `current_patrol_index` is writable:

```python
editor.set_component(uuid, 'AI', {
    'move_speed': 180.0,
    'movement_mode': 2,
    'perception_enabled': True,
    'perception_require_los': True,
    'perception_target_tags': ['Player', 'Ally'],
    'patrol_points': [(0, 0), (400, 0), (400, 300)]
})
```

> Writing `patrol_points` replaces the whole route and resets `current_patrol_index` to `0`. Writing `perception_target_tags` replaces the whole tag list. `movement_mode` is clamped to `0..2`, and the avoidance values to the ranges of the [AI Brain](Assets-EN-DOC.md#logic) fields: radius `0..1000`, priority `0..100`, neighbor distance `0..5000`, max neighbors `0..64`, both time horizons `0.05..10`.

**Example for FX:**
```python
fx = editor.get_component(uuid, 'FX')
# {
#     'instance_count': 1,
#     'fx_path': 'Content/FX/explosion.ice_fx',
#     'playing': False,
#     'loop': False,
#     'speed': 1.0,
#     'play_on_wake': False,
#     'visible': True,
#     'render_layers': 1               # render layers mask, 1 = Default
# }
```

**Example for Widget:**
```python
widget = editor.get_component(uuid, 'Widget')
# {
#     'instance_count': 1,
#     'widget_path': 'Content/UI/health_bar.ice_widget',
#     'visible': True,
#     'render_in_game': True,
#     'render_layers': 1,               # render layers of a widget in the world
#     'screen_space': True,
#     'scale': 1.0,
#     'render_order': 0,
#     'interactable': True,
#     'player_index': -1    # -1 = all players, 0..3 = specific player
# }
```

**Example for Tilemap:**
```python
tm = editor.get_component(uuid, 'Tilemap')
# {
#     'instance_count': 1,
#     'tilemap_path': 'Content/Maps/forest.ice_tm',
#     'visible': True,
#     'render_layers': 1,               # render layers mask, 1 = Default
#     'flip_x': False,
#     'flip_y': False,
#     'seamless_collision': True
# }
```

**Example for PointMarker:**
```python
pm = editor.get_component(uuid, 'PointMarker')
# {
#     'instance_count': 1,
#     'color': (1.0, 0.0, 0.0),
#     'shape': 0,    # 0 = Circle, 1 = Square, ...
#     'size': 10.0,
#     'visible': True
# }
```

**Example for Decal:**
```python
dc = editor.get_component(uuid, 'Decal')
# {
#     'instance_count': 1,
#     'decal_path': 'Content/Decals/DC_Crack.ice_decal',
#     'color': (1.0, 1.0, 1.0, 1.0),
#     'visible': True,
#     'render_layers': 1               # render layers mask, 1 = Default
# }
```

**Example for Joint:**
```python
joint = editor.get_component(uuid, 'Joint')
# {
#     'instance_count': 1,
#     'joint_type': 0,
#     'target_entity_tag': 'Ground',
#     'target_entity_uuid': 987654321,
#     'target_part_name': '',
#     'anchor_a': (0.0, 0.0),
#     'anchor_b': (0.0, 0.0),
#     'collide_connected': False,
#     'enable_spring': False,
#     'hertz': 1.0,
#     'damping_ratio': 0.7,
#     'enable_limit': False,
#     'enable_motor': False,
#     'motor_speed': 0.0,
#     'max_motor_torque': 0.0
# }
```

> ℹ️ Limits and break thresholds (`lower_limit`, `upper_limit`, `max_motor_force`, `break_force`, `break_torque`) are only available through `get_instance` / `set_instance` — see [5.13](#513-multi-instance-components).

**Example for Destructible:**
```python
d = editor.get_component(uuid, 'Destructible')
# {
#     'enabled': True,
#     'destruct_on_start': False,
#     'health': 100.0,
#     'fragment_count': 8,
#     'pattern': 0,
#     'fragment_shape': 0,              # 0 Rectangles, 1 Triangles, 2 Shards, 3 Splinters
#     'fragment_seed': 0,               # 0 = a different cut every time
#     'explosion_force': 200.0,
#     'impact_threshold': 5.0,
#     'impact_damage_scale': 0.0,       # > 0: hits deal (speed × scale) damage instead of breaking at once
#     'inherit_velocity': 0.0,          # 0..1
#     'fragment_lifetime': 5.0,         # 0 = permanent debris
#     'fragment_fade_time': 1.0,
#     'fragment_gravity_scale': 1.0,
#     'fragment_density': 1.0,
#     'fragment_friction': 0.3,
#     'fragment_restitution': 0.0,
#     'fragment_linear_damping': 0.4,
#     'fragment_angular_damping': 0.4,
#     'fragment_is_sensor': False,
#     'fragment_enable_contact_events': False,
#     'fragment_enable_sensor_events': False,
#     'fragment_enable_hit_events': False,
#     'fragment_enable_presolve_events': False,
#     'fragment_collision_group': 0,
#     'max_debris_count': 100,
#     'fragment_cast_shadow': False,
#     'fragment_dont_block_shadows': False,
#     'fragment_shadow_origin': 0,
#     'fragment_shadow_edge_fade': 0.0,
#     'fragment_shadow_z_order': 0.0,
#     'debris_generations': 0,          # 0..8, how many more times debris can break
#     'debris_fragment_count': 3,       # 2..32 pieces per break
#     'debris_impact_threshold': 0.0,   # hit speed that breaks a piece, 0 = scripts/explosions only
#     'debris_min_size': 8.0,           # pieces smaller than this never break
#     'debris_force_scale': 0.5,
#     'destroy_original': True
# }
```

> Every Destructible field above is writable via `set_component`.

**Example for ClassComponent:**
```python
cc = editor.get_component(uuid, 'ClassComponent')
# {
#     'instance_count': 2,
#     'class_path': 'Content/Classes/Turret.ice_class'    # first instance only
# }
```

> Use `get_instance` / `set_instance` to reach the other nested class instances and their local transforms.

**Example for Stencil:**
```python
st = editor.get_component(uuid, 'Stencil')
# {
#     'enabled': True,
#     'mode': 0,           # 0..2
#     'stencil_id': 1,     # 1..255
#     'compare_func': 0    # 0..1
# }
```

> On write, `mode`, `stencil_id`, and `compare_func` are clamped to the ranges above.

**Example for GameplayTag:**
```python
gt = editor.get_component(uuid, 'GameplayTag')
# {'tags': ['Enemy.Boss', 'Faction.Undead']}

# Writing replaces the whole set
editor.set_component(uuid, 'GameplayTag', {'tags': ['Enemy.Elite']})
```

**Example for Interface:**
```python
ic = editor.get_component(uuid, 'Interface')
# {'interfaces': ['IDamageable', 'IInteractable']}

# Writing replaces the whole set
editor.set_component(uuid, 'Interface', {'interfaces': ['IDamageable']})
```

**Example for Replication (network):**
```python
rep = editor.get_component(uuid, 'Replication')
# {
#     'replicate': False,
#     'owner_mode': 0,                 # 0 = Server, 1 = Player
#     'owner_player_id': 0,
#     'sync_transform': True,
#     'sync_velocity': True,
#     'sync_visuals': True,
#     'sync_full_state': True,
#     'full_state_rate_hz': 0.0,       # 0 = use the server default
#     'script_mode': 0,                # 0 = Auto, 1 = AlwaysRun, 2 = NeverRun
#     'relevancy': 0,                  # 0 = AreaOfInterest, 1 = AlwaysRelevant
#     'make_kinematic_on_clients': True,
#     'runtime_prefab_path': '',
#     'is_default': True               # read-only: True while every field is at its default
# }

# Make an entity a player-owned replicated actor
editor.add_component(uuid, 'Replication')
editor.set_component(uuid, 'Replication', {
    'replicate': True,
    'owner_mode': 1,
    'owner_player_id': 0,
    'relevancy': 1
})
```

> Every field except `is_default` is writable. `owner_mode` is clamped to `0..1`, `script_mode` to `0..2`, `relevancy` to `0..1`. Like `Stencil`, `Replication` cannot be removed with `remove_component`.

**Example for Hierarchy:**
```python
h = editor.get_component(uuid, 'Hierarchy')
# {
#     'parent_uuid': 123456789,        # 0 if the entity has no parent
#     'children': [111, 222, 333],
#     'local_position': (10.0, 0.0, 0.0),
#     'local_scale': (1.0, 1.0),
#     'local_rotation': 0.0
# }

# The local transform is writable
editor.set_component(uuid, 'Hierarchy', {
    'local_position': (0.0, 40.0, 0.0),
    'local_rotation': 15.0
})
```

> ⚠️ `parent_uuid` and `children` are **read-only** — change the links with `set_parent` / `clear_parent` (see [5.6](#56-folders)). Only `local_position`, `local_scale`, and `local_rotation` can be written.

#### Plugin components

Native plugins can register their own component types, named `Plugin.Type`
([Plugins & Mods → Class components](Plugins-And-Mods-EN-DOC.md#3144-class-components)). Every
component function of this section, the batch functions of [5.7](#57-batch-operations) and the
instance functions of [5.13](#513-multi-instance-components) accept those names.

**Example for a plugin component:**
```python
spinner = editor.get_component(uuid, 'MyPlugin.Spinner')
# {
#     'instance_count': 2,
#     'name': 'Spinner',               # the first instance
#     'type': 'MyPlugin.Spinner',
#     'position': (0.0, 0.0, 0.0),     # local, relative to the entity
#     'scale': (1.0, 1.0),
#     'rotation': 0.0,
#     'properties': {'speed': 90.0, 'tint': [1.0, 1.0, 1.0, 1.0], 'mode': 0}
# }

# Only the keys you pass change
editor.set_component(uuid, 'MyPlugin.Spinner', {'properties': {'speed': 180}})
```

* `get_component` / `set_component` work on the first instance of the type; `get_instance` /
  `set_instance` reach the others. `name`, `position`, `scale`, `rotation` and `properties` are
  writable, `type` and `instance_count` are not.
* `properties` holds every property the plugin declares, completed with its default: a `Vec2`,
  `Vec3` or `Color` comes back as a list, an `Enum` as the index of its choice, an `Asset` as a
  project path. Values you write are converted and clamped by the declaration, so
  `{'speed': '180'}` stores the number `180`; a key the plugin does not declare is stored as given.
* `add_component` adds the first instance with the default values. It returns `False` when the
  entity already holds the type or when no loaded plugin registers it. `remove_component` removes
  every instance of the type.
* An entity keeps the instances of a plugin that is not loaded: reading, writing and removing them
  still works, adding needs the plugin.

`get_instance(uuid, type, index)` — see section [5.13](#513-multi-instance-components).

#### `editor.set_component(uuid, component_type, data)` → `bool`

Sets component data from a Python dictionary. Pass **only** fields you want to change — others remain unchanged.

```python
# Change the camera's orthographic width only
editor.set_component(uuid, 'Camera', {'ortho_width': 1920.0})

# Configure rigidbody
editor.set_component(uuid, 'Rigidbody', {
    'body_type': 1,           # Dynamic
    'gravity_scale': 1.5,
    'fixed_rotation': True
})

# Change sprite and color
editor.set_component(uuid, 'SpriteRenderer', {
    'sprite_path': 'Content/Textures/enemy.png',
    'color': (1.0, 0.0, 0.0, 1.0),  # Red
    'flip_x': True
})

# Configure point light
editor.set_component(uuid, 'PointLight', {
    'color': (1.0, 0.8, 0.3),
    'intensity': 2.0,
    'radius': 500.0
})

# Configure audio
editor.set_component(uuid, 'Audio', {
    'sound_path': 'Content/Sounds/bgm.ogg',
    'volume': 0.7,
    'loop': True,
    'play_on_wake': True
})

# Configure collider — change properties of existing box colliders
editor.set_component(uuid, 'Collider', {
    'boxes': [
        {'size': (100, 50), 'density': 2.0, 'friction': 0.5}
    ]
})
```

#### `editor.find_entities_by_component(component_type)` → `list[int]`

Finds UUIDs of all entities that have the specified component.

```python
# Find all entities with a physics body
physics_entities = editor.find_entities_by_component('Rigidbody')
print(f'Physics objects: {len(physics_entities)}')

# Find all cameras
cameras = editor.find_entities_by_component('Camera')

# Find all lights
lights = editor.find_entities_by_component('PointLight')
```

---

### 5.4.1 Individual colliders

`get_component` / `set_component` treat the `Collider` component as one blob and cannot change how many colliders an entity has. These five functions work on a single collider at a time and can add and remove them.

The `shape` argument is `'box'`, `'sphere'`, `'capsule'`, `'polygon'` or `'chain'` (case-insensitive). An unknown shape logs a warning and returns `0` / `{}` / `False`.

#### `editor.get_collider_count(uuid, shape)` → `int`

Number of colliders of that shape on the entity. `0` if the entity has no `Collider` component.

```python
print(editor.get_collider_count(uuid, 'box'))       # 2
print(editor.get_collider_count(uuid, 'capsule'))   # 1
```

#### `editor.get_collider(uuid, shape, index)` → `dict`

One collider's full field set — the shared fields listed in [5.4](#54-components) plus its shape-specific size fields. Returns an empty dict if the index is out of range.

```python
for i in range(editor.get_collider_count(uuid, 'box')):
    box = editor.get_collider(uuid, 'box', i)
    print(box['name'], box['size'], box['is_sensor'])
```

#### `editor.set_collider(uuid, shape, index, data)` → `bool`

Changes one collider. Pass only the fields you want to change.

```python
# Turn the second box into a one-way platform facing up
editor.set_collider(uuid, 'box', 1, {
    'is_one_way': True,
    'one_way_dir': 1,
    'is_sensor': False
})

# Resize and offset a capsule
editor.set_collider(uuid, 'capsule', 0, {
    'radius': 12.0,
    'length': 48.0,
    'position': (0.0, 24.0, 0.0),
    'rotation': 0.0
})
```

#### `editor.add_collider(uuid, shape, name='')` → `bool`

Appends a new collider of that shape. **Creates the `Collider` component if the entity does not have one.** With no name, the engine default is used (`Box Collider`, `Sphere Collider`, `Capsule Collider`, `Polygon Collider`, `Chain Collider`). A new polygon starts as a 1 × 1 square, a new chain as a straight line of 3 points.

```python
editor.add_collider(uuid, 'box', 'Feet')
editor.add_collider(uuid, 'capsule', 'Body')
editor.add_collider(uuid, 'sphere')

# A triangular wedge and a ground line
editor.add_collider(uuid, 'polygon', 'Wedge')
editor.set_collider(uuid, 'polygon', 0, {'points': [(0, 0), (2, 0), (0, 1)]})
editor.add_collider(uuid, 'chain', 'Ground')
editor.set_collider(uuid, 'chain', 0, {'points': [(0, 0), (4, 0.5), (8, 0)], 'loop': False})
```

#### `editor.remove_collider(uuid, shape, index)` → `bool`

Removes one collider by index and destroys its runtime physics shape.

```python
editor.remove_collider(uuid, 'box', 0)

# Clear every sphere collider
while editor.get_collider_count(uuid, 'sphere') > 0:
    editor.remove_collider(uuid, 'sphere', 0)
```

> ✅ All five record Undo state.

---

### 5.5 Sprites (Sprite)

Convenient short functions for working with sprites (first SpriteRenderer instance).

#### `editor.set_sprite(uuid, sprite_path)` → `bool`

Sets sprite texture path. If SpriteRenderer is missing — it is created automatically.

```python
editor.set_sprite(uuid, 'Content/Textures/player.png')
```

#### `editor.get_sprite(uuid)` → `str`

Returns sprite texture path.

```python
path = editor.get_sprite(uuid)
```

#### `editor.set_sprite_color(uuid, r, g, b)` → `bool`

Sets sprite tint color (RGB, 0.0–1.0).

```python
editor.set_sprite_color(uuid, 1.0, 0.0, 0.0)  # Red
editor.set_sprite_color(uuid, 1.0, 1.0, 1.0)  # White (no tint)
```

#### `editor.set_sprite_alpha(uuid, alpha)` → `bool`

Sets sprite transparency (0.0 — fully transparent, 1.0 — opaque).

```python
editor.set_sprite_alpha(uuid, 0.5)  # Semi-transparent
```

---

### 5.6 Folders

Folders are used in the Level Outliner to organize entities into groups.

#### `editor.get_folders()` → `list[str]`

Returns list of all folder names.

```python
folders = editor.get_folders()
# ['Characters', 'Environment', 'UI']
```

#### `editor.create_folder(name)` → `bool`

Creates a new folder in the Level Outliner.

```python
editor.create_folder('Enemies')
```

#### `editor.delete_folder(name)` → `bool`

Deletes a folder.

```python
editor.delete_folder('OldFolder')
```

#### `editor.rename_folder(old_name, new_name)` → `bool`

Renames a folder.

```python
editor.rename_folder('Mobs', 'Enemies')
```

#### `editor.move_to_folder(uuid, folder_name)` → `bool`

Moves an entity to the specified folder.

```python
editor.move_to_folder(uuid, 'Characters')
```

#### `editor.move_to_root(uuid)` → `bool`

Moves an entity from a folder to the root.

```python
editor.move_to_root(uuid)
```

#### `editor.get_entity_folder(uuid)` → `str`

Returns the folder name that the entity is in. Empty string if in root.

```python
folder = editor.get_entity_folder(uuid)
```

#### `editor.get_entities_in_folder(folder_name)` → `list[int]`

Returns UUIDs of all entities in the specified folder.

```python
chars = editor.get_entities_in_folder('Characters')
```

#### `editor.get_root_entities()` → `list[int]`

Returns UUIDs of all entities in root (not in any folder).

```python
root = editor.get_root_entities()
```

#### Transform parenting

Attach/detach entities in the transform hierarchy (separate from outliner folders).

#### `editor.set_parent(child_uuid, parent_uuid)` → `bool`

Makes `child_uuid` a child of `parent_uuid`. Returns `False` and does nothing if either UUID is invalid, if they are the same, or if it would create a cycle. Creates a `Hierarchy` component on both entities as needed.

```python
sword = editor.find_entity('Sword')
hero = editor.find_entity('Hero')
editor.set_parent(sword, hero)
```

#### `editor.clear_parent(uuid)` → `bool`

Detaches `uuid` from its parent. Returns `True` if it had one.

```python
editor.clear_parent(sword)
```

#### `editor.get_parent(uuid)` → `int`

Returns the parent UUID, or `0` if the entity has no parent.

#### `editor.get_children(uuid)` → `list[int]`

Returns the UUIDs of the direct children.

```python
for child in editor.get_children(hero):
    print(editor.get_entity_name(child))
```

> ℹ️ You can also read the full link via `editor.get_component(uuid, 'Hierarchy')` → `{'parent_uuid', 'children', 'local_position', 'local_scale', 'local_rotation'}`.

---

### 5.7 Batch operations

Batch operations apply an action to many entities in one call. Return the number of successfully processed entities (except `batch_duplicate`).

#### `editor.batch_set_position(uuids, x, y, z=0)` → `int`

Sets the same position for all entities.

```python
uuids = editor.get_entity_uuids()
count = editor.batch_set_position(uuids, 0, 0)
print(f'Moved: {count}')
```

#### `editor.batch_translate(uuids, dx, dy, dz=0)` → `int`

Moves all entities by the specified delta.

```python
enemies = editor.find_entities('^Enemy')
editor.batch_translate(enemies, 100, 0)  # Move all enemies right
```

#### `editor.batch_delete(uuids)` → `int`

Deletes multiple entities.

```python
temp = editor.find_entities('^Temp')
deleted = editor.batch_delete(temp)
print(f'Deleted: {deleted}')
```

#### `editor.batch_scale(uuids, sx, sy)` → `int`

Sets scale for multiple entities.

```python
all_uuids = editor.get_entity_uuids()
editor.batch_scale(all_uuids, 2.0, 2.0)  # Scale up 2x
```

#### `editor.batch_rotate(uuids, rotation)` → `int`

Sets rotation for multiple entities (degrees).

```python
editor.batch_rotate(uuids, 45.0)
```

#### `editor.batch_move_to_folder(uuids, folder_name)` → `int`

Moves multiple entities to a folder.

```python
enemies = editor.find_entities('^Enemy')
editor.batch_move_to_folder(enemies, 'Enemies')
```

#### `editor.batch_duplicate(uuids)` → `list[int]`

Duplicates multiple entities. Returns list of UUIDs of copies.

```python
originals = editor.get_selected_uuids()
copies = editor.batch_duplicate(originals)
print(f'Created {len(copies)} copies')
```

#### `editor.batch_add_component(uuids, component_type)` → `int`

Adds a component to multiple entities.

```python
all_uuids = editor.get_entity_uuids()
editor.batch_add_component(all_uuids, 'Rigidbody')
```

#### `editor.batch_remove_component(uuids, component_type)` → `int`

Removes a component from multiple entities.

```python
editor.batch_remove_component(uuids, 'Collider')
```

#### `editor.batch_set_sprite(uuids, sprite_path)` → `int`

Sets sprite for multiple entities.

```python
trees = editor.find_entities('^Tree')
editor.batch_set_sprite(trees, 'Content/Textures/oak.png')
```

#### `editor.batch_set_sprite_color(uuids, r, g, b)` → `int`

Sets sprite color for multiple entities.

```python
editor.batch_set_sprite_color(uuids, 0.5, 0.5, 0.5)  # Darken
```

#### `editor.batch_rename(uuids, base_name)` → `int`

Renames entities with automatic numbering: `base_name_0`, `base_name_1`, ...

```python
trees = editor.find_entities('^Tree')
editor.batch_rename(trees, 'Tree')
# Result: Tree_0, Tree_1, Tree_2, ...
```

---

### 5.8 Camera & viewport

#### `editor.get_camera_position()` → `tuple(x, y)`

Returns editor camera position.

```python
x, y = editor.get_camera_position()
```

#### `editor.get_camera_zoom()` → `float`

Returns current camera zoom.

```python
zoom = editor.get_camera_zoom()
```

#### `editor.set_camera(x, y, zoom=-1)`

Sets editor camera position and zoom. If `zoom` is not specified or ≤ 0, zoom is unchanged.

```python
editor.set_camera(0, 0, 1.0)       # Center, default zoom
editor.set_camera(500, 300)        # Move camera, keep zoom
editor.set_camera(0, 0, 0.5)       # Zoom out
```

#### `editor.focus_entity(uuid)`

Focuses editor camera on the specified entity position.

```python
uuid = editor.find_entity('Player')
editor.focus_entity(uuid)
```

#### `editor.zoom_to_fit()`

Automatically adjusts camera to show all entities in the scene.

```python
editor.zoom_to_fit()
```

#### `editor.zoom_to_selection()`

Adjusts camera so all selected entities are visible.

```python
editor.select_entities(some_uuids)
editor.zoom_to_selection()
```

#### `editor.get_viewport_size()` → `tuple(width, height)`

Returns viewport size in pixels.

```python
w, h = editor.get_viewport_size()
print(f'Viewport: {w}x{h}')
```

#### `editor.screen_to_world(screen_x, screen_y)` → `tuple(x, y)`

Converts screen coordinates to world coordinates.

```python
world_x, world_y = editor.screen_to_world(400, 300)
```

#### `editor.is_viewport_focused()` → `bool`

Checks if the viewport is focused.

#### `editor.is_viewport_hovered()` → `bool`

Checks if the mouse is over the viewport.

#### `editor.get_camera_rotation()` → `float`

Rotation of the editor camera in degrees.

#### `editor.set_camera_zoom(zoom)` → `bool`

Changes only the zoom, keeping the camera where it is.

```python
editor.set_camera_zoom(editor.get_camera_zoom() * 0.5)   # zoom out 2x
```

#### `editor.pan_camera(dx, dy)` → `bool`

Moves the editor camera by a world-space delta.

```python
editor.pan_camera(0, 500)    # slide up
```

#### `editor.focus_position(x, y, z=0.0)` → `bool`

Moves the viewport camera onto a world position (the same request `editor.focus_entity()` makes).

#### `editor.world_to_screen(world_x, world_y)` → `tuple`

The inverse of `editor.screen_to_world()`: converts world coordinates into viewport pixel coordinates.

```python
uuid = editor.find_entity('Player')
x, y, z = editor.get_position(uuid)
print('player is at screen', editor.world_to_screen(x, y))
```

#### `editor.screenshot(path="")` → `str`

Captures the game viewport to a PNG and returns the path it will be written to,
or an empty string if the request was refused.

The capture happens **at the end of the current frame**, not inside the call: at
the moment your script runs, the frame you want does not exist yet. So the file
appears one frame later — poll `editor.is_screenshot_pending()` or come back on a
timer before reading it.

Only the game viewport is captured. Panels, the toolbar and the console are never
in the image, so a screenshot taken from editor automation matches what the built
game would produce.

Paths are **not** sandboxed here — this is a maintainer tool. A relative path
resolves against the project folder; an absolute path is used as given; an empty
path writes a timestamped file into `<project>/Screenshots`. Missing folders are
created, and `.png` is appended when the extension is missing.

```python
# timestamped, into <project>/Screenshots
path = editor.screenshot()

# named, relative to the project
editor.screenshot('Docs/shots/boss_fight.png')

# absolute
editor.screenshot('D:/captures/frame.png')
```

Only one capture can be queued at a time. Asking for a second one in the same
frame returns `''` and logs a warning rather than replacing the first. A minimized
or hidden editor window has nothing to capture, so the request is refused with `''`
as well (see [5.27 Screenshots](#527-screenshots)).

#### `editor.is_screenshot_pending()` → `bool`

`True` while a queued capture has not been written yet.

#### `editor.get_last_screenshot()` → `str`

Absolute path of the most recent capture that was attempted. Empty until one has
been.

```python
import os

def shoot_then_check():
    target = editor.screenshot('Docs/shots/proof.png')
    if not target:
        editor.log_error('screenshot refused')
        return

    def verify():
        if editor.is_screenshot_pending():
            editor.set_timer(0.1, verify)     # not written yet, come back
            return
        last = editor.get_last_screenshot()
        editor.log_info(f'{last} exists: {os.path.exists(last)}')

    editor.set_timer(0.1, verify)

shoot_then_check()
```

> **See also:** games capture their own screen with the `Screenshot` table in the
> Lua API, where paths are sandboxed to the writable saves area.

---

### 5.9 Editor panels

#### `editor.get_panel_names()` → `list[str]`

Returns list of all available panel names.

```python
panels = editor.get_panel_names()
for p in panels:
    print(f'{p}: {"✅" if editor.is_panel_visible(p) else "❌"}')
```

**Dockable panels** — can be shown and hidden freely:

`Hierarchy`, `Properties`, `Stats`, `ContentBrowser`, `Settings`, `NetworkPanel`, `AudioMixer`, `Profiler`, `WorldSettings`, `HotKeys`, `Documentation`, `LuaDebugger`, `Plugins`, `Console`, `PythonConsole`, `About`, `PropertyMatrix`, `LevelScriptEditor`, `TextNoteEditor`, `RemotePreview`

**One-shot dialog triggers** — setting them to `True` opens a modal; they reset themselves to `False` immediately, so `is_panel_visible` on them is almost always `False`:

`BuildGame`, `DLCPackager`

**Asset editor panels** — opened by `open_asset`, and can only be *closed* by name:

`TilesetEditor`, `TilemapEditor`, `ClassEditor`, `LuaScriptEditor`, `TextureSettings`, `SpriteEditor`, `FlipbookEditor`, `SkeletonEditor`, `SoundSettings`, `SpritesheetSlicer`, `AnimationEditor`, `MaterialEditor`, `MaterialInstanceEditor`, `MaterialFunctionEditor`, `MPCEditor`, `FXEditor`, `FontEditor`, `WidgetEditor`, `ViewEditor`, `CinemaEditor`, `Localization`, `AIEditor`, `VideoPlayer`

#### `editor.set_panel_visible(panel_name, visible)`

Shows or hides a panel.

```python
editor.set_panel_visible('Console', True)
editor.set_panel_visible('Properties', False)
```

> ⚠️ For **asset editor panels** only `visible=False` works — it closes every open instance of that panel. `visible=True` cannot work, because an asset panel needs a file to open: use `editor.open_asset(path)` instead. An unknown panel name is logged as a warning and otherwise ignored.

#### `editor.is_panel_visible(panel_name)` → `bool`

Checks if a panel is visible. For asset editor panels this returns `True` while at least one instance of that panel is open.

#### `editor.open_asset(asset_path)` → `bool`

Opens an asset file in the corresponding editor (Class Editor, Sprite Editor, etc.)

```python
editor.open_asset('Content/Classes/Player.ice_class')
editor.open_asset('Content/Sprites/hero.ice_sprite')
```

#### `editor.save_panel(panel_name)` → `bool`

Saves the currently open asset in the panel. If several instances of that panel are open, every dirty one is saved.

```python
editor.save_panel('ClassEditor')
```

> Only asset editor panels and `PropertyMatrix` can be saved. `SpritesheetSlicer` has nothing to save, so it returns `False`, as does any name that is not an asset panel. `VideoPlayer` saves the video's **Is Post Processed** / **Is Lit** settings to its `.ice_video` sidecar. For `PropertyMatrix`, saving applies its pending edits to every selected asset, exactly like **Apply to All**; `is_panel_dirty('PropertyMatrix')` reports whether edits are pending, `close_panel('PropertyMatrix')` applies them before hiding the panel, and `save_all_panels()` includes it.

#### `editor.close_panel(panel_name)` → `bool`

Saves and closes the panel.

```python
editor.close_panel('SpriteEditor')
```

#### `editor.is_panel_dirty(panel_name)` → `bool`

Checks if the panel has unsaved changes.

```python
if editor.is_panel_dirty('FXEditor'):
    editor.save_panel('FXEditor')
```

#### `editor.save_all_panels()`

Saves all panels with unsaved changes.

```python
editor.save_all_panels()
```

#### `editor.refresh_browser()`

Refreshes the content browser (usually updates automatically).

---

### 5.10 Play mode

#### `editor.is_play_mode()` → `bool`

Checks if play mode is running.

#### `editor.is_paused()` → `bool`

Checks if the game is paused.

#### `editor.play()`

Starts play mode.

```python
if not editor.is_play_mode():
    editor.play()
```

#### `editor.stop()`

Stops play mode.

#### `editor.pause()`

Pauses the game.

#### `editor.resume()`

Resumes the game.

```python
# Example of automated testing
editor.play()
editor.set_timer(5.0, lambda: editor.stop())  # Stop after 5 seconds
```

#### `editor.is_editor_cursor()` → `bool`

`True` while the pointer belongs to the editor. Outside Play mode this is always
`True`; during Play it mirrors the `Shift+F1` toggle (and it is forced `True` while
the camera is ejected, because the free camera needs the mouse).

#### `editor.set_editor_cursor(enabled)`

Gives the pointer to the editor (`True`) or back to the running game (`False`) —
the same switch as `Shift+F1`. With the game cursor active the pointer is confined
to the game viewport and the editor UI ignores the mouse; with the editor cursor
active the game receives no mouse input at all.

This never touches the **game** cursor: its visibility, its relative-mouse mode and
its sprite or flipbook stay exactly as the game's Lua left them, and are restored
when the pointer goes back to the game.

```python
editor.play()
editor.set_timer(1.0, lambda: editor.set_editor_cursor(True))   # inspect panels
```

#### `editor.toggle_editor_cursor()` → `bool`

Flips the switch and returns the new state (`True` = the editor owns the pointer).

#### `editor.get_cursor_owner()` → `str`

`'editor'` or `'game'`. The same value is in `editor.get_stats()['cursor_owner']`.

To press keys, buttons and touches in the running game — a test that plays it — use the
[`inputsim` module](#14-inputsim-module--simulated-input-for-the-running-game).

---

### 5.11 Undo / Redo

#### `editor.undo()`

Undo last action.

```python
editor.undo()
```

#### `editor.redo()`

Redo last undone action.

```python
editor.redo()
```

> ℹ️ Most API functions (create, delete, move, modify components) **automatically** record state for Undo. No need to call undo before each operation.

#### `editor.begin_undo()` / `editor.end_undo()`

Group many edits into a **single** undo step (an editor transaction). Every console command, script run, tool script, timer callback, and event callback is **already wrapped automatically**, so a whole script collapses into one `Ctrl+Z` — you rarely need these directly. Use them only for manual fine-grained control, and always pair them (calls may nest):

```python
editor.begin_undo()
try:
    for uuid in editor.get_entity_uuids():
        editor.translate(uuid, 100, 0)   # 1000 moves...
finally:
    editor.end_undo()                    # ...become ONE undo step
```

> ℹ️ Without grouping, each individual edit records its own undo snapshot. Because the undo history is capped, a large batch could otherwise evict your earlier history — transactions prevent that and are far faster on big scenes.

---

### 5.12 Clipboard

#### `editor.copy_entities(uuids)` → `bool`

Copies entities to the clipboard.

```python
editor.copy_entities([uuid1, uuid2])
```

#### `editor.cut_entities(uuids)` → `bool`

Cuts entities to the clipboard (removed on paste).

```python
editor.cut_entities([uuid1])
```

#### `editor.paste_entities()` → `list[int]`

Pastes entities from clipboard. Returns UUIDs of new entities. Copies are offset 50 pixels.

```python
new_uuids = editor.paste_entities()
```

#### `editor.has_clipboard()` → `bool`

Checks if clipboard has entities.

#### `editor.copy_selected()` → `bool`

Copies current selection to clipboard.

#### `editor.cut_selected()` → `bool`

Cuts current selection to clipboard.

---

### 5.13 Multi-instance components

Some components support multiple instances on one entity. For example, SpriteRenderer can have multiple sprite layers, PointLight — multiple light sources.

**Multi-instance components**: `SpriteRenderer`, `Flipbook`, `Audio`, `FX`, `Widget`, `PointLight`, `SpotLight`, `PointMarker`, `Decal`, `Tilemap`, `Joint`, `ClassComponent`, and every [plugin component](#plugin-components) type its plugin does not declare unique

#### `editor.get_instance_count(uuid, component_type)` → `int`

Returns the number of component instances.

```python
count = editor.get_instance_count(uuid, 'SpriteRenderer')
print(f'Sprites: {count}')
```

#### `editor.get_instance(uuid, component_type, index)` → `dict`

Returns data of a specific instance. Unlike `get_component`, returns **full information** including name, local position, scale, and rotation.

**SpriteRenderer:**
```python
sprite_data = editor.get_instance(uuid, 'SpriteRenderer', 1)
# {
#     'name': 'Shadow',
#     'sprite_path': 'Content/Textures/shadow.png',
#     'texture': '',                    # texture by name instead of the sprite ('' = the sprite)
#     'attach_to_collider': '',
#     'attach_to_socket': '',           # socket name this instance follows ('' = none)
#     'attach_socket_source': 0,        # 0=Auto, 1=Sprite, 2=Flipbook, 3=Skeleton
#     'attach_socket_source_index': -1, # source instance index, -1 = any
#     'attach_socket_inherit_flip_x': True,
#     'attach_socket_offset': (0.0, 0.0),
#     'attach_socket_offset_rotation': 0.0,
#     'color': (0.0, 0.0, 0.0, 0.5),
#     'flip_x': False,
#     'flip_y': False,
#     'ysort': False,
#     'ysort_bias': 0.0,
#     'visible': True,
#     'render_in_game': True,
#     'render_layers': 1,               # render layers mask, 1 = Default
#     'cast_shadow': False,
#     'cast_shadow_mode': 0,
#     'shadow_origin': 0,
#     'shadow_edge_fade': 0.0,
#     'shadow_z_order': 0.0,
#     'dont_block_shadows': True,
#     'vertex_effects': {...},          # see "Vertex effects" below
#     'draw_mode': 1,                   # 0 Simple, 1 Sliced (9-slice), 2 Tiled
#     'draw_size': (240.0, 96.0),       # pixels before scale, 0 = region size on that axis
#     'tile_mode': 0,                   # 0 Continuous, 1 Adaptive
#     'position': (0.0, -10.0, 0.0),
#     'scale': (1.2, 0.3),
#     'rotation': 0.0
# }
```

**Flipbook:**
```python
fb_data = editor.get_instance(uuid, 'Flipbook', 0)
# {
#     'name': 'RunAnimation',
#     'flipbook_path': 'Content/Flipbooks/run.ice_flipbook',
#     'attach_to_collider': '',
#     'attach_to_socket': '',           # socket name this instance follows ('' = none)
#     'attach_socket_source': 0,        # 0=Auto, 1=Sprite, 2=Flipbook, 3=Skeleton
#     'attach_socket_source_index': -1, # source instance index, -1 = any
#     'attach_socket_inherit_flip_x': True,
#     'attach_socket_offset': (0.0, 0.0),
#     'attach_socket_offset_rotation': 0.0,
#     'playing': True,
#     'speed': 1.0,
#     'color': (1.0, 1.0, 1.0, 1.0),
#     'flip_x': False,
#     'flip_y': False,
#     'ysort': False,
#     'ysort_bias': 0.0,
#     'visible': True,
#     'render_in_game': True,
#     'render_layers': 1,               # render layers mask, 1 = Default
#     'cast_shadow': False,
#     'cast_shadow_mode': 0,
#     'shadow_origin': 0,
#     'shadow_edge_fade': 0.0,
#     'shadow_z_order': 0.0,
#     'dont_block_shadows': True,
#     'vertex_effects': {...},          # see "Vertex effects" below
#     'draw_mode': 0,
#     'draw_size': (0.0, 0.0),
#     'tile_mode': 0,
#     'current_frame': 0,
#     'position': (0.0, 0.0, 0.0),
#     'scale': (1.0, 1.0),
#     'rotation': 0.0
# }
```

#### Vertex effects

`SpriteRenderer` and `Flipbook` instances carry a nested `vertex_effects` dict — GPU vertex-shader animation applied to the quad. Read it whole, write only the keys you want:

```python
fx = editor.get_instance(uuid, 'SpriteRenderer', 0)['vertex_effects']
# {
#     'parallax_x': 0.0,
#     'parallax_y': 0.0,
#     'sway_amplitude': 0.0,
#     'sway_speed': 0.0,
#     'sway_phase_offset': 0.0,
#     'sway_gradient': 0.0,
#     'wind_strength': 0.0,
#     'wind_speed': 1.5
# }

# Make foliage sway in the wind
editor.set_instance(uuid, 'SpriteRenderer', 0, {
    'vertex_effects': {
        'sway_amplitude': 4.0,
        'sway_speed': 1.2,
        'sway_gradient': 1.0,
        'wind_strength': 0.6
    }
})
```

**Audio:**
```python
audio_data = editor.get_instance(uuid, 'Audio', 0)
# {
#     'name': 'FootstepSound',
#     'sound_path': 'Content/Sounds/step.wav',
#     'group': -1,
#     'volume': -1.0,
#     'pitch': -1.0,
#     'loop': False,
#     'play_on_wake': False,
#     'spatial': False,
#     'min_distance': 1.0,
#     'max_distance': 100.0,
#     'rolloff': 1.0,
#     'override_loop': False,
#     'override_spatial': False,
#     'stop_on_destroy': True,
#     'position': (0.0, 0.0, 0.0)
# }
```

> `loop` and `spatial` only take effect once their override flag is on. Writing `loop` or `spatial` through `set_instance` / `set_component` sets the matching override flag for you; write `override_loop` / `override_spatial` directly to fall back to the sound asset's own setting.

**FX:**
```python
fx_data = editor.get_instance(uuid, 'FX', 0)
# {
#     'name': 'Explosion',
#     'fx_path': 'Content/FX/explosion.ice_fx',
#     'playing': False,
#     'loop': False,
#     'speed': 1.0,
#     'play_on_wake': False,
#     'flip_x': False,
#     'flip_y': False,
#     'visible': True,
#     'render_in_game': True,
#     'render_layers': 1,               # render layers mask, 1 = Default
#     'cast_shadow': False,
#     'shadow_origin': 0,
#     'shadow_edge_fade': 0.0,
#     'shadow_z_order': 0.0,
#     'dont_block_shadows': True,
#     'position': (0.0, 0.0, 0.0),
#     'scale': (1.0, 1.0),
#     'rotation': 0.0
# }
```

> Writing another `fx_path` (here or with `set_component`) releases the instance's emitters; in Play the new ones are
> created right away, in the editor when the effect is next drawn. `remove_instance` releases the emitters of the
> removed FX.

**Widget:**
```python
widget_data = editor.get_instance(uuid, 'Widget', 0)
# {
#     'name': 'HealthBar',
#     'widget_path': 'Content/UI/health_bar.ice_widget',
#     'visible': True,
#     'render_in_game': True,
#     'render_layers': 1,               # render layers of a widget in the world
#     'screen_space': True,
#     'scale': 1.0,
#     'render_order': 0,
#     'interactable': True,
#     'player_index': -1,
#     'position': (0.0, 0.0, 0.0)
# }
```

**PointLight:**
```python
light_data = editor.get_instance(uuid, 'PointLight', 0)
# {
#     'name': 'MainLight',
#     'color': (1.0, 0.9, 0.7),
#     'intensity': 1.0,
#     'radius': 300.0,
#     'falloff': 2.0,
#     'cast_shadows': True,
#     'enabled': True,
#     'render_layers': 1,               # render layers mask, 1 = Default
#     'cookie_texture': '',
#     'cookie_intensity': 1.0,
#     'cookie_rotation': 0.0,
#     'position': (0.0, 0.0, 0.0)
# }
```

> ℹ️ Lights have no `visible` / `render_in_game` fields — use `enabled` to switch a light instance on and off.

**SpotLight:**
```python
spot_data = editor.get_instance(uuid, 'SpotLight', 0)
# {
#     'name': 'Spotlight1',
#     'color': (1.0, 1.0, 1.0),
#     'intensity': 1.0,
#     'radius': 500.0,
#     'falloff': 2.0,
#     'direction': (0.0, -1.0),
#     'inner_angle': 15.0,
#     'outer_angle': 30.0,
#     'cast_shadows': True,
#     'enabled': True,
#     'render_layers': 1,               # render layers mask, 1 = Default
#     'cookie_texture': '',
#     'cookie_intensity': 1.0,
#     'cookie_rotation': 0.0,
#     'position': (0.0, 0.0, 0.0)
# }
```

> ℹ️ A light's `position` is local to the entity and the spot `direction` is in the light's own axes: the light
> turns with the entity and its own rotation, and the entity's Flip X mirrors its position, direction and cookie
> ([Assets → Lighting](Assets-EN-DOC.md#lighting)).

**PointMarker:**
```python
marker_data = editor.get_instance(uuid, 'PointMarker', 0)
# {
#     'name': 'SpawnPoint',
#     'color': (1.0, 0.0, 0.0),
#     'shape': 0,                      # 0 Arrow, 1 Line, 2 Circle, 3 Square
#     'size': 10.0,
#     'thickness': 2.0,
#     'arrow_head_size': 10.0,         # Arrow shape only
#     'arrow_direction': 0.0,          # Arrow shape only, degrees
#     'line_end_offset': (50.0, 0.0),  # Line shape only
#     'visible': True,
#     'render_in_game': False,
#     'position': (0.0, 0.0, 0.0)
# }
```

**Decal:**
```python
decal_data = editor.get_instance(uuid, 'Decal', 0)
# {
#     'name': 'Graffiti',
#     'decal_path': 'Content/Decals/DC_Graffiti.ice_decal',
#     'color': (1.0, 1.0, 1.0, 1.0),
#     'size_override': (0.0, 0.0),     # 0 = take the size from the decal asset
#     'variant_index': -1,             # -1 = pick a texture variant automatically
#     'use_sort_order_override': False,
#     'sort_order': 0,
#     'flip_x': False,
#     'flip_y': False,
#     'visible': True,
#     'render_in_game': True,
#     'render_layers': 1,               # render layers mask, 1 = Default
#     'position': (0.0, 0.0, 0.0),
#     'scale': (1.0, 1.0),
#     'rotation': 0.0
# }
```

**Tilemap:**
```python
tm_data = editor.get_instance(uuid, 'Tilemap', 0)
# {
#     'name': 'ForestMap',
#     'tilemap_path': 'Content/Maps/forest.ice_tm',
#     'visible': True,
#     'render_in_game': True,
#     'render_layers': 1,               # render layers mask, 1 = Default
#     'flip_x': False,
#     'flip_y': False,
#     'seamless_collision': True,
#     'position': (0.0, 0.0, 0.0),
#     'scale': (1.0, 1.0),
#     'rotation': 0.0
# }
```

`seamless_collision` is the **Seamless Collision** of the instance: solid tiles collide through one smooth outline,
joined with the touching tilemaps (see *Tile colliders* in the Lua API). `set_instance` takes every field above; a new
`tilemap_path` loads that map. During Play the colliders of the instance follow the change at once.

**Joint:**
```python
joint_data = editor.get_instance(uuid, 'Joint', 0)
# {
#     'name': 'HingeJoint',
#     'joint_type': 0,
#     'target_entity_tag': 'Ground',
#     'target_entity_uuid': 987654321,
#     'target_part_name': '',
#     'anchor_a': (0.0, 0.0),
#     'anchor_b': (0.0, 0.0),
#     'collide_connected': False,
#     'enable_spring': False,
#     'hertz': 1.0,
#     'damping_ratio': 0.7,
#     'enable_limit': False,
#     'lower_limit': 0.0,
#     'upper_limit': 0.0,
#     'enable_motor': False,
#     'motor_speed': 0.0,
#     'max_motor_torque': 0.0,
#     'max_motor_force': 0.0,
#     'break_force': 0.0,
#     'break_torque': 0.0,
#     'reference_angle': 0.0,
#     'local_axis_a': (1.0, 0.0),         # Prismatic / Wheel axis
#     'linear_hertz': 0.0,                # Motor joint
#     'angular_hertz': 0.0,               # Motor joint
#     'linear_damping_ratio': 1.0,        # Motor joint
#     'angular_damping_ratio': 1.0,       # Motor joint
#     'max_force': 1.0,                   # Motor joint
#     'max_torque': 1.0,                  # Motor joint
#     'correction_factor': 0.3,           # Motor joint
#     'linear_offset': (0.0, 0.0),        # Motor joint
#     'position': (0.0, 0.0, 0.0)
# }
```

`joint_type` values: `0` Revolute, `1` Distance, `2` Weld, `3` Prismatic, `4` Wheel, `5` Motor.

**ClassComponent:**
```python
cc_data = editor.get_instance(uuid, 'ClassComponent', 0)
# {
#     'name': 'Turret',
#     'class_path': 'Content/Classes/Turret.ice_class',
#     'overrides_json': '',            # per-instance property overrides, raw JSON
#     'position': (0.0, 40.0, 0.0),
#     'scale': (1.0, 1.0),
#     'rotation': 0.0
# }
```

**Plugin component:**
```python
spinner = editor.get_instance(uuid, 'MyPlugin.Spinner', 1)
# {
#     'name': 'Spinner1',
#     'type': 'MyPlugin.Spinner',      # read-only
#     'position': (0.0, 40.0, 0.0),
#     'scale': (1.0, 1.0),
#     'rotation': 0.0,
#     'properties': {'speed': 45.0, 'tint': [0.0, 1.0, 0.0, 1.0], 'mode': 1}
# }
```

For a plugin type, `index` counts only the instances of that type. `properties` follows the rules of
[Plugin components](#plugin-components).

#### `editor.set_instance(uuid, component_type, index, data)` → `bool`

Changes instance data. Pass only fields to change. For each instance you can also change `name`, `position`, `scale`, `rotation` (if supported by the component).

```python
# Change sprite and its local position
editor.set_instance(uuid, 'SpriteRenderer', 0, {
    'name': 'MainSprite',
    'sprite_path': 'Content/Textures/hero_alt.png',
    'color': (1.0, 0.8, 0.8, 1.0),
    'position': (10.0, 0.0, 0.0),
    'scale': (2.0, 2.0),
    'rotation': 15.0
})

# Configure light source
editor.set_instance(uuid, 'PointLight', 0, {
    'color': (1.0, 0.0, 0.0),
    'radius': 200.0,
    'intensity': 3.0,
    'position': (50.0, 0.0, 0.0)
})

# Configure joint with parameters
editor.set_instance(uuid, 'Joint', 0, {
    'joint_type': 1,
    'enable_limit': True,
    'lower_limit': -45.0,
    'upper_limit': 45.0,
    'enable_motor': True,
    'motor_speed': 5.0,
    'max_motor_torque': 100.0,
    'max_motor_force': 50.0,
    'break_force': 1000.0,
    'break_torque': 500.0
})
```

#### `editor.add_instance(uuid, component_type, name='')` → `bool`

Adds a new instance. If name is not specified, uses the component type name.

```python
editor.add_instance(uuid, 'SpriteRenderer', 'Shadow')
editor.add_instance(uuid, 'PointLight', 'RedLight')
editor.add_instance(uuid, 'Audio', 'FootstepSound')
editor.add_instance(uuid, 'MyPlugin.Spinner')   # 'Spinner1' next to an existing 'Spinner'
```

> Like every other type, a plugin type needs its first instance already — `add_component` adds it.
> A new plugin instance starts with the default property values; without a name it is named after
> the part of the type name after the last dot, with a number added when that name is taken. A type
> declared unique never gets a second instance, and the plugin must be loaded.

#### `editor.remove_instance(uuid, component_type, index)` → `bool`

Removes an instance by index.

```python
editor.remove_instance(uuid, 'PointLight', 1)  # Remove second light source
```

---

### 5.14 World physics settings

#### `editor.get_world_settings()` → `dict`

Returns physics settings of the current scene.

```python
ws = editor.get_world_settings()
# {
#     'gravity_x': 0.0,
#     'gravity_y': -9.8,
#     'ppm': 100.0,               # Pixels Per Meter
#     'sub_step_count': 4,
#     'restitution_threshold': 1.0,
#     'hit_event_threshold': 1.0,
#     'contact_hertz': 30.0,
#     'contact_damping_ratio': 10.0,
#     'max_contact_push_speed': 3.0,
#     'maximum_linear_speed': 400.0,
#     'enable_sleep': True,
#     'enable_continuous': True
# }
```

#### `editor.set_world_settings(data)` → `bool`

Changes physics settings. Pass only fields you want to change.

```python
# Disable gravity (space)
editor.set_world_settings({'gravity_x': 0, 'gravity_y': 0})

# Increase gravity
editor.set_world_settings({'gravity_y': -20.0})

# Change scale (PPM)
editor.set_world_settings({'ppm': 50.0})

# Fixed physics step — write-only, not returned by get_world_settings()
editor.set_world_settings({'fixed_timestep': 1.0 / 60.0})
```

> ℹ️ `fixed_timestep` is the one key `set_world_settings` accepts that `get_world_settings` does not return. Every other key is symmetric.

---

### 5.14.1 Level world overrides

`get_world_settings` / `set_world_settings` above touch the **live** physics state of the scene. A level can additionally carry its own **world override** — a saved block inside the `.icemap` that replaces the project-wide physics and rendering settings whenever that level is loaded. This is what the **World Settings** panel edits.

The override has two independent halves, each with its own `enabled` switch:

| Half | Turns on with | Replaces |
|------|---------------|----------|
| `physics` | `physics.enabled = True` | Gravity, PPM, solver and sleep settings |
| `rendering` | `rendering.enabled = True` | Lighting mode, ambient, clear colour, shadows, raytracing, directional light |

> ⚠️ While `enabled` is `False` for a half, its values are still stored and saved — they simply have no effect. Turning it on later brings them back.

#### `editor.get_world_override()` → `dict`

Returns the level's override block as two nested dicts.

The `rendering` dict also contains `lighting_pixel_size` (float, default `0`)
and `lighting_pixel_origin` (two-component tuple, default `(0, 0)`). Pass these
same keys to `editor.set_world_override()`; the origin accepts a tuple/list.
A positive size samples lighting and shadows on a fixed world-space grid,
independently of geometry and scene resolution; `0` disables it. Negative or
non-finite sizes become `0`, positive sizes below `0.0001` use that minimum,
and non-finite origin components become `0`. As with the other rendering
fields, the level override only takes effect when `rendering.enabled` is true.

```python
wo = editor.get_world_override()
print(wo['physics']['enabled'], wo['rendering']['enabled'])

# wo == {
#   'physics': {
#       'enabled': False,
#       'ppm': 100.0,
#       'gravity_x': 0.0,
#       'gravity_y': -9.8,
#       'sub_step_count': 4,
#       'fixed_timestep': 0.016666,
#       'restitution_threshold': 1.0,
#       'hit_event_threshold': 1.0,
#       'contact_hertz': 30.0,
#       'contact_damping_ratio': 10.0,
#       'max_contact_push_speed': 3.0,
#       'maximum_linear_speed': 400.0,
#       'enable_sleep': True,
#       'enable_continuous': True
#   },
#   'rendering': {
#       'enabled': False,
#       'near_plane': -1.0,
#       'far_plane': 1.0,
#       'lighting_mode': 0,
#       'ambient_intensity': 0.0,
#       'ambient_color': (0.1, 0.1, 0.15),
#       'clear_color': (0.1, 0.1, 0.1),
#       'shadows_enabled': False,
#       'shadow_quality': 2,
#       'shadow_softness': 0.0,
#       'shadow_intensity': 1.0,
#       'shadow_bias': (0.0, 0.0),
#       'shadow_pcf_samples': 5,
#       'shadow_directional_length': 0.0,
#       'shadow_directional_depth_fade': 0.0,
#       'colliders_block_shadows': False,
#       'raytracing_enabled': False,
#       'raytracing_quality': 1,
#       'raytracing_intensity': 1.0,
#       'raytracing_bounce': 1.0,
#       'raytracing_max_bounces': 2,
#       'raytracing_reflection': 0.0,
#       'raytracing_max_distance': 512.0,
#       'raytracing_denoise': True,
#       'raytracing_shadows': True,
#       'raytracing_ao_intensity': 0.65,
#       'raytracing_ao_radius': 96.0,
#       'raytracing_albedo_response': 0.75,
#       'raytracing_sky_intensity': 1.0,
#       'raytracing_sharpness': 0.5,
#       'raytracing_screen_radiance': True,
#       'dir_light_enabled': False,
#       'dir_light_cast_shadows': False,
#       'dir_light_dir_x': 0.0,
#       'dir_light_dir_y': -1.0,
#       'dir_light_color': (1.0, 1.0, 0.9),
#       'dir_light_intensity': 0.0
#   }
# }
```

#### `editor.set_world_override(data)` → `bool`

Writes into the override block. Pass only the halves and keys you want to change — everything else keeps its value. Changes are applied to the live scene immediately and the scene is marked dirty, so a normal level save persists them.

```python
# Low-gravity moon level
editor.set_world_override({
    'physics': {'enabled': True, 'gravity_y': -1.6}
})

# Dark interior with soft shadows and a warm directional light
editor.set_world_override({
    'rendering': {
        'enabled': True,
        'lighting_mode': 1,
        'ambient_color': (0.02, 0.02, 0.04),
        'ambient_intensity': 0.15,
        'shadows_enabled': True,
        'shadow_quality': 3,
        'shadow_softness': 0.4,
        'dir_light_enabled': True,
        'dir_light_color': (1.0, 0.85, 0.6),
        'dir_light_intensity': 0.8,
        'dir_light_dir_y': -1.0
    }
})
```

Returns `False` if nothing recognisable was passed, or if the World Settings panel is unavailable.

> `ambient_color`, `clear_color`, `dir_light_color` take 3 numbers; `shadow_bias` takes 2. Tuples and lists both work.
>
> ⚠️ **Not undoable.** Like the World Settings panel itself, these functions mark the scene dirty and push a scene snapshot, but the Undo snapshot only covers **entities** — `Ctrl+Z` will not roll an override back. Read the old values with `get_world_override()` first if you need to restore them.

#### `editor.reset_world_override()` → `bool`

Resets **both** halves back to engine defaults, which also switches both `enabled` flags off — the level falls back to the project-wide settings.

```python
editor.reset_world_override()
```

#### `editor.apply_world_override()` → `bool`

Pushes the current override values into the live scene and applies them, without changing any value. `set_world_override` and `reset_world_override` already do this for you; call it directly only if something else changed the World Settings panel and you want the viewport to catch up.

```python
editor.apply_world_override()
```

**Batch example — retune every level in the project:**

```python
for level in scene.list_scenes():
    scene.load(level)
    editor.set_world_override({'physics': {'enabled': True, 'ppm': 64.0}})
    scene.save(level)
```

---

### 5.14.2 Level world assets

Besides entities, a level can hold **world assets** — assets placed directly on the level rather than on an entity, listed in the Level Outliner under the level itself and saved inside the `.icemap`. Typical uses are post-process **View** volumes (`.ice_view`) and **Cinema** sequences (`.ice_cinema`), plus the world asset types native plugins add, each with its own file extension ([Plugins & Mods → World asset types](Plugins-And-Mods-EN-DOC.md#3145-world-asset-types)).

Each world asset is a dict:

| Field | Type | Description |
|-------|------|-------------|
| `index` | `int` | Its position in the list (read-only, informational) |
| `name` | `str` | Display name — defaults to the file stem |
| `asset_path` | `str` | Path to the asset file (read-only after adding) |
| `position` | `(x, y, z)` | World position |
| `scale` | `(x, y)` | World scale |
| `expanded` | `bool` | Outliner tree expanded state |
| `cinema_auto_play` | `bool` | Cinema: start automatically |
| `cinema_play_once` | `bool` | Cinema: play only once |
| `cinema_trigger_on_overlap` | `bool` | Cinema: start when a tagged entity overlaps |
| `cinema_trigger_tag` | `str` | Cinema: which gameplay tag triggers it (empty = any entity) |
| `cinema_trigger_size` | `(w, h)` | Cinema: trigger box size in pixels, centered on the position (minimum 1) |
| `properties` | `dict` | Plugin world assets: the values of the properties the plugin declares, completed with defaults (`{}` for other assets) |

#### `editor.get_world_asset_count()` → `int`

Number of world assets on the current level.

#### `editor.get_world_assets()` → `list[dict]`

All world assets, in outliner order.

```python
for wa in editor.get_world_assets():
    print(wa['index'], wa['name'], wa['asset_path'], wa['position'])
```

#### `editor.get_world_asset(index)` → `dict`

One world asset by index. Empty dict if the index is out of range.

#### `editor.set_world_asset(index, data)` → `bool`

Changes one world asset. Pass only the fields you want to change. `index` and `asset_path` are ignored — to point at a different file, remove and re-add.

```python
# Move a post-process volume and rename it
editor.set_world_asset(0, {
    'name': 'CaveGrade',
    'position': (1200.0, -300.0, 0.0),
    'scale': (2.0, 2.0)
})

# Make a cinema fire when the player walks in
editor.set_world_asset(1, {
    'cinema_auto_play': False,
    'cinema_trigger_on_overlap': True,
    'cinema_trigger_tag': 'Player',
    'cinema_trigger_size': (256.0, 128.0),
    'cinema_play_once': True
})

# Change one property of a plugin world asset — the other properties keep their values
editor.set_world_asset(2, {'properties': {'radius': 300}})
```

> `properties` follows the rules of [plugin components](#plugin-components): each value is converted
> and clamped by the plugin's declaration, and a key it does not declare is stored as given.

#### `editor.add_world_asset(asset_path, x=0, y=0, z=0)` → `bool`

Adds a world asset at an exact position. Returns `False` if the file does not exist or that asset path is already on the level (each asset can appear once per level).

```python
editor.add_world_asset('Content/Views/cave_grade.ice_view', 1200, -300)
editor.add_world_asset('Content/Cinema/intro.ice_cinema')
```

> ℹ️ Unlike dragging an asset into the viewport — which centres the volume on the drop point — this places the asset's origin at exactly the coordinates you give. A plugin world asset starts with the default values of its properties.

#### `editor.remove_world_asset(index)` → `bool`

Removes one world asset by index.

#### `editor.remove_world_asset_by_path(asset_path)` → `bool`

Removes every world asset pointing at that file. Returns `False` if nothing matched.

```python
editor.remove_world_asset_by_path('Content/Views/old_grade.ice_view')
```

#### `editor.clear_world_assets()` → `bool`

Removes all world assets from the level.

#### `editor.get_selected_world_asset()` → `int`

Index of the world asset selected in the Level Outliner, or `-1` if none is.

#### `editor.select_world_asset(index)` → `bool`

Selects a world asset in the outliner. Pass `-1` to clear the selection. Selecting a world asset clears any entity and folder selection, mirroring what a click in the outliner does.

```python
editor.select_world_asset(0)
print(editor.get_world_asset(editor.get_selected_world_asset()))
```

> Every function that changes a world asset marks the scene dirty and rebuilds post-process volumes, so the viewport updates immediately. `select_world_asset` and the getters change nothing.
>
> ⚠️ **Not undoable**, for the same reason as world overrides: the Undo snapshot only covers entities. Snapshot the list with `get_world_assets()` before a bulk edit if you may need to restore it.

---

### 5.14.3 Level script

Every level carries its own Lua script, saved inside the `.icemap` and edited in the **Level Script** panel. It can be authored either as Lua text or as a visual graph — in the latter case the Lua is generated by the compiler on save.

#### `editor.get_level_script()` → `str`

Returns the level's Lua script text. Empty string if the level has none.

```python
code = editor.get_level_script()
print(f'{len(code.splitlines())} lines')
```

#### `editor.set_level_script(code)` → `bool`

Replaces the level's Lua script text and marks the level dirty, so a normal level save persists it.

```python
editor.set_level_script('''
function OnLevelStart()
    Log("level started")
end
''')
```

> ⚠️ Returns `False` when the level is authored as a **visual graph** — its Lua is generated from the graph on every save, so writing the text would be discarded. Check with `is_level_using_visual_script()` first.

#### `editor.is_level_using_visual_script()` → `bool`

`True` when the level's script is authored as a visual graph rather than Lua text.

```python
if editor.is_level_using_visual_script():
    editor.log_warn('Level uses a visual graph — script text is read-only')
else:
    editor.set_level_script(new_code)
```

**Batch example — audit level scripts across the project:**

```python
for level in scene.list_scenes():
    scene.load(level)
    code = editor.get_level_script()
    kind = 'graph' if editor.is_level_using_visual_script() else 'lua'
    print(f'{level}: {kind}, {len(code)} chars')
```

---

### 5.15 Editor settings

#### `editor.get_editor_settings()` → `dict`

Returns current editor settings.

```python
es = editor.get_editor_settings()
# {
#     'show_grid': True,
#     'show_physics_colliders': False,
#     'show_nav_grid': False,
#     'viewport_width': 1280.0,
#     'viewport_height': 720.0,
#     'is_viewport_focused': True,
#     'is_viewport_hovered': True,
#     'start_level': 'Content/Levels/main.icemap',
#     'current_level_path': 'Content/Levels/main.icemap',
#     'is_level_dirty': False,
#     'grid_size': 32.0,
#     'snap_to_grid': True,
#     'thumbnails_autosave': True,
#     'layout_autosave': True
# }
```

`show_grid` is the effective grid visibility of the main viewport: the **Show Viewport Grid** setting AND the grid toggle on the toolbar. It is `False` if either of them is off. The class editor has its own grid toggle stored inside the `.ice_class` asset, and it is not reported here.

`start_level` is the level game builds start on: the open level (the same as `current_level_path`) while **Use Current Level** is on, otherwise the level picked in [Editor → Preferences → Engine → Start Level](Editor-EN-DOC.md#101-engine). It is kept in the project's `.iceproject` (`StartScene`), and the editor opens it when the project is opened.

#### `editor.set_editor_settings(data)` → `bool`

Changes the editor settings that can be changed at runtime. Returns `True` when at least one key was
applied; unknown or read-only keys are reported as a warning in the console.

| Key | Type | Effect |
|-----|------|--------|
| `level_dirty` | `bool` | Mark the level modified / clean |
| `show_grid` | `bool` | Viewport grid visibility (saved to `Config/Editor.json`) |
| `show_physics_colliders` | `bool` | Collider overlay (same flag as `editor.set_debug_flag('ShowColliders', …)`) |
| `show_nav_grid` | `bool` | Nav-grid overlay |
| `current_level_path` | `str` | Path the next save writes to |
| `thumbnails_autosave` | `bool` | Write the project thumbnails when the editor closes (**Thumbnails AutoSave**), for this session |
| `layout_autosave` | `bool` | Write the panel layout to `imgui.ini` (**Layout AutoSave**), for this session |

```python
editor.set_editor_settings({'level_dirty': True})
editor.set_editor_settings({'show_grid': False, 'show_physics_colliders': True})
```

`thumbnails_autosave` and `layout_autosave` change the two switches of
[Preferences → Editor](Editor-EN-DOC.md#104-editor) for the current session only, as if they were set there and
applied; `Config/Engine.json` keeps its saved values (`Editor.ThumbnailsAutoSave`, `Editor.LayoutAutoSave`) until the
settings are saved. A tool that drives the editor automatically turns both off first, so the run leaves the
project thumbnails and `imgui.ini` untouched:

```python
editor.set_editor_settings({'thumbnails_autosave': False, 'layout_autosave': False})
```

The remaining keys returned by `get_editor_settings()` (`grid_size`, `snap_to_grid`, viewport size,
focus flags, `start_level`) are **read-only** — they are owned by the Settings panel and the
viewport. Change the persistent ones through the project config instead:

```python
project.merge_config('Engine', {'Editor': {'GridSize': 64.0, 'SnapToGrid': True}})
```

#### `editor.mark_dirty()` → `bool`

Marks the scene as modified (asterisk `*` in the title).

#### `editor.is_dirty()` → `bool`

Checks if there are unsaved changes.

```python
if editor.is_dirty():
    print('There are unsaved changes!')
```

---

### 5.16 Localization

#### `editor.get_locale()` → `str`

Returns current language code (e.g., `'en'`, `'ru'`).

```python
lang = editor.get_locale()  # 'ru'
```

#### `editor.set_locale(lang_code)`

Sets UI language. `lang_code` is the name of a language file in `Config/Languages`
(`'en'`, `'ru'`, `'kr'` …); the editor font is rebuilt for the new language on the next frame.

```python
editor.set_locale('en')
editor.set_locale('ru')
```

#### `editor.get_localized_string(key)` → `str`

Returns the editor interface string for `key` in the current language. Keys are the ones stored in `Config/Languages/<lang>.json` (for example `btn_save`); an unknown key is returned unchanged.

```python
text = editor.get_localized_string('btn_save')  # 'Save'
```

---

### 5.17 Spatial queries

#### `editor.distance_between(uuid1, uuid2)` → `float`

Calculates distance between two entities (2D). Returns `-1` if one entity is not found.

```python
dist = editor.distance_between(player_uuid, enemy_uuid)
print(f'Distance: {dist:.1f} px')
```

#### `editor.get_entities_in_radius(x, y, radius)` → `list[int]`

Finds all entities within radius from a point (world coordinates).

```python
# Find all entities within 500 px from center
nearby = editor.get_entities_in_radius(0, 0, 500)
print(f'In radius: {len(nearby)}')
```

#### `editor.get_closest_entity(x, y)` → `int`

Finds the closest entity to a point. Returns `0` if no entities.

```python
closest = editor.get_closest_entity(100, 200)
if closest:
    name = editor.get_entity_name(closest)
    print(f'Closest: {name}')
```

---

### 5.18 Classes & export

#### `editor.list_classes(directory='Content', recursive=True)` → `list[str]`

Finds all `.ice_class` files in the specified directory.

```python
classes = editor.list_classes()
for c in classes:
    print(c)
```

#### `editor.save_as_class(uuid, filepath)` → `bool`

Saves an entity as a class file (`.ice_class`).

```python
uuid = editor.find_entity('Player')
editor.save_as_class(uuid, 'Content/Classes/Player.ice_class')
```

---

### 5.19 Events

The event system lets you subscribe to editor change notifications.

#### Available events

| Event | Description | Callback args |
|-------|-------------|---------------|
| `entity_created` | New entity created | `uuid, name` |
| `entity_deleted` | Entity deleted | `uuid` |
| `selection_changed` | Selection changed | — |
| `scene_saved` | Scene saved to file | `path` |
| `scene_loaded` | Scene loaded from file | `path` |
| `scene_new` | New empty scene created | — |

> **All events are source-agnostic.** `entity_created`, `entity_deleted`, and `selection_changed` fire no matter how the change happened — a Python call, the level outliner, the viewport, paste, undo/redo, or a plugin. The `scene_*` events fire from the editor's Save/Open/New flows as well. Subscribe once at startup and you are notified of every change.
>
> Entity and selection events are dispatched once per frame by diffing editor state, so a script that creates 100 entities triggers 100 `entity_created` callbacks at the end of that frame (transient entities created and destroyed within a single frame are not reported). Loading or creating a scene re-baselines the tracker instead of emitting one event per entity.

#### `editor.on(event_name, callback)`

Subscribes to an event.

```python
def on_entity_created(uuid, name):
    print(f'Entity "{name}" created (UUID: {uuid})')

editor.on('entity_created', on_entity_created)

def on_selection():
    selected = editor.get_selected()
    print(f'Selected: {selected}')

editor.on('selection_changed', on_selection)
```

#### `editor.off(event_name)`

Unsubscribes **all** callbacks for the event.

```python
editor.off('entity_created')
```

#### `editor.get_events()` → `list[str]`

Returns list of events with active subscriptions.

```python
events = editor.get_events()
print(events)  # ['entity_created', 'selection_changed']
```

#### `editor.off_callback(event_name, callback)` → `bool`

Unsubscribes **one** callback while leaving the others in place. Returns `True` when it was found.

```python
def watcher(uuid, name):
    print('created', name)

editor.on('entity_created', watcher)
editor.off_callback('entity_created', watcher)   # only this one
```

#### `editor.get_event_count(event_name)` → `int`

How many callbacks are subscribed to an event.

#### `editor.clear_events()`

Removes every event subscription in one call — handy at the start of a tool script that installs its own.

```python
editor.clear_events()
```

---

### 5.20 Timers

#### `editor.set_timer(delay_sec, callback)` → `int`

Creates a one-shot timer. Callback is called after `delay_sec` seconds. Returns timer ID.

```python
def delayed_action():
    print('3 seconds passed!')

timer_id = editor.set_timer(3.0, delayed_action)
```

#### `editor.set_interval(interval_sec, callback)` → `int`

Creates a repeating timer. Callback is called every `interval_sec` seconds. Returns timer ID.

```python
def periodic_check():
    fps = engine.fps()
    if fps < 30:
        editor.log_warn(f'Low FPS: {fps:.0f}')

interval_id = editor.set_interval(5.0, periodic_check)
```

#### `editor.cancel_timer(timer_id)` → `bool`

Cancels a timer by ID.

```python
editor.cancel_timer(timer_id)
```

#### `editor.clear_timers()`

Cancels **all** active timers.

```python
editor.clear_timers()
```

#### `editor.defer(callback)` → `int`

Runs a callback on the **next editor tick** — the idiomatic way to wait for something the editor only
does between frames (a queued play-mode switch, a screenshot, a level load). Returns a timer id.

```python
editor.screenshot_window('Screenshots/now.png')
editor.defer(lambda: print('written to', editor.get_last_screenshot()))
```

#### `editor.get_timers()` → `list[int]`

Ids of every active timer.

#### `editor.has_timer(timer_id)` → `bool`

Is this timer still active? A one-shot timer disappears after it fires.

```python
tid = editor.set_timer(5.0, lambda: None)
print(editor.has_timer(tid), editor.get_timers())
```

---

### 5.21 Logging

#### `editor.log(message, level=1)`

Prints a message in the editor console. Levels: `1` — Info, `2` — Warning, `3` — Error.

```python
editor.log('Information')
editor.log('Warning', 2)
editor.log('Error!', 3)
```

#### `editor.log_info(message)`

Short form for info messages.

```python
editor.log_info('All good')
```

#### `editor.log_warn(message)`

Short form for warnings.

```python
editor.log_warn('Something looks suspicious')
```

#### `editor.log_error(message)`

Short form for errors.

```python
editor.log_error('Something went wrong')
```

---

### 5.22 User scripts & script execution

This subsection covers the Python tooling surface: executing script files on disk, controlling the Python console autocomplete, and integrating with the Python Console panel's **Run Python Script** menu, which is backed by `Tools/PythonScripts/`.

> 📁 **Script locations (editor-only — NOT game content):**
> - `Tools/PythonScripts/` — user tool scripts, discovered recursively. Each subfolder becomes a **category** (submenu) in the panel's *Run Python Script* menu.
> - `Tools/PythonScripts/Startup/` — scripts executed automatically once, right after the editor initializes the Python interpreter. Use them to register event handlers, timers, custom tools, etc.

#### `editor.execute_file(filepath)` → `dict`

Executes a Python script file in the main (`__main__`) namespace — the same scope shared by all file runs, startup scripts, and `run_user_script`. Variables, imports, and functions it defines persist there afterwards; any event handlers or timers it registers stay active too. This is a separate namespace from the interactive console (the **Run Script** button and **Quick Command** field) — see [Console vs. global execution scope](#console-vs-global-execution-scope).

Returns a dictionary:

| Key | Type | Description |
|-----|------|-------------|
| `success` | `bool` | `True` if the script finished without raising. |
| `output` | `str` | Captured `stdout` contents. |
| `errors` | `str` | Captured `stderr` / traceback (empty if `success`). |

```python
result = editor.execute_file('Tools/PythonScripts/cleanup.py')
if result['success']:
    editor.log_info(result['output'])
else:
    editor.log_error(result['errors'])
```

> ⚠️ Path is resolved relative to the project working directory. Absolute paths are also accepted.

#### `editor.list_user_scripts()` → `list[str]`

Returns display names of every `.py` file discovered under `Tools/PythonScripts/` — a recursive scan that **also includes** `Startup/`. The display name is the script's **bare file stem** (no folder prefix). Results are sorted by category, then by name; the category is what becomes a submenu in the panel's *Run Python Script* menu.

```python
for name in editor.list_user_scripts():
    print(name)
# cleanup_scene
# spawn_grid
# spawn_circle
```

> ⚠️ Two scripts with the same file name in different subfolders produce the same display name. To target one unambiguously, pass its file path to `run_user_script` instead.

#### `editor.run_user_script(name)` → `bool`

Runs a previously discovered user script by its **display name** (as returned by `list_user_scripts`) or by the **file path it was discovered under** (e.g. `Tools/PythonScripts/level_gen/spawn_grid.py`). The first entry that matches wins. Returns `True` on successful execution. Logs a warning if the name is not found.

```python
if editor.run_user_script('spawn_grid'):
    editor.log_info('Grid spawned')

# Unambiguous form — by path
editor.run_user_script('Tools/PythonScripts/level_gen/spawn_grid.py')
```

> This is the same entry point the panel's **Run Python Script → <category> → <script>** menu items use.

#### `editor.rediscover_user_scripts()` → `int`

Re-scans `Tools/PythonScripts/` and rebuilds the script list used by both `list_user_scripts` and the Tools menu. Returns the total number of scripts found. Call this after you add, remove, or rename files on disk while the editor is running.

```python
count = editor.rediscover_user_scripts()
print(f'Found {count} user scripts')
```

#### `editor.reload_autocomplete()`

Rebuilds the Python console autocomplete index from the currently loaded modules. Useful after you `import` new modules, define new functions/classes in the console, or register new bindings from a script.

```python
import math
def my_helper(x):
    return x * 2
editor.reload_autocomplete()
# `math.` and `my_helper` now appear in Tab-completion
```

#### `editor.get_autocomplete_items()` → `list[str]`

Returns the current list of autocomplete entries used by the Python console. Handy for building your own fuzzy-search tools or inspecting what symbols are exposed.

```python
items = editor.get_autocomplete_items()
print(f'{len(items)} autocomplete entries')
print([i for i in items if i.startswith('editor.batch_')])
```

---

### 5.23 Entity state, transform & layout

Beyond the individual `get_position` / `set_scale` calls, the whole transform is available as one dictionary, and the editor-only state flags (visible, enabled, render in game) have direct accessors.

#### `editor.get_transform(uuid)` → `dict`

Returns `position` (3-tuple), `scale` (2-tuple), `rotation`, `enabled`, `visible`, `render_in_game`.

```python
uuid = editor.find_entity('Player')
t = editor.get_transform(uuid)
print(t['position'], t['rotation'], t['visible'])
```

#### `editor.set_transform(uuid, data)` → `bool`

Applies any subset of the same keys in one undoable step.

```python
editor.set_transform(uuid, {
    'position': (100, 200, 0),
    'scale': (2.0, 2.0),
    'rotation': 45.0,
    'visible': True,
})
```

#### Visibility and enabled state

| Function | Returns | Description |
|----------|---------|-------------|
| `editor.set_visible(uuid, visible)` | `bool` | Show/hide the entity in the **editor viewport** |
| `editor.is_visible(uuid)` | `bool` | Is it visible in the editor? |
| `editor.set_enabled(uuid, enabled)` | `bool` | Enable/disable the entity entirely — the **Enabled** checkbox of its Transform. In Play it turns off or on at once, with its children, as `SetEnabled` in Lua does |
| `editor.is_enabled(uuid)` | `bool` | Is its own Enabled flag on? |
| `editor.is_active_in_hierarchy(uuid)` | `bool` | Is it enabled together with all its parents? |
| `editor.set_render_in_game(uuid, render)` | `bool` | Should it render in play mode? |
| `editor.get_render_in_game(uuid)` | `bool` | Does it render in play mode? |

```python
# Hide every helper marker while you work on the level
for uuid in editor.find_entities('Marker_.*'):
    editor.set_visible(uuid, False)
```

What a disabled entity does in Play is described in
[Lua API → Disabling an entity](LuaAPI-EN-DOC.md#disabling-an-entity). `set_transform` and
`set_component(uuid, 'Transform', ...)` with the `enabled` key work the same way as `set_enabled`.

#### Entity time scale

| Function | Returns | Description |
|----------|---------|-------------|
| `editor.set_time_scale(uuid, scale)` | `bool` | Play only: the entity's own time scale, a number of 0 or more — its physics, animations, FX, scripts and timers run at that pace, and its children inherit it. `False` with a warning outside Play or for a bad scale |
| `editor.get_time_scale(uuid)` | `float` | Its own time scale; `1.0` outside Play |

```python
# During Play: watch the selected enemy in slow motion while the rest of the game runs on
if editor.is_play_mode():
    for uuid in editor.get_selected_uuids():
        editor.set_time_scale(uuid, 0.25)
```

The scale is the one of `SetEntityTimeScale` in Lua — see
[Lua API → Per-entity time scale](LuaAPI-EN-DOC.md#per-entity-time-scale). It is not saved with the level, and Stop
resets it.

#### Layout helpers

#### `editor.align_entities(uuids, axis)` → `int`

Aligns entities. `axis` is one of `'left'`, `'right'`, `'top'`, `'bottom'`, `'center_x'`, `'center_y'`
(the aliases `'x_min'`, `'x_max'`, `'y_min'`, `'y_max'`, `'x'`, `'y'` also work). Returns the number of entities moved.

```python
editor.align_entities(editor.get_selected_uuids(), 'left')
```

#### `editor.distribute_entities(uuids, axis)` → `int`

Spreads entities evenly between the two outermost ones along `'x'` / `'horizontal'` or `'y'` / `'vertical'`.
Needs at least three entities.

```python
editor.distribute_entities(editor.get_selected_uuids(), 'x')
```

#### `editor.snap_entities_to_grid(uuids, grid_size=0.0)` → `int`

Rounds positions to a grid. `grid_size=0` uses the editor's own grid size from Settings.

```python
editor.snap_entities_to_grid(editor.get_selected_uuids())       # editor grid
editor.snap_entities_to_grid(editor.get_entity_uuids(), 64.0)   # explicit 64px grid
```

#### `editor.get_selection_center()` → `tuple`

Average `(x, y)` of the selected entities.

#### `editor.get_scene_bounds()` → `dict`

Bounding box of every entity position: `count`, `min`, `max`, `center`, `size`.

```python
b = editor.get_scene_bounds()
print(f"{b['count']} entities span {b['size'][0]:.0f} x {b['size'][1]:.0f}")
```

#### `editor.select_by_pattern(pattern)` → `int`

Selects every entity whose name matches a regular expression and returns how many were selected.

```python
editor.select_by_pattern('Enemy_.*')
```

#### `editor.get_entity_tree()` → `list[dict]`

The whole hierarchy as nested dictionaries — `uuid`, `name`, `folder`, `children`.

```python
def walk(nodes, depth=0):
    for node in nodes:
        print('  ' * depth + node['name'])
        walk(node['children'], depth + 1)

walk(editor.get_entity_tree())
```

---

### 5.24 Levels

These functions work on the level file itself. They respect unsaved changes: when the current level is dirty the editor shows its usual *Save / Don't save / Cancel* dialog first.

| Function | Returns | Description |
|----------|---------|-------------|
| `editor.open_level(path)` | `bool` | Open an existing `.icemap` |
| `editor.new_level(path='Content/NewLevel.icemap')` | `bool` | Create a new empty level |
| `editor.reload_level()` | `bool` | Re-read the current level from disk, **discarding** unsaved changes |
| `editor.get_level_path()` | `str` | Path of the level open in the editor |

```python
editor.open_level('Content/Levels/Forest.icemap')
print(editor.get_level_path())

# Throw away an experiment
editor.reload_level()
```

> ⚠️ `reload_level()` intentionally drops unsaved changes — that is the point of the call. Use `scene.save()` first if you want to keep them.

---

### 5.25 Gizmo & outliner

#### `editor.get_gizmo_operation()` → `str`

Current viewport gizmo mode: `'translate'`, `'scale'` or `'rotate'`.

#### `editor.set_gizmo_operation(operation)` → `bool`

Sets it. Accepts `'translate'` / `'move'` / `'t'`, `'scale'` / `'s'`, `'rotate'` / `'r'`.

```python
editor.set_gizmo_operation('rotate')
```

#### `editor.get_outliner_filter()` / `editor.set_outliner_filter(filter)`

Reads and writes the search box of the Level Outliner panel, exactly as if the user had typed into it.

```python
editor.set_outliner_filter('Enemy')   # show only enemies in the outliner
editor.set_outliner_filter('')        # clear
```

---

### 5.26 Editor application & window

#### `editor.quit(save=False)` → `bool`

Closes the editor. `save=True` writes the current level first; otherwise unsaved changes are dropped without a dialog.
The launcher is not opened afterwards — only **File → Exit** does that.
This is what makes unattended runs possible — see [18. Command line & automation](#18-command-line--automation).

```python
editor.quit()            # close now, discard changes
editor.quit(save=True)   # save the level, then close
```

The editor opens maximized and visible, whatever window the program that starts it asks for — a minimized or hidden
start (`Start-Process -WindowStyle Minimized`, `-WindowStyle Hidden`) opens it maximized too, so an automated run
cannot hide it. On Windows, when it is started as a normal window — PowerShell `Start-Process -WindowStyle Normal`, a
shortcut set to "Normal window" — and is still in its normal size when the start-up splash is gone, the editor
maximizes then, so an automated run always gets the full-size viewport for its screenshots.

| Function | Returns | Description |
|----------|---------|-------------|
| `editor.is_quitting()` | `bool` | Is a quit request pending? |
| `editor.cancel_quit()` | — | Cancel a pending quit request |
| `editor.notify(message, seconds=5.0)` | `bool` | Show a toast notification in the editor |
| `editor.focus_panel(panel_name)` | `bool` | Bring a panel to the front (same names as `get_panel_names()`) |
| `editor.get_open_assets()` | `list[dict]` | Assets open in editor panels — `type`, `path` |
| `editor.open_url(url)` | `bool` | Open a URL in the system browser |
| `editor.show_in_explorer(path)` | `bool` | Reveal a file or folder in the OS file browser |
| `editor.get_available_locales()` | `list[str]` | Editor interface languages installed |
| `editor.get_stats()` | `dict` | One-call editor snapshot |

```python
editor.notify('Batch rename finished')
editor.focus_panel('Properties')

stats = editor.get_stats()
print(stats['entity_count'], stats['level_dirty'], stats['fps'])
```

`editor.get_stats()` returns `entity_count`, `selected_count`, `folder_count`, `world_asset_count`,
`level_path`, `level_dirty`, `play_mode`, `paused`, `cursor_owner`, `undo_count`, `redo_count`, `fps`.

#### Undo / redo counters

| Function | Returns | Description |
|----------|---------|-------------|
| `editor.get_undo_count()` | `int` | Scene undo steps available |
| `editor.get_redo_count()` | `int` | Scene redo steps available |
| `editor.get_file_undo_count()` | `int` | Content-browser file-operation undo steps |
| `editor.get_file_redo_count()` | `int` | Content-browser file-operation redo steps |
| `editor.undo_file()` | — | Undo the last file operation |
| `editor.redo_file()` | — | Redo the last undone file operation |

---

### 5.27 Screenshots

`editor.screenshot()` captures the **viewport** (the game view only). `editor.screenshot_window()` captures the **whole editor window**, panels and menus included — that is the one you want when you need to look at the editor itself.

#### `editor.screenshot_window(path='')` → `str`

Queues a full-window capture for the next rendered frame and returns the path it will be written to.
An empty path writes a timestamped file into `<project>/Screenshots`.

```python
print(editor.screenshot_window())                          # timestamped
print(editor.screenshot_window('Screenshots/ui.png'))      # explicit
```

#### `editor.screenshot_dir()` → `str`

The default folder used by `editor.screenshot()` and `editor.screenshot_window()`.

> Both captures are queued and resolved during the next frame's render, so `editor.is_screenshot_pending()` is `True` for a moment and `editor.get_last_screenshot()` returns the finished path afterwards. Only one capture can be queued per frame.

> A minimized or hidden editor window has no picture to capture: `editor.screenshot()` and `editor.screenshot_window()` refuse the request and return `''`, and a capture queued just before the window was minimized is skipped with a warning in the console and no file — instead of a tiny image of the minimized window. Keep the window open and visible while a script takes screenshots.

```python
# Capture, then confirm it landed
path = editor.screenshot_window('Screenshots/state.png')

def confirm():
    print('written:', editor.get_last_screenshot())

editor.set_timer(0.5, confirm)
```

---

### 5.28 Python runtime control

These functions manage the embedded interpreter itself: where it imports from, how long a script may run, and what went wrong last time.

#### `editor.get_python_info()` → `dict`

Everything about the interpreter in one call: `version`, `prefix`, `exec_prefix`, `search_paths`,
`initialized`, `executing`, `execution_count`, `error_count`, `last_duration_ms`, `last_error`,
`timeout`, `timer_count`, `event_count`, `user_script_count`.

```python
info = editor.get_python_info()
print(info['version'], info['execution_count'], 'errors:', info['error_count'])
```

#### Import paths

| Function | Returns | Description |
|----------|---------|-------------|
| `editor.get_python_paths()` | `list[str]` | Current `sys.path` |
| `editor.add_python_path(directory)` | `bool` | Append a folder to `sys.path` |
| `editor.remove_python_path(directory)` | `bool` | Remove a folder from `sys.path` |
| `editor.reload_module(module_name)` | `dict` | `importlib.reload()` a module — `ok`, `error` |
| `editor.get_imported_modules()` | `list[str]` | Everything in `sys.modules` |

`Tools/PythonScripts`, `Tools/PythonScripts/Lib`, `Tools/PythonScripts/Modules` and the project root are
added to `sys.path` automatically at startup, so a helper module you drop into `Tools/PythonScripts/Lib/`
is importable straight away:

```python
import my_helpers          # Tools/PythonScripts/Lib/my_helpers.py
editor.reload_module('my_helpers')   # picked up your latest edit
```

#### Running code

| Function | Returns | Description |
|----------|---------|-------------|
| `editor.execute_file(filepath)` | `dict` | Run a file in the global scope — `success`, `output`, `errors` |
| `editor.execute_string(code)` | `dict` | Run source in the global scope — adds `duration_ms` |
| `editor.execute_in_console(code)` | `dict` | Run in the **console namespace** with REPL echo — adds `result` |
| `editor.run_script_file(path, args=[])` | `dict` | Run a file with `sys.argv = [path] + args` |
| `editor.reset_console_environment()` | `bool` | Wipe the console namespace and re-seed it from globals |

```python
r = editor.execute_in_console('2 ** 10')
print(r['result'])     # '1024'   (the value, as the console would echo it)
print(r['output'])     # '1024\n' (what was printed)

r = editor.run_script_file('Tools/PythonScripts/export.py', ['Content', '--dry-run'])
print(r['success'], r['duration_ms'])
```

#### Runaway-script protection

#### `editor.set_script_timeout(seconds)` → `bool`

Aborts any Python execution that runs longer than `seconds` by raising `KeyboardInterrupt` inside it.
`0` (the default) disables the guard.

```python
editor.set_script_timeout(30)        # nothing may block the editor for over 30s
print(editor.get_script_timeout())   # 30.0
editor.set_script_timeout(0)         # back to no limit
```

#### `editor.interrupt_script()` → `bool`

Raises `KeyboardInterrupt` in the running script immediately. Useful from a timer or an event callback.

#### `editor.get_last_python_error()` → `str`

Full traceback of the last failed execution — the same text the console showed.

```python
r = editor.execute_string('1 / 0')
if not r['success']:
    print(editor.get_last_python_error())
```

#### Tool scripts

| Function | Returns | Description |
|----------|---------|-------------|
| `editor.get_user_script_paths()` | `list[dict]` | Discovered tool scripts — `name`, `path`, `category` |
| `editor.list_user_scripts()` | `list[str]` | Just the display names |
| `editor.run_user_script(name)` | `bool` | Run one by display name or path |
| `editor.rediscover_user_scripts()` | `int` | Rescan `Tools/PythonScripts` |
| `editor.reload_autocomplete()` | — | Rebuild the console autocomplete index |
| `editor.get_autocomplete_items()` | `list[str]` | Current autocomplete entries |

---

### 5.29 API self-documentation

Every module carries a grouped listing of its own functions. This is the fastest way to remember a name
without leaving the editor, and it is always in sync with the build you are running.

```python
print(editor.api())
print(scene.api()); print(engine.api()); print(browser.api())
print(console.api()); print(lua.api()); print(project.api()); print(assets.api())
print(packages.api())
```

The same listings are available from the Python console's **Help** menu, and `help()` prints the
overview screen. Python's own introspection works as usual:

```python
help(editor.create_entity)     # the docstring of one function
dir(assets)                    # every name in a module
len([f for f in dir(editor) if not f.startswith('_')])
```
---

### 5.30 Viewport debug overlays

The Statistics panel's debug overlays — collider shapes, the nav grid, light radii, wireframe mode and
the rest — are fully scriptable. Combined with `editor.screenshot_window()` this is the fastest way to
*see* what the level is actually doing.

| Function | Returns | Description |
|----------|---------|-------------|
| `editor.get_debug_flag_names()` | `list[str]` | Every overlay flag name |
| `editor.get_debug_flags()` | `dict` | Every flag and its current state |
| `editor.get_debug_flag(name)` | `bool` | Is this overlay on? |
| `editor.set_debug_flag(name, value)` | `bool` | Turn one overlay on or off |
| `editor.set_debug_flags(data)` | `bool` | Apply several at once from a dict |
| `editor.clear_debug_flags()` | `bool` | Turn every overlay off |

Flag names (24): `ShowColliders`, `ShowNavGrid`, `ShowEntityMarkers`, `ShowLightRadius`,
`ShowAudioRange`, `ShowCameraFrustum`, `ShowJoints`, `ShowPhysicsContacts`, `ShowSleepingBodies`,
`ShowVelocityVectors`, `ShowTilemapGrid`, `ShowFXBounds`, `ShowWidgetBounds`, `ShowZDepthColor`,
`WireframeMode`, `FreezeCulling`, `ShowShadowMaps`, `ShowShadowEdges`, `ShowLightHeatmap`,
`ShowNavGridHeatmap`, `ShowAIStateOverlay`, `ShowAIPerception`, `ShowAIPaths`, `ShowAIAvoidance`.

```python
# Show colliders and joints, then capture the editor
editor.set_debug_flags({'ShowColliders': True, 'ShowJoints': True})
editor.screenshot_window('Screenshots/physics.png')
editor.defer(editor.clear_debug_flags)
```

```python
# What is currently on?
print([name for name, on in editor.get_debug_flags().items() if on])
```

> Changing a flag saves it into `Config/Editor.json`, exactly as toggling it in the Statistics panel does,
> so the state survives an editor restart. Unknown names are refused with a warning rather than silently
> ignored.


---

## 6. `scene` module — Working with scenes

#### `scene.get_entity_count()` → `int`

Returns number of entities in the current scene.

```python
count = scene.get_entity_count()
print(f'Entities: {count}')
```

#### `scene.get_path()` → `str`

Returns path of the currently loaded scene.

```python
path = scene.get_path()
print(f'Current scene: {path}')
```

#### `scene.save(path='')` → `bool`

Saves the current scene. If path is not specified, saves to the current path.

```python
scene.save()                                    # Save current
scene.save('Content/Levels/backup.icemap')   # Save as
```

> 🔔 Generates `scene_saved` event.

#### `scene.load(path)` → `bool`

Loads a scene from a file.

```python
scene.load('Content/Levels/level2.icemap')
```

> 🔔 Generates `scene_loaded` event.

#### `scene.new()`

Creates a new empty scene.

```python
scene.new()
```

#### `scene.list_scenes(directory='Content', recursive=True)` → `list[str]`

Finds all `.icemap` files in the specified directory.

```python
scenes = scene.list_scenes()
for s in scenes:
    print(s)
# Content/Levels/main.icemap
# Content/Levels/boss.icemap
```

#### `scene.export_entity(uuid)` → `str`

Exports an entity to a JSON string.

```python
json_str = scene.export_entity(uuid)
print(json_str)
```

#### `scene.import_entity(json_str)` → `int`

Imports an entity from a JSON string. Returns UUID of the new entity.

```python
json_data = scene.export_entity(old_uuid)
new_uuid = scene.import_entity(json_data)
```

#### `scene.save_entity(uuid, filepath)` → `bool`

Saves an entity to a file.

```python
scene.save_entity(uuid, 'Content/Templates/player_template.json')
```

#### `scene.load_entity(filepath)` → `int`

Loads an entity from a file. Returns UUID.

```python
uuid = scene.load_entity('Content/Templates/player_template.json')
```

---

### 6.1 Level state and reloading

| Function | Returns | Description |
|----------|---------|-------------|
| `scene.reload()` | `bool` | Re-read the current level from disk, discarding unsaved changes |
| `scene.is_dirty()` | `bool` | Does the level have unsaved changes? |
| `scene.mark_dirty()` | `bool` | Mark the level as modified |
| `scene.save_as(path)` | `bool` | Save to a new path and keep working there |
| `scene.clear()` | `int` | Delete every entity in the level (one undo step) |
| `scene.copy_level(source, destination)` | `bool` | Duplicate a level file on disk |
| `scene.read_level(path)` | `dict` \| `None` | Read a `.icemap` into Python data **without** opening it |

```python
if scene.is_dirty():
    scene.save(scene.get_path())

scene.copy_level('Content/Levels/Forest.icemap', 'Content/Levels/Forest_Backup')
data = scene.read_level('Content/Levels/Forest.icemap')
print(len(data.get('Entities', [])))
```

---

### 6.2 Statistics and validation

#### `scene.stats()` → `dict`

Level statistics in one call: `entity_count`, `components` (a histogram of component type → count),
`folder_count`, `root_entity_count`, `world_asset_count`, `path`, `dirty`.

```python
s = scene.stats()
print(f"{s['entity_count']} entities in {s['path']}")
for name, count in sorted(s['components'].items(), key=lambda kv: -kv[1]):
    print(f'  {name:<20} {count}')
```

#### `scene.validate()` → `dict`

Walks every entity (including every multi-instance component) and every world asset on the level and
reports any asset reference that does not resolve on disk — the `Asset` properties of plugin
components and plugin world assets included. Returns `ok`, `checked_entities` and
`problems` — a list of `{uuid, entity, reference}`.

```python
report = scene.validate()
if report['ok']:
    print('Level is clean')
else:
    for problem in report['problems']:
        print(f"{problem['entity']}: missing {problem['reference']}")
```

> This is the single most useful call before shipping a level: it catches sprites, classes, materials,
> tilemaps, sounds and widgets that were renamed or deleted outside the editor.

---

## 7. `engine` module — Engine information

### 7.1 General info

#### `engine.version()` → `str`

Returns engine version.

```python
print(engine.version())  # '1.0.0'
```

#### `engine.working_dir()` → `str`

Returns current working directory.

#### `engine.project_path()` → `str`

Returns project root path.

#### `engine.content_path()` → `str`

Returns `Content` directory path.

#### `engine.uptime()` → `float`

Returns engine uptime in seconds since launch.

```python
hours = engine.uptime() / 3600
print(f'Engine has been running for {hours:.1f} hours')
```

#### `engine.has_scene()` → `bool`

Checks if there is an active scene.

#### `engine.entity_count()` → `int`

Returns entity count in the active scene.

---

### 7.2 Performance and statistics

#### `engine.fps()` → `float`

Returns the frames per second, averaged over the last 60 frames — steady enough to print, but a
single slow frame barely moves it. Use `engine.frame_time()` to catch individual hitches.

```python
fps = engine.fps()
print(f'FPS: {fps:.0f}')
```

#### `engine.frame_time()` → `float`

Returns the time of the last frame in **milliseconds** — `engine.delta_time()` × 1000, not an average,
so a single long frame shows up in full. `profiler_stats()['frame_time_ms']` is the same value.

```python
ms = engine.frame_time()
print(f'Frame time: {ms:.2f} ms')
```

#### `engine.delta_time()` → `float`

Returns delta time in **seconds** (time between frames).

#### `engine.render_stats()` → `dict`

Returns detailed rendering statistics.

```python
stats = engine.render_stats()
# {
#     'entity_count': 150,
#     'sprite_count': 120,
#     'draw_calls': 45,
#     'quad_count': 300,
#     'physics_bodies': 30,
#     'active_scripts': 10,
#     'flipbook_count': 5,
#     'audio_count': 8,
#     'fx_count': 3,
#     'light_count': 12,
#     'camera_count': 1,
#     'widget_count': 4,
#     'tilemap_count': 2,
#     'animator_count': 6,
#     'collider_count': 25
# }
```

#### `engine.memory_stats()` → `dict`

Returns memory usage information.

```python
mem = engine.memory_stats()
# {
#     'ram_mb': 256,
#     'ram_peak_mb': 310,
#     'ram_total_mb': 16384,
#     'vram_mb': 128,
#     'vram_peak_mb': 200,
#     'vram_total_mb': 8192,
#     'cpu_usage': 15.5,
#     'gpu_time': 3.2
# }
```

#### `engine.system_info()` → `dict`

Returns system information.

```python
sys = engine.system_info()
# {
#     'cpu_cores': 8,
#     'cpu_logical': 16,
#     'cpu_freq_ghz': 3.6
# }
```

#### `engine.cpu_scopes()` → `list[dict]`

The CPU profiler scopes of the last rendered frame — the same rows the **CPU Scope Breakdown** table in the
Profiler panel shows — slowest first. Each row is `{'name', 'time_ms', 'self_ms', 'calls', 'thread'}`:
`time_ms` includes child scopes, `self_ms` is the time spent in the scope itself, `thread` is the profiler
thread index (`0` is the main thread).

```python
for scope in engine.cpu_scopes()[:5]:
    print(f"{scope['name']:32s} {scope['time_ms']:7.3f} ms  self {scope['self_ms']:7.3f}  x{scope['calls']}")
```

#### `engine.render_passes()` → `list[dict]`

The render passes of the last frame in submission order — `{'name', 'cpu_ms', 'gpu_ms', 'depth'}`. `gpu_ms` is
`0` on backends without GPU timers. Batch flushes (`Batch.FlushInstanced`, `Batch.Flush`) appear once per flush,
so counting them tells you how many draw batches a frame produced.

```python
passes = engine.render_passes()
flushes = [p for p in passes if p['name'].startswith('Batch.')]
print(len(flushes), 'batch flushes,', sum(p['cpu_ms'] for p in flushes), 'ms CPU')
```

#### `engine.lua_stats()` → `dict`

The Lua script profiler: `total_ms` and `calls` of the last frame; for the game VM `memory_kb`,
`peak_memory_kb`, `alloc_rate_kbps` (memory allocated per second, smoothed — every allocation counts, also
garbage freed in the same frame), `frame_alloc_kb` and `frame_allocs` (allocated in the last frame); the same
numbers for the UI VM of widget scripts as `ui_memory_kb`, `ui_peak_memory_kb`, `ui_alloc_rate_kbps`,
`ui_frame_alloc_kb` and `ui_frame_allocs`; the number of script `errors`; and `rows` — one dict per script
callback with `script`, `path`, `callback`, `total_ms`, `last_frame_ms`, `avg_ms`, `max_ms`, `calls`,
`last_frame_calls`, `last_frame_alloc_kb`, `last_frame_allocs`, `total_alloc_kb`, `instances` and `errors`.

```python
lua_ms = engine.lua_stats()['total_ms']
if lua_ms > 4.0:
    editor.log_warn(f'scripts took {lua_ms:.2f} ms this frame')
```

#### `engine.profiler_counters()` → `list[dict]`

Every named profiler counter (the **Counters** section of the Profiler panel): `{'group', 'name', 'value',
'budget', 'unit', 'higher_is_worse', 'stale'}`. `unit` is `0` count, `1` milliseconds, `2` bytes, `3` KB,
`4` MB, `5` percent, `6` per second; `stale` is `True` for a counter that has not been updated for a few frames.

#### `engine.hitches()` → `list[dict]`, `engine.clear_hitches()` → `bool`

The frame hitches the profiler recorded (a hitch is a frame far above the running average — see
*Hitch detection* in the Profiler panel), oldest first: `{'timestamp', 'frame_ms', 'average_ms', 'budget_ms',
'gpu_ms', 'top_scope', 'top_scope_ms'}`. `clear_hitches()` forgets them all — call it before a measurement so
only the hitches of the run you are looking at remain.

```python
# An unattended performance probe: play for 600 frames, then report.
engine.clear_hitches()
samples = []

def tick():
    samples.append(engine.cpu_scopes())
    if len(samples) < 600:
        editor.defer(tick)
    else:
        render = [s for frame in samples for s in frame if s['name'] == 'Render']
        print('Render avg', sum(s['time_ms'] for s in render) / len(render), 'ms')
        print('hitches', [h['frame_ms'] for h in engine.hitches()])

editor.play()
editor.defer(tick)
```

> Network traffic has its own profiler in the same module — bandwidth, packets, message types, peers and
> recorded network traces are covered in [7.8 Network profiler](#78-network-profiler).

---

### 7.3 Resources

#### `engine.get_loaded_textures()` → `list[str]`

Returns names of all loaded textures.

```python
textures = engine.get_loaded_textures()
print(f'Loaded textures: {len(textures)}')
```

#### `engine.get_loaded_shaders()` → `list[str]`

Returns names of all loaded shaders.

#### `engine.get_loaded_sounds()` → `list[str]`

Returns names of all loaded sounds.

#### `engine.texture_count()` → `int`

Number of loaded textures.

#### `engine.shader_count()` → `int`

Number of loaded shaders.

#### `engine.sound_count()` → `int`

Number of loaded sounds.

#### `engine.is_texture_loaded(name)` → `bool`

Checks if a texture is loaded.

```python
if engine.is_texture_loaded('player_idle'):
    print('Texture loaded')
```

#### `engine.is_sound_loaded(name)` → `bool`

Checks if a sound is loaded.

#### `engine.reload_texture(name)`

Reloads a texture from disk.

```python
engine.reload_texture('player_idle')
```

#### `engine.collect_unused()`

Unloads unused resources from memory.

```python
engine.collect_unused()
```

---

### 7.4 Audio

#### `engine.play_sound(name)`

Plays a sound by name.

```python
engine.play_sound('explosion')
```

#### `engine.stop_sound(name)`

Stops a sound.

#### `engine.pause_sound(name)`

Pauses a sound.

#### `engine.resume_sound(name)`

Resumes a sound.

#### `engine.is_sound_playing(name)` → `bool`

Checks if a sound is playing.

```python
if engine.is_sound_playing('bgm'):
    print('Music is playing')
```

#### `engine.set_sound_volume(name, volume)`

Sets sound volume (0.0–1.0).

```python
engine.set_sound_volume('bgm', 0.5)
```

#### `engine.set_sound_pitch(name, pitch)`

Sets sound pitch.

```python
engine.set_sound_pitch('engine_sound', 1.5)  # Speed up
```

#### `engine.set_sound_loop(name, loop)`

Enables/disables sound looping.

```python
engine.set_sound_loop('bgm', True)
```

#### `engine.set_master_volume(volume)`

Sets master volume (0.0–1.0).

```python
engine.set_master_volume(0.8)
```

#### `engine.get_master_volume()` → `float`

Returns current master volume.

#### `engine.stop_all_sounds()`

Stops all sounds.

```python
engine.stop_all_sounds()
```

#### `engine.audio_info()` → `dict`

Returns audio device info.

```python
info = engine.audio_info()
# {
#     'device_name': 'Speakers (High Definition Audio Device)',
#     'sample_rate': 44100,
#     'channels': 2,
#     'master_volume': 1.0,
#     'quality': 'High'
# }
```

---

### 7.5 Platform, build and rendering backend

| Function | Returns | Description |
|----------|---------|-------------|
| `engine.platform()` | `str` | `'windows'`, `'macos'` or `'linux'` |
| `engine.arch()` | `str` | `'64-bit'` or `'32-bit'` |
| `engine.render_backend()` | `str` | Active backend, e.g. `'OpenGL 4.6'`, `'Vulkan'`, `'Direct3D 12'`, `'Metal'` |
| `engine.gpu_info()` | `dict` | `backend`, `driver`, `gpu_time_ms`, `gpu_timer_available`, `gpu_temperature_c` (°C, `-1` when no sensor answers), `vram_mb`, `vram_total_mb` |
| `engine.build_info()` | `dict` | `version`, `editor`, `configuration`, `compiled`, `python` |
| `engine.python_version()` | `str` | Embedded Python version |
| `engine.python_paths()` | `list[str]` | Current `sys.path` |
| `engine.engine_dir()` | `str` | Folder the editor was installed into |
| `engine.saved_dir()` | `str` | Folder holding saves, logs and screenshots |
| `engine.log_path()` | `str` | Folder the engine writes log files into |
| `engine.frame_count()` | `int` | Frames rendered since startup |
| `engine.profiler_stats()` | `dict` | CPU/GPU/render counters in one dict |
| `engine.cpu_scopes()` | `list[dict]` | CPU profiler scopes of the last frame, slowest first (see 7.2) |
| `engine.render_passes()` | `list[dict]` | Render passes of the last frame with CPU/GPU times (see 7.2) |
| `engine.lua_stats()` | `dict` | Lua script profiler: frame time, memory and allocations of both VMs, per-callback rows (see 7.2) |
| `engine.profiler_counters()` | `list[dict]` | Every named profiler counter (see 7.2) |
| `engine.hitches()` / `engine.clear_hitches()` | `list[dict]` / `bool` | Recorded frame hitches (see 7.2) |
| `engine.network_stats()` and the other `engine.network_…` functions | `dict` / `list[dict]` | Network profiler and network traces (see 7.8) |

```python
print(engine.build_info())
print(engine.gpu_info()['driver'])
print(f"frame {engine.frame_count()} @ {engine.fps():.1f} fps")
```

---

### 7.6 Editor window and application

| Function | Returns | Description |
|----------|---------|-------------|
| `engine.quit()` | `bool` | Close the editor without saving |
| `engine.window_size()` | `tuple` | Window size in logical points |
| `engine.window_pixel_size()` | `tuple` | Window size in physical pixels |
| `engine.set_window_size(width, height)` | `bool` | Resize the editor window |
| `engine.window_title()` | `str` | Window title |
| `engine.set_window_title(title)` | `bool` | Change the window title |
| `engine.is_fullscreen()` | `bool` | Is the window fullscreen? |
| `engine.set_fullscreen(enabled)` | `bool` | Toggle fullscreen |
| `engine.focus_window()` | `bool` | Bring the editor window to the front |
| `engine.get_target_fps()` | `int` | Editor frame-rate cap (0 = uncapped) |
| `engine.set_target_fps(fps)` | `bool` | Change the frame-rate cap |

```python
engine.set_window_size(1920, 1080)     # deterministic size before a screenshot
engine.set_target_fps(0)               # uncapped while profiling
```

---

### 7.7 Resource inventory

| Function | Returns | Description |
|----------|---------|-------------|
| `engine.list_resources()` | `dict` | `textures`, `shaders`, `sounds` — every loaded name |
| `engine.reload_all_assets()` | `bool` | Reload every cached asset from disk |

```python
res = engine.list_resources()
print(len(res['textures']), 'textures |', len(res['shaders']), 'shaders')
```

---

### 7.8 Network profiler

The engine's network profiler — the same one behind the **Network Profiler** tab of the Network Manager
panel, the Debug-runtime overlay and Lua's `NetworkProfiler` table — is always active in the editor. It sees
every message the game sends and receives (ENet on desktop and mobile, WebSocket on Web), no matter who
started the session: game scripts in Play mode, the Network Manager panel, or your own Python through the
[`lua` bridge](#10-lua-module--bridge-into-the-game-lua-vm). These functions let you measure multiplayer
traffic from the editor the same way `cpu_scopes()` and `hitches()` measure frame time. The game itself
(Debug builds on a device, dedicated servers) drives the same profiler from Lua — `NetworkProfiler.*` in
the [Lua API](LuaAPI-EN-DOC.md).

**Two kinds of bytes.**

| Counter | What it measures |
|---------|------------------|
| **Payload** (`bytes_*`, `packets_*`, message types, channels) | What your messages weigh: the one-byte message type plus its payload (encrypted when encryption is on), *before* ENet's packet compression. This is what your code controls. |
| **Wire** (`wire_*`) | What ENet actually put on and took off the UDP socket: *after* packet compression, including ENet's protocol headers, acknowledgements and pings (and online-room signalling that arrives on the game socket). This is what the network pays. Not available in Web builds; always available in the editor. |

The ratio of the two tells you whether packet compression pays off and how much the protocol costs:
below 1 the compression saves more than the headers cost, above 1 many small messages spend more on
headers, acknowledgements and pings than they carry.

**Ping** is the round-trip time to the host on a client and the *average* round-trip time to the connected
clients on a server.

The counters run from the editor start or the last `engine.network_reset()` and span every Play session in
between, so reset them — or, better, record a [trace](#network-traces) — before you measure.

#### `engine.network_stats()` → `dict`

One-call snapshot of the whole profiler:

| Key | Meaning |
|-----|---------|
| `enabled` | `True` — the profiler is compiled into every editor build |
| `role`, `state`, `session_ready` | `'server'` / `'client'` / `'offline'`; `'disconnected'`, `'connecting'`, `'connected'`, `'reconnecting'` or `'failed'`; whether the session finished its handshake |
| `players`, `ping_ms` | Players in the session (the host included) and the ping described above |
| `elapsed_sec` | Seconds since the profiler started or was reset |
| `bytes_sent`, `bytes_received`, `packets_sent`, `packets_received` | Payload totals |
| `kbps_sent`, `kbps_received`, `pps_sent`, `pps_received` | Smoothed payload rates (KB/s and packets/s, updated once a second) |
| `avg_packet_bytes_sent`, `avg_packet_bytes_received` | Average payload size of one message |
| `peak_kbps_sent`, `peak_kbps_received` | Busiest second of the last 120 s |
| `wire_available` | Whether the wire counters exist on this platform |
| `wire_bytes_sent`, `wire_bytes_received`, `wire_packets_sent`, `wire_packets_received` | Wire totals (`wire_packets_*` are UDP datagrams) |
| `wire_kbps_sent`, `wire_kbps_received` | Smoothed wire rates |
| `peak_wire_kbps_sent`, `peak_wire_kbps_received` | Busiest wire second of the last 120 s |
| `wire_ratio_sent`, `wire_ratio_received` | Wire bytes per payload byte (`0` until something was sent) |
| `history_seconds`, `history_capacity` | Seconds of history held and the capacity (120) |
| `entities`, `replicated_entities` | Entities in the network snapshot and entities driven by the replication layer |
| `tracing`, `trace_name`, `trace_seconds`, `trace_count` | The running trace and how many finished traces this session keeps |

```python
s = engine.network_stats()
print(f"{s['role']} | {s['players']} players | ping {s['ping_ms']} ms")
print(f"TX {s['kbps_sent']:.1f} KB/s payload, {s['wire_kbps_sent']:.1f} KB/s on the wire")
```

#### `engine.network_message_types(include_idle=False)` → `list[dict]`

Traffic per message type, heaviest first. Each row: `id`, `name`, `channel`, `packets_sent`,
`packets_received`, `bytes_sent`, `bytes_received`, `bytes_total`, `avg_bytes_sent`, `avg_bytes_received`,
`max_bytes_sent`, `max_bytes_received` and `share` (fraction of all payload bytes, `0.0`–`1.0`). Engine
messages carry their names (`Snapshot`, `DeltaSnapshot`, `EntitySync`, `RemoteCall`, `UserData`,
`Custom`, …); an unknown id shows up as `Type_<id>`. `include_idle=True` also lists every known type that
has no traffic yet.

The `max_bytes_*` columns catch oversized messages: ENet splits a packet larger than its MTU (about
1400 bytes) into fragments, and losing any fragment loses the whole message.

```python
for row in engine.network_message_types()[:5]:
    flag = '  <- fragmented' if max(row['max_bytes_sent'], row['max_bytes_received']) > 1400 else ''
    print(f"{row['name']:<18} {row['share']:6.1%}  avg {row['avg_bytes_sent']:.0f} B{flag}")
```

#### `engine.network_channels()` → `list[dict]`

The same statistics grouped by ENet channel — `control`, `state` (snapshots and entity sync), `input`
(input and rollback) and `voice` — with the same row keys (`id`, `name`, packets, bytes, `bytes_total`,
averages, maxima, `share`).

#### `engine.network_history(seconds=0)` → `list[dict]`

The per-second ring buffer of the last 120 seconds, oldest first: `t` (profiler seconds), `bytes_sent`,
`bytes_received`, `packets_sent`, `packets_received`, their wire twins `wire_bytes_sent`,
`wire_bytes_received`, `wire_packets_sent`, `wire_packets_received`, `ping_ms` and `players`. Every value
covers one second, so bytes are bytes per second. `seconds=N` keeps only the newest `N` samples.

```python
last = engine.network_history(10)
print('last 10 s TX:', sum(s['bytes_sent'] for s in last) / 1024 / max(1, len(last)), 'KB/s')
```

#### `engine.network_peers()` → `list[dict]`

Connection quality per peer: on a server one row per connected client, on a client one row for the link
to the host. Keys: `id`, `name`, `is_host`, `route` (`'local'`, `'lan'`, `'direct'`, `'relay'` or `'web'`,
empty when unknown), `rtt_ms`, `rtt_variance_ms`, `lowest_rtt_ms`, `packet_loss_percent` (ENet's smoothed
loss of reliable packets), `packets_lost` (in the current 10-second loss window), `mtu`, `bytes_sent`,
`bytes_received` (payload of this connection) and `connected_sec`. A Web build fills only `rtt_ms` (the
engine's own ping) of the transport fields; on a native server the transport fields of a `'web'` peer
describe the hop to the WebSocket bridge or gateway, not the browser itself.

```python
for peer in engine.network_peers():
    if peer['packet_loss_percent'] > 2.0 or peer['rtt_ms'] > 150:
        print(f"{peer['name']}: {peer['rtt_ms']} ms, {peer['packet_loss_percent']:.1f}% loss via {peer['route']}")
```

#### `engine.network_config()` → `dict`

The settings that shape the traffic: `role`, `port`, `max_players`, `tick_rate`, `snapshot_rate`,
`full_state_rate_hz`, `interpolation_delay_ms` (the effective, possibly adaptive, delay),
`delta_compression`, `packet_compression`, `encryption`, `area_of_interest`, `area_of_interest_radius`,
`prediction`, `lag_compensation`, `validation`, `voice_chat`, `dedicated_server` and `trust_model`
(`'competitive'` or `'coop'`). Every trace stores the same dict, so you can tell which settings produced it.

#### `engine.network_rollback()` → `dict`

The rollback-netcode state: `running`, `synchronized`, `session` (`'idle'`, `'p2p'` or `'synctest'`),
`local_handle`, `players`, `current_frame`, `confirmed_frame`, `predicted_frames`, `rollbacks_per_second`,
`avg_rollback_frames`, `max_rollback_frames`, `frame_advantage` and `remote_ping_ms`. The frame fields are
meaningful only while `running` is `True`.

#### `engine.network_reset()` → `bool` and `engine.network_save_report(path='')` → `str`

`network_reset()` zeroes the totals, the per-type statistics and the history; a running trace is not
affected. `network_save_report()` writes the current counters to a JSON file — totals, wire counters,
message types, channels, the 120-second history, peers and network settings — and returns the file's full
path, or `''` on failure. Without a path the file goes to `Tools/Helpers/NetworkProfiler/` in the project
(`network_profile_<date>_<time>.json`); a relative path is taken from the project folder, and missing
folders are created. Read a report back with `browser.read_json(path)`.

#### Network traces

A **trace** records the traffic from start to stop: one sample per second (aligned to the trace's own
start), the per-type and per-channel traffic, and the wire counters — independently of `network_reset()`,
so a reset in the middle does not spoil it. When it stops, the engine computes a summary, stores the
network settings and the peer list of that moment, writes everything to
`Tools/Helpers/NetworkProfiler/<name>.json` and keeps it in the session's trace list (the newest 20).
The same traces can be recorded from the Network Profiler tab and from Lua (`NetworkProfiler.StartTrace`).

| Function | Returns | Description |
|----------|---------|-------------|
| `engine.network_start_trace(name='')` | `bool` | Start recording. The name defaults to `NetTrace_<date>_<time>`; a taken name gets `_1`, `_2`, … `False` when a trace is already recording |
| `engine.network_stop_trace()` | `dict` | Stop, save and return the summary; `{}` when nothing was recording |
| `engine.network_is_tracing()` | `bool` | Is a trace recording? |
| `engine.network_traces()` | `list[dict]` | Summaries of this session's traces, oldest first |
| `engine.network_trace(index=-1)` | `dict` | One trace in full; `-1` is the newest, `{}` when there is no such trace |
| `engine.network_load_trace(path)` | `dict` | A saved trace file in the same format as `network_trace()` — also traces from earlier editor sessions; `{}` (and a warning in the log) when the file cannot be read |

A **summary** holds: `name`, `file`, `started_at`, `role` (the session the trace saw), `duration_sec`,
`truncated`, `sample_count`, `spike_count`, the payload totals `bytes_sent`, `bytes_received`,
`packets_sent`, `packets_received`, the wire totals `wire_available`, `wire_bytes_sent`,
`wire_bytes_received`, `wire_packets_sent`, `wire_packets_received`, the rates `avg_kbps_sent`,
`avg_kbps_received`, `peak_kbps_sent`, `peak_kbps_received`, `p95_kbps_sent`, `p95_kbps_received`,
`avg_pps_sent`, `avg_pps_received`, `peak_pps_sent`, `peak_pps_received`, their wire twins
`wire_avg_kbps_*`, `wire_peak_kbps_*`, `wire_p95_kbps_*`, plus `ping_min_ms`, `ping_avg_ms`,
`ping_max_ms`, `players_min` and `players_max`. `network_trace()` and `network_load_trace()` add
`message_types` and `channels` (rows as in `network_message_types()`), `config` (as in
`network_config()`), `peers` (as in `network_peers()`), `samples` (rows as in `network_history()`, with `t`
counted from the trace start) and `spikes` — the indices of the samples whose sent or received traffic
exceeded twice the trace average (seconds under 1 KB are never spikes).

Averages divide the totals by the full duration; peaks and P95 come from the complete seconds (a trace
shorter than a second reports its average there). Samples stop after 24 hours (`truncated` becomes `True`)
while the totals keep counting. The file itself uses camelCase keys (`avgKbpsSent`, …) under `summary`.

```python
# Before/after: compare today's run with a trace saved before the optimisation
before = engine.network_load_trace('Tools/Helpers/NetworkProfiler/lobby_8p.json')
after = engine.network_trace()
for key in ('avg_kbps_sent', 'p95_kbps_sent', 'wire_avg_kbps_sent', 'avg_pps_sent'):
    print(f"{key:<20} {before[key]:9.2f} -> {after[key]:9.2f}")
```

#### A complete network profiling session

```python
# Host a session in Play mode, record one minute, then report where the bandwidth goes.
def start():
    if not editor.is_play_mode():                 # play mode begins on a following frame
        editor.defer(start)
        return
    lua.exec('Network.StartServer(7777, 8)')      # skip when the game hosts by itself;
                                                  # clients (another editor, a build) join port 7777
    engine.network_start_trace('lobby_8p')
    editor.set_timer(60.0, report)

def report():
    summary = engine.network_stop_trace()
    trace = engine.network_trace()
    print(f"{summary['name']}: {summary['duration_sec']:.0f} s, up to {summary['players_max']} players")
    print(f"TX avg {summary['avg_kbps_sent']:.1f} KB/s, P95 {summary['p95_kbps_sent']:.1f}, "
          f"peak {summary['peak_kbps_sent']:.1f}, spikes {summary['spike_count']}")
    if summary['wire_available'] and summary['bytes_sent']:
        print(f"wire TX {summary['wire_avg_kbps_sent']:.1f} KB/s "
              f"({summary['wire_bytes_sent'] / summary['bytes_sent']:.2f}x payload)")
    for row in trace['message_types'][:5]:
        print(f"  {row['name']:<18} {row['share']:6.1%}  avg {row['avg_bytes_sent']:.0f} B  "
              f"max {max(row['max_bytes_sent'], row['max_bytes_received'])} B")
    for peer in trace['peers']:
        print(f"  {peer['name']}: {peer['rtt_ms']} ms, {peer['packet_loss_percent']:.1f}% loss")
    print(summary['file'])
    editor.stop()

editor.play()
editor.defer(start)
```

> A trace records the traffic of the machine it runs on: on the host it shows what the server sends to
> every client, on a client what that one client costs. Record on both when you need both sides.

---

## 8. `browser` module — Content browser

The `browser` module lets you programmatically manage project files and folders via the content browser.

### 8.1 Navigation

#### `browser.get_current_dir()` → `str`

Returns current directory in the content browser.

```python
current = browser.get_current_dir()
print(f'Current folder: {current}')
```

#### `browser.set_current_dir(path)` → `bool`

Navigates to the specified directory.

```python
browser.set_current_dir('Content/Textures')
```

#### `browser.navigate(path)` → `bool`

Alias for `set_current_dir`.

```python
browser.navigate('Content/Levels')
```

#### `browser.get_content_root()` → `str`

Returns root `Content` directory.

---

### 8.2 Files and folders

#### `browser.list_files(path='')` → `list[str]`

List of files in a directory. Defaults to current directory.

```python
files = browser.list_files('Content/Textures')
for f in files:
    print(f)
```

#### `browser.list_folders(path='')` → `list[str]`

List of folders in a directory.

```python
folders = browser.list_folders('Content')
```

#### `browser.list_all(path='')` → `list[str]`

List of files and folders.

#### `browser.find_files(pattern, recursive=True)` → `list[str]`

Finds files by regex pattern in `Content`.

```python
# Find all PNG files
pngs = browser.find_files(r'\.png$')

# Find files containing "player"
player_files = browser.find_files('player')
```

#### `browser.find_by_extension(extension, recursive=True)` → `list[str]`

Finds files by extension.

```python
classes = browser.find_by_extension('.ice_class')
textures = browser.find_by_extension('png')  # Dot added automatically
```

#### `browser.create_folder(name, parent_path='')` → `bool`

Creates a folder. If `parent_path` is not specified, creates in current directory.

```python
browser.create_folder('NewLevel', 'Content/Levels')
```

#### `browser.create_file(name, content='', parent_path='')` → `bool`

Creates a file with the specified content.

```python
browser.create_file('notes.txt', 'Level notes', 'Content')
```

#### `browser.delete(path)` → `bool`

Deletes a file or folder (recursive).

```python
browser.delete('Content/Temp')
browser.delete('Content/old_texture.png')
```

#### `browser.rename(path, new_name)` → `bool`

Renames a file or folder.

```python
browser.rename('Content/Textures/old.png', 'new.png')
```

#### `browser.move(source_path, dest_folder)` → `bool`

Moves a file or folder to another directory.

```python
browser.move('Content/player.png', 'Content/Textures')
```

#### `browser.copy(source_path, dest_folder)` → `bool`

Copies a file or folder.

```python
browser.copy('Content/Textures/player.png', 'Content/Backup')
```

#### `browser.exists(path)` → `bool`

Checks if path exists.

```python
if browser.exists('Content/Levels/boss.icemap'):
    print('Boss level exists!')
```

#### `browser.is_dir(path)` → `bool`

Checks if path is a directory.

#### `browser.is_file(path)` → `bool`

Checks if path is a file.

---

### 8.3 Reading and writing files

#### `browser.read_file(path)` → `str`

Reads text file contents.

```python
content = browser.read_file('Content/Scripts/notes.txt')
print(content)
```

#### `browser.write_file(path, content)` → `bool`

Writes text content to a file.

```python
browser.write_file('Content/config.txt', 'difficulty=hard\nvolume=0.8')
```

#### `browser.get_file_size(path)` → `int`

Returns file size in bytes. Returns `-1` if file not found.

```python
size = browser.get_file_size('Content/Textures/player.png')
print(f'Size: {size / 1024:.1f} KB')
```

---

### 8.4 Assets

#### `browser.get_asset_type(path)` → `str`

Determines asset type by file extension.

```python
t = browser.get_asset_type('Content/player.ice_class')
print(t)  # 'Class'

t = browser.get_asset_type('Content/map.icemap')
print(t)  # 'Level'
```

**Asset types:**

| Extension | Type |
|-----------|-----|
| `.ice_class` | Class |
| `.ice_ts` | Tileset |
| `.ice_tm` | Tilemap |
| `.ice_flipbook` | Flipbook |
| `.ice_animation` | Animation |
| `.ice_sprite` | Sprite |
| `.ice_material` | Material |
| `.ice_sound` | Sound |
| `.ice_fx` | FX |
| `.ice_widget` | Widget |
| `.ice_view` | View |
| `.ice_cinema` | Cinema |
| `.icemap` | Level |
| `.png`, `.jpg`, `.jpeg` | Texture |
| `.wav`, `.mp3`, `.ogg`, `.flac` | Audio |
| `.ttf`, `.otf` | Font |
| `.lua` | Script |
| `.txt` | Text file |

#### `browser.get_asset_extension(asset_type)` → `str`

Returns extension for asset type.

```python
ext = browser.get_asset_extension('Class')  # '.ice_class'
ext = browser.get_asset_extension('Level')  # '.icemap'
```

#### `browser.get_supported_types()` → `list[str]`

Returns list of all supported asset types.

```python
types = browser.get_supported_types()
# ['Class', 'Tileset', 'Tilemap', 'Flipbook', 'Animation',
#  'Sprite', 'Material', 'Sound', 'FX', 'Widget', 'View',
#  'Cinema', 'Level', 'Texture', 'Audio', 'Font', 'Script', 'Text']
```

#### `browser.import_file(external_path, dest_folder='')` → `bool`

Imports an external file into the `Content` folder exactly like the Content Browser's **+ Import**: an image,
sound, font or video gets its type prefix (`T_`, `S_`, `F_`, `V_`) unless its name already starts with it, and
its sidecar with default settings; a `.gif` becomes a flipbook. `dest_folder` defaults to the browser's current
folder. Returns `False` when the source file is missing, a file with the resulting name already exists, or the
import fails.

```python
browser.import_file('C:/Downloads/texture.png', 'Content/Textures')
```

---

### 8.5 Browser selection

#### `browser.get_selected()` → `list[str]`

Returns paths of selected items in the content browser.

```python
selected = browser.get_selected()
```

#### `browser.select(path)` → `bool`

Selects an item in the content browser.

```python
browser.select('Content/Textures/player.png')
```

#### `browser.select_multiple(paths)` → `bool`

Selects multiple items.

```python
browser.select_multiple([
    'Content/Textures/player.png',
    'Content/Textures/enemy.png'
])
```

#### `browser.clear_selection()`

Clears selection.

#### `browser.has_selection()` → `bool`

`True` if anything is selected. Cheaper than `len(browser.get_selected()) > 0`.

```python
if browser.has_selection():
    print(browser.get_selected())
```

---

### 8.6 Panel state, search and refresh

#### `browser.refresh()`

Rebuilds the content browser view. Call it after creating, deleting, or moving files on disk from Python so the panel picks up the change.

```python
browser.write_file('Content/Data/levels.json', '{}')
browser.refresh()
```

> `editor.refresh_browser()` does the same thing from the `editor` module.

#### `browser.is_focused()` → `bool`

`True` while the content browser panel has keyboard focus.

```python
if browser.is_focused():
    editor.log_info('Content browser is focused')
```

#### `browser.get_search_filter()` → `str`

Current text in the browser's search box (`''` when empty).

#### `browser.set_search_filter(filter)`

Types text into the browser's search box, exactly as if the user had. Pass `''` to clear it.

```python
# Show only files whose name contains "player"
browser.set_search_filter('player')
print(browser.get_visible_paths())

browser.set_search_filter('')
```

> While a search filter is active the browser switches to a **recursive** view, so results come from subfolders too.

#### `browser.get_visible_paths()` → `list[str]`

Paths currently shown in the browser, after the search box and the type filters are applied — i.e. exactly what the user sees. Compare with `browser.list_all()`, which ignores filters.

```python
browser.set_search_filter('.ice_class')
for p in browser.get_visible_paths():
    print(p)
```

---

### 8.7 Browser clipboard

#### `browser.copy_to_clipboard(paths)` → `bool`

Copies paths to browser clipboard.

```python
browser.copy_to_clipboard(['Content/Textures/player.png'])
```

#### `browser.cut_to_clipboard(paths)` → `bool`

Cuts paths to clipboard (moved on paste).

#### `browser.paste(dest_folder='')` → `bool`

Pastes from clipboard. Defaults to current directory.

```python
browser.paste('Content/Backup')
```

#### `browser.get_clipboard()` → `list[str]`

Returns clipboard contents.

---

### 8.8 Path utilities

#### `browser.abs_path(relative_path)` → `str`

Converts a relative path to an absolute path.

```python
full = browser.abs_path('Content/Textures/player.png')
# 'C:/Projects/MyGame/Content/Textures/player.png'
```

#### `browser.rel_path(absolute_path)` → `str`

Converts an absolute path to a relative path.

#### `browser.join(base, child)` → `str`

Joins path components.

```python
path = browser.join('Content/Textures', 'player.png')
# 'Content/Textures/player.png'
```

#### `browser.parent(path)` → `str`

Returns parent directory.

```python
parent = browser.parent('Content/Textures/player.png')
# 'Content/Textures'
```

#### `browser.filename(path)` → `str`

Returns filename from a path.

```python
name = browser.filename('Content/Textures/player.png')
# 'player.png'
```

#### `browser.stem(path)` → `str`

Returns filename without extension.

```python
stem = browser.stem('Content/Textures/player.png')
# 'player'
```

#### `browser.extension(path)` → `str`

Returns file extension.

```python
ext = browser.extension('Content/Textures/player.png')
# '.png'
```

---

### 8.9 Batch file operations

#### `browser.batch_delete(paths)` → `int`

Deletes multiple files/folders. Returns number deleted.

```python
count = browser.batch_delete(['Content/temp1.txt', 'Content/temp2.txt'])
```

#### `browser.batch_move(paths, dest_folder)` → `int`

Moves multiple files. Returns number moved.

```python
files = browser.find_by_extension('.png')
browser.batch_move(files, 'Content/Textures')
```

#### `browser.batch_copy(paths, dest_folder)` → `int`

Copies multiple files. Returns number copied.

---

### 8.10 JSON, metadata and checksums

| Function | Returns | Description |
|----------|---------|-------------|
| `browser.read_json(path)` | `dict`/`list`/`None` | Parse a JSON file into Python data |
| `browser.write_json(path, data, indent=4)` | `bool` | Write Python data as JSON (`indent=0` = compact) |
| `browser.file_info(path)` | `dict` | `path`, `name`, `stem`, `extension`, `exists`, `is_directory`, `size`, `modified_unix` |
| `browser.checksum(path)` | `str` | 64-bit FNV-1a hex digest (empty when unreadable) |
| `browser.dir_size(path)` | `int` | Total byte size of everything under a folder |
| `browser.normalize(path)` | `str` | Forward slashes, no `.` / `..` segments |
| `browser.is_asset(path)` | `bool` | Does this path look like an engine asset? |

```python
data = browser.read_json('Content/Enemies/goblin.ice_class')
data['Entity']['TagComponent']['Tag'] = 'Goblin'
browser.write_json('Content/Enemies/goblin.ice_class', data)

print(browser.checksum('Content/hero.png'))
print(browser.dir_size('Content') / 1024 / 1024, 'MB')
```

> `read_json` / `write_json` are the safe way to script asset edits: they never corrupt a file through
> string surgery, and `write_json` keeps the same 4-space layout the editor writes.

---

### 8.11 Folder trees and file creation

| Function | Returns | Description |
|----------|---------|-------------|
| `browser.list_tree(path='Content', include_directories=False)` | `list[str]` | Everything under a folder, recursively |
| `browser.make_dirs(path)` | `bool` | Create a folder and every missing parent |
| `browser.append_file(path, content)` | `bool` | Append text, creating the file when needed |
| `browser.touch(path)` | `bool` | Create an empty file, or refresh its modification time |

```python
browser.make_dirs('Content/Levels/Chapter2')
browser.append_file('Saved/import.log', 'imported 42 sprites\n')
```

---

### 8.12 Opening assets from the browser

| Function | Returns | Description |
|----------|---------|-------------|
| `browser.open(path)` | `bool` | Open an asset in its editor panel (same as `editor.open_asset`) |
| `browser.reveal(path)` | `bool` | Show the file or folder in the OS file browser |

```python
browser.open('Content/Enemies/goblin.ice_class')
browser.reveal('Content/Enemies')
```

---

## 9. `console` module — Editor console and logs

The `console` module gives Python full read/write access to the editor's Console panel — the same buffer
that shows engine messages, Lua errors, asset warnings and your own `print()` output. It is the fastest
way to answer "did anything go wrong?" from a script, and it is what makes unattended runs meaningful:
a headless pass can read back exactly what the editor logged.

Severity levels are integers: **0 trace, 1 info, 2 warn, 3 error**.

---

### 9.1 Reading the log

#### `console.get_logs(count=200, level=-1, filter='', category='')` → `list[dict]`

Returns the newest entries. `count=0` returns everything in the buffer, `level=-1` returns every severity.
Each entry is a dict with `message`, `level`, `level_name`, `category`, `repeat`, `timestamp_ms`.

```python
for entry in console.get_logs(20):
    print(entry['level_name'], entry['message'])

# Only errors, only from the Lua category
for entry in console.get_logs(0, 3, category='Lua'):
    print(entry['message'])
```

#### `console.get_messages(count=200, level=-1)` → `list[str]`

The same, as plain strings.

#### `console.get_errors(count=100)` / `console.get_warnings(count=100)` → `list[str]`

Shortcuts for levels 3 and 2.

```python
errors = console.get_errors()
if errors:
    print(f'{len(errors)} error(s), newest: {errors[-1]}')
```

#### `console.get_text(count=200, level=-1, timestamps=False)` → `str`

Everything joined into one string with `[INFO ]` / `[WARN ]` / `[ERROR]` tags — ready to paste into a
bug report.

#### `console.find(pattern, regex=False, count=0)` → `list[dict]`

Searches the buffer. With `regex=True` the pattern is a case-insensitive regular expression.

```python
console.find('texture')                       # substring
console.find(r'failed|missing', regex=True)   # regex
```

---

### 9.2 Counting and summarising

| Function | Returns | Description |
|----------|---------|-------------|
| `console.get_count(level=-1)` | `int` | Buffered entries, optionally for one severity |
| `console.get_counts()` | `dict` | `trace`, `info`, `warn`, `error`, `total` |
| `console.has_errors()` | `bool` | Was at least one error logged? |
| `console.has_warnings()` | `bool` | Was at least one warning logged? |
| `console.get_last_error()` | `str` | Newest error message, or `''` |
| `console.get_categories()` | `list[str]` | Every category present in the buffer |
| `console.summary()` | `dict` | Counts + last error/warning + panel state, in one call |

```python
s = console.summary()
print(f"errors={s['error']} warnings={s['warn']} last={s['last_error']}")
```

---

### 9.3 Writing to the console

| Function | Description |
|----------|-------------|
| `console.write(message, level=1)` | Append a message at any level |
| `console.trace(message)` | Level 0 |
| `console.info(message)` | Level 1 |
| `console.warn(message)` | Level 2 |
| `console.error(message)` | Level 3 |

```python
console.info('Import finished')
console.warn('3 sprites had no pivot')
console.error('Level references a missing tileset')
```

> `console.write()` and `editor.log()` write to the same place; `icebox.log.*` writes to the **engine**
> log instead (see [15. `icebox.log` module](#15-iceboxlog-module--system-logging)).

---

### 9.4 Managing the buffer and the panel

| Function | Returns | Description |
|----------|---------|-------------|
| `console.clear()` | — | Clear every buffered entry |
| `console.save(path, visible_only=False)` | `bool` | Write the log to a file (`visible_only` = what the panel currently shows) |
| `console.get_filter()` / `console.set_filter(filter)` | `str` / — | The panel's text filter |
| `console.get_level_mask()` / `console.set_level_mask(mask)` | `int` / — | Severity bitmask (bit 0 trace … bit 3 error; `0xF` shows everything) |
| `console.is_paused()` / `console.set_paused(paused)` | `bool` / — | Pause the panel (new logs are buffered, not dropped) |
| `console.get_buffer_limit()` / `console.set_buffer_limit(limit)` | `int` / — | Max buffered entries (100…50000) |
| `console.get_language()` / `console.set_language(language)` | `str` / `bool` | Default language of the console input bar: `'lua'`, `'python'`, `'shell'` |
| `console.execute(text)` | — | Run a line through the console input bar (obeys the language and `/commands`) |

```python
console.set_level_mask(0b1100)          # show only warnings and errors
console.save('Saved/session.log')
console.clear()

console.set_language('python')
console.execute('print(engine.fps())')
```

---

### 9.5 A typical health check

```python
console.clear()
editor.reload_level()

def report():
    s = console.summary()
    if s['has_errors']:
        console.save('Saved/level_errors.log')
        print('FAILED —', s['error'], 'errors; log saved')
    else:
        print('OK — no errors after reload')

editor.set_timer(1.0, report)
```

---

## 10. `lua` module — Bridge into the game Lua VM

The `lua` module lets an editor Python script talk to the **game's** Lua virtual machine: run code,
evaluate expressions, compile-check every class script, inspect the call stack, and read the level
script. It is the piece that turns the Python API into a real test harness — Python drives the editor,
Lua answers for the game.

> The Lua API itself (`Entity`, `Physics`, `Input`, …) is documented separately in the **Lua API**
> documentation. This chapter only covers the Python-side bridge.

---

### 10.1 Running and evaluating

#### `lua.exec(code)` → `dict`

Runs Lua source in the level environment. Returns `{'ok': bool, 'error': str}`.

```python
r = lua.exec('print("hello from Lua")')
if not r['ok']:
    print('Lua error:', r['error'])
```

#### `lua.eval(expression)` → `str`

Evaluates a Lua expression and returns its value rendered as a string. Errors come back as
`'Error: …'` text rather than raising.

The expression runs where `lua.exec` runs code: in the level script's environment while a level script is
loaded (every global is still visible there), otherwise in the global one — so a value one `lua.exec` call
stored is readable here. Numbers come back exactly: integers in full, other numbers with as many digits as it
takes to read them back unchanged (`0.1`, `1e-07`, `3.1415926535897931` for `math.pi`); a number with a whole value is written
like an integer (`3`). A string comes back between double quotes exactly as it is, nothing escaped, so
`lua.eval(expr)[1:-1]` is the text itself. A table shows its first 8 entries.

```python
print(lua.eval('_VERSION'))
print(lua.eval('GetDeltaTime()'))
```

#### `lua.run(code)` → `None`

Runs Lua source where `lua.exec` runs it, but a failure raises `lua.LuaError` with the Lua message instead of
returning a dict, so a test fails at the line that broke.

#### `lua.value(expression)` → value

Evaluates a Lua expression where `lua.eval` does and returns the **value itself** instead of a string: `nil` is
`None`, booleans, integers and floats keep their type, a string is a `str` (`bytes` when it is not UTF-8 — binary
data packed with `string.pack`, for example), and a table follows the [JSON rules](LuaAPI-EN-DOC.md#json) of
`Json.Encode`: exactly `1..n` becomes a `list`, any other table a `dict` with string keys (numbers are written as
text, keys of other types are left out). A table that contains
itself, a table nested deeper than 64 levels, a function and a non-finite number come back as `None`. A failing
expression raises `lua.LuaError`.

```python
lua.run('_G.probe = { name = "Terra", year = 1960, regions = { 4, 8, 15 } }')
probe = lua.value('_G.probe')
print(probe['name'], probe['year'], sum(probe['regions']))   # Terra 1960 27

try:
    lua.value('nothing.here')
except lua.LuaError as error:
    print('Lua failed:', error)
```

`lua.LuaError` is a `RuntimeError`. Both functions also raise it while the Lua debugger is paused on a breakpoint
— the same moment `lua.exec` refuses — so a script never runs code inside a stopped function by accident; to look
at a paused frame, use `lua.eval`, `lua.get_locals` and `lua.get_table`.

#### `lua.call_global(function_name)` → `bool`

Calls a global Lua function with no arguments.

---

### 10.2 Compile checking

#### `lua.check(code)` → `dict`

Compiles Lua source **without running it**. Returns `{'ok': bool, 'error': str}`.

#### `lua.check_file(path)` → `dict`

The same for a `.lua` file on disk. Adds `path`.

#### `lua.compile_all()` → `list[dict]`

Compile-checks **every class script in the project**. Each item is `{'path', 'ok', 'error'}`.
This is the fastest project-wide correctness gate there is.

```python
broken = [r for r in lua.compile_all() if not r['ok']]
for r in broken:
    print(r['path'], '->', r['error'])
print(f'{len(broken)} broken script(s)')
```

---

### 10.3 The level script

| Function | Returns | Description |
|----------|---------|-------------|
| `lua.get_level_script()` | `str` | Lua source currently loaded into the VM |
| `lua.set_level_script(code)` | `bool` | Replace the source held by the scripting engine (does not reload it) |
| `lua.reload_level_script(code='')` | `bool` | Reload the level script into the VM; empty string reloads the current source |
| `lua.is_level_script_loaded()` | `bool` | Is a level script loaded? |
| `lua.has_level_function(name)` | `bool` | Does the level script define this function? |
| `lua.call_level_function(name)` | `str` | Call it and return the result as a string |

```python
if lua.has_level_function('OnLevelStart'):
    print(lua.call_level_function('OnLevelStart'))
```

> `editor.get_level_script()` / `editor.set_level_script()` work on the **editor's text buffer** (what the
> Level Script panel shows). `lua.*` works on what the **VM** currently holds. Edit with `editor.*`, verify
> with `lua.check()`, apply with `lua.reload_level_script()`.

---

### 10.4 Scripts, modules and events

| Function | Returns | Description |
|----------|---------|-------------|
| `lua.reload_all_scripts()` | — | Reload every entity script in the active scene |
| `lua.clear_module_cache()` | — | Drop cached project Lua modules so `require()` re-reads them |
| `lua.emit_event(event_name, payload='')` | — | Emit a Lua event with a string payload |
| `lua.has_entity_data(entity_id, key)` | `bool` | Does the Lua entity data store hold this key? |
| `lua.clear_entity_data(entity_id)` | — | Clear an entity's Lua data store |

---

### 10.5 Inspecting the VM

| Function | Returns | Description |
|----------|---------|-------------|
| `lua.get_globals()` | `list[str]` | Every global name in the VM — the whole Lua API surface |
| `lua.get_call_stack()` | `list[dict]` | `function`, `source`, `line` |
| `lua.get_locals(level=0)` | `list[dict]` | `name`, `value`, `type` |
| `lua.get_upvalues(level=0)` | `list[dict]` | `name`, `value`, `type` |
| `lua.get_environment(source_name)` | `list[dict]` | Variables of one script environment |
| `lua.get_table(expression, max_depth=2)` | `list[dict]` | Expand a Lua table expression |
| `lua.is_debug_paused()` | `bool` | Is a script paused in the Lua debugger (breakpoint, step, error stop or hang watchdog)? |
| `lua.is_debug_hook_active()` | `bool` | Is the Lua debugger watching the VM right now (a debug hook is installed)? |
| `lua.is_runtime_active()` | `bool` | Is the Lua runtime bound to a scene (play mode)? |
| `lua.memory_kb()` | `float` | VM memory usage in KB |
| `lua.collect_garbage()` | — | Run a full Lua GC cycle |
| `lua.info()` | `dict` | VM snapshot: memory, level-script state, debugger state, global count |

> While a script is paused in the Lua debugger, `get_call_stack()`, `get_locals(level)` and
> `get_upvalues(level)` describe that script — level `0` is the function that stopped — and
> `lua.eval()` / `lua.get_table()` are evaluated inside it, so its local variables are
> visible. `lua.exec()` is refused until the script continues.

```python
print(f"Lua exposes {len(lua.get_globals())} globals, using {lua.memory_kb():.0f} KB")
print(lua.info())
```

---

### 10.6 A project-wide script check

```python
console.clear()
broken = [r for r in lua.compile_all() if not r['ok']]

for r in broken:
    console.error(f"{r['path']}: {r['error']}")

print('Lua scripts OK' if not broken else f'{len(broken)} broken script(s)')
```

---

## 11. `project` module — Project, configuration, plugins and mods

The `project` module reads and writes the files that describe the project itself: the `Config/*.json`
files, the plugin and mod registries, the build settings and the project layout. It also builds the
game, the way the **Build Game** panel does.

---

### 11.1 Layout

| Function | Returns | Description |
|----------|---------|-------------|
| `project.name()` | `str` | Folder name of the open project |
| `project.path()` | `str` | Absolute project path |
| `project.content_path()` | `str` | Absolute `Content` path |
| `project.config_path()` | `str` | Absolute `Config` path |
| `project.engine_path()` | `str` | Engine installation folder |
| `project.saved_path()` | `str` | `Saved` folder (logs, screenshots) |
| `project.engine_version()` | `str` | Engine version string |
| `project.scripting_mode()` | `str` | `'code'` or `'visual'` |
| `project.get_levels()` | `list[str]` | Every `.icemap` in the project |
| `project.get_locales()` | `list[str]` | Language codes in `Config/Languages` |
| `project.info()` | `dict` | All of the above plus the current level, its dirty flag and the project's start level (`start_level`) |

```python
info = project.info()
print(f"{info['name']} — {info['level_count']} levels, engine {info['engine_version']}")
```

---

### 11.2 Configuration files

`Config/<name>.json` files are read and written as ordinary Python data.

| Function | Returns | Description |
|----------|---------|-------------|
| `project.list_configs()` | `list[str]` | Names of every `Config/*.json` |
| `project.get_config(name)` | `dict`/`list`/`None` | Read one (without the `.json`) |
| `project.set_config(name, data)` | `bool` | **Replace** it with a dict |
| `project.merge_config(name, data)` | `bool` | **Deep-merge** a dict into it, keeping untouched keys |
| `project.has_config(name)` | `bool` | Does it exist? |
| `project.backup_config(name, suffix='.bak')` | `bool` | Copy it next to itself |
| `project.get_editor_config()` | `dict` | Raw `Config/Editor.json` |
| `project.get_collision_groups()` | `dict` | Raw `Config/CollisionGroups.json` |

```python
project.backup_config('Engine')
project.merge_config('Engine', {'Physics': {'GravityY': -20.0}})
print(project.get_config('Engine')['Physics']['GravityY'])
```

> ⚠️ The editor keeps `Config/Editor.json` in memory and writes it out every 5 seconds and when it
> closes ([Editor → Panel persistence](Editor-EN-DOC.md#23-panel-persistence)), so a change that
> `set_config` or `merge_config` makes to that file while the editor runs is overwritten within
> seconds. Change the build settings with `set_build_settings()` ([11.4](#114-build-settings-and-game-builds)),
> the panels and the rest of the editor state through their own functions, and the file itself while
> the editor is closed.

---

### 11.3 Plugins and mods

| Function | Returns | Description |
|----------|---------|-------------|
| `project.get_plugins()` | `list[dict]` | `name`, `description`, `author`, `version`, `folder`, `icon`, `dependencies`, `enabled`, `loaded`, `static`, `editor_only`, `api_version` |
| `project.set_plugin_enabled(name, enabled)` | `bool` | Enable/disable and persist to `Config/Plugins.json`; the plugin is loaded or unloaded on the next editor frame |
| `project.get_plugin_settings(name)` | `dict`/`None` | Applied values of the settings a plugin adds to **Edit → Preferences → Plugins**, completed with defaults |
| `project.set_plugin_settings(name, values, save=False)` | `bool` | Change some of them and apply them at once; `save=True` also writes them to `Config/Engine.json` |
| `project.get_mods()` | `list[dict]` | `name`, …, `entry_script`, `load_order` |
| `project.set_mod_enabled(name, enabled)` | `bool` | Enable/disable and persist to `Config/Mods.json` |
| `project.reload_plugin_config()` | — | Rescan `Plugins/` and `Mods/`, re-read both registries from disk and reload what is enabled, on the next editor frame |

```python
for p in project.get_plugins():
    state = 'on ' if p['enabled'] else 'off'
    print(f"[{state}] {p['name']} {p['version']} — {p['description']}")
```

> `set_plugin_enabled` writes the config at once, but the plugin itself is loaded or unloaded on the
> **next editor frame**, never underneath the script that asked for it: `get_plugins()` reports the new
> `enabled` immediately and the new `loaded` one frame later. Plugins that depend on it follow — they are
> unloaded before it goes and loaded again once it is back. `reload_plugin_config()` is deferred the same
> way: on the next frame every plugin and mod is unloaded, both folders are rescanned and the enabled
> plugins are loaded again — the enabled mods too if the game is running and does not start mods itself
> ([Plugins & Mods → 4.4](Plugins-And-Mods-EN-DOC.md#mods-started-by-the-game)).

**Plugin settings.** A plugin can add its own section to **Edit → Preferences → Plugins**
([Plugins & Mods → Engine settings](Plugins-And-Mods-EN-DOC.md#3143-engine-settings)); these two
functions read and change the same values.

```python
settings = project.get_plugin_settings('MyPlugin')
if settings is not None:
    print(settings['quality'])

project.set_plugin_settings('MyPlugin', {'quality': 2})              # for this session
project.set_plugin_settings('MyPlugin', {'quality': 2}, save=True)   # and in Config/Engine.json
```

> `set_plugin_settings` works like the tab's **Apply** button — with `save=True` like **Save** as
> well: each value is converted to the type the plugin declares, keys you leave out keep their
> values, and the plugin is told about the change. It returns `False` while the plugin is not loaded
> or registers no settings. `get_plugin_settings` returns what `Config/Engine.json` stores for a
> plugin that is not loaded, and `None` when nothing is stored.

---

### 11.4 Build settings and game builds

Python runs the very build that the **Build** button of the **Build Game** panel runs: the same
settings, the same steps ([Profiling & Building → What happens when you click Build](Profiling-And-Building-EN-DOC.md#11-what-happens-when-you-click-build))
and the same output folder. One game build runs at a time.

| Function | Returns | Description |
|----------|---------|-------------|
| `project.get_build_settings()` | `dict` | Every setting of the panel, under the key names of `BuildSettings` in `Config/Editor.json` |
| `project.set_build_settings(settings)` | `bool` | Change some of them, as if typed into the panel, and save them |
| `project.build_game(timeout=0.0)` | `dict` | Build the game and wait for the end; returns `build_status()` |
| `project.start_build()` | `bool` | Start the build in the background, as the **Build** button does |
| `project.build_status()` | `dict` | State of the running or the last build |
| `project.wait_build(timeout=0.0)` | `dict` | Block until the running build ends or `timeout` seconds pass (`0`: no limit); returns `build_status()` |
| `project.cancel_build()` | `bool` | Stop the running build, as the **Stop** button does |
| `project.open_build_panel()` | `bool` | Open the **Build Game** panel |

#### Settings

`get_build_settings()` returns the values the panel holds right now. Every field of the panel has its
own key — print the dict to see them all. The ones used most:

| Key | Panel field and values |
|-----|------------------------|
| `BuildName`, `BuildVersion`, `BuildVersionCode`, `BuildPublisher` | **Game Name**, **Version Name**, **Version Code**, **Publisher** |
| `BuildPath` | **Output Path**; the build's own folder is created inside it |
| `BuildIconPath`, `BuildIconBackground`, `BuildIconMobileScale`, `BuildIconMonochromePath` | The **Icon** section: **Icon Path**, **Background Color** as `"#RRGGBB"`, **Mobile Icon Scale** (`0` Standard, `1` Fill Mask, `2` With Margins), **Monochrome Icon** ([Profiling & Building → Game icon](Profiling-And-Building-EN-DOC.md#77-game-icon)) |
| `BuildPlatform` | **Target Platform**: `0` Windows, `1` Linux, `2` Android, `3` Web, `4` macOS, `5` iOS, `6` Xbox |
| `BuildConfig` | **Configuration**: `0` Debug, `1` Release |
| `BuildArch` | **Architecture** on Windows and Linux: `0` x64, `1` x86, `2` arm64 |
| `BuildBackend` | **Graphics API** on Windows and Linux: `0` OpenGL 4.6, `1` OpenGL 3.3, `2` Vulkan, `3` Direct3D 12 |
| `IncludePlugins`, `IncludeMods` | **Include Plugins**, **Include Mods** |
| `CookAssets`, `PackContent`, `GenerateManifest`, `CreateInstaller` | **Cook Assets**, **Pack Content**, **Generate Manifest**, **Create Installer** |
| `PlayerDataInUserFolder` | **Keep Player Data in the User Folder** (Windows and Linux) |
| `SplashScreen`, `SplashImagePath`, `SplashFit`, `SplashBackground`, `SplashProgressBar` | The **Splash Screen** section: on or off, **Splash Image**, **Fit** (`0` Smart, `1` Fill, `2` Fit), **Background Color** as `"#RRGGBB"`, **Loading Bar** ([Profiling & Building → Splash screen](Profiling-And-Building-EN-DOC.md#76-splash-screen)) |
| `ProtectContent` | **Protect Content** (Windows, Linux and macOS; needs `PackContent`). Setting it to `True` creates the content key `Config/ContentKey.json` when the project has none, as ticking the checkbox does; if the key cannot be created, nothing changes and the function returns `False`. The key itself is never a build setting ([Profiling & Building → Protect Content](Profiling-And-Building-EN-DOC.md#protect-content)) |
| `WindowsPackageFormat`, `LinuxPackageFormat` | The installer format: `0`, `1` or `2`, in the order of the panel's list |

`set_build_settings(settings)` changes only the keys you pass. A value must have the type the key
already has (`bool`, `int` or `str`) and must be one the panel can hold: an unknown key, a wrong type,
a choice out of range or a text too long for its field changes nothing — the function returns `False`
and the console says why. `BuildPath`, `BuildIconPath`, `BuildIconMonochromePath`, `SplashImagePath` and the iOS file
paths are kept with `/` separators, as the panel saves them; a `BuildIconBackground` or `SplashBackground` that is not
a `#RRGGBB` color is refused. While a build runs, the settings cannot change.

The Android keystore passwords are never saved: `AndroidKeystorePassword` and `AndroidKeyPassword` set
them for this editor session only, like the panel's password fields, and `get_build_settings()` does
not return them.

```python
b = project.get_build_settings()
print(b['BuildName'], b['BuildVersion'], b['BuildPlatform'])
project.set_build_settings({'BuildPath': 'D:/Builds', 'BuildConfig': 1, 'CreateInstaller': False})
```

#### Building

`build_game()` starts the build and returns only when it has ended — the call for unattended runs and
CI. While it waits, the editor does not draw its window; the script output still goes to the console
with the `[build]` prefix. `start_build()` returns at once and leaves the editor working while the
build runs; follow it with `build_status()` from a timer, the way `packages.start()` is followed
([13.4](#134-long-installs-without-freezing-the-editor)). `wait_build()` waits for a build that is
already running.

A build always runs to its end, whether the **Build Game** panel is open or not, and the panel shows
it — progress bar and **Stop** button included — when you open it. `start_build()` returns `False`,
and `build_game()` a dict with `ok` set to `False`, when another game build, DLC packaging or the
Android keystore generation is running, or when the build stops before its script starts (an empty
**Game Name** or **Output Path**, a missing start level): `status` says why.

| Key of the status dict | Meaning |
|------------------------|---------|
| `running` | The build is still going |
| `ok` | The last build ended with success |
| `cancelled` | The last build was stopped |
| `status` | The status line of the panel: `Success! …`, `Error: …`, or why the build did not start |
| `platform`, `config` | `'Windows'` … `'Xbox'`; `'Debug'` or `'Release'` |
| `output_dir` | The build's own folder, `<BuildPath>/<Name>-<version>-<Config>-<Platform>-<arch>` |
| `game_file` | The built game in that folder after a successful build (`<Name>.exe`, the `.app` bundle, …); `''` when the folder holds none — after a failure, or when an installer took its place |
| `packages` | The installers and packages the build made (`.exe` and `.msi`, `.deb` and `.AppImage`, `.dmg` and `.pkg`, `.msixvc` and `.xvc`) |
| `seconds` | How long the build has run so far, or took |

```python
result = project.build_game()
print(result['status'])
if not result['ok']:
    raise SystemExit('the game build failed')
print('game:', result['game_file'])
```

```python
if project.start_build():
    def watch():
        state = project.build_status()
        if state['running']:
            editor.set_timer(2.0, watch)
        else:
            print('built' if state['ok'] else 'failed', f"in {state['seconds']:.0f} s:", state['status'])
    editor.set_timer(2.0, watch)
```

> With a `timeout`, `build_game()` and `wait_build()` return when it passes, and the build goes on in
> the background (`running` is still `True`). The script time limit of `editor.set_script_timeout()`
> ([5.28](#528-python-runtime-control)) stops the waiting the same way, and the script ends with its
> timeout error. With `--quit-after-python` the editor closes as soon as the scripts return, and closing
> the editor stops a build that is still running, as **Stop** does, so wait for the build there without
> a timeout ([18.3](#183-examples)). The build prints many lines, and the
> console keeps only the newest ones up to its buffer limit ([9.4](#94-managing-the-buffer-and-the-panel)):
> raise it with `console.set_buffer_limit()` before the build and write the log out with
> `console.save()` after it.

---

## 12. `assets` module — Creating, inspecting and validating assets

Where `browser` deals in files, `assets` deals in **engine assets**: it knows the type table, can create
a valid empty asset of any type, can follow references between assets, and can tell you what is broken.

---

### 12.1 Types

| Function | Returns | Description |
|----------|---------|-------------|
| `assets.types()` | `list[str]` | Every type name this module understands |
| `assets.type_table()` | `list[dict]` | `type`, `extension`, `description`, `creatable` |
| `assets.extension_for(type)` | `str` | `'sprite'` → `'.ice_sprite'` |
| `assets.type_of(path)` | `str` | `'Content/x.ice_sprite'` → `'sprite'` |

```python
for row in assets.type_table():
    mark = '+' if row['creatable'] else ' '
    print(f"{mark} {row['type']:<18} {row['extension']:<18} {row['description']}")
```

Creatable types: `class`, `sprite`, `flipbook`, `animation`, `skeleton`, `tileset`, `tilemap`,
`material`, `material_instance`, `material_function`, `material_params`, `decal`, `fx`, `widget`,
`view`, `cinema`, `ai`, `localization`, `lua`, `note`.
Read-only types (produced by the editor): `level`, `texture`, `font`, `sound`, `video`.

---

### 12.2 Creating assets

#### `assets.create(type, path, overwrite=False)` → `bool`

Creates a new, **valid, empty** asset. The extension is appended automatically when missing, parent
folders are created, and the file is written with exactly the same default content the content browser's
*Create* menu produces — so the asset opens correctly in its editor panel.

```python
assets.create('class',    'Content/Enemies/CL_Goblin')
assets.create('sprite',   'Content/Enemies/SP_Goblin')
assets.create('material', 'Content/Materials/M_Water')

# Generate a folder of variants
for i in range(1, 6):
    assets.create('sprite', f'Content/Tiles/SP_Tile_{i:02d}', overwrite=True)
```

---

### 12.3 Browsing and statistics

| Function | Returns | Description |
|----------|---------|-------------|
| `assets.list(type='', directory='Content', recursive=True)` | `list[str]` | Project-relative asset paths; empty type = every asset |
| `assets.count(type)` | `int` | How many of one type |
| `assets.stats()` | `dict` | Counts per type plus `total` |
| `assets.exists(path)` | `bool` | Does the file exist? |
| `assets.info(path)` | `dict` | `path`, `name`, `stem`, `extension`, `type`, `exists`, `is_directory`, `size`, `modified_unix` |
| `assets.read(path)` | `dict`/`list`/`None` | Parse a JSON-backed asset |
| `assets.write(path, data)` | `bool` | Overwrite a JSON-backed asset (4-space indent) |
| `assets.open(path)` | `bool` | Open it in its editor panel |
| `assets.refresh()` | — | Reload every cached asset |

```python
print(assets.stats())
for path in assets.list('class'):
    print(path, assets.info(path)['size'], 'bytes')
```

---

### 12.4 The dependency graph

#### `assets.dependencies(path)` → `list[str]`

Every asset path referenced by this file — textures, materials, sprites, classes, scripts. Works for
JSON assets and for `.lua` files.

#### `assets.find_references(path, directory='Content')` → `list[str]`

The inverse: every file under `directory` that references the given asset. Use it before renaming or
deleting anything.

```python
sprite = 'Content/Enemies/SP_Goblin.ice_sprite'
users = assets.find_references(sprite)
if users:
    print(f'{sprite} is used by:')
    for u in users:
        print('  ', u)
else:
    print('Nothing references it — safe to delete')
```

---

### 12.5 Health checks

| Function | Returns | Description |
|----------|---------|-------------|
| `assets.validate(path)` | `dict` | `ok`, `errors`, `type`, `path` — parseable, known type, references resolve |
| `assets.find_missing(directory='Content')` | `list[dict]` | Every broken reference — `file`, `reference` |
| `assets.find_unused(directory='Content')` | `list[str]` | Assets nothing references (levels and classes are never reported) |
| `assets.find_duplicate_names(directory='Content')` | `list[dict]` | File names that appear more than once — `name`, `paths` |

```python
missing = assets.find_missing()
for m in missing:
    console.error(f"{m['file']} -> {m['reference']}")
print('Content is clean' if not missing else f'{len(missing)} broken reference(s)')

for dup in assets.find_duplicate_names():
    print(dup['name'], '->', dup['paths'])
```

> `find_unused` is a hint, not a verdict: an asset spawned by name from Lua at runtime looks unused to a
> static scan. Always check `find_references` before deleting.

---

### 12.6 A full content audit

```python
console.clear()

missing = assets.find_missing()
dups = assets.find_duplicate_names()
broken_lua = [r for r in lua.compile_all() if not r['ok']]
level = scene.validate()

print(f'assets       : {assets.stats()["total"]}')
print(f'broken refs  : {len(missing)}')
print(f'duplicates   : {len(dups)}')
print(f'broken Lua   : {len(broken_lua)}')
print(f'level issues : {len(level["problems"])}')

console.save('Saved/content_audit.log')
```

---

## 13. `packages` module — Installing Python libraries (pip)

The editor ships a complete CPython 3.12 — standard library, native extension modules (`socket`, `ssl`,
`ctypes`, `sqlite3`, `zlib`, `lzma`, …) and its own `python` executable. The `packages` module uses them
to run **pip**, so any library from PyPI can be installed straight into the editor's interpreter and
imported by your tool scripts.

```python
packages.install('requests')

import requests
print(requests.get('https://example.com').status_code)
```

That is the whole workflow. pip itself is bootstrapped automatically the first time you install
something (from the wheel bundled with Python, so it works offline).

---

### 13.1 Availability

| Function | Returns | Description |
|----------|---------|-------------|
| `packages.is_available()` | `bool` | Can pip run in this build? |
| `packages.unavailable_reason()` | `str` | Why not — empty string when everything is fine |
| `packages.python_executable()` | `str` | The interpreter used to run pip |
| `packages.site_packages()` | `str` | `site-packages` of the embedded interpreter |
| `packages.pip_installed()` | `bool` | Is pip already bootstrapped? |
| `packages.info()` | `dict` | Everything above plus `target`, `busy`, `python_version` |

```python
if not packages.is_available():
    print(packages.unavailable_reason())
else:
    print(packages.info())
```

> `is_available()` is `False` only when the build has no shipped interpreter or no `ssl`/`socket`
> support. A normal editor build has both.

---

### 13.2 Installing and removing

#### `packages.install(packages, upgrade=False, target='', index_url='', extra_args=[], timeout=600.0)` → `dict`

Installs one package or a list of them and **blocks** until pip finishes. Accepts a plain string or a
list. Returns a result dict: `ok`, `finished`, `exit_code`, `command`, `output`, `duration_sec`.

```python
packages.install('numpy')
packages.install(['pillow', 'requests'])
packages.install('numpy', upgrade=True)
packages.install('numpy', index_url='https://my-mirror/simple')
packages.install('numpy', extra_args=['--no-deps'])

r = packages.install('scipy', timeout=900)
if not r['ok']:
    print(r['output'])
```

`target` installs into a specific folder with `pip install --target` instead of the editor
site-packages; the folder is added to `sys.path` automatically:

```python
packages.install('rich', target='Tools/PythonScripts/Lib')
```

#### `packages.install_requirements(path, target='', timeout=900.0)` → `dict`

Installs everything listed in a `requirements.txt`.

```python
packages.install_requirements('Tools/PythonScripts/requirements.txt')
```

#### `packages.uninstall(packages, timeout=300.0)` → `dict`

Removes packages from the editor site-packages. (pip cannot uninstall from a `--target` folder — delete
that folder yourself.)

```python
packages.uninstall('requests')
packages.uninstall(['six', 'idna'])
```

---

### 13.3 Where packages go

| Function | Returns | Description |
|----------|---------|-------------|
| `packages.get_target()` | `str` | Folder new packages are installed into by default |
| `packages.set_target(path='')` | `bool` | Override it; empty string restores the default |

The default is the embedded interpreter's `Lib/site-packages`. If that folder is **not writable** — an
engine installed under `Program Files`, for example — the default becomes
`<project>/Tools/PythonScripts/Lib`, which is already on `sys.path`. Setting a target also puts it on
`sys.path` immediately.

```python
packages.set_target('Tools/PythonScripts/Lib')   # keep the engine install pristine
print(packages.get_target())
packages.set_target('')                          # back to the default
```

---

### 13.4 Long installs without freezing the editor

`install()` blocks, which is fine for small packages. For something large, start it in the background
and poll:

| Function | Returns | Description |
|----------|---------|-------------|
| `packages.start(args)` | `bool` | Start a pip command in the background |
| `packages.is_busy()` | `bool` | Is it still running? |
| `packages.poll()` | `dict` | `busy` plus the output collected so far |
| `packages.wait(timeout=600.0)` | `dict` | Block until it finishes and return the result |
| `packages.last_result()` | `dict` | Result of the most recent operation |
| `packages.reset()` | `bool` | Forget the last result and buffered output |

```python
packages.start(['install', 'numpy'])

def watch():
    state = packages.poll()
    if state['busy']:
        editor.set_timer(1.0, watch)
    else:
        print('done:', state['ok'])
        packages.refresh()

editor.set_timer(1.0, watch)
```

Only one package operation runs at a time; `start()` returns `False` while another is in flight.

---

### 13.5 Querying what is installed

| Function | Returns | Description |
|----------|---------|-------------|
| `packages.list()` | `list[dict]` | Installed distributions — `name`, `version`, `location` |
| `packages.is_installed(name)` | `bool` | Is this distribution installed? |
| `packages.version(name)` | `str` | Its version, or an empty string |
| `packages.freeze()` | `list[str]` | `name==version` lines, like `pip freeze` |

```python
for dist in packages.list():
    print(f"{dist['name']:<24} {dist['version']}")

if not packages.is_installed('numpy'):
    packages.install('numpy')
```

---

### 13.6 Importing what you just installed

| Function | Returns | Description |
|----------|---------|-------------|
| `packages.refresh()` | `bool` | Re-scan the install folder so new packages become importable |
| `packages.import_module(name)` | `dict` | Try to import and report `ok` / `error` instead of raising |

`install()` already refreshes the import system, so a plain `import` works right after it. Use
`refresh()` when something was installed outside the editor.

```python
r = packages.import_module('numpy')
if r['ok']:
    import numpy
    print(numpy.__version__)
else:
    print('not importable:', r['error'])
```

---

### 13.7 Raw pip access

| Function | Returns | Description |
|----------|---------|-------------|
| `packages.ensure_pip(timeout=180.0)` | `dict` | Bootstrap pip explicitly (offline, from the bundled wheel) |
| `packages.pip_version(timeout=60.0)` | `dict` | Run `pip --version` |
| `packages.run_pip(args, timeout=600.0)` | `dict` | Run pip with arbitrary arguments |

```python
print(packages.run_pip(['list', '--outdated'])['output'])
print(packages.run_pip(['show', 'requests'])['output'])
print(packages.run_pip(['download', 'requests', '-d', 'Saved/wheels'])['output'])
```

---

### 13.8 Things worth knowing

- **Installing a package runs its code.** pip executes build hooks and the package itself once you
  import it. Install only what you trust — the same rule as running any Python script in the editor.
- **Packages live with the engine, not the game.** They are editor tooling: they are not cooked into a
  build and the game runtime has no Python. Use Lua for anything the game itself needs.
- **Binary wheels must match CPython 3.12 on your platform.** pip picks the right wheel automatically;
  a package with no matching wheel falls back to building from source, which needs a compiler.
- **A blocking `install()` freezes the editor** for as long as pip runs. Use `start()` + `poll()` for
  anything big.
- **Reinstalling the engine replaces `Lib/site-packages`.** Keep a `requirements.txt` in the project
  and re-run `packages.install_requirements(...)`, or use `set_target('Tools/PythonScripts/Lib')` so the
  packages live inside the project instead.

```python
# Project-local packages that survive an engine reinstall
packages.set_target('Tools/PythonScripts/Lib')
packages.install_requirements('Tools/PythonScripts/requirements.txt')
```

---

## 14. `inputsim` module — Simulated input for the running game

The `inputsim` module presses keys, types text, moves and clicks the mouse, plugs in gamepads, touches the screen and
presses actions in the game running in Play — the player's input for automated tests. It is the Python side of the Lua
`InputSim` table ([Lua API → Input simulation](LuaAPI-EN-DOC.md#input-simulation--automated-tests-inputsim)), and the
input takes the same path as the player's: keys, actions and their bindings, `DetectInputBinding`, widgets, virtual
controls, the gamepad cursor and `OnGamepadConnected` see it exactly like real devices. With `editor.play()`, the
[timers](#520-timers) and the [`lua`](#10-lua-module--bridge-into-the-game-lua-vm) module it turns the editor into a
harness that walks through menus and controls and checks the result.

```python
editor.play()

def press_start():
    inputsim.key('enter')                      # the title screen reacts to Enter
    editor.set_timer(1.0, check_level)

def check_level():
    print('level:', lua.value('GetCurrentLevel()'))
    inputsim.key('right', 1.5)                 # walk right for a second and a half
    editor.set_timer(2.0, editor.stop)

editor.set_timer(1.0, press_start)
```

---

### 14.1 Availability and timing

Simulated input is accepted only **during Play**: `inputsim.is_available()` tells whether it is. Outside Play every
function returns `False` (`connect_gamepad` returns `-1`) and writes a warning to the log.

A call returns at once and its input reaches the game **at the start of the next frame**, like an event of a real
device. `key('space')` presses the key for one frame and releases it on the next; `seconds` holds it for that long,
counted in real time from the frame the press reached the game, so slow motion and a pause do not stretch it. Calls for
the same key, mouse, gamepad button, stick, trigger or finger run one after another — two `key('a')` calls in a row are
a double press — while different keys run side by side. `key_down` / `key_up` and the other `…_down` / `…_up` functions
cancel the automatic release still waiting from a timed call of the same key. Python runs between the frames, so to see
what the input did, wait with `editor.set_timer(...)` or `editor.defer(...)`; `inputsim.is_busy()` is `True` while
holds, glides, drags or swipes are still in progress.

#### `inputsim.is_available()` → `bool`

`True` while the game runs (Play mode).

#### `inputsim.is_busy()` → `bool`

`True` while simulated input is still waiting for its frame.

#### `inputsim.reset()` → `bool`

Cancels everything still waiting, releases every simulated key, mouse button and finger on the next frame and unplugs
the simulated gamepads and touch screen. Stopping Play drops all simulated input at once.

---

### 14.2 Keyboard and text

Keys are named as in the Lua API (`'space'`, `'a'`, `'enter'`, `'escape'`, `'left'`, `'shift'`, `'f1'`, `'numpad0'` …).

#### `inputsim.key_down(key)` → `bool` / `inputsim.key_up(key)` → `bool`

Presses a key and holds it / releases it.

#### `inputsim.key(key, seconds=0.0)` → `bool`

Presses a key and releases it after `seconds` (`0` = one frame).

#### `inputsim.text(text)` → `bool`

Types text into the focused input field of a widget, or into the script text input of the game, the way a screen
keyboard or an input method does. Enter, Backspace and the arrows come from `key()`.

```python
inputsim.key_down('shift')
inputsim.key('right', 1.0)       # run right with Shift held
editor.set_timer(1.2, lambda: inputsim.key_up('shift'))

inputsim.text('Terra')           # the name field of a new save
inputsim.key('enter')
```

---

### 14.3 Mouse

Positions are **screen pixels** — the space of the Lua `GetMousePosition`: origin at the bottom-left corner of the
game viewport, Y up. After the first simulated move the game reads the simulated pointer instead of the real mouse
until `reset()` or the end of Play; buttons and the wheel add to the real ones. Mouse calls run in the order they were
made, and a click right after a move lands at the new place in the same frame.

Like the real mouse, the simulated one reaches the game only **while the game holds the pointer**: after
`editor.play()` it does; after `Shift+F1` or `editor.set_editor_cursor(True)` the editor holds it, and
`editor.set_editor_cursor(False)` gives it back. Keys, text, touches and gamepads reach the game either way.

#### `inputsim.mouse_move(x, y, seconds=0.0)` → `bool`

Moves the pointer, gliding over `seconds`.

#### `inputsim.mouse_down(button=1)` → `bool` / `inputsim.mouse_up(button=1)` → `bool`

`1` left, `2` middle, `3` right, `4`, `5`.

#### `inputsim.click(x=None, y=None, button=1, seconds=0.0)` → `bool`

Clicks at `(x, y)`, or where the pointer is when both are `None`, holding the button for `seconds`.

#### `inputsim.drag(from_x, from_y, to_x, to_y, seconds=0.2, button=1)` → `bool`

Presses at the start, glides to the end over `seconds` and releases.

#### `inputsim.scroll(y, x=0.0)` → `bool`

Turns the wheel: `y > 0` away from the player, `x > 0` to the right.

```python
view = lua.value('GetViewportSize()')             # the game's screen space: {'width': ..., 'height': ...}
inputsim.click(view['width'] * 0.5, view['height'] * 0.4)   # the button in the middle of the menu
inputsim.drag(100, 100, 400, 100, seconds=0.5)    # drag an inventory item
```

---

### 14.4 Gamepads

#### `inputsim.connect_gamepad(type='xboxone')` → `int`

Plugs a simulated gamepad into the lowest free slot `0`-`3` and returns the slot, or `-1` when four gamepads are
connected already. `type` is `'xboxone'`, `'xbox360'`, `'ps3'`, `'ps4'`, `'ps5'`, `'switch_pro'` or `'standard'` — the
values of the Lua `GetGamepadType`: the game gets `OnGamepadConnected`, and button labels and glyphs follow the type.
A simulated gamepad has no rumble, light bar, touchpad or motion sensors. While one is connected, gamepads keep
working when the editor window loses the focus. When the system cannot create a virtual gamepad, it returns `-1` too
and the log says why.

#### `inputsim.disconnect_gamepad(index=-1)` → `bool`

Unplugs it; the game gets `OnGamepadDisconnected`.

#### `inputsim.gamepad_button_down(button, index=-1)` → `bool` / `inputsim.gamepad_button_up(button, index=-1)` → `bool`

Buttons are named as in the Lua `IsGamepadButtonPressed`: `'a'`, `'b'`, `'x'`, `'y'`, `'cross'`, `'circle'`, `'start'`,
`'back'`, `'lb'`, `'rb'`, `'dpadup'` …

#### `inputsim.gamepad_button(button, seconds=0.0, index=-1)` → `bool`

Presses a button and releases it after `seconds` (`0` = one frame).

#### `inputsim.gamepad_stick(stick, x, y, seconds=0.0, index=-1)` → `bool`

Pushes `'left'` or `'right'` stick to `(x, y)`, each `-1`..`1`, Y up. With `seconds = 0` it stays there; otherwise it
springs back to rest after that time. The dead zone applies as for a real stick.

#### `inputsim.gamepad_trigger(trigger, value, seconds=0.0, index=-1)` → `bool`

Pulls `'left'` or `'right'` trigger to `0`..`1`.

`index=-1` means the lowest slot that holds a simulated gamepad.

```python
pad = inputsim.connect_gamepad('ps5')
inputsim.gamepad_stick('left', 1.0, 0.0, seconds=2.0)
inputsim.gamepad_button('cross', 0.2, pad)
```

---

### 14.5 Touch

Fingers are numbered `0`-`15`; positions run from `0` to `1` over the game viewport, origin bottom-left, Y up — the
space of the Lua `GetTouchPosition`. The first simulated touch gives the game a touch screen (`IsTouchSupported()` is
`true`) until `disconnect_touch_screen()`, `reset()` or the end of Play.

#### `inputsim.connect_touch_screen()` → `bool` / `inputsim.disconnect_touch_screen()` → `bool`

Gives the game a touch screen before the first touch / lifts every simulated finger and takes it away.

#### `inputsim.touch_down(finger, x, y)` → `bool` / `inputsim.touch_up(finger)` → `bool`

Puts a finger down / lifts it.

#### `inputsim.touch_move(finger, x, y, seconds=0.0)` → `bool`

Moves a finger that is down, gliding over `seconds`.

#### `inputsim.tap(x, y, seconds=0.0)` → `bool`

Taps with the lowest finger that is not held down; two taps in a row are a double tap.

#### `inputsim.swipe(from_x, from_y, to_x, to_y, seconds=0.2)` → `bool`

Puts a finger down, slides it over `seconds` and lifts it.

```python
inputsim.tap(0.85, 0.15)                     # the jump button of the on-screen controls
inputsim.swipe(0.2, 0.5, 0.8, 0.5)           # swipe right
```

---

### 14.6 Actions

#### `inputsim.action(name, seconds=0.0)` → `bool`
#### `inputsim.action_down(name)` → `bool` / `inputsim.action_up(name)` → `bool`

Press the first source of the action's bindings that can be pressed — a key, else a mouse button, else a button of a
simulated gamepad (touch bindings are skipped) — so the binding is tested as well. An action without such a source
returns `False` and writes a warning. `action_up` releases what `action_down` pressed.

```python
inputsim.action('Jump')
inputsim.action('Attack', 0.5)               # a charged attack
```

---

### 14.7 What the editor does with simulated input

The editor itself ignores it: its hotkeys (`F2`, `F5`), the free camera and the panels read only the real devices,
and text typed with `inputsim.text()` reaches the game's input fields even while this script window has the keyboard
focus. The game input gate of the game — `SetGameInputEnabled(false)`, a cinema with *Block Gameplay Input*, the
ejected camera — blocks simulated input like real input.

---

## 15. `icebox.log` module — System logging

The `icebox.log` module writes messages directly to the engine log (output window), not the editor Python console.

#### `icebox.log.info(msg)`

Info message.

```python
icebox.log.info('Script started')
```

#### `icebox.log.warn(msg)`

Warning message.

```python
icebox.log.warn('Texture not found')
```

#### `icebox.log.error(msg)`

Error message.

```python
icebox.log.error('Critical error!')
```

#### `icebox.log.trace(msg)`

Trace message — the quietest level, for detail you only want while debugging.

```python
icebox.log.trace('entering import loop')
```

> ℹ️ Unlike `editor.log_info()`, which writes to the editor console (visible to the user), `icebox.log.info()` writes to the engine system log. Both are useful for different purposes.

---

## 16. Component types — Full reference

### Table of all components

| Type | Multi-instance | Description |
|-----|:-:|----------|
| `Transform` | ❌ | Position (x, y, z), scale (x, y), rotation (degrees). **Every entity has it.** |
| `SpriteRenderer` | ✅ | Sprite rendering. Texture path, color, flip, visibility. |
| `Camera` | ❌ | Scene camera. Orthographic width, offset, background color, primary flag. |
| `Rigidbody` | ❌ | Physics body (Box2D). Body type, gravity, damping, bullet, sleep. |
| `Collider` | ❌ | Physics colliders. Array of Box, Sphere, and Capsule colliders with size, density, friction. |
| `Flipbook` | ✅ | Frame animation. Flipbook path, speed, color, playback. |
| `Audio` | ✅ | Sound sources. Sound path, volume, pitch, loop, spatial sound. |
| `Animator` | ❌ | State Machine animation. Animation path, current state, frame. |
| `Skeleton` | ❌ | Skeletal (2D bone) animation. Skeleton path, current animation/skin, playback, color, ragdoll, dynamics (hair, cloth, dynamic bones). |
| `Tilemap` | ✅ | Tilemaps. Tilemap path, visibility, flip. |
| `FX` | ✅ | Particle systems. FX path, playback, loop, speed. |
| `Widget` | ✅ | UI widgets. Widget path, visibility, screen space, scale, order, interactable, player index. |
| `PointLight` | ✅ | Point light. Color, intensity, radius, falloff, shadows. |
| `SpotLight` | ✅ | Spotlight. Color, direction, cone angles, shadows. |
| `PointMarker` | ✅ | Point marker (editor). Color, shape, size. |
| `Decal` | ✅ | Placed decals. Decal asset path, tint, size override, texture variant, sort order, flip. |
| `Script` | ❌ | Lua script. File name and class path. |
| `AI` | ❌ | AI behaviour. AI asset path, move speed, movement mode, detection/attack radius, perception settings, patrol route. |
| `Joint` | ✅ | Physics joints. Type, anchors, springs, motors, limits, break forces. |
| `Destructible` | ❌ | Destruction. Health, fragment count/pattern, explosion force, fragment physics, debris cap. |
| `ClassComponent` | ✅ | Nested class component instances. Each instance has a `class_path` and local transform. |
| `Stencil` | ❌ | Stencil masking. `enabled`, `mode`, `stencil_id`, `compare_func`. |
| `GameplayTag` | ❌ | Gameplay tag set. `{'tags': ['Enemy.Boss', ...]}` — read/replace the whole set. |
| `Interface` | ❌ | Implemented interface names. `{'interfaces': ['IDamageable', ...]}`. |
| `Replication` | ❌ | Network replication: ownership, what to sync, script mode, relevancy. Cannot be removed. |
| `Hierarchy` | ❌ | Parent/child links: `parent_uuid`, `children`, `local_position`, `local_scale`, `local_rotation`. **Read** via `get_component`; **edit** via `set_parent` / `clear_parent` (see 5.6). |
| `Plugin.Type` | ✅ | Component types of loaded native plugins: instance name, local transform and the declared `properties`. A type its plugin declares unique holds one instance. See [Plugin components](#plugin-components). |

### Enum reference

All enum-valued component fields, with their integer meanings.

**Rigidbody `body_type`**

| Value | Type | Description |
|:-----:|------|-------------|
| `0` | Static | Static body (does not move) |
| `1` | Dynamic | Dynamic body (responds to physics) |
| `2` | Kinematic | Kinematic body (moved by script, no forces) |

**Collider `one_way_dir`**

| Value | Direction |
|:-----:|-----------|
| `0` | None |
| `1` | Up |
| `2` | Down |
| `3` | Left |
| `4` | Right |

**Collider `collision_enabled`** — bit mask, `0..3`. `3` (both bits) is the default "fully enabled".

**Joint `joint_type`**

| Value | Type |
|:-----:|------|
| `0` | Revolute |
| `1` | Distance |
| `2` | Weld |
| `3` | Prismatic |
| `4` | Wheel |
| `5` | Motor |

**PointMarker `shape`**

| Value | Shape |
|:-----:|-------|
| `0` | Arrow |
| `1` | Line |
| `2` | Circle |
| `3` | Square |

**AI `movement_mode`**

| Value | Mode |
|:-----:|------|
| `0` | Auto |
| `1` | Transform |
| `2` | Physics |

**Replication `owner_mode`** — `0` Server, `1` Player.
**Replication `script_mode`** — `0` Auto, `1` AlwaysRun, `2` NeverRun.
**Replication `relevancy`** — `0` AreaOfInterest, `1` AlwaysRelevant.

**Stencil `mode`** — `0..2`. **Stencil `compare_func`** — `0..1`. **Stencil `stencil_id`** — `1..255`.

**Camera / Widget `player_index`** — `-1` all players, `0..3` a specific split-screen slot.

**Audio `group`** — `-1` From Asset (the sound asset decides), `0` Master, `1` Music, `2` SFX, `3` Voice, `4` Ambient, `5` UI. **Audio `volume` / `pitch`** — `-1` uses the sound asset value.

**Sprite / Flipbook / Skeleton `cast_shadow_mode`** — `0` Colliders, `1` Contour.

**Sprite / Flipbook `draw_mode`** — `0` Simple, `1` Sliced (9-slice by the border of the sprite asset), `2` Tiled.
**Sprite / Flipbook `tile_mode`** — `0` Continuous, `1` Adaptive (used only by `draw_mode` `2`). Out-of-range values of
both are clamped.
**Sprite / Flipbook `draw_size`** — `(width, height)` in pixels before scale; `0` on an axis uses the region size,
negative values are stored as `0`. Ignored by `draw_mode` `0`. The modes are described in the
[Lua API](LuaAPI-EN-DOC.md#draw-mode-9-slice-and-tiled).

**Sprite / Flipbook `ysort` / `ysort_bias`** — automatic Y sorting (`bool`) and the bias (`float`) added to the order it
computes, the same settings as `SetSpriteYSort` / `SetSpriteYSortBias` in the
[Lua API](LuaAPI-EN-DOC.md#draw-order-and-more). Both `get_component` / `set_component` (first instance) and
`get_instance` / `set_instance` read and write them.

**Skeleton `shadow_origin`** — `0` Bottom, `1` Center, `2` Top.
**Skeleton `shading_mode`** — `0` Lit, `1` Unlit.
**Skeleton `blend_mode`** — `0` Masked, `1` Additive, `2` Translucent, `3` Opaque.

**Transform `enabled` / `visible` / `render_in_game`** — booleans, not enums: `enabled` disables the whole entity, `visible` hides it in the editor viewport, `render_in_game` hides it in play mode and the shipped game.

### Full instance fields

When using `get_instance` / `set_instance` for multi-instance components, **additional fields** are available that are not returned by `get_component`:

| Field | Component types | Description |
|------|:---:|-------------|
| `name` | All multi-instance | Instance name (`str`) |
| `position` | All multi-instance | Local position `(x, y, z)` relative to entity |
| `scale` | SpriteRenderer, Flipbook, FX, Tilemap, ClassComponent, plugin types | Local scale `(x, y)` |
| `rotation` | SpriteRenderer, Flipbook, FX, Tilemap, ClassComponent, plugin types | Local rotation in degrees |
| `render_in_game` | SpriteRenderer, Flipbook, FX, Widget, PointMarker | Render in game mode |
| `attach_to_collider` | SpriteRenderer, Flipbook | Name of the collider the instance follows (`''` = none) |
| `attach_to_socket` | SpriteRenderer, Flipbook | Name of the socket (attach point) the instance follows (`''` = none). The engine keeps the instance glued to it every frame, correct under entity rotation, entity scale and Flip X. |
| `attach_socket_source` | SpriteRenderer, Flipbook | Which component provides the socket: `0` Auto, `1` Sprite, `2` Flipbook, `3` Skeleton |
| `attach_socket_source_index` | SpriteRenderer, Flipbook | Instance index of the source component, `-1` = search all instances |
| `attach_socket_inherit_flip_x` | SpriteRenderer, Flipbook | Copy Flip X from the socket owner so the attached art mirrors with it |
| `attach_socket_offset` | SpriteRenderer, Flipbook | Extra offset `(x, y)` layered on top of the socket, in socket space |
| `attach_socket_offset_rotation` | SpriteRenderer, Flipbook | Extra rotation in degrees layered on top of the socket angle |
| `cast_shadow` | SpriteRenderer, Flipbook, FX | Instance casts a shadow |
| `cast_shadow_mode` | SpriteRenderer, Flipbook | Shadow mode, `0..1` |
| `shadow_origin` | SpriteRenderer, Flipbook, FX | Shadow origin mode |
| `shadow_edge_fade` | SpriteRenderer, Flipbook, FX | Shadow edge fade |
| `shadow_z_order` | SpriteRenderer, Flipbook, FX | Shadow Z order |
| `dont_block_shadows` | SpriteRenderer, Flipbook, FX | Do not occlude other shadows |
| `vertex_effects` | SpriteRenderer, Flipbook | Nested dict of vertex-shader effects (see 5.13) |
| `current_frame` | Flipbook | Current animation frame |
| `flip_x` / `flip_y` | FX | Mirror horizontally / vertically |
| `player_index` | Widget | Owning player: `-1` = all, `0..3` = specific player (clamped) |
| `rolloff` | Audio | Spatial distance rolloff |
| `override_loop` / `override_spatial` | Audio | Use the instance's own `loop` / `spatial` instead of the sound asset's |
| `stop_on_destroy` | Audio | Stop the sound when the entity is destroyed; `False` lets a playing sound finish on its own |
| `thickness` | PointMarker | Line thickness |
| `arrow_head_size` | PointMarker | Arrow head size (Arrow shape) |
| `arrow_direction` | PointMarker | Arrow direction in degrees (Arrow shape) |
| `line_end_offset` | PointMarker | Line end offset `(x, y)` (Line shape) |
| `decal_path` | Decal | Path to the `.ice_decal` asset the instance renders |
| `size_override` | Decal | Size in pixels `(w, h)`; `(0, 0)` takes the size from the decal asset |
| `variant_index` | Decal | Texture variant index; `-1` picks one automatically |
| `use_sort_order_override` | Decal | Use the instance `sort_order` instead of the one from the decal asset |
| `sort_order` | Decal | Draw order among decals on the same Z; higher values draw on top |
| `cookie_texture` | PointLight, SpotLight | Light cookie (gobo) texture path |
| `cookie_intensity` | PointLight, SpotLight | Light cookie intensity |
| `cookie_rotation` | PointLight, SpotLight | Light cookie rotation in degrees |
| `overrides_json` | ClassComponent | Per-instance property overrides, raw JSON string |
| `target_part_name` | Joint | Name of the target skeleton/ragdoll part |
| `lower_limit` | Joint | Lower limit |
| `upper_limit` | Joint | Upper limit |
| `max_motor_force` | Joint | Max motor force |
| `break_force` | Joint | Break force |
| `break_torque` | Joint | Break torque |
| `reference_angle` | Joint | Reference angle |
| `local_axis_a` | Joint | Local axis `(x, y)` for Prismatic / Wheel |
| `linear_hertz` / `angular_hertz` | Joint | Motor joint spring frequencies |
| `linear_damping_ratio` / `angular_damping_ratio` | Joint | Motor joint damping ratios |
| `max_force` / `max_torque` | Joint | Motor joint force / torque caps |
| `correction_factor` | Joint | Motor joint correction factor |
| `linear_offset` | Joint | Motor joint linear offset `(x, y)` |
| `type` | Plugin types | The component type name (read-only) |
| `properties` | Plugin types | Values of the properties the plugin declares (see [Plugin components](#plugin-components)) |

> ⚠️ `PointLight` and `SpotLight` instances have **no** `visible` or `render_in_game` field — use `enabled` instead.

---

## 17. Supported asset types

| Type | Extension | Description |
|-----|-----------|----------|
| Class | `.ice_class` | Entity class template |
| Level | `.icemap` | Level/scene |
| Tileset | `.ice_ts` | Tileset |
| Tilemap | `.ice_tm` | Tilemap |
| Flipbook | `.ice_flipbook` | Frame animation |
| Animation | `.ice_animation` | Animation state machine |
| Skeleton | `.ice_skeleton` | Skeletal animation rig |
| Sprite | `.ice_sprite` | Sprite |
| Material | `.ice_material` | Material |
| MaterialInstance | `.ice_matinst` | Material instance |
| MaterialFunction | `.ice_matfunc` | Material function |
| MaterialCollection | `.ice_mpc` | Material parameter collection |
| Decal | `.ice_decal` | Decal (bullet holes, blood splatter, scorch marks) |
| Sound | `.ice_sound` | Sound asset (sidecar for audio files) |
| FX | `.ice_fx` | FX system |
| Widget | `.ice_widget` | UI widget |
| View | `.ice_view` | View |
| Cinema | `.ice_cinema` | Cinematic |
| AI | `.ice_ai` | AI asset |
| TextureSettings | `.ice_texture` | Texture settings (sidecar for images) |
| FontAsset | `.ice_font` | Font settings (sidecar for fonts) |
| Localization | `.ice_localization` | Localization table |
| VideoSettings | `.ice_video` | Video settings (sidecar for video): probed metadata plus `IsPostProcessed` / `IsLit` |
| Texture | `.png`, `.jpg`, `.jpeg` | Raster images |
| Audio | `.wav`, `.mp3`, `.ogg`, `.flac` | Audio files |
| Font | `.ttf`, `.otf` | Fonts |
| Video | `.mp4`, `.avi`, `.mkv`, `.mov`, `.webm` | Video files |
| Script | `.lua` | Lua script |
| Text | `.txt` | Text file |

> ℹ️ Sidecar `.ice_sound` / `.ice_texture` / `.ice_font` / `.ice_video` files store import settings next to their source media. `open_asset` on a sidecar opens the editor for its source file.

---

## 18. Command line & automation

The editor can run Python without anyone touching the UI. That is what makes the Python API usable from
a build server, a batch file, a git hook — or an assistant that needs to check something for you.

---

### 18.1 Flags

```
IceBoxEngine[.exe] [<project path>] [flags]
```

| Flag | Argument | Description |
|------|----------|-------------|
| `--python` (`-py`) | `<file.py>` | Run a Python script once the editor is ready. May be repeated |
| `--python-cmd` | `<code>` | Run inline Python source. May be repeated |
| `--python-arg` | `<value>` | Append a value to `sys.argv` for those scripts. May be repeated |
| `--python-delay-frames` | `<n>` | Frames to wait before running (default **3**) |
| `--quit-after-python` | — | Close the editor when the queued scripts finish |

Scripts run **in the order given**, in the global (`__main__`) namespace, after the editor has
initialised, loaded the start level and rendered `--python-delay-frames` frames — so the viewport,
the asset cache and the Lua VM are all live by the time your code runs.

Inside the script, `__file__` is the script's own path and `sys.argv` is
`[script path] + every --python-arg value`.

---

### 18.2 Exit code

With `--quit-after-python` the process exits with:

| Code | Meaning |
|------|---------|
| `0` | Every queued script finished without an uncaught exception |
| `1` | At least one script raised |
| `2` | Python was unavailable in this build |

That makes the editor usable as a checker in CI:

```bash
IceBoxEngine.exe . --python Tools/PythonScripts/CI/check_content.py --quit-after-python || exit 1
```

---

### 18.3 Examples

**Screenshot a level, unattended:**

```bash
IceBoxEngine.exe MyGame --python-cmd "editor.open_level('Content/Levels/Forest.icemap')" --python-cmd "editor.screenshot_window('Screenshots/forest.png')" --python-delay-frames 60 --quit-after-python
```

**Content gate — fails the build on a broken reference:**

```python
# Tools/PythonScripts/CI/check_content.py
import sys

problems = []
problems += [f"{m['file']} -> {m['reference']}" for m in assets.find_missing()]
problems += [f"{r['path']}: {r['error']}" for r in lua.compile_all() if not r['ok']]
problems += [f"{p['entity']} -> {p['reference']}" for p in scene.validate()['problems']]

for line in problems:
    print('PROBLEM:', line)

console.save('Saved/ci_content.log')

if problems:
    raise SystemExit(f'{len(problems)} content problem(s)')
print('content OK')
```

```bash
IceBoxEngine.exe MyGame --python Tools/PythonScripts/CI/check_content.py --quit-after-python
echo exit code: %ERRORLEVEL%
```

**Build the game unattended** with the settings of the **Build Game** panel
([11.4](#114-build-settings-and-game-builds)):

```python
# Tools/PythonScripts/CI/build_game.py
console.set_buffer_limit(50000)
result = project.build_game()
console.save('Saved/build_game.log')
print(result['status'])
if not result['ok']:
    raise SystemExit('the game build failed')
```

```bash
IceBoxEngine.exe MyGame --python Tools/PythonScripts/CI/build_game.py --quit-after-python
echo exit code: %ERRORLEVEL%
```

**Play through a menu with simulated input.** A scenario that waits for frames runs **without**
`--quit-after-python` — that flag closes the editor as soon as the script returns — ends with `editor.quit()`
and reports through a file of its own:

```python
# Tools/PythonScripts/CI/pause_menu.py
import json

def press_escape():
    inputsim.key('escape')
    editor.set_timer(0.5, check)

def check():
    with open('Saved/pause_menu.json', 'w') as stream:
        json.dump({'pause_opens': lua.value('IsPaused()')}, stream)
    editor.quit()

editor.play()
editor.set_timer(1.0, press_escape)
```

```bash
IceBoxEngine.exe MyGame --python Tools/PythonScripts/CI/pause_menu.py
```

**Pass arguments to a script:**

```bash
IceBoxEngine.exe MyGame --python Tools/PythonScripts/export.py --python-arg Content/Enemies --python-arg --dry-run --quit-after-python
```

```python
# export.py
import sys
folder = sys.argv[1] if len(sys.argv) > 1 else 'Content'
dry_run = '--dry-run' in sys.argv
print('exporting', folder, '(dry run)' if dry_run else '')
```

---

### 18.4 Startup scripts vs. the command line

| | Startup scripts | Command line |
|---|---|---|
| Where | `Tools/PythonScripts/Startup/*.py` | `--python` / `--python-cmd` |
| When | Every editor start, during initialisation | Once, after the level has loaded and the first frames rendered |
| Viewport ready | Not yet | Yes — screenshots and viewport queries work |
| Typical use | Install event handlers, register tools | One-shot checks, captures, batch edits, CI |

```python
# Tools/PythonScripts/Startup/watch_errors.py — runs at every editor start
def on_saved(path=None):
    if console.has_errors():
        console.warn('Level saved with errors in the log')

editor.on('scene_saved', on_saved)
```

---

### 18.5 Safety notes

- `--quit-after-python` closes the editor **without saving**. Call `scene.save(...)` or
  `editor.quit(save=True)` yourself when a script is supposed to persist its work.
- Play mode rewrites the level script buffer; do **not** enter play mode from an unattended script that
  also saves the level unless that is exactly what you want.
- Use `editor.set_script_timeout(n)` in long unattended runs so a hung loop cannot block the machine
  forever.

---

## 19. Practical examples

### Example 1: Mass entity creation

Create a 10×10 grid of trees with equal spacing.

```python
folder_name = 'Forest'
editor.create_folder(folder_name)

for row in range(10):
    for col in range(10):
        uuid = editor.create_entity(f'Tree_{row}_{col}')
        editor.set_position(uuid, col * 150, row * 150)
        editor.set_sprite(uuid, 'Content/Textures/tree.png')
        editor.move_to_folder(uuid, folder_name)

print(f'Created {10*10} trees')
```

### Example 2: Find and replace sprites

Replace texture on all entities containing "Coin".

```python
coins = editor.find_entities('Coin')
for uuid in coins:
    editor.set_sprite(uuid, 'Content/Textures/gold_coin.png')
    editor.set_sprite_color(uuid, 1.0, 0.9, 0.0)

print(f'Updated {len(coins)} coins')
```

### Example 3: Organize entities into folders

Automatically organize entities into folders based on components.

```python
# Create folders
for folder in ['Physics', 'Lights', 'Cameras', 'UI']:
    editor.create_folder(folder)

# Distribute to folders
physics = editor.find_entities_by_component('Rigidbody')
editor.batch_move_to_folder(physics, 'Physics')

lights = editor.find_entities_by_component('PointLight')
lights += editor.find_entities_by_component('SpotLight')
editor.batch_move_to_folder(lights, 'Lights')

cameras = editor.find_entities_by_component('Camera')
editor.batch_move_to_folder(cameras, 'Cameras')

widgets = editor.find_entities_by_component('Widget')
editor.batch_move_to_folder(widgets, 'UI')

print('Entities organized!')
```

### Example 4: Scene report

Generate a text report about scene contents.

```python
names = editor.get_entity_names()
report = f'=== Scene Report ===\n'
report += f'Path: {scene.get_path()}\n'
report += f'Entities: {len(names)}\n'
report += f'FPS: {engine.fps():.0f}\n\n'

# Stats by component
types = editor.get_component_types()
for t in types:
    entities = editor.find_entities_by_component(t)
    if entities:
        report += f'  {t}: {len(entities)}\n'

report += f'\n--- Folders ---\n'
for folder in editor.get_folders():
    entities = editor.get_entities_in_folder(folder)
    report += f'  📁 {folder} ({len(entities)} entities)\n'

root = editor.get_root_entities()
report += f'  📄 Root ({len(root)} entities)\n'

print(report)

# Save to file
browser.write_file('Content/scene_report.txt', report)
```

### Example 5: Autosave by timer

```python
def autosave():
    if editor.is_dirty():
        scene.save()
        editor.log_info('Autosave done!')
    else:
        editor.log_info('No changes — skip autosave')

# Autosave every 5 minutes
autosave_id = editor.set_interval(300.0, autosave)
print(f'Autosave enabled (ID: {autosave_id})')

# To disable:
# editor.cancel_timer(autosave_id)
```

### Example 6: Performance monitoring

```python
def perf_monitor():
    fps = engine.fps()
    mem = engine.memory_stats()
    stats = engine.render_stats()

    if fps < 30:
        editor.log_warn(f'⚠️ Low FPS: {fps:.0f}')

    editor.log_info(
        f'FPS: {fps:.0f} | RAM: {mem["ram_mb"]}MB | '
        f'Draw Calls: {stats["draw_calls"]} | '
        f'Entities: {stats["entity_count"]}'
    )

# Monitor every 10 seconds
monitor_id = editor.set_interval(10.0, perf_monitor)
```

### Example 7: Arrange entities in a circle

```python
import math

center_x, center_y = 0, 0
radius = 300
count = 12

enemies = []
for i in range(count):
    angle = (2 * math.pi / count) * i
    x = center_x + radius * math.cos(angle)
    y = center_y + radius * math.sin(angle)

    uuid = editor.create_entity(f'Enemy_{i}')
    editor.set_position(uuid, x, y)
    editor.set_rotation(uuid, math.degrees(angle) + 90)
    enemies.append(uuid)

print(f'Created {len(enemies)} enemies in a circle')
```

### Example 8: Duplicate with modification

```python
# Duplicate entity and create mirrored version
original = editor.find_entity('Player')
if original:
    copy = editor.duplicate_entity(original)
    editor.set_entity_name(copy, 'Player_Mirror')

    # Mirror horizontally
    ox, oy, oz = editor.get_position(original)
    editor.set_position(copy, -ox, oy, oz)
    editor.set_scale(copy, -1, 1)
```

### Example 9: Lighting setup for entire scene

```python
# Find all point lights
lights = editor.find_entities_by_component('PointLight')

for uuid in lights:
    count = editor.get_instance_count(uuid, 'PointLight')
    for i in range(count):
        editor.set_instance(uuid, 'PointLight', i, {
            'color': (1.0, 0.9, 0.7),    # Warm light
            'intensity': 1.5,
            'radius': 400.0,
            'falloff': 2.5,
            'cast_shadows': True
        })

print(f'Updated {len(lights)} light sources')
```

### Example 10: Subscribe to events and logging

```python
def log_creation(uuid, name):
    editor.log_info(f'✨ Created: "{name}" (UUID: {uuid})')

def log_deletion(uuid):
    editor.log_warn(f'🗑️ Deleted: UUID {uuid}')

def log_selection():
    sel = editor.get_selected()
    if sel:
        editor.log_info(f'🔵 Selected: {", ".join(sel)}')
    else:
        editor.log_info('🔵 Selection cleared')

def log_save():
    editor.log_info(f'💾 Scene saved: {scene.get_path()}')

editor.on('entity_created', log_creation)
editor.on('entity_deleted', log_deletion)
editor.on('selection_changed', log_selection)
editor.on('scene_saved', log_save)

print('Event logging enabled!')
# To disable: editor.off('entity_created') etc.
```

### Example 11: Project asset inventory

```python
types_to_check = ['Class', 'Level', 'Flipbook', 'Sound', 'FX', 'Widget', 'Sprite']

report = '=== Asset Inventory ===\n\n'

for asset_type in types_to_check:
    ext = browser.get_asset_extension(asset_type)
    files = browser.find_by_extension(ext)
    report += f'{asset_type} ({ext}): {len(files)} files\n'
    for f in files[:5]:  # Show first 5
        size = browser.get_file_size(f)
        report += f'  • {browser.filename(f)} ({size/1024:.1f} KB)\n'
    if len(files) > 5:
        report += f'  ... and {len(files)-5} more\n'
    report += '\n'

print(report)
```

### Example 12: Export and move entity between scenes

```python
# Step 1: Export entity from current scene
player_uuid = editor.find_entity('Player')
json_data = scene.export_entity(player_uuid)

# Save to file
scene.save_entity(player_uuid, 'Content/Templates/player.json')

# Step 2: Load in another scene
scene.load('Content/Levels/level2.icemap')

# Step 3: Import
new_uuid = scene.load_entity('Content/Templates/player.json')
editor.set_position(new_uuid, 100, 100)
print(f'Player imported: {new_uuid}')
```

---

## 20. FAQ and troubleshooting

### Frequently asked questions

**Q: Where is the Python console?**
A: In the IceBoxEngine editor, open it via **`Tools → Run Python Script`**. See [Opening the "Run Python Script" window](#opening-the-run-python-script-window) for a full tour of the panel.

**Q: Why does `editor.create_entity()` return 0?**
A: Most likely there is no active scene. Check with `engine.has_scene()`.

**Q: Why does `editor.set_position()` return `False`?**
A: The entity with the specified UUID was not found. Check UUID with `editor.entity_exists(uuid)`.

**Q: Can I undo operations from Python?**
A: Yes! Most functions automatically record state for Undo. Use `editor.undo()`.

**Q: How do I get an entity UUID?**
A: Use `editor.find_entity('Name')` or `editor.get_entity_uuids()`.

**Q: What's the difference between `editor.log_info()` and `icebox.log.info()`?**
A: `editor.log_info()` writes to the editor console (visible to the user). `icebox.log.info()` writes to the engine system log.

**Q: How do I use standard Python libraries?**
A: Standard modules (math, os, sys, re, etc.) are available via `import`:
```python
import math
import os
import re
```

**Q: Why doesn’t my timer fire?**
A: Timers are processed in the editor main loop. Make sure the editor is not blocked and the console is running.

**Q: How do I reset the console environment?**
A: Open **Show Console → Reset Environment**. That clears every variable, import and registered callback without restarting the editor.

### Tips

- 💡 Use `help` in the console for quick help
- 💡 UUIDs are big numbers. Don’t try to memorize them — use variables
- 💡 Batch operations (`batch_*`) are faster than calling single functions in a loop (Undo records one state per call, not per element)
- 💡 Use `editor.find_entities(regex)` for flexible search
- 💡 Subscribe to events (`editor.on()`) for reactive programming
- 💡 Autosave via `editor.set_interval()` is a great way to avoid losing work

### Common mistakes

```python
# ❌ Wrong — UUID as string
editor.set_position('12345', 100, 200)

# ✅ Right — UUID as number
editor.set_position(12345, 100, 200)

# ❌ Wrong — forgot to check return of find_entity
uuid = editor.find_entity('NonExistent')
editor.set_position(uuid, 100, 200)  # uuid = 0, entity not found

# ✅ Right
uuid = editor.find_entity('Player')
if uuid:
    editor.set_position(uuid, 100, 200)

# ❌ Wrong — wrong component name
editor.has_component(uuid, 'sprite_renderer')

# ✅ Right — case and name must match
editor.has_component(uuid, 'SpriteRenderer')
```

---

> 📌 **Available only in the editor**
