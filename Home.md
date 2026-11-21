# Arma 3 SQF OOP System — Developer Guide

**SQF OOP (`TAG_OOP`)** is a lightweight, namespace-backed Object-Oriented Programming macro DSL and runtime for Arma 3 SQF. Originally built to power the **Camera Feed Monitors** addon, it is structured as an independent, tag-agnostic module (`TAG_OOP`) that any Arma 3 mod or mission developer can adopt to organize complex stateful, multiplayer-aware SQF systems into clean classes, instances, fields, and methods.

> **Target audience:** Arma 3 SQF developers and mod authors evaluating or integrating `TAG_OOP` into their own projects.  
> **Dependencies:** `CBA_A3` (`cba_common`), `A3_Functions_F`, and `TAG_EFL` ([Extended Function Library](https://github.com/VaZaR00/arma3-extended-functions-library)) — *see [Section 10](#10-removing-the-tag_efl-dependency-standalone-mode) if you want to strip out `TAG_EFL` and run `TAG_OOP` standalone with only `CBA_A3`.*

> **Note on `TAG`:** The OOP and EFL addons do **not** require a fixed prefix — the addon tag can be **anything you choose** (configured via `PREFX`, `OOP_PREFX`, `EFL_PREFX`, and `ADDON_PATH` in `OOP/includes/main.hpp`, `OOP/config.cpp`, and `EFL/includes/main.hpp`).  
> Throughout this guide, **`TAG`** (e.g., `TAG_OOP`, `TAG_EFL`, `\z\tag\addons\tag_oop\...`) is used as a placeholder for that addon prefix. Replace `TAG` with whatever tag your OOP and EFL PBOs are built with (for example, `MYTAG_OOP` / `MYTAG_EFL`, or `CFM_OOP` / `CFM_EFL` if depending on an existing build). Consumer mod examples use `MYMOD` as their own `PREFX`; if you bundle OOP and EFL under your own mod's tag, `TAG` and `MYMOD` will simply be the same prefix.

---

## Table of Contents

1. [Overview & Architecture](#1-overview--architecture)
   - [Dependency Stack](#dependency-stack)
   - [Design Philosophy](#design-philosophy)
   - [How Classes, Instances, and Fields Are Stored](#how-classes-instances-and-fields-are-stored)
   - [Compile-Time Static Field Analysis](#compile-time-static-field-analysis)
   - [Class Caching (`parsingNamespace`)](#class-caching-parsingnamespace)
2. [Getting Started & Mod Integration](#2-getting-started--mod-integration)
   - [Configuring the Library Tag (`TAG`)](#configuring-the-library-tag-tag)
   - [Addon Dependencies (`CfgPatches`)](#addon-dependencies-cfgpatches)
   - [Header & Macro Configuration](#header--macro-configuration)
   - [Compiling Your Classes](#compiling-your-classes)
3. [Defining Classes](#3-defining-classes)
   - [Singleton vs. Multi-Instance Classes](#singleton-vs-multi-instance-classes)
   - [Self Alias & Variable Prefixing](#self-alias--variable-prefixing)
   - [Fields, Defaults & Runtime Type Validation](#fields-defaults--runtime-type-validation)
   - [Methods & The `"Init"` Constructor](#methods--the-init-constructor)
   - [Built-In Context Variables Inside Methods](#built-in-context-variables-inside-methods)
   - [Semantic Access & Locality Annotations](#semantic-access--locality-annotations)
4. [Creating, Calling & Remote-Executing Instances](#4-creating-calling--remote-executing-instances)
   - [Supported Target Namespaces](#supported-target-namespaces)
   - [Instantiation Macros & Return Values](#instantiation-macros--return-values)
   - [Calling & Spawning Methods](#calling--spawning-methods)
   - [Nested (`CALL_SELF`) Method Calls](#nested-call_self-method-calls)
   - [Multiplayer Remote Execution](#multiplayer-remote-execution)
5. [Managing State, Persistence & Parameters](#5-managing-state-persistence--parameters)
   - [Immediate Field Persistence (`SET_SELFVAR*`)](#immediate-field-persistence-set_selfvar)
   - [Batch Persistence on Method Exit (`SAVE_VARS` / `SAVE_VAR`)](#batch-persistence-on-method-exit-save_vars--save_var)
   - [Method Arguments & `NP_PARAMS`](#method-arguments--np_params)
   - [Reading & Writing Fields Externally](#reading--writing-fields-externally)
6. [Complete Practical Examples](#6-complete-practical-examples)
   - [Example 1: Global Singleton Service (`missionNamespace`)](#example-1-global-singleton-service-missionnamespace)
   - [Example 2: Object-Attached Singleton with MP Sync](#example-2-object-attached-singleton-with-mp-sync)
   - [Example 3: Multi-Instance Class + Functional API Facade](#example-3-multi-instance-class--functional-api-facade)
7. [Pros & Cons (Honest Engineering Trade-Offs)](#7-pros--cons-honest-engineering-trade-offs)
   - [Advantages (Pros)](#advantages-pros)
   - [Limitations, Costs & Caveats (Cons)](#limitations-costs--caveats-cons)
8. [Performance Guidelines & Best Practices](#8-performance-guidelines--best-practices)
9. [Debugging, Caching & Exception Reference](#9-debugging-caching--exception-reference)
10. [Removing the `TAG_EFL` Dependency (Standalone Mode)](#10-removing-the-tag_efl-dependency-standalone-mode)
    - [What `TAG_OOP` Actually Uses From `TAG_EFL`](#what-tag_oop-actually-uses-from-tag_efl)
    - [Step 1: Remove `TAG_EFL` From Config & Headers](#step-1-remove-tag_efl-from-config--headers)
    - [Step 2: Add a Minimal `standaloneMacros.hpp`](#step-2-add-a-minimal-standalonemacroshpp)
    - [Step 3: Inline the Function Loader in `XEH_prep.sqf`](#step-3-inline-the-function-loader-in-xeh_prepsqf)
    - [Step 4: Replace `RemoteEvent` and `pushBackNet` in `fn_compile.sqf`](#step-4-replace-remoteevent-and-pushbacknet-in-fn_compilesqf)
    - [Step 5: Update Consumer Addons](#step-5-update-consumer-addons)

---

## 1. Overview & Architecture

### Dependency Stack

```text
+---------------------------------------------------------------+
|  Your Addon / Mission (PREFX = MYMOD)                         |
|  - Defines classes via classDefines.hpp                       |
|  - Exposes public MYMOD_fnc_* API wrappers                    |
+------------------------------+--------------------------------+
                               | uses macros & runtime calls
                               v
+---------------------------------------------------------------+
|  TAG_OOP  (OOP_PREFX = TAG_OOP)                               |
|  - Class compiler, instance manager, method dispatcher        |
|  - Runtime field type validation & parsingNamespace cache     |
|  - Registers CBA event: "TAG_OOP_callClassInstance"           |
+------------------------------+--------------------------------+
                               | uses networking & base macros
                               v
+---------------------------------------------------------------+
|  TAG_EFL  (EFL_PREFX = TAG_EFL)                               |
|  - remoteEvent, pushBackNet, base preprocessor macros         |
+------------------------------+--------------------------------+
                               |
                               v
+---------------------------------------------------------------+
|  CBA_A3 (cba_common)  +  Arma 3 Engine (A3_Functions_F)       |
+---------------------------------------------------------------+
```

### Design Philosophy

SQF has no native class syntax. Existing SQF OOP solutions typically choose between two approaches:
1. Storing objects inside custom HashMaps/Locations managed by a manual lifecycle or garbage collector.
2. Attaching structured variables directly onto native Arma 3 entities (`Object`, `Group`, `Display`, `missionNamespace`, etc.).

`TAG_OOP` takes the **native namespace attachment** approach:
- Every instance lives directly inside an existing Arma 3 namespace (most commonly a game `Object` or `missionNamespace`).
- When Arma deletes an `Object` (e.g., via `deleteVehicle`), all instance data attached to that object disappears automatically — no external garbage collector is required.
- Multiple classes — and even **multiple instances of the same class** — can coexist cleanly on the same `Object` using variable prefixes (`SET_VARS_PREFIX`) and auto-incremented instance IDs.
- **Multiplayer is a first-class concern:** compiled method code is stored once in `missionNamespace` on every machine, while instances only replicate lightweight variable-name pointers over the network.

### How Classes, Instances, and Fields Are Stored

Understanding the exact variable layout makes debugging and writing high-performance hot-path readers effortless.

Assuming your consumer addon defines `#define PREFX MYMOD`, the OOP addon uses tag `TAG` (`OOP_PREFX = TAG_OOP`), and you define a class `Radar` with `SET_VARS_PREFIX("_rad")` and `FIELD ["_range", 500]`:

| Concept | Storage Location | Naming Pattern | Example |
| :--- | :--- | :--- | :--- |
| **Class Registry Entry** | `missionNamespace` | `TAG_OOP_CLASS_<PREFX>_<ClassName>` | `TAG_OOP_CLASS_MYMOD_Radar` |
| **Compiled Method Code** | `missionNamespace` | `<ClassRegistryName>_<MethodName>` | `TAG_OOP_CLASS_MYMOD_Radar_Scan` |
| **Singleton Instance Name** | Target `_namespace` | `<ClassRegistryName>_instance` | `TAG_OOP_CLASS_MYMOD_Radar_instance` |
| **Multi-Instance Name** | Target `_namespace` | `<ClassRegistryName>_instance_<ID>` | `TAG_OOP_CLASS_MYMOD_Radar_instance_1` |
| **Singleton Field Variable** | Target `_namespace` | `<PREFX><varsPrefix><fieldName>` | `MYMOD_rad_range` |
| **Multi-Instance Field Variable** | Target `_namespace` | `<PREFX><varsPrefix><fieldName>_<ID>` | `MYMOD_rad_range_1` |
| **Method Descriptor on Instance** | Target `_namespace` | `<InstanceName>_<MethodName>` | `["TAG_OOP_CLASS_MYMOD_Radar_Scan", [...]]` |
| **Multi-Instance ID List** | Target `_namespace` | `TAG_OOP_class_<ClassRegistryName>_InstanceIds` | `[1, 2, 3]` |
| **Namespace Instance List** | Target `_namespace` | `TAG_OOP_namespaceClassesInstances` | `["TAG_OOP_CLASS_MYMOD_Radar_instance_1", ...]` |
| **Global Instance Registry** | `missionNamespace` | `TAG_OOP_CLASS_instances` | `["TAG_OOP_CLASS_MYMOD_Radar_instance_1_1", ...]` |

Because every class registry name and field variable is automatically prefixed with your addon's `PREFX`, **two independent mods can both define a class named `Controller` or `Monitor` without colliding**.

### Compile-Time Static Field Analysis

When a class is compiled (`TAG_OOP_fnc_class`), each method's code block is converted to a lowercase string (`toLower (str _method)`), and the compiler checks which declared field names appear inside that string:

```sqf
private _methodStr = toLower (str _method);
private _methodSelfFields = _fieldsCompiled select {(toLower (_x#0)) in _methodStr};
```

At runtime, `TAG_OOP_fnc_callClassInstance` **only fetches and type-checks the fields actually referenced by that specific method** — not every field of the class. A class with 40 fields calling a small method that touches 2 fields only loads those 2 fields.

> **Important implication:** Because detection is substring-based, choose distinct field names with a leading underscore (e.g., `_radarRange`, not `_id` or `_pos`). See [Limitations, Costs & Caveats](#limitations-costs--caveats-cons) for details.

### Class Caching (`parsingNamespace`)

In production builds (`FINAL` defined), `TAG_OOP` enables class caching in `parsingNamespace` (`TAG_OOP_cacheClasses = true`).
- The first time a class compiles, its compiled class `HashMap` is cloned into `parsingNamespace` (`TAG_OOP_classesCache`).
- On subsequent mission starts/restarts in the same Arma 3 session, `TAG_OOP`'s `XEH_preInit` calls `TAG_OOP_fnc_restoreAllCachedClasses`, and any `CLASS(...)` block hits `TAG_OOP_fnc_restoreCachedClass` immediately, restoring compiled methods into `missionNamespace` without re-running field analysis.
- In development builds (`FINAL` not defined), caching defaults to `false` so live class edits take effect immediately on mission restart.

---

## 2. Getting Started & Mod Integration

### Configuring the Library Tag (`TAG`)

If you are building and packaging the OOP and EFL source repositories inside your own project, set your chosen tag (`TAG`) consistently in `OOP/includes/main.hpp` and `OOP/config.cpp` (and match it with your EFL addon's `PREFX`):

```cpp
// OOP/includes/main.hpp
#define PREFX TAG_OOP
#define OOP_PREFX PREFX
#define EFL_PREFX TAG_EFL

#define ADDON_PATH z\tag\addons\##PREFX##\functions
#ifdef DEV
#define ADDON_PATH mods\OOP_proj\OOP\functions
#endif
```

```cpp
// OOP/config.cpp (excerpt)
class CfgPatches {
    class PREFX {
        name = "OOP System";
        requiredAddons[] = {
            "cba_common",
            "A3_Functions_F",
            "TAG_EFL"
        };
        ...
    };
};
```

> **Remember:** `TAG` can be **any valid Arma 3 addon tag** (e.g., `MYMOD`, `ACE`, `CFM`, `EX`, etc.). Just make sure the same `TAG_OOP` / `TAG_EFL` identifiers and PBO include paths (`\z\tag\addons\...`) are used across `EFL`, `OOP`, and your consumer addon.

### Addon Dependencies (`CfgPatches`)

In your consumer addon's `config.cpp`, declare `TAG_OOP` (and its base dependencies) in `requiredAddons[]`:

```cpp
class CfgPatches {
    class MYMOD {
        name = "My Custom Mod";
        author = "YourName";
        units[] = {};
        weapons[] = {};
        requiredVersion = 2.10;
        requiredAddons[] = {
            "cba_common",
            "A3_Functions_F",
            "TAG_EFL",
            "TAG_OOP"
        };
    };
};
```

### Header & Macro Configuration

`classDefines.hpp` relies on base utility macros from `TAG_EFL` (`STR`, `SPREFX`, `VAR_PREFIX`, `_NIL`, `IF_NIL`, `NIL_DEF`) plus two prefix definitions from your addon (`PREFX` and `OOP_PREFX`).

#### 1. `includes/main.hpp`

Define your addon prefix and point `OOP_PREFX` to `TAG_OOP`:

```cpp
#define PREFX MYMOD
#define EFL_PREF TAG_EFL
#define OOP_PREFX TAG_OOP
```

#### 2. `includes/defines.hpp`

Include `TAG_EFL`'s `defines.hpp` before your `main.hpp`:

```cpp
#include "\z\tag\addons\tag_efl\includes\defines.hpp"
#include "main.hpp"
```

#### 3. `functions/modDefines.hpp`

Include `TAG_OOP`'s `classDefines.hpp` and initialize `_ADDON_PREFX` for scripts compiled at file scope:

```cpp
#include "\z\tag\addons\tag_oop\includes\classDefines.hpp"

// Your mod-specific macros & constants here...

_ADDON_PREFX = SPREFX;
```

#### 4. `functions/defines.hpp` (included at the top of your `.sqf` files)

```cpp
#include "..\includes\defines.hpp"
#include "modDefines.hpp"
```

> **Development vs. Packed Addon Paths:** During mission-based development before packing PBOs, you can use an `#ifdef DEV` / `#ifndef DEV` switch to include relative local paths (e.g., `..\..\..\OOP_proj\OOP\includes\classDefines.hpp`) in dev mode and `\z\tag\addons\tag_oop\includes\classDefines.hpp` in packed builds.

### Compiling Your Classes

Create one `.sqf` file per class (e.g., `functions/Classes/Radar.sqf`, `functions/Classes/SensorChannel.sqf`) and bundle them inside a single `fn_compileClasses.sqf`:

```sqf
// functions/Classes/fn_compileClasses.sqf
#include "..\defines.hpp"

#include "MissionRegistry.sqf"
#include "Radar.sqf"
#include "SensorChannel.sqf"
```

Invoke `MYMOD_fnc_compileClasses` during `XEH_preInit` (or `postInit` / `preInit` after `TAG_OOP` has loaded its functions and CBA event handler). Because `MYMOD` lists `"TAG_OOP"` in `requiredAddons[]`, CBA runs `TAG_OOP`'s `XEH_preInit` before `MYMOD`'s `XEH_preInit`.

```sqf
// functions/XEH_preInit.sqf
call MYMOD_fnc_compileClasses;
```

> **Note:** Class compilation must happen on **all machines** (server and all clients) because method code is stored locally in `missionNamespace` on each machine rather than sent over the network.

---

## 3. Defining Classes

### Singleton vs. Multi-Instance Classes

Every class block opens with `CLASS(Name)` or `SINGLETON_CLASS(Name)` and closes with `CLASS_END`.

#### Multi-Instance Class

Allows **multiple independent instances** on the same target namespace/object. Each instance receives an auto-incremented 1-based integer `_instanceIndex` (`1`, `2`, `3`, ...).

```sqf
PUBLIC GLOBAL CLASS(SensorChannel)
    // fields & methods...
CLASS_END
```

#### Singleton Class

Allows **at most one instance per target namespace/object** (`_instanceIndex = -1`).

```sqf
PUBLIC GLOBAL SINGLETON_CLASS(Radar)
    // fields & methods...
CLASS_END
```

Alternatively, you can place `IS_SINGLETON` inside a `CLASS(...)` body:

```sqf
PUBLIC LOCAL CLASS(MissionRegistry)
    IS_SINGLETON
    // fields & methods...
CLASS_END
```

> **Important distinction:** A "singleton" in `TAG_OOP` means *one instance per namespace/object*, not necessarily one per mission!
> - If instantiated on `missionNamespace` (`NEW_INSTANCE`), it is a **mission-wide global singleton** (e.g., a global `MissionRegistry` or `DbHandler`).
> - If instantiated on game objects (`NEW_OBJINSTANCE`), each object gets **its own single instance** of that class (e.g., one `Radar` controller per vehicle).

### Self Alias & Variable Prefixing

Place these optional directives near the top of the class definition:

```sqf
SET_SELF_VAR("_vehicle");
SET_VARS_PREFIX("_rad");
```

- **`SET_SELF_VAR("_alias")`** — Binds a readable local variable (e.g., `_vehicle`, `_monitor`, `_operator`) to the host `_namespace` inside every method of the class. If omitted, defaults to `"_namespace"`. Must be a valid local variable name string starting with `_`.
- **`SET_VARS_PREFIX("_prefix")`** — Inserts a custom prefix between `<PREFX>` and `<fieldName>` when storing field variables on `_namespace`.
  - **When to use it:** Whenever **two or more classes are attached to the same Arma object**. For example, attaching `Monitor` (prefix `""`) and `DisplayHandler` (prefix `"_dh"`) to the exact same monitor object ensures fields like `_turnedOffLocal` or `_uiParams` never overwrite each other.

### Fields, Defaults & Runtime Type Validation

Declare class fields before your methods using `FIELD`:

```sqf
FIELD ["_fieldName", _defaultValue];
FIELD ["_fieldName", _defaultValue, _allowedTypes];
VOLATILE FIELD ["_fieldName", _defaultValue];
```

| Syntax | Default Value | Runtime Type Check (`validateFieldType`) |
| :--- | :--- | :--- |
| `FIELD ["_count"];` | `-1` (Number) | Must match `Number` (`isEqualType -1`) |
| `FIELD ["_name", ""];` | `""` (String) | Must match `String` |
| `FIELD ["_targets", []];` | `[]` (Array) | Must match `Array` (engine converts `[]` to `[[]]` automatically) |
| `FIELD ["_map", createHashMap];` | Empty `HashMap` | Must match `HashMap` |
| `FIELD ["_target", objNull, [objNull, []]];` | `objNull` | Accepts **either** `Object` **or** `Array` |
| `VOLATILE FIELD ["_payload", nil];` | `nil` | **Disabled** (`_fieldType = []`) — any SQF type allowed |

#### How Validation Works
- Validation executes **on method entry** (when the field is read from `_namespace` into a local variable), not on `setVar`.
- If the stored value is `nil`, the local variable remains `nil`.
- If the stored value fails `isEqualType` against all allowed types, the local variable silently falls back to `_defaultValue` instead of throwing an error.
- **Mutable default container warning:** At class compile time, default `Array` and `HashMap` values are cloned once (`+_fieldDef`). However, when a method reads an *unsaved* field from `_namespace`, `getVariable [_name, _fieldDef]` returns a reference to that template container. **Always initialize mutable `Array`/`HashMap` fields in `"Init"`** (e.g., `_targets = []; _map = createHashMap;`) and persist them so you never accidentally mutate the class's shared default container!

### Methods & The `"Init"` Constructor

Define methods with `METHOD("Name") { ... };`:

```sqf
PRIVATE METHOD("Init") {
    // Constructor — automatically called by NEW_INSTANCE / NEW_OBJINSTANCE
    params [["_initialRange", 500]];
    _range = _initialRange;
    SET_SELFVAR(_range);
    true // returned to caller of NEW_*
};

PUBLIC METHOD("GetRange") {
    _range
};
```

- The `"Init"` method is **required** (it is invoked unconditionally by `newInstance` — omitting `"Init"` triggers `EXCEPTION_METHOD_DONT_EXISTS`).
- Whatever `"Init"` returns becomes the return value of `NEW_INSTANCE` / `NEW_OBJINSTANCE` (for singletons) or the second element of `[_instanceId, _initResult]` (for multi-instance classes).
- Methods can return any SQF value just like normal functions.

### Built-In Context Variables Inside Methods

Inside any `METHOD(...)` block, the dispatcher automatically populates these local variables:

| Variable | Type | Description |
| :--- | :--- | :--- |
| `_self` | `Code` | Callable closure representing this instance (`["Method", _args] CALL_SELF` or `["_field", _def] CALL_SELF`). |
| `_namespace` | Namespace / Object | Host namespace/object the instance is attached to. |
| `_selfNamespace` | Namespace / Object | Alias for `_namespace`. |
| `_selfObj` | Namespace / Object | Alias for `_namespace` (idiomatic when attached to an `Object`). |
| `<SET_SELF_VAR>` | Namespace / Object | Your custom alias (e.g., `_vehicle`, `_monitor`) if configured via `SET_SELF_VAR`. |
| `_instanceName` | `String` | Full internal instance key (e.g., `TAG_OOP_CLASS_MYMOD_Radar_instance_1`). |
| `_instanceIndex` | `Number` | `-1` for singletons; 1-based integer (`1, 2, ...`) for multi-instance classes. |
| `_className` | `String` | Short class name (e.g., `"Radar"`). |
| `_classRegistryName` | `String` | Prefixed registry key (e.g., `"TAG_OOP_CLASS_MYMOD_Radar"`). |
| `_varsPrefix` | `String` | The class's configured `SET_VARS_PREFIX` string. |
| `_this` / `_thisArgs` | Any | Arguments passed into the method call. |
| `_thisMethod` | `Code` | Compiled code block of the currently executing method. |
| `_parentCallerClass` | `String` | Class name of the calling OOP method (or `""` if called externally). |
| `_parentCallerMethodName` | `String` | Method name of the calling OOP method (or `""`). |
| `_parentCallerNamespace` | Namespace / `""` | Namespace of the calling OOP method. |
| `_parentCallerSelfObj` | Namespace / `""` | `_selfObj` of the calling OOP method. |

### Semantic Access & Locality Annotations

`classDefines.hpp` provides zero-overhead annotation macros that expand to nothing at compile time. They act as structured documentation right next to `CLASS`, `FIELD`, and `METHOD` declarations:

| Macro | Intended Meaning |
| :--- | :--- |
| `PUBLIC` | Part of the intended public interface (safe to expose via framework wrappers). |
| `PRIVATE` | Internal implementation detail; fields should be treated as internal/read-only externally. |
| `LOCAL` | Method runs locally only; field is **not** synced across multiplayer clients. |
| `GLOBAL` | Method should run globally across clients; field **is** replicated across the network. |
| `SERVER` / `SE` | Server Execution only — should only be invoked on the server (`isServer`). |
| `LE` | Local Effect (only affects the executing machine). |
| `GE` | Global Effect (replicates its effect globally; execute on one machine at a time). |
| `LA` / `GA` | Local Argument / Global Argument (matching BI Wiki locality conventions). |
| `UNUSED_METHOD(name)` | Empty placeholder marker for deprecated or intentionally disabled methods. |

Example combining annotations:

```sqf
PUBLIC GLOBAL CLASS(Radar)
    PRIVATE GLOBAL FIELD ["_range", 500];
    PRIVATE LOCAL FIELD ["_drawEH", -1];

    PRIVATE SERVER METHOD("Init") { ... };
    PUBLIC LOCAL GE METHOD("SetRange") { ... };
    PRIVATE LOCAL LE METHOD("RefreshOverlay") { ... };
CLASS_END
```

---

## 4. Creating, Calling & Remote-Executing Instances

### Supported Target Namespaces

`TAG_OOP` accepts any of the following Arma 3 namespace types as the host `_namespace` (`IS_VALID_SELF_NAMESPACE`):

- `Object` (`objNull` type — vehicles, units, props, game logics, helipads, etc.)
- `missionNamespace`
- `Group` (`grpNull` type)
- `Location` (`locationNull` type)
- `Display` (`displayNull` type)
- `Control` (`controlNull` type)
- `TeamMember` (`teamMemberNull` type)
- `Task` (`taskNull` type)

Passing anything else (such as `nil`, a string, or a number) raises `EXCEPTION_NON_NAMESPACE` (`1`).

### Instantiation Macros & Return Values

| Macro | Target Namespace | Sync (`_global`) | Scheduled? | Input `_this` |
| :--- | :--- | :---: | :---: | :--- |
| `NEW_OBJINSTANCE("Class")` | `_obj` | `false` (local) | `call` | `[_obj, _initArgs, _def]` |
| `NEW_OBJINSTANCE_GLOBAL("Class", _global)` | `_obj` | `_global` (`true`/`false`) | `call` | `[_obj, _initArgs, _def]` |
| `SPAWN_NEW_OBJINSTANCE("Class")` | `_obj` | `false` | `spawn` | `[_obj, _initArgs, _def]` |
| `SPAWN_NEW_OBJINSTANCE_GLOBAL("Class", _global)` | `_obj` | `_global` | `spawn` | `[_obj, _initArgs, _def]` |
| `NEW_INSTANCE("Class")` | `missionNamespace` | `false` | `call` | `[_initArgs, _def]` |
| `NEW_INSTANCE_GLOBAL("Class", _global)` | `missionNamespace` | `_global` | `call` | `[_initArgs, _def]` |
| `SPAWN_NEW_INSTANCE("Class")` | `missionNamespace` | `false` | `spawn` | `[_initArgs, _def]` |
| `SPAWN_NEW_INSTANCE_GLOBAL("Class", _global)` | `missionNamespace` | `_global` | `spawn` | `[_initArgs, _def]` |

#### Return Values
- **Singleton class:** Returns the result of `"Init"` directly (or `_def` if `"Init"` returns `nil`).
  ```sqf
  private _ok = [_vehicle, [1200]] NEW_OBJINSTANCE_GLOBAL("Radar", true);
  ```
- **Multi-instance class:** Returns `[_instanceId, _initResult]`.
  ```sqf
  ([_vehicle, ["Thermal", 0.75]] NEW_OBJINSTANCE_GLOBAL("SensorChannel", true)) params ["_instId", "_initOk"];
  ```

#### Re-Instantiating an Existing Singleton
If you call `NEW_OBJINSTANCE` on a `_namespace` that already holds an instance of that **singleton** class:
- The existing instance metadata is reused (no duplicate registration).
- **`"Init"` IS executed again** with the new `_initArgs`. Add an `_initialized` guard flag inside `"Init"` if you want strict initialize-once behavior.

### Calling & Spawning Methods

#### From Inside a Method (Same Instance)

```sqf
// Synchronous call on self
private _val = ["CalculatePower", [1.5]] CALL_SELF;

// Scheduled spawn on self
["MonitorLoop", []] SPAWN_SELF;

// Direct field-read shortcut via _self closure (reads field without invoking a method)
private _currentRange = ["_range", 500] CALL_SELF;
```

#### From Outside — Global Singletons (`missionNamespace`)

```sqf
private _list = ["GetAllRadars", []] CALL_CLASS("MissionRegistry");
["RunCleanup", []] SPAWN_CLASS("MissionRegistry");

// Direct field-read shortcut also works on global singletons:
private _count = ["_registeredCount", 0] CALL_CLASS("MissionRegistry");
```

#### From Outside — Object-Attached Singletons

```sqf
// ["MethodName", _args, _defaultIfNil]
private _range = ["GetRange", [], 0] CALL_OBJCLASS("Radar", _vehicle);
["StartSweep", [true]] SPAWN_OBJCLASS("Radar", _vehicle);
```

#### From Outside — Multi-Instance Classes

```sqf
// ["MethodName", _args, _defaultIfNil]
private _fov = ["GetFov", [], 0.75] CALL_OBJINSTANCE("SensorChannel", _instId, _vehicle);
["AnimateZoom", [0.25]] SPAWN_OBJINSTANCE("SensorChannel", _instId, _vehicle);
```

### Nested (`CALL_SELF`) Method Calls

When Method A calls Method B on the **same class and same namespace** via `CALL_SELF`:
- `TAG_OOP` detects `_parentCallerClass == _currentCalledClassName && _parentCallerNamespace == _currentCallerNamespace`.
- Any fields already loaded by Method A are **NOT** re-privatized or re-fetched from `_namespace`.
- This means uncommitted local modifications made by Method A are visible to Method B (and vice versa) within the same call stack!
- Any additional fields needed only by Method B are loaded freshly into Method B's scope.

> **Caveat for Multi-Instance Classes:** The check compares class name and namespace, **not** `_instanceIndex`. Do not call a method on *Instance #2* of the same class on the *same* object from inside a method of *Instance #1* synchronously if they share field names — see [Limitations](#limitations-costs--caveats-cons).

### Multiplayer Remote Execution

Use `REMOTE_EXEC_OBJCLASS` (singletons) and `REMOTE_EXEC_OBJINSTANCE` (multi-instance) to invoke methods on remote machines over CBA's event system (`TAG_OOP_callClassInstance` via `TAG_EFL_fnc_remoteEvent`):

```sqf
// Singleton (pass missionNamespace as _obj for global singletons)
["MethodName", _args, _remoteExecParams, _def] REMOTE_EXEC_OBJCLASS("Radar", _vehicle);

// Multi-instance
["MethodName", _args, _remoteExecParams, _def] REMOTE_EXEC_OBJINSTANCE("SensorChannel", _instId, _vehicle);
```

#### `_remoteExecParams` Routing Reference

| Value of `_remoteExecParams` | Executed Where | JIP? | Underlying Mechanism | Returns Value? |
| :--- | :--- | :---: | :--- | :---: |
| `false` *(default)* | Local machine only | No | Direct `TAG_OOP_fnc_callClassInstance` | **Yes** (synchronous) |
| `true` | All machines (server + clients) | **Yes** | `CBA_fnc_globalEventJIP` | No (async) |
| `[true, _jipIdOrObj]` | All machines (with explicit JIP ID string or JIP Object) | **Yes** | `CBA_fnc_globalEventJIP` | No (async) |
| `[0]` or `[0, false]` | All machines (server + clients) | No | `CBA_fnc_globalEvent` | No (async) |
| `[2]` or `[2, false]` | Server only | No | `CBA_fnc_serverEvent` | No (async) |
| `[_clientOwnerId]` | Specific client ID (`Number`, e.g., `owner _unit`) | No | `CBA_fnc_ownerEvent` | No (async) |
| `[_targetObj]` | Machine where `_targetObj` is local | No | `CBA_fnc_targetEvent` | No (async) |
| `[[2, _owner1, _owner2]]` | Each target in the inner array | No | Loops `TAG_EFL_fnc_remoteEvent` per entry | No (async) |

Example — notify only active viewers and the server without JIP:

```sqf
private _targets = [2, _viewerOwnerId];
["OnStateChanged", [_newState], [_targets, false]] REMOTE_EXEC_OBJCLASS("Radar", _vehicle);
```

> **Tip:** To remote-execute a method on a `missionNamespace` global singleton, pass `missionNamespace` as the object argument:
> ```sqf
> ["RegisterRadar", [_vehicle], [2, false]] REMOTE_EXEC_OBJCLASS("MissionRegistry", missionNamespace);
> ```

---

## 5. Managing State, Persistence & Parameters

> **CRITICAL RULE:** Inside a method, declared fields are loaded into **local variable copies**. Assigning `_range = 1000;` only changes the local variable — **it does NOT persist to `_namespace` automatically** unless you save it explicitly using one of the two mechanisms below.

### Immediate Field Persistence (`SET_SELFVAR*`)

Use immediate setters when you want a field written to `_namespace` right away (for example, before calling another object's method or spawning a loop that reads it):

```sqf
GLOBAL_SETTER           // sets _oopSetVarGlobal = true for subsequent SET_SELFVAR / SAVE_VARS calls
LOCAL_SETTER            // sets _oopSetVarGlobal = false (this is the default on every method entry)

SET_SELFVAR(_range);            // saves _range using current _oopSetVarGlobal setting
SET_SELFVARG(_range);           // saves _range globally (public = true), ignoring _oopSetVarGlobal
SET_SELFVART(_range, _target);  // saves _range with explicit setVariable target (false, true, clientId, [ids])
```

#### Dynamic Field Name (String) Variant
If the field name is held in a string variable:

```sqf
SET_SELFSVAR("_range");             // uses _oopSetVarGlobal
SET_SELFSVART("_range", true);      // explicit target (use this instead of SET_SELFSVARG)
```

> **Known macro quirk:** Avoid `SET_SELFSVARG` (it has a typo in `classDefines.hpp` calling `SET_SELFVART` instead of `SET_SELFSVART`). Use `SET_SELFSVART(_fieldNameStr, true)` instead.

#### Refreshing a Field Mid-Method
If another script or remote sync may have updated a field while your method was running (e.g., after a `sleep` or `waitUntil` in a spawned method), re-read it from `_namespace` with `GET_SELFVAR`:

```sqf
_range = GET_SELFVAR("_range");
```

> **Known macro quirk:** Do **not** use `SELFVAR(...)` — its macro expansion mixes an unquoted identifier on the LHS with a string argument expected by `GET_SELFVAR`. Always write `_myField = GET_SELFVAR("_myField");`.

### Batch Persistence on Method Exit (`SAVE_VARS` / `SAVE_VAR`)

Instead of writing dozens of `SET_SELFVAR(...)` lines, you can instruct the dispatcher to persist fields automatically right after your method finishes:

#### Mode 1: Save All Referenced Fields (`SAVE_VARS`)

```sqf
PRIVATE SERVER METHOD("Init") {
    SAVE_VARS
    GLOBAL_SETTER

    _range = 1000;
    _active = true;
    _localCache = [];

    // Override locality for a single field:
    SAVE_VAR_LOCAL(_localCache);
};
```

When the method exits, every field referenced in the method (`_methodSelfFieldsVars`) is written to `_namespace` using `_oopSetVarGlobal`, except fields with a per-field override:

| Override Macro | Effect on Exit Save |
| :--- | :--- |
| `SAVE_VAR_GLOBAL(_field)` | Forces `target = true` for `_field` |
| `SAVE_VAR_LOCAL(_field)` | Forces `target = false` for `_field` |
| `SAVE_VAR_TARGET(_field, _target)` | Forces custom `setVariable` target (e.g. `[2, clientOwner]`) for `_field` |
| `SAVE_VAR_DEF(_field)` | Removes override; falls back to `_oopSetVarGlobal` |
| `DONT_SAVE_VARS` | Cancels exit saving completely (useful before an early error `exitWith`) |

#### Mode 2: Selective Save (`SAVE_VARS_DEF` + `SAVE_VAR`)

To save **only** specific fields while leaving other referenced fields untouched:

```sqf
PUBLIC METHOD("TogglePower") {
    SAVE_VARS_DEF          // REQUIRED! Switches save mode from false to selective (0)
    GLOBAL_SETTER

    _active = !_active;
    SAVE_VAR(_active);     // Only _active will be saved; _range (even if read below) won't be rewritten

    if (_range > 0) then {
        // ...
    };
};
```

You can remove a field from the selective save map with `DONT_SAVE_VAR(_field)`.

> **Common pitfall:** Calling `SAVE_VAR(_active)` **without** `SAVE_VARS_DEF` will **not save anything**, because `_oopSaveVars` remains `false` by default!

### Method Arguments & `NP_PARAMS`

In standard SQF, `params ["_range"]` automatically declares `_range` as a **brand-new `private` variable** in the current scope, **shadowing and severing** the auto-loaded class field `_range`! Even worse, if you didn't pass an argument, `params` resets it to `nil` or the param default, and `SAVE_VARS` will save the shadowed value or miss changes depending on scope nesting.

`TAG_OOP` solves this with **`NP_PARAMS`** (Non-Private Params):
- For every variable name that **already exists** in scope (i.e., your auto-loaded class fields), `NP_PARAMS` assigns directly into it without re-privatizing it.
- For any variable name that is `isNil` (i.e., temporary constructor-only parameters that are not fields), `NP_PARAMS` automatically calls `private` on it so it never leaks to outer scopes.

```sqf
PRIVATE SERVER METHOD("Init") {
    [
        ["_range", 500],          // existing FIELD -> writes directly into class field!
        ["_active", false],       // existing FIELD -> writes directly into class field!
        ["_notifyClients", true]  // NOT a field -> automatically privatized!
    ] NP_PARAMS;

    SAVE_VARS
    GLOBAL_SETTER

    if (_notifyClients) then {
        // ...
    };
    true
};
```

> **Alternative:** Outside constructors (or in hot methods where you want to avoid `NP_PARAMS`'s internal `call compile`), simply use standard SQF `params` with distinct parameter names (e.g., `params [["_newRange", 500]]; _range = _newRange; SET_SELFVAR(_range);`).

### Reading & Writing Fields Externally

#### Singleton Field Readers

> Note that `name` is an **unquoted identifier** (`_range`, not `"_range"`), because the macro calls `STR(name)`.

```sqf
// Expression returning the field value:
private _r = SOIVAR(_vehicle, "Radar", _range, 500);

// Declare a NEW private local variable with the same name as the field:
PR_SOIVAR_S(_vehicle, "Radar", _range, 500);

// Assign into an EXISTING variable (e.g., copying a field from one class into another class's field):
SOIVAR_S(_vehicle, "Radar", _range, 500);
```

#### Multi-Instance Field Readers

```sqf
// Expression returning the field value:
private _fov = OIVAR(_vehicle, "SensorChannel", _fov, _instId, 0.75);

// Declare a NEW private local variable:
PR_OIVAR_S(_vehicle, "SensorChannel", _fov, _instId, 0.75);

// Assign into an EXISTING variable:
OIVAR_S(_vehicle, "SensorChannel", _fov, _instId, 0.75);
```

#### Low-Level Functions (String Field Names & Cross-Addon Reads)

```sqf
// Read field (works across addons by passing the owning addon's PREFX as 6th arg):
private _val = [_namespace, "Radar", "_range", 500, -1, "MYMOD"] call TAG_OOP_fnc_getVar;

// Write field directly:
[_namespace, "Radar", "_range", 1200, true, -1, "MYMOD"] call TAG_OOP_fnc_setVar;
```

> **Cross-addon tip:** Macros like `CALL_OBJCLASS`, `SOIVAR`, and `OIVAR` inject `PREFIX_VAR` (`_ADDON_PREFX = SPREFX`), which resolves to the **calling** addon's `PREFX`. If Mod B wants to interact with Mod A's classes, Mod A should publish standard `MYMOD_fnc_*` wrapper functions (see [Example 3](#example-3-multi-instance-class--functional-api-facade)) rather than expecting Mod B to invoke raw OOP macros.

---

## 6. Complete Practical Examples

### Example 1: Global Singleton Service (`missionNamespace`)

A mission-wide registry tracking all active radar vehicles.

```sqf
// functions/Classes/MissionRegistry.sqf
PUBLIC GLOBAL SINGLETON_CLASS(MissionRegistry)

    PRIVATE GLOBAL FIELD ["_radars", []];

    PRIVATE SERVER METHOD("Init") {
        // Initialize fresh mutable array so default template is never mutated
        _radars = [];
        SET_SELFVARG(_radars);
        true
    };

    PUBLIC SERVER METHOD("Register") {
        params [["_vehicle", objNull]];
        if (isNull _vehicle) exitWith {false};

        _radars pushBackUnique _vehicle;
        SET_SELFVARG(_radars);
        true
    };

    PUBLIC SERVER METHOD("Unregister") {
        params [["_vehicle", objNull]];
        _radars = _radars - [_vehicle, objNull];
        SET_SELFVARG(_radars);
        true
    };

    PUBLIC LOCAL METHOD("GetAll") {
        _radars select {!isNull _x}
    };

CLASS_END
```

**Usage:**

```sqf
// In server preInit / postInit:
if (isServer) then {
    [[]] NEW_INSTANCE_GLOBAL("MissionRegistry", true);
};

// Register a radar from anywhere (server-executed):
["Register", [_veh], [2, false]] REMOTE_EXEC_OBJCLASS("MissionRegistry", missionNamespace);

// Read locally on any client:
private _allRadars = ["GetAll", []] CALL_CLASS("MissionRegistry");
```

---

### Example 2: Object-Attached Singleton with MP Sync

A `Radar` class attached directly onto a vehicle, using `SET_SELF_VAR`, `SET_VARS_PREFIX`, local vs. global fields, and targeted remote execution.

```sqf
// functions/Classes/Radar.sqf
PUBLIC GLOBAL SINGLETON_CLASS(Radar)

    SET_SELF_VAR("_vehicle");
    SET_VARS_PREFIX("_rad");

    PRIVATE GLOBAL FIELD ["_range", 500];
    PRIVATE GLOBAL FIELD ["_active", false];
    PRIVATE GLOBAL FIELD ["_mode", "AIR", [""]];
    PRIVATE LOCAL  FIELD ["_localSoundId", -1];

    PRIVATE SERVER METHOD("Init") {
        [
            ["_range", 500],
            ["_active", false],
            ["_mode", "AIR"]
        ] NP_PARAMS;

        SAVE_VARS
        GLOBAL_SETTER

        // Register ourselves in the global MissionRegistry singleton
        ["Register", [_vehicle]] CALL_CLASS("MissionRegistry");
        true
    };

    PUBLIC LOCAL GE METHOD("SetActive") {
        params [["_state", false]];
        if (_active isEqualTo _state) exitWith {false};

        _active = _state;
        SET_SELFVARG(_active);

        // Trigger local audio feedback on all clients (no JIP)
        ["OnPowerChanged", [_active], [0, false]] REMOTE_EXEC_OBJCLASS("Radar", _vehicle);
        true
    };

    PRIVATE LOCAL LE METHOD("OnPowerChanged") {
        params [["_state", false]];
        if (!hasInterface) exitWith {};

        if (_state) then {
            _vehicle say3D "MYMOD_RadarPowerOn";
        } else {
            _vehicle say3D "MYMOD_RadarPowerOff";
        };
    };

    PUBLIC LOCAL METHOD("GetStatus") {
        [_active, _range, _mode]
    };

    PUBLIC SERVER METHOD("Deinit") {
        ["Unregister", [_vehicle]] CALL_CLASS("MissionRegistry");
        _active = false;
        SET_SELFVARG(_active);
        true
    };

CLASS_END
```

**Usage:**

```sqf
// Initialize on server:
[_veh, [1500, true, "GROUND"]] NEW_OBJINSTANCE_GLOBAL("Radar", true);

// Toggle from a player action (global effect):
["SetActive", [false]] CALL_OBJCLASS("Radar", _veh);

// Read a single field without calling a method:
private _isOn = SOIVAR(_veh, "Radar", _active, false);
```

---

### Example 3: Multi-Instance Class + Functional API Facade

A `SensorChannel` class where a single vehicle can host **multiple independent channels** (e.g., Channel 1 = Daylight Optics, Channel 2 = Thermal Turret), exposed through clean functional wrappers (`MYMOD_fnc_*`) — ideal for complex multi-component entities such as vehicle sensors, turrets, or multi-screen monitors.

```sqf
// functions/Classes/SensorChannel.sqf
PUBLIC GLOBAL CLASS(SensorChannel)

    SET_SELF_VAR("_host");
    SET_VARS_PREFIX("_ch");

    PUBLIC  GLOBAL FIELD ["_label", "Channel"];
    PUBLIC  GLOBAL FIELD ["_fov", 0.75];
    PUBLIC  GLOBAL FIELD ["_tiMode", -1, [0, []]]; // accepts Number (-1) or Array ([0, 1])
    PRIVATE LOCAL  FIELD ["_lastPingTime", 0];

    PRIVATE SERVER METHOD("Init") {
        [
            ["_label", "Channel"],
            ["_fov", 0.75],
            ["_tiMode", -1]
        ] NP_PARAMS;

        SAVE_VARS
        GLOBAL_SETTER
        SAVE_VAR_LOCAL(_lastPingTime);

        _lastPingTime = diag_tickTime;
        true
    };

    PUBLIC LOCAL GE METHOD("SetFov") {
        params [["_newFov", 0.75], ["_syncTargets", true]];

        SAVE_VARS_DEF
        _fov = (_newFov max 0.05) min 1.2;
        SAVE_VAR(_fov);
        SAVE_VAR_TARGET(_fov, _syncTargets);

        _fov
    };

    PUBLIC LOCAL METHOD("Deinit") {
        // Manual cleanup: reset fields & remove instance ID from host tracking if needed
        _label = "";
        SET_SELFVARG(_label);
        true
    };

CLASS_END
```

#### Public Functional Facade (`functions/framework/`)

Expose simple, self-contained SQF functions for mission makers and other mods so they never need to include `classDefines.hpp` or know your internal class layout:

```sqf
// functions/framework/fn_createSensorChannel.sqf
#include "..\defines.hpp"
params [["_host", objNull], ["_label", "Channel"], ["_fov", 0.75], ["_tiMode", -1]];
if (isNull _host) exitWith {[-1, false]};

[_host, [_label, _fov, _tiMode]] NEW_OBJINSTANCE_GLOBAL("SensorChannel", true)
```

```sqf
// functions/framework/fn_setChannelFov.sqf
#include "..\defines.hpp"
params [["_host", objNull], ["_channelId", -1], ["_fov", 0.75]];
if (isNull _host || {_channelId < 1}) exitWith {-1};

["SetFov", [_fov]] CALL_OBJINSTANCE("SensorChannel", _channelId, _host)
```

```sqf
// Hot-path direct read macro (zero OOP dispatch overhead for EachFrame / Draw3D):
#define CH_GVAR(host, instId, var, def) ((host) getVariable [format ["MYMOD_ch_%1_%2", var, instId] I def])
// Usage inside EachFrame:
// private _fov = CH_GVAR(_host, _channelId, "fov", 0.75);
```

---

## 7. Pros & Cons (Honest Engineering Trade-Offs)

Choosing an architecture in SQF is always about matching the tool to the workload. Below is a candid engineering breakdown based directly on `TAG_OOP`'s implementation.

### Advantages (Pros)

1. **Native Arma 3 Entity Binding (Zero External GC):**
   Instances live directly on Arma Objects, Groups, Displays, Controls, or `missionNamespace`. When an object is deleted, its state disappears with it — no leaked global tables or background cleanup sweeps needed for deleted vehicles/units.
2. **True Multi-Instance Composition on a Single Object:**
   Using `SET_VARS_PREFIX` + auto-incremented `_instanceIndex`, a single vehicle or prop can simultaneously host multiple classes (e.g., `MonitorHost` + `Monitor` + `DisplayHandler`) and multiple instances of each without variable collisions.
3. **Selective Field Loading (Compile-Time Analysis):**
   Methods only load and validate the fields they actually reference rather than copying an entire object's field table on every call.
4. **Built-In Runtime Type Safety (With Escape Hatch):**
   `validateFieldType` protects methods from corrupted or unexpected `setVariable` types with graceful fallback to default values, while `VOLATILE FIELD` lets polymorphic fields opt out cleanly.
5. **Multiplayer-First Design:**
   - Compiled method code lives once in `missionNamespace` on each machine; global instances only replicate tiny variable-name pointers.
   - Granular replication per field (`SET_SELFVAR`, `SET_SELFVARG`, `SET_SELFVART`, `SAVE_VAR_TARGET`) prevents unnecessary broadcast traffic (e.g., sending updates only to active viewers + server).
   - First-class JIP-capable remote method execution (`REMOTE_EXEC_OBJCLASS` / `REMOTE_EXEC_OBJINSTANCE`) built on reliable CBA events.
6. **Addon Isolation & Production Caching:**
   `PREFX`-scoped class registry names prevent inter-mod collisions, and `parsingNamespace` caching eliminates redundant class compilation across mission restarts in `FINAL` builds.
7. **Natural Nested `CALL_SELF` Semantics:**
   Helper methods called via `CALL_SELF` on the same class/namespace see uncommitted local field changes without redundant `getVariable`/`setVariable` round-trips.
8. **Readable, Self-Documenting Structure:**
   `SET_SELF_VAR`, `FIELD`, `METHOD`, and semantic locality/access tags (`PUBLIC`, `PRIVATE`, `LOCAL`, `GLOBAL`, `SERVER`, `LE`, `GE`) make complex 1,000+ line multiplayer entities dramatically easier to maintain than scattered `fn_*.sqf` files with magic `getVariable` string keys.

### Limitations, Costs & Caveats (Cons)

1. **Runtime `call compile` Overhead — Unsuitable for Per-Frame Hot Paths:**
   Inside `TAG_OOP_fnc_callClassInstance`:
   - **Every loaded field** executes `call compile (format [...])` once on method entry.
   - A custom `SET_SELF_VAR` executes an additional `call compile`.
   - `NP_PARAMS` executes `call compile` once per parameter.
   - `SET_SELFSVART` (used internally by `SAVE_VARS`) executes `call compile` per saved field.
   
   **Impact:** Totally negligible for user actions, UI events, initialization, and state changes (tens of calls per second), **but far too heavy for `EachFrame` / `Draw3D` loops or tight `forEach` iterations over hundreds of objects**. Always read variables directly via `getVariable` macros inside per-frame loops (see [Section 8](#8-performance-guidelines--best-practices)).

2. **No Inheritance, Interfaces, or Polymorphism:**
   `TAG_OOP` is a **flat, composition-only** class system. There is no `EXTENDS`, no `SUPER`, no abstract base classes, and no dynamic method overriding. Reuse is achieved via composition (attaching multiple classes to the same object or holding references to helper instances) and functional utilities.

3. **No Built-In Destructor / Automatic Instance Deletion:**
   There is no `DELETE_INSTANCE` macro. If you dynamically create and destroy many multi-instance objects on the *same* persistent entity (like `missionNamespace` or a permanent base object), you must write a manual `Deinit` method to reset fields and clean up instance metadata/IDs yourself.

4. **Substring-Based Field Detection False Positives:**
   Because compile-time analysis checks `(toLower _fieldName) in (toLower str _method)`:
   - Declaring a short field like `_pos` or `_id` will cause it to be loaded in **every method** that happens to mention `_position`, `_idList`, or even `"_pos"` inside a string literal!
   - With `SAVE_VARS`, a falsely matched field would also be written back unnecessarily on method exit.
   - **Mitigation:** Always give fields distinct, descriptive names (e.g., `_radarPos`, `_channelUid`), and avoid short ambiguous stems.

5. **Access & Locality Modifiers Are Purely Semantic (Not Enforced):**
   `PUBLIC`, `PRIVATE`, `LOCAL`, `GLOBAL`, `SERVER`, `LE`, `GE`, `LA`, `GA` expand to empty tokens. Nothing prevents external code from calling a `PRIVATE` method or calling a `SERVER` method on a client unless you add explicit runtime guards (`if (!isServer) exitWith {};`) and route external callers through a functional API facade.

6. **Easy-to-Hit Beginner Footguns:**
   - **Forgetting to persist:** Assigning `_field = _val;` without `SET_SELFVAR*` or `SAVE_VARS` discards the change when the method returns.
   - **`SAVE_VAR` without `SAVE_VARS_DEF`:** Calling `SAVE_VAR(_x)` alone does nothing unless `SAVE_VARS_DEF` is also present in the method.
   - **Shadowing fields with `params`:** Standard SQF `params ["_myField"]` shadows the class field with a new private variable; use `NP_PARAMS` or different parameter names (e.g., `_myFieldArg`).
   - **Mutating unsaved default containers:** Pushing into an unsaved default `Array` or `HashMap` mutates the class's default template reference; always initialize fresh containers in `"Init"`.

7. **Network Weight of Global Instantiation:**
   Calling `NEW_OBJINSTANCE_GLOBAL("Class", true)` executes roughly **10+ global `setVariable` calls plus 1 per method** on `_namespace`, plus global instance registry updates via `pushBackNet`.
   - **Good fit:** Long-lived domain entities (vehicles, monitors, operators, turrets, bases, mission services).
   - **Bad fit:** High-frequency transient objects (bullets, particles, temporary projectiles, per-frame structs).

8. **Known Minor Engine & Macro Quirks:**
   - **Cross-instance nested calls on the same object:** `_doPrivateVars` in `callClassInstance` checks `(_parentCallerClass != _currentCalledClassName) || (_parentCallerNamespace != _currentCallerNamespace)` without checking `_instanceIndex`. Calling a method on *Instance #2* of class `Foo` on `_obj` synchronously from inside *Instance #1* of class `Foo` on the **same** `_obj` will skip re-fetching fields already loaded by Instance #1! Avoid synchronous cross-instance calls of the same multi-instance class on the same object (or dispatch via `spawn` / pass data explicitly).
   - **`SET_SELFSVARG` typo:** Expands to `SET_SELFVART(name, true)` instead of `SET_SELFSVART(name, true)`. Use `SET_SELFSVART(name, true)`.
   - **`SELFVAR(name)` mismatch:** Expands to `name = GET_SELFVAR(name); name` where LHS needs an identifier and RHS needs a string. Use `_x = GET_SELFVAR("_x");`.
   - **Custom `_globalNamespace` limitation:** While `newInstance` accepts a `_globalNamespace` parameter (`uiNamespace`, `parsingNamespace`, etc.), `callClassInstance` resolves compiled methods from `OOP_GLOBAL_NAMESPACE` (hardcoded to `missionNamespace`). Keep `_globalNamespace` at its default `missionNamespace`.
   - **Preprocessor commas in macro args:** Because SQF preprocessor macros split arguments on raw commas, use `TAG_EFL`'s `I` macro (defined as `#define I ,`) if passing array literals inside nested macro arguments.
   - **External dependency footprint:** Out of the box, `TAG_OOP` depends on `TAG_EFL` alongside `CBA_A3`. However, the coupling to `TAG_EFL` is very small and can be removed completely in ~100 lines (see [Section 10](#10-removing-the-tag_efl-dependency-standalone-mode)).

---

## 8. Performance Guidelines & Best Practices

### The Hybrid Pattern (Recommended Production Architecture)

The most effective way to use `TAG_OOP` in a real Arma 3 mod is a **three-layer architecture**:

| Layer | Responsibility | Implementation Style | Frequency |
| :--- | :--- | :--- | :--- |
| **1. Public Facade (`MYMOD_fnc_*`)** | External API for mission scripts, Eden modules, UI actions, other mods | Standard SQF functions calling OOP macros | Event-driven |
| **2. Domain Model (`Classes/*.sqf`)** | State transitions, lifecycle, validation, MP sync, business logic | `TAG_OOP` classes & methods | Low–medium frequency |
| **3. Hot-Path Loops (`EachFrame` / `Draw3D`)** | Camera updates, HUD rendering, distance checks, per-frame polling | Direct `getVariable` macros matching OOP field names (`<PREFX><varsPrefix><fieldName>_<instId>`, e.g., `MYMOD_ch_fov_1`) | 60+ Hz |

### Practical Checklist

- **Keep hot paths OOP-free:** Never invoke `CALL_OBJCLASS` or `CALL_OBJINSTANCE` inside `addMissionEventHandler ["EachFrame", ...]` or `Draw3D`. Read the underlying namespace variable directly with a macro (like `CH_GVAR` shown in [Example 3](#example-3-multi-instance-class--functional-api-facade)).
- **Use distinctive field names:** Avoid `_id`, `_pos`, `_dir`, `_obj`, `_val`, `_var`. Prefer `_turretIndex`, `_camPos`, `_radarDir`, `_monitorObj` to prevent substring false positives in `_methodSelfFields`.
- **Always set `SET_VARS_PREFIX` when sharing host objects:** If an object can ever hold more than one class, give each class a short unique prefix (`"_dh"`, `"_rad"`, `"_turret"`).
- **Initialize mutable collections in `"Init"`:** Explicitly assign `_myArr = [];` / `_myMap = createHashMap;` and save them during `"Init"`.
- **Use targeted replication over blind broadcasts:** When only specific players need a field update (e.g., crew inside a vehicle or viewers of a screen), pass an array of owner IDs (`[2, _owner1, _owner2]`) to `SET_SELFVART` / `SAVE_VAR_TARGET` instead of `true`.
- **Prefer `SET_SELFVAR` over `SAVE_VARS` in small methods:** If a method reads 8 fields and modifies only 1, `SET_SELFVAR(_changedField)` writes 1 variable instead of 8 (or use `SAVE_VARS_DEF` + `SAVE_VAR(_changedField)`).
- **Guard `SERVER` methods explicitly:** Add `if (!isServer) exitWith {false};` inside critical `SERVER` methods rather than relying solely on the semantic annotation.
- **Avoid `NEW_OBJINSTANCE_GLOBAL` in loops for short-lived entities:** Instantiate global OOP objects only for persistent game entities.

---

## 9. Debugging, Caching & Exception Reference

### Exception Codes (`TAG_OOP_fnc_raiseException`)

When `TAG_OOP` encounters an invalid call or broken class definition, it logs a formatted diagnostic line to the RPT via `DLOG` containing the error ID, namespace, instance name, method name, arguments, and parent caller class/method stack:

```text
[DLOG:TAG_OOP]  ... :: TAG_OOP EXCEPTION: 5 | DATA : _namespace: ...; _instanceName: ...; _methodName: ...; _parentCallerClass: ...; _parentCallerMethodName: ...
```

| Code | Constant | Cause & Fix |
| :---: | :--- | :--- |
| `0` | `EXCEPTION_CLASS_DONT_EXISTS` | `newInstance` was called for a class not registered in `missionNamespace` (or `parsingNamespace` cache). Ensure `compileClasses` ran on this machine and `PREFX` matches. |
| `1` | `EXCEPTION_NON_NAMESPACE` | Target `_namespace` failed `IS_VALID_SELF_NAMESPACE` (e.g., `nil`, `""`, or invalid type passed instead of an `Object` / `missionNamespace`). |
| `2` | `EXCEPTION_NO_CLASSNAME` | Corrupted class map missing `"classname"` key. |
| `3` | `EXCEPTION_NO_FIELDS` | Corrupted class map missing `"fields"` key. |
| `4` | `EXCEPTION_NO_METHODS` | Corrupted class map missing `"methods"` key. |
| `5` | `EXCEPTION_METHOD_DONT_EXISTS` | Method descriptor `<instanceName>_<methodName>` not found on `_namespace`. Common causes: typo in method name, missing `"Init"` method, calling before `NEW_OBJINSTANCE` ran on this machine, or wrong `_instanceId`. |
| `6` | `EXCEPTION_METHOD_FUNC_DONT_EXISTS` | Method descriptor existed on `_namespace`, but the compiled code variable was missing in `missionNamespace`. Usually means classes were compiled on the server but **not** on the client! |
| `7` | `EXCEPTION_SELF_VAR_NOT_STRING` | `SET_SELF_VAR(...)` was given a non-string value. Pass a quoted local variable name like `SET_SELF_VAR("_vehicle")`. |

### Managing the Class Cache During Development

In packed `FINAL` builds, `TAG_OOP_cacheClasses` defaults to `true` in `parsingNamespace`. If you hot-reload scripts in the Eden Editor or Debug Console and want classes to recompile cleanly:

```sqf
// Disable class caching for the current Arma 3 session:
parsingNamespace setVariable ["TAG_OOP_cacheClasses", false];

// Clear the entire class cache:
[] call TAG_OOP_fnc_clearClassesCache;

// Or clear a single class from the cache (using your addon's PREFX or full registry name):
["TAG_OOP_CLASS_MYMOD_Radar"] call TAG_OOP_fnc_clearClassesCache;

// Re-run your class compiler:
call MYMOD_fnc_compileClasses;
```

To force a restore of all cached classes manually into `missionNamespace`:

```sqf
call TAG_OOP_fnc_restoreAllCachedClasses;
```

### Build Flags (`OOP/includes/options.hpp`)

| Flag | Purpose |
| :--- | :--- |
| `FINAL` | Enables `compileFinal` on OOP core functions and defaults `TAG_OOP_cacheClasses` to `true`. |
| `DEV` | Switches includes to local mission-folder development paths instead of packed `\z\tag\addons\...` paths; disables class caching by default. |
| `ADDON` | Marks addon build mode. |
| `DIAG_NET` | Enables `TAG_EFL` network diagnostics macros (`testsMacros.hpp`). |


---

## 10. Removing the `TAG_EFL` Dependency (Standalone Mode)

If you want to use `TAG_OOP` in a project without shipping or depending on `TAG_EFL` ([Extended Function Library](https://github.com/VaZaR00/arma3-extended-functions-library)), you can decouple it completely in just a few minutes. After removing `TAG_EFL`, **`TAG_OOP` depends only on `CBA_A3` (`cba_common`) and `A3_Functions_F`**, with **zero loss of OOP functionality**.

### What `TAG_OOP` Actually Uses From `TAG_EFL`

The coupling between `TAG_OOP` and `TAG_EFL` is limited to four small areas:

| Category | EFL Files / Symbols Used | Purpose in `TAG_OOP` |
| :--- | :--- | :--- |
| **1. Config & includes** | `"TAG_EFL"` in `config.cpp`, `EFL_PREFX`, `EFL_FUNC`, `defines.hpp` | Addon dependency & include chain |
| **2. Utility macros** | ~20 short macros from `EFL/includes/defines/generic.hpp` | Stringification (`STR`, `SPREFX`), nil-safety (`_NIL`, `IF_NIL`, `NIL_DEF`), XEH paths, and RPT logging (`DLOG`, `VARS_STR`) |
| **3. Function loader** | `EFL/functions/fnc_prepFunc.sqf` + `COMPILE_FINAL.sqf` (~50 lines total) | Compiles `fn_initCBAEvents.sqf` and `compileFinal`s `CFUNC(...)` functions in `XEH_prep.sqf` |
| **4. Runtime helpers** | `EFL_fnc_remoteEvent` and `EFL_fnc_pushBackNet` *(only 2 functions!)* | Routes `REMOTE_EXEC_OBJ*` via CBA events and appends instance IDs/names to tracking arrays |

> **Note:** `fn_compile.sqf` also declares `CFUNC(RemoteExec)` and `CFUNC(pushBackGlobal)` pass-through wrappers, but neither is called internally anywhere in `TAG_OOP`.

---

### Step 1: Remove `TAG_EFL` From Config & Headers

1. **`OOP/config.cpp`** — remove `"TAG_EFL"` from `requiredAddons[]`:
   ```cpp
   requiredAddons[] = {
       "cba_common",
       "A3_Functions_F"
   };
   ```
2. **`OOP/includes/main.hpp`** — remove `#define EFL_PREFX TAG_EFL`:
   ```cpp
   #define PREFX TAG_OOP
   #define OOP_PREFX PREFX

   #define ADDON_PATH z\tag\addons\##PREFX##\functions
   #ifdef DEV
   #define ADDON_PATH mods\OOP_proj\OOP\functions
   #endif
   ```
3. **`OOP/includes/defines.hpp`** — replace the EFL `#include` block with your new local macro header (created in Step 2):
   ```cpp
   #include "options.hpp"
   #include "standaloneMacros.hpp"
   #include "main.hpp"
   #include "classDefines.hpp"
   ```
4. **`OOP/functions/modDefines.hpp`** — remove `#define EFL_FUNC(f) TRIPLE(EFL_PREFX,_fnc_,f)`.

---

### Step 2: Add a Minimal `standaloneMacros.hpp`

Create `OOP/includes/standaloneMacros.hpp` containing only the ~20 base macros actually referenced by `TAG_OOP` and `classDefines.hpp`:

```cpp
// OOP/includes/standaloneMacros.hpp

// Token & prefix helpers
#define STR(s) #s
#define DOUBLE(a,b) a##b
#define TRIPLE(a,b,c) a##b##c
#define I ,

#define SPREFX STR(PREFX)
#define PREF_ PREFX##_
#define SPREF_ STR(PREF_)
#define PREF_FNC PREFX##_fnc_
#define FUNC(f) PREF_FNC##f
#define SFUNC_NAME(name) (STR(PREF_FNC) + name)
#define VAR_PREFIX (if (isNil "_ADDON_PREFX") then {SPREFX} else {_ADDON_PREFX})

// XEH & CfgFunctions path helpers
#define FUNC_PATH_JOIN(path) ADDON_PATH\##path
#define FUNC_PATH(path) STR(FUNC_PATH_JOIN(path))
#define CALL_FUNC_XEH(f) STR(call compileScript ['FUNC_PATH_JOIN(f)'])
#define DO_FUNC_RECOMPILE recompile = 1;
#define FUNC_PRE_START preStart = 1;

// Function collector macro (used with FINAL compilation in XEH_prep.sqf)
#define CFUNC(f) _cFuncs pushBack [STR(DOUBLE(_,f)), STR(FUNC(f))]; private DOUBLE(_,f)

// Nil-safety helpers
#define _NIL(var) (if !(isNil STR(var)) then {var})
#define IF_NIL(v, d) (if (isNil STR(v)) then {d} else {v})
#define NIL_DEF _NIL(_def)

// Diagnostic logging (used in raiseException)
#define VARS_STR call { \
    if !(_this isEqualType []) then {_this = ["", _this]}; \
    params ["_txt", ["_varstr", ""]]; \
    if (_varstr isEqualTo "") then {_varstr = _txt}; \
    private _ar = _varstr splitString (",;.     " + endl); \
    private _arvs = _ar apply { \
        private _val = call compile format ["if !(isNil '%1') then {%1}", _x]; \
        if (isNil "_val") then {""} else {format ["%1: %2", _x, _val]} \
    }; \
    _txt + "  :  " + (_arvs joinString "; ") \
}
#define DLOG call {diag_log text format ["[DLOG:%3] %2 :: %1", _this, serverTime, SPREFX]}
```

---

### Step 3: Inline the Function Loader in `XEH_prep.sqf`

`OOP/functions/XEH_prep.sqf` only includes `fnc_prepFunc.sqf` and `COMPILE_FINAL.sqf` from EFL to compile `fn_initCBAEvents.sqf` and finalize the `CFUNC(...)` entries in `fn_compile.sqf`. Replace `OOP/functions/XEH_prep.sqf` with this self-contained version:

```sqf
// OOP/functions/XEH_prep.sqf
#include "defines.hpp"

#define FOLDER_PATH(path) _path = STR(path);
#define PREP(name) [STR(name), _path] call _compileFunc;

#ifdef FINAL
    #define COMPILE_C compileFinal
#else
    #define COMPILE_C compile
#endif

private _cFuncs = [];
private _path = "";

private _compileFunc = {
    params ["_name", ["_folderPath", ""]];
    if (_folderPath != "") then {_folderPath = _folderPath + "\";};

    private _funcName = SFUNC_NAME(_name);

    #ifdef FINAL
        private _cached = uiNamespace getVariable _funcName;
        if !(isNil "_cached") exitWith {
            missionNamespace setVariable [_funcName, _cached];
        };
    #endif

    private _funcPath = format ["%1\%2fn_%3.sqf", STR(ADDON_PATH), _folderPath, _name];
    private _scriptStr = preprocessFileLineNumbers _funcPath;
    private _funcStr = format [
        "private _fnc_scriptNameParent = if (isNil '_fnc_scriptName') then {'%1'} else {_fnc_scriptName}; private _fnc_scriptName = '%1'; scriptName _fnc_scriptName; %2",
        _funcName,
        _scriptStr
    ];
    private _compiled = COMPILE_C _funcStr;

    missionNamespace setVariable [_funcName, _compiled];
    uiNamespace setVariable [_funcName, _compiled];
};

#include "PREP.hpp"
#include "fn_compile.sqf"

#ifdef FINAL
{
    _x params ["_funcVar", "_funcName"];
    private _compiled = COMPILE_C (call COMPILE_C _funcVar);
    missionNamespace setVariable [_funcName, _compiled];
    uiNamespace setVariable [_funcName, _compiled];
} forEach _cFuncs;
#endif
```

---

### Step 4: Replace `RemoteEvent` and `pushBackNet` in `fn_compile.sqf`

In `OOP/functions/fn_compile.sqf` (near lines 525–546), replace the four `EFL_FUNC(...)` pass-throughs (`RemoteExec`, `RemoteEvent`, `pushBackGlobal`, `pushBackNet`).

#### 1. Standalone `CFUNC(RemoteEvent)` (CBA-only)

This ~25-line dispatcher preserves 100% of `REMOTE_EXEC_OBJCLASS` / `REMOTE_EXEC_OBJINSTANCE` routing behavior using standard `CBA_fnc_*Event` functions:

```sqf
CFUNC(RemoteEvent) = {
    params ["_eventName", ["_args", []], ["_target", false], ["_jip", false]];

    if (_target in [false, clientOwner]) exitWith {
        [_eventName, _args] call CBA_fnc_localEvent;
    };
    if (_target isEqualTo 2) exitWith {
        [_eventName, _args] call CBA_fnc_serverEvent;
    };
    if (_target isEqualTo true) exitWith {
        if !(_jip isEqualTypeAny ["", objNull]) then {_jip = "";};
        [_eventName, _args, _NIL(_jip)] call CBA_fnc_globalEventJIP;
    };
    if (_target isEqualTo 0) exitWith {
        [_eventName, _args] call CBA_fnc_globalEvent;
    };
    if (_target isEqualType 1) exitWith {
        [_eventName, _args, _target] call CBA_fnc_ownerEvent;
    };
    if (_target isEqualType objNull) exitWith {
        [_eventName, _args, _target] call CBA_fnc_targetEvent;
    };
    if (_target isEqualType []) exitWith {
        {
            [_eventName, _args, _x] call FUNC(RemoteEvent);
        } forEach _target;
    };
    [_eventName, _args] call CBA_fnc_localEvent;
};
```

#### 2. Standalone `CFUNC(pushBackNet)` — Choose Option A or Option B

**Option A (Recommended — CBA delta-sync, identical MP safety to EFL):**  
Register a tiny event handler in `OOP/functions/fn_initCBAEvents.sqf` alongside `callClassInstance`:

```sqf
// OOP/functions/fn_initCBAEvents.sqf
[OOP_SPREF(pushBack), {
    params ["_namespace", "_varname", "_element", ["_unique", true]];
    if !(_namespace isEqualTypeAny [objNull, missionNamespace, grpNull, locationNull, displayNull, controlNull, teamMemberNull, taskNull]) exitWith {};
    private _array = _namespace getVariable [_varname, []];
    if (_unique) then {
        _array pushBackUnique _element;
    } else {
        _array pushBack _element;
    };
    _namespace setVariable [_varname, _array];
}] call CBA_fnc_addEventHandler;
```

Then implement `CFUNC(pushBackNet)` in `OOP/functions/fn_compile.sqf`:

```sqf
CFUNC(pushBackNet) = {
    params ["_namespace", "_varname", "_element", ["_unique", true], ["_callEH", false], ["_target", true], ["_jip", true]];
    if (isNil "_element") exitWith {};
    [OOP_SPREF(pushBack), [_namespace, _varname, _element, _unique], _target, _jip] call FUNC(RemoteEvent);
};
```

**Option B (Simplest — pure `setVariable`, no extra CBA event):**  
If all global instances are created from a single authority (e.g., always on the server), you can replace `CFUNC(pushBackNet)` with 6 lines and leave `fn_initCBAEvents.sqf` untouched:

```sqf
CFUNC(pushBackNet) = {
    params ["_namespace", "_varname", "_element", ["_unique", true], ["_callEH", false], ["_target", false]];
    if (isNil "_element") exitWith {};
    private _array = +(_namespace getVariable [_varname, []]);
    if (_unique) then {_array pushBackUnique _element} else {_array pushBack _element};
    _namespace setVariable [_varname, _array, _target];
};
```

> **Trade-off between Option A and B:** Option A appends incrementally on each client (no lost updates if two machines instantiate concurrently, and avoids re-transmitting the entire global instance array on every new instance). Option B is simpler and uses native `setVariable` JIP state directly, making it ideal when only the server creates global instances.

#### 3. Delete Unused EFL Pass-Throughs

Remove `CFUNC(RemoteExec)` and `CFUNC(pushBackGlobal)` from `fn_compile.sqf` (unless your own scripts call them directly).

---

### Step 5: Update Consumer Addons

In any consumer mod (`MYMOD`) using standalone `TAG_OOP`:
1. Remove `"TAG_EFL"` from `requiredAddons[]` in `MYMOD/config.cpp` (keep `"cba_common"`, `"A3_Functions_F"`, `"TAG_OOP"`).
2. Remove `#define EFL_PREF TAG_EFL` from `MYMOD/includes/main.hpp`.
3. In `MYMOD/includes/defines.hpp`, include `standaloneMacros.hpp` from `TAG_OOP` instead of `TAG_EFL`'s `defines.hpp`:
   ```cpp
   #include "\z\tag\addons\tag_oop\includes\standaloneMacros.hpp"
   #include "main.hpp"
   ```

> **What about removing `CBA_A3` as well?**  
> `TAG_OOP` only uses `CBA_A3` for two things: `Extended_PreStart_EventHandlers` / `Extended_PreInit_EventHandlers` (which can be replaced by Arma's native `CfgFunctions` `preStart = 1` / `preInit = 1` — already templated in `OOP/includes/CfgFunctions.hpp`) and `CBA_fnc_*Event` inside `RemoteEvent` (which can be replaced with native `remoteExecCall` + `CfgRemoteExec` whitelisting). Keeping `CBA_A3` is strongly recommended for multiplayer mods, however, because CBA events require no `CfgRemoteExec` configuration and handle JIP IDs cleanly.
