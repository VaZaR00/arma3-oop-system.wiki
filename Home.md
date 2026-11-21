# Arma 3 SQF OOP System — Developer Guide

**SQF OOP (`TAG_OOP`)** is a lightweight, standalone, namespace-backed Object-Oriented Programming macro DSL and runtime for Arma 3 SQF. Originally built to power the **Camera Feed Monitors** addon, it is structured as a self-contained, tag-agnostic module (`TAG_OOP`) that any Arma 3 mod or mission developer can adopt to organize complex stateful, multiplayer-aware SQF systems into clean classes, instances, fields, and methods.

> **Target audience:** Arma 3 SQF developers and mod authors evaluating or integrating `TAG_OOP` into their own projects.  
> **Dependencies:** `CBA_A3` (`cba_common`) and `A3_Functions_F` only (zero additional library dependencies).

> **Note on `TAG`:** The OOP addon does **not** require a fixed prefix — the addon tag can be **anything you choose** (configured via `PREFX`, `OOP_PREFX`, and `ADDON_PATH` in `OOP/includes/main.hpp`).  
> Throughout this guide, **`TAG`** (e.g., `TAG_OOP`, `\z\tag\addons\tag_oop\...`) is used as a placeholder for that addon prefix. Replace `TAG` with whatever tag your OOP PBO is built with (for example, `MYTAG_OOP`, or `CFM_OOP` if depending on an existing build). Consumer mod examples use `MYMOD` as their own `PREFX`; if you bundle OOP under your own mod's tag, `TAG` and `MYMOD` will simply be the same prefix.

---

## Table of Contents

1. [Overview & Architecture](#1-overview--architecture)
   - [Dependency Stack](#dependency-stack)
   - [Design Philosophy](#design-philosophy)
   - [How Classes, Instances, and Fields Are Stored](#how-classes-instances-and-fields-are-stored)
   - [Compile-Time Token Analysis & Precompilation](#compile-time-token-analysis--precompilation)
   - [Runtime `DEV` vs. Production Mode & Class Caching](#runtime-dev-vs-production-mode--class-caching)
2. [Getting Started & Mod Integration](#2-getting-started--mod-integration)
   - [Configuring the Library Tag (`TAG`)](#configuring-the-library-tag-tag)
   - [Addon Dependencies (`CfgPatches`)](#addon-dependencies-cfgpatches)
   - [Header & Macro Configuration](#header--macro-configuration)
   - [Compiling Your Classes](#compiling-your-classes)
3. [Defining Classes](#3-defining-classes)
   - [Singleton vs. Multi-Instance Classes](#singleton-vs-multi-instance-classes)
   - [Self Alias & Variable Prefixing](#self-alias--variable-prefixing)
   - [Fields, Defaults & Runtime Type Validation](#fields-defaults--runtime-type-validation)
   - [Methods, `"Init"` Constructor & `"Deinit"` Destructor](#methods-init-constructor--deinit-destructor)
   - [Built-In Context Variables Inside Methods](#built-in-context-variables-inside-methods)
   - [Semantic Access & Locality Annotations](#semantic-access--locality-annotations)
4. [Creating, Calling, Deleting & Remote-Executing Instances](#4-creating-calling-deleting--remote-executing-instances)
   - [Supported Target Namespaces](#supported-target-namespaces)
   - [Instantiation Macros & Return Values](#instantiation-macros--return-values)
   - [Deleting Instances (`DELETE_*`)](#deleting-instances-delete_)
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
9. [Debugging, `devMode`, Caching & Exception Reference](#9-debugging-devmode-caching--exception-reference)

---

## 1. Overview & Architecture

### Dependency Stack

```text
+---------------------------------------------------------------+
|  Your Addon / Mission (PREFX = MYMOD)                         |
|  - Defines classes via classDefines.hpp (self-contained!)     |
|  - Exposes public MYMOD_fnc_* API wrappers                    |
+------------------------------+--------------------------------+
                               | uses macros & runtime calls
                               v
+---------------------------------------------------------------+
|  TAG_OOP  (OOP_PREFX = TAG_OOP)                               |
|  - Class compiler (precompiled loaders/savers, 0 runtime      |
|    call compile), instance lifecycle & method dispatcher      |
|  - Native isEqualType/Any validation & parsingNamespace cache |
|  - Runtime TAG_OOP_devMode toggle (Prod vs. Dev diagnostics)  |
|  - CBA events: callClassInstance, pushBack, removeFromArray   |
+------------------------------+--------------------------------+
                               |
                               v
+---------------------------------------------------------------+
|  CBA_A3 (cba_common)  +  Arma 3 Engine (A3_Functions_F)       |
+---------------------------------------------------------------+
```

### Design Philosophy

SQF has no native class syntax. `TAG_OOP` takes the **native namespace attachment** approach:
- Every instance lives directly inside an existing Arma 3 namespace (most commonly a game `Object` or `missionNamespace`).
- When Arma deletes an `Object` (e.g., via `deleteVehicle`), all instance data attached to that object disappears automatically — no external garbage collector is required.
- Multiple classes — and even **multiple instances of the same class** — can coexist cleanly on the same `Object` using variable prefixes (`SET_VARS_PREFIX`) and auto-incremented instance IDs.
- **Multiplayer is a first-class concern:** compiled classes and precompiled field loaders/savers live locally in `missionNamespace` on every machine. Creating a global instance writes **only 1 tiny metadata tuple** for singletons (or **2 lightweight writes** for multi-instance classes) — **zero compiled code is ever transmitted over the network**.

### How Classes, Instances, and Fields Are Stored

Understanding the exact variable layout makes debugging and writing high-performance hot-path readers effortless.

Assuming your consumer addon defines `#define PREFX MYMOD`, the OOP addon uses tag `TAG` (`OOP_PREFX = TAG_OOP`), and you define a class `Radar` with `SET_VARS_PREFIX("_rad")` and `FIELD ["_range", 500]`:

| Concept | Storage Location | Naming Pattern | Example |
| :--- | :--- | :--- | :--- |
| **Class Registry Entry** | `missionNamespace` | `TAG_OOP_CLASS_<PREFX>_<ClassName>` | `TAG_OOP_CLASS_MYMOD_Radar` |
| **Compiled Method Code** | `missionNamespace` | `<ClassRegistryName>_<MethodName>` | `TAG_OOP_CLASS_MYMOD_Radar_Scan` |
| **Singleton Instance Marker** | Target `_namespace` | `<ClassRegistryName>_instance` | `["Radar", -1, "MYMOD"]` |
| **Multi-Instance Marker** | Target `_namespace` | `<ClassRegistryName>_instance_<ID>` | `["Radar", 1, "MYMOD"]` |
| **Singleton Field Variable** | Target `_namespace` | `<PREFX><varsPrefix><fieldName>` | `MYMOD_rad_range` |
| **Multi-Instance Field Variable** | Target `_namespace` | `<PREFX><varsPrefix><fieldName>_<ID>` | `MYMOD_rad_range_1` |
| **Multi-Instance ID List** | Target `_namespace` | `TAG_OOP_class_<ClassRegistryName>_InstanceIds` | `[1, 2, 3]` |
| **Namespace Instance List** *(DEV only)* | Target `_namespace` (local) | `TAG_OOP_namespaceClassesInstances` | `["TAG_OOP_CLASS_MYMOD_Radar_instance_1", ...]` |
| **Global Instance Registry** *(DEV only)* | `missionNamespace` (local) | `TAG_OOP_CLASS_instances` | `["TAG_OOP_CLASS_MYMOD_Radar_instance_1_1", ...]` |

Because every class registry name and field variable is automatically prefixed with your addon's `PREFX`, **two independent mods can both define a class named `Controller` or `Monitor` without colliding**.

### Compile-Time Token Analysis & Precompilation

When a class is compiled (`TAG_OOP_fnc_class`), each method is analyzed **once**:
1. **Exact identifier-token detection:** The method body string is tokenized by all non-identifier ASCII delimiters into a `HashMap` (`_methodTokens`), and each declared field is matched via exact $O(1)$ lookup `(toLower _fieldName) in _methodTokens`. Short names like `_pos` will **not** falsely match `_position` or `_posX`.
2. **Precompiled loader & saver code:** For every method, `TAG_OOP_fnc_class` compiles a dedicated `_loadCode` block (fetching only the fields referenced by that method, performing native C++ `isEqualType` / `isEqualTypeAny` validation, and deep-copying mutable `Array`/`HashMap` defaults) and a dedicated `_saveCode` block (for `SAVE_VARS` / `SAVE_VAR`), plus a single precompiled `_selfVarCode` block for `SET_SELF_VAR`.
3. **Zero runtime `call compile`:** When methods execute at runtime (`TAG_OOP_fnc_callClassInstance`), they simply invoke the precompiled `Code` blocks directly — no `format` and no `call compile` per field!

### Runtime `DEV` vs. Production Mode & Class Caching

`TAG_OOP` supports a dynamic runtime variable **`TAG_OOP_devMode`** in `missionNamespace`:
- On `XEH_preInit` (if `TAG_OOP_devMode` is not already set), `TAG_OOP` automatically sets it to `true` if either `#define DEV` was enabled at build time **or a marker file named `OOP_DEV` exists in the mission root folder** (`fileExists "OOP_DEV"` — checked once at `preInit`, works in both Eden Editor and packed MP mission PBOs). Otherwise it defaults to `false`.
- **`TAG_OOP_devMode == false` (Production):**
  - Class caching in `parsingNamespace` (`TAG_OOP_classesCache`) is enabled (in `FINAL` builds). On mission restarts, `XEH_preInit` calls `TAG_OOP_fnc_restoreAllCachedClasses`, restoring all precompiled classes and method loaders/savers instantly without re-analyzing scripts.
  - `newInstance` writes **only** the minimal instance marker (`1` `setVariable` for singletons, `2` writes for multi-instance). Zero debug registries or inspection variables are allocated.
- **`TAG_OOP_devMode == true` (Development / Debug):**
  - Class caching is automatically bypassed so every class compiles fresh on mission restart or hot reload.
  - `newInstance` populates local (`_global = false`) debug inspection variables on `_namespace` (`_className`, `_classRegistryName`, `_instanceIndex`, `_varsPrefix`, `_selfNamespaceVar`, `_methods`, `_fields`, `_globalId`) and updates the local `namespaceClassesInstances` / `CLASS_instances` registries — without adding any extra network traffic!
  - `callClassInstance` enables strict exception reporting on invalid namespaces (`EXCEPTION_NON_NAMESPACE`).

---

## 2. Getting Started & Mod Integration

### Configuring the Library Tag (`TAG`)

If you are building and packaging the OOP source repository inside your own project, set your chosen tag (`TAG`) in `OOP/includes/main.hpp`:

```cpp
// OOP/includes/main.hpp
#define PREFX TAG_OOP
#define OOP_PREFX PREFX

#define ADDON_PATH z\tag\addons\##PREFX##\functions
#ifdef DEV
#define ADDON_PATH mods\OOP_proj\OOP\functions
#endif
```

`OOP/config.cpp` uses `class PREFX` automatically and only requires `"cba_common"` and `"A3_Functions_F"`.

> **Remember:** `TAG` can be **any valid Arma 3 addon tag** (e.g., `MYMOD`, `ACE`, `CFM`, `EX`, etc.). Just use the same `TAG_OOP` identifier and PBO include path (`\z\tag\addons\tag_oop\...`) in your consumer addon.

### Addon Dependencies (`CfgPatches`)

In your consumer addon's `config.cpp`, declare `TAG_OOP` in `requiredAddons[]`:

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
            "TAG_OOP"
        };
    };
};
```

### Header & Macro Configuration

`classDefines.hpp` is completely **self-contained** (it includes `#ifndef`-guarded fallbacks for all base helper macros like `STR`, `SPREFX`, `VAR_PREFIX`, `_NIL`, `IF_NIL`, `NIL_DEF`, `I`), so it works standalone AND coexists cleanly if your mod also uses other macro libraries.

#### 1. `includes/main.hpp`

Define your addon prefix and point `OOP_PREFX` to `TAG_OOP`:

```cpp
#define PREFX MYMOD
#define OOP_PREFX TAG_OOP
```

#### 2. `functions/defines.hpp` (included at the top of your `.sqf` files)

```cpp
#include "..\includes\main.hpp"
#include "\z\tag\addons\tag_oop\includes\classDefines.hpp"

// Initialize default addon prefix for file-scope calls
_ADDON_PREFX = SPREFX;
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

Invoke `MYMOD_fnc_compileClasses` during `XEH_preInit` (or `postInit` / `preInit` after `TAG_OOP` has loaded its functions and CBA event handlers). Because `MYMOD` lists `"TAG_OOP"` in `requiredAddons[]`, CBA runs `TAG_OOP`'s `XEH_preInit` before `MYMOD`'s `XEH_preInit`.

```sqf
// functions/XEH_preInit.sqf
call MYMOD_fnc_compileClasses;
```

> **Note:** Class compilation must happen on **all machines** (server and all clients) because compiled classes and methods live locally in `missionNamespace` on each machine rather than being sent over the network.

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

#### Persistent Namespace Classes (`parsingNamespace` / `uiNamespace` / `XEH_preStart`)

To define classes that **persist across mission restarts** and work directly from `XEH_preStart`, Main Menu UI, or 3DEN Editor without being wiped when `missionNamespace` resets:

```sqf
PARS_SINGLETON_CLASS(ConfigCache)   // registers class in parsingNamespace
    // ...
CLASS_END

UI_SINGLETON_CLASS(HudThemeManager)    // registers class in uiNamespace
    // ...
CLASS_END

// Multi-instance variants: PARS_CLASS(Name), UI_CLASS(Name)
// Or inside any CLASS(...) body: SET_CLASS_NAMESPACE(parsingNamespace);
```

- Classes registered in `parsingNamespace` or `uiNamespace` are found **automatically** by `NEW_OBJINSTANCE`, `CALL_OBJCLASS`, `CALL_OBJINSTANCE`, `DELETE_*`, `SOIVAR`, and `OIVAR` via automatic lookup fallback (`preferred` → `parsingNamespace` → `uiNamespace` → `missionNamespace`).
- You can compile `PARS_CLASS` / `UI_CLASS` once in `XEH_preStart` and instantiate them onto `parsingNamespace`, `uiNamespace`, UI `Display`/`Control`s, or mission `Object`s!

> **Important distinction:** A "singleton" in `TAG_OOP` means *one instance per namespace/object*, not necessarily one per mission!
> - If instantiated on `missionNamespace` (`NEW_INSTANCE`), it is a **mission-wide global singleton** (e.g., `DbHandler`).
> - If instantiated on `parsingNamespace` / `uiNamespace` (`NEW_PARS_INSTANCE` / `NEW_UI_INSTANCE`), it is a **session-wide persistent singleton** that survives mission restarts and works right from `XEH_preStart`.
> - If instantiated on game objects (`NEW_OBJINSTANCE`), each object gets **its own single instance** of that class (e.g., one `Radar` controller per vehicle).

### Self Alias & Variable Prefixing

Place these optional directives near the top of the class definition:

```sqf
SET_SELF_VAR("_vehicle");
SET_VARS_PREFIX("_rad");
```

- **`SET_SELF_VAR("_alias")`** — Binds a readable local variable (e.g., `_vehicle`, `_monitor`, `_operator`) to the host `_namespace` inside every method of the class via a precompiled assignment block. Defaults to `"_namespace"`. Must be a string starting with `_`.
- **`SET_VARS_PREFIX("_prefix")`** — Inserts a custom prefix between `<PREFX>` and `<fieldName>` when storing field variables on `_namespace`.
  - **When to use it:** Whenever **two or more classes are attached to the same Arma object** (e.g., `Monitor` with prefix `""` and `DisplayHandler` with prefix `"_dh"` on the same object).

### Fields, Defaults & Runtime Type Validation

Declare class fields before your methods using `FIELD`:

```sqf
FIELD ["_fieldName", _defaultValue];
FIELD ["_fieldName", _defaultValue, _allowedTypes];
VOLATILE FIELD ["_fieldName", _defaultValue];
```

| Syntax | Default Value | Runtime Type Check (Precompiled Native Check) |
| :--- | :--- | :--- |
| `FIELD ["_count"];` | `-1` (Number) | Native `_v isEqualType -1` |
| `FIELD ["_name", ""];` | `""` (String) | Native `_v isEqualType ""` |
| `FIELD ["_targets", []];` | `[]` (Array) | Native `_v isEqualTypeAny [[]]` (deep-copied if unset!) |
| `FIELD ["_map", createHashMap];` | Empty `HashMap` | Native `_v isEqualType createHashMap` (deep-copied if unset!) |
| `FIELD ["_target", objNull, [objNull, []]];` | `objNull` | Native `_v isEqualTypeAny [objNull, []]` |
| `VOLATILE FIELD ["_payload", nil];` | `nil` | **Disabled** — any SQF type allowed (zero check overhead) |

#### How Validation & Defaults Work
- Validation executes inline inside each method's precompiled `_loadCode` on method entry using native C++ `isEqualType` / `isEqualTypeAny`.
- If the stored value is unset (`nil`), the default value is loaded. For mutable containers (`Array` and `HashMap`), `TAG_OOP` automatically deep-copies (`+_fieldDef`) on read so mutating an unsaved default never corrupts other instances!
- If the stored value fails type validation, the local variable safely falls back to the default value (also deep-copied if mutable).

### Methods, `"Init"` Constructor & `"Deinit"` Destructor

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

PUBLIC METHOD("Deinit") {
    // Optional destructor — automatically called by DELETE_* (unless _callDeinit = false)
    // Put custom teardown here (e.g., removing event handlers, unregistering from registries)
    true
};
```

- The `"Init"` method is **required** (invoked unconditionally by `newInstance`). Its return value is returned from `NEW_INSTANCE` / `NEW_OBJINSTANCE` (for singletons) or as the second element of `[_instanceId, _initResult]` (for multi-instance classes).
- The `"Deinit"` method is **optional**. If defined, calling `DELETE_*` invokes `"Deinit"` automatically before clearing all declared field variables and removing the instance marker.

### Built-In Context Variables Inside Methods

Inside any `METHOD(...)` block, the dispatcher automatically populates these local variables:

| Variable | Type | Description |
| :--- | :--- | :--- |
| `_self` | `Code` | Synchronous self-call helper (`{_this CALL_SELF}`). Prefer `CALL_SELF` / `SPAWN_SELF` directly. |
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
| `_parentCallerInstanceName` | `String` | Full instance name of the calling OOP method (or `""`). |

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

---

## 4. Creating, Calling, Deleting & Remote-Executing Instances

### Supported Target Namespaces

`TAG_OOP` accepts any of the following Arma 3 namespace types as the host `_namespace` (`IS_VALID_SELF_NAMESPACE`):

- **Network-capable namespaces (3-arg `setVariable`):** `Object`, `missionNamespace`, `Group`, `Location`, `TeamMember`, `Task`
- **Local-only / persistent namespaces (auto 2-arg `setVariable`):** `parsingNamespace`, `uiNamespace`, `profileNamespace`, `localNamespace`, `Display`, `Control`

`TAG_OOP` automatically detects local-only namespaces (`IS_LOCAL_ONLY_NAMESPACE`) across `newInstance`, `deleteInstance`, `SET_SELFVAR*`, `SAVE_VARS` / `SAVE_VAR`, `setVar`, and `pushBackNet` — always using Arma's 2-argument `setVariable [name, val]` and suppressing network replication so `uiNamespace`, `parsingNamespace`, `Display`, and `Control` never throw `setVariable` argument-count errors.

### Instantiation Macros & Return Values

| Macro | Target Namespace | Sync (`_global`) | Scheduled? | Input `_this` |
| :--- | :--- | :---: | :---: | :--- |
| `NEW_OBJINSTANCE("Class")` | `_obj` / any namespace | `false` (local) | `call` | `[_obj, _initArgs, _def]` |
| `NEW_OBJINSTANCE_GLOBAL("Class", _global)` | `_obj` | `_global` (`true`/`false`) | `call` | `[_obj, _initArgs, _def]` |
| `SPAWN_NEW_OBJINSTANCE("Class")` | `_obj` | `false` | `spawn` | `[_obj, _initArgs, _def]` |
| `SPAWN_NEW_OBJINSTANCE_GLOBAL("Class", _global)` | `_obj` | `_global` | `spawn` | `[_obj, _initArgs, _def]` |
| `NEW_INSTANCE("Class")` | `missionNamespace` | `false` | `call` | `[_initArgs, _def]` |
| `NEW_INSTANCE_GLOBAL("Class", _global)` | `missionNamespace` | `_global` | `call` | `[_initArgs, _def]` |
| `SPAWN_NEW_INSTANCE("Class")` | `missionNamespace` | `false` | `spawn` | `[_initArgs, _def]` |
| `SPAWN_NEW_INSTANCE_GLOBAL("Class", _global)` | `missionNamespace` | `_global` | `spawn` | `[_initArgs, _def]` |
| `NEW_PARS_INSTANCE("Class")` | `parsingNamespace` | local (2-arg) | `call` | `[_initArgs, _def]` |
| `NEW_UI_INSTANCE("Class")` | `uiNamespace` | local (2-arg) | `call` | `[_initArgs, _def]` |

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
- The existing instance marker is reused (no duplicate registration).
- **`"Init"` IS executed again** with the new `_initArgs`. Add an `_initialized` guard flag inside `"Init"` if you want strict initialize-once behavior.

### Deleting Instances (`DELETE_*`)

When tearing down an instance on a persistent entity (such as `missionNamespace` or a vehicle that remains alive), use the built-in `DELETE_*` macros:

| Macro | Target | Sync (`_global`) | Input `_this` (optional) |
| :--- | :--- | :---: | :--- |
| `DELETE_OBJCLASS("Class", _obj)` | Object singleton | `false` | `[_callDeinit, _deinitArgs]` |
| `DELETE_OBJCLASS_GLOBAL("Class", _obj, _global)` | Object singleton | `_global` | `[_callDeinit, _deinitArgs]` |
| `DELETE_OBJINSTANCE("Class", _instId, _obj)` | Multi-instance | `false` | `[_callDeinit, _deinitArgs]` |
| `DELETE_OBJINSTANCE_GLOBAL("Class", _instId, _obj, _global)` | Multi-instance | `_global` | `[_callDeinit, _deinitArgs]` |
| `DELETE_INSTANCE("Class")` | `missionNamespace` singleton | `false` | `[_callDeinit, _deinitArgs]` |
| `DELETE_INSTANCE_GLOBAL("Class", _global)` | `missionNamespace` singleton | `_global` | `[_callDeinit, _deinitArgs]` |
| `DELETE_PARS_INSTANCE("Class")` | `parsingNamespace` singleton | local (2-arg) | `[_callDeinit, _deinitArgs]` |
| `DELETE_UI_INSTANCE("Class")` | `uiNamespace` singleton | local (2-arg) | `[_callDeinit, _deinitArgs]` |

What `DELETE_*` (`TAG_OOP_fnc_deleteInstance`) does:
1. If `_callDeinit` is `true` *(default)* and the class defines `METHOD("Deinit")`, invokes `"Deinit"` with `_deinitArgs`.
2. Clears all declared field variables for that instance (`setVariable [..., nil, _global]`).
3. Clears the instance marker (`_instanceName`) on `_namespace`.
4. For multi-instance classes, removes `_instanceId` from `_classInstancesIdsVarName` (synced via CBA delta event when `_global` is `true`).
5. Cleans up any local `devMode` introspection variables if present. Returns `true` if deleted, `false` if the instance did not exist.

```sqf
// Delete a global multi-instance sensor channel (calls Deinit with default args):
[] DELETE_OBJINSTANCE_GLOBAL("SensorChannel", _channelId, _vehicle, true);

// Delete without calling Deinit:
[false] DELETE_OBJCLASS_GLOBAL("Radar", _vehicle, true);
```

### Calling & Spawning Methods

#### From Inside a Method (Same Instance)

```sqf
// Synchronous call on self
private _val = ["CalculatePower", [1.5]] CALL_SELF;

// Scheduled spawn on self (returns Script handle)
private _hndl = ["MonitorLoop", []] SPAWN_SELF;

// Direct field-read shortcut (reads field without invoking a method)
private _currentRange = ["_range", 500] CALL_SELF;
```

#### From Outside — Global Singletons (`missionNamespace`)

```sqf
private _list = ["GetAllRadars", []] CALL_CLASS("MissionRegistry");
private _hndl = ["RunCleanup", []] SPAWN_CLASS("MissionRegistry");

// Direct field-read shortcut also works on global singletons:
private _count = ["_registeredCount", 0] CALL_CLASS("MissionRegistry");
```

#### From Outside — Persistent Namespace Singletons (`parsingNamespace` / `uiNamespace`)

```sqf
private _val = ["Get", ["version"]] CALL_PARS_CLASS("ConfigCache");
private _col = ["GetColor", ["primary"]] CALL_UI_CLASS("HudThemeManager");
// Also available: SPAWN_PARS_CLASS("Name"), SPAWN_UI_CLASS("Name")
```

#### From Outside — Object-Attached Singletons

```sqf
// ["MethodName", _args, _defaultIfNil]
private _range = ["GetRange", [], 0] CALL_OBJCLASS("Radar", _vehicle);
private _hndl = ["StartSweep", [true]] SPAWN_OBJCLASS("Radar", _vehicle);
```

#### From Outside — Multi-Instance Classes

```sqf
// ["MethodName", _args, _defaultIfNil]
private _fov = ["GetFov", [], 0.75] CALL_OBJINSTANCE("SensorChannel", _instId, _vehicle);
private _hndl = ["AnimateZoom", [0.25]] SPAWN_OBJINSTANCE("SensorChannel", _instId, _vehicle);
```

### Nested (`CALL_SELF`) Method Calls

When Method A calls Method B on the **exact same instance and namespace** via `CALL_SELF`:
- `TAG_OOP` compares **both** `_parentCallerInstanceName == _instanceName` (which encodes class **and** `_instanceIndex`) **and** `_parentCallerNamespace == _currentCallerNamespace`.
- For same-instance `CALL_SELF`: fields already loaded by Method A are **not** re-privatized or re-fetched, so uncommitted local edits are immediately visible across nested `CALL_SELF` calls within the same call stack!
- For cross-instance calls (e.g., Instance #1 of `SensorChannel` calling Instance #2 of `SensorChannel` on the **same** vehicle): `_instanceName` differs, so Instance #2 gets a completely isolated fresh set of privatized field variables!

### Multiplayer Remote Execution

Use `REMOTE_EXEC_OBJCLASS` (singletons) and `REMOTE_EXEC_OBJINSTANCE` (multi-instance) to invoke methods on remote machines over CBA's event system (`TAG_OOP_callClassInstance` via `TAG_OOP_fnc_RemoteEvent`):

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
| `[[2, _owner1, _owner2]]` | Each target in the inner array | No | Loops `TAG_OOP_fnc_RemoteEvent` per entry | No (async) |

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

Inside methods, `SET_SELFVAR*` and `GET_SELFVAR` / `SELFVAR` write and read **directly** on `_selfNamespace` using precomputed `_oopFieldPrefix` and `_oopFieldSuffix` (zero extra function calls!):

```sqf
GLOBAL_SETTER           // sets _oopSetVarGlobal = true for subsequent SET_SELFVAR / SAVE_VARS calls
LOCAL_SETTER            // sets _oopSetVarGlobal = false (default on every method entry)

SET_SELFVAR(_range);            // saves _range using current _oopSetVarGlobal setting
SET_SELFVARG(_range);           // saves _range globally (public = true), ignoring _oopSetVarGlobal
SET_SELFVART(_range, _target);  // saves _range with explicit setVariable target (false, true, clientId, [ids])
```

#### Dynamic Field Name (String) Variant
If the field name is held in a string variable:

```sqf
SET_SELFSVAR("_range");             // uses _oopSetVarGlobal
SET_SELFSVARG("_range");            // forced global (public = true)
SET_SELFSVART("_range", _target);   // explicit target
```

#### Refreshing a Field Mid-Method
If another script or remote sync may have updated a field while your method was running (e.g., after a `sleep` or `waitUntil` in a spawned method), re-read it from `_namespace`:

```sqf
_range = GET_SELFVAR("_range");
// Or shorthand (reloads _range in-place and returns the refreshed value):
SELFVAR(_range);
```

### Batch Persistence on Method Exit (`SAVE_VARS` / `SAVE_VAR`)

Batch persistence uses each method's **precompiled `_saveCode`** (zero runtime `call compile` and direct `_namespace setVariable` writes):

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

    // Or exclude a specific referenced field from SAVE_VARS:
    DONT_SAVE_VAR(_tempField);
};
```

| Override Macro | Effect on Exit Save |
| :--- | :--- |
| `SAVE_VAR_GLOBAL(_field)` | Forces `target = true` for `_field` |
| `SAVE_VAR_LOCAL(_field)` | Forces `target = false` for `_field` |
| `SAVE_VAR_TARGET(_field, _target)` | Forces custom `setVariable` target (e.g. `[2, clientOwner]`) for `_field` |
| `SAVE_VAR_DEF(_field)` | Removes per-field target override; falls back to `_oopSetVarGlobal` |
| `DONT_SAVE_VAR(_field)` | Excludes `_field` from exit saving (works in both `SAVE_VARS` and selective mode) |
| `DONT_SAVE_VARS` | Cancels exit saving completely (useful before an early error `exitWith`) |

#### Mode 2: Selective Save (`SAVE_VAR`)

To save **only** specific fields while leaving other referenced fields untouched:

```sqf
PUBLIC METHOD("TogglePower") {
    GLOBAL_SETTER

    _active = !_active;
    SAVE_VAR(_active);     // Automatically enables selective save mode! Only _active is saved.

    if (_range > 0) then {
        // _range is read here, NOT rewritten on exit
    };
};
```

*(You can also write `SAVE_VARS_DEF` explicitly before `SAVE_VAR(...)` if you want to switch from `SAVE_VARS` back to selective mode.)*

### Method Arguments & `NP_PARAMS`

In standard SQF, `params ["_range"]` automatically declares `_range` as a **brand-new `private` variable** in the current scope, **shadowing and severing** the auto-loaded class field `_range`!

`TAG_OOP` solves this with **`NP_PARAMS`** (Non-Private Params):
- For every variable name that **already exists** in scope (your auto-loaded class fields), `NP_PARAMS` assigns directly into it without re-privatizing it.
- For any variable name that is `isNil` (temporary constructor-only parameters that are not fields), `NP_PARAMS` automatically calls `private` on it so it never leaks to outer scopes.
- `TAG_OOP_fnc_nonPrivateParams` **caches** the compiled assignment block in `parsingNamespace` (`TAG_OOP_npParamsCache`) keyed by parameter-name signature — **1 `compile` once per Arma 3 session per signature, 0 `compile` thereafter** (works in `XEH_preStart` and survives mission restarts).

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

A `Radar` class attached directly onto a vehicle, using `SET_SELF_VAR`, `SET_VARS_PREFIX`, local vs. global fields, `Deinit`, and targeted remote execution.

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

// Tear down (calls Deinit and clears all Radar fields on _veh globally):
[] DELETE_OBJCLASS_GLOBAL("Radar", _veh, true);
```

---

### Example 3: Multi-Instance Class + Functional API Facade

A `SensorChannel` class where a single vehicle can host **multiple independent channels** (e.g., Channel 1 = Daylight Optics, Channel 2 = Thermal Turret), exposed through clean functional wrappers (`MYMOD_fnc_*`).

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

        _fov = (_newFov max 0.05) min 1.2;
        SAVE_VAR(_fov);
        SAVE_VAR_TARGET(_fov, _syncTargets);

        _fov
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

1. **Zero External Dependencies Beyond `CBA_A3`:**
   `TAG_OOP` is completely self-contained (`cba_common` + `A3_Functions_F` only), and `classDefines.hpp` ships with `#ifndef`-guarded fallbacks so external mods can include it directly without conflicting with existing macro suites.
2. **Zero Runtime `call compile`:**
   Field loading, native `isEqualType` / `isEqualTypeAny` validation, `SET_SELF_VAR` aliasing, and `SAVE_VARS` / `SAVE_VAR` persistence are all precompiled **once** per method at class compile time (and cached across mission restarts in `parsingNamespace`). `NP_PARAMS` compiles once per unique parameter signature and caches the binder in `missionNamespace`. `SET_SELFVAR*` / `GET_SELFVAR` read/write `_selfNamespace` directly with zero extra function calls.
3. **Ultra-Lightweight Multiplayer Instantiation:**
   Creating a global singleton executes **1 tiny `setVariable`** (`[_className, -1, _prefix]`), and a multi-instance object executes **2 lightweight writes** (ID list delta + instance marker). Compiled method code is never transmitted over the network, and granular per-field replication (`SET_SELFVART`, `SAVE_VAR_TARGET`) plus CBA-backed `REMOTE_EXEC_OBJ*` keep bandwidth minimal.
4. **Native Arma 3 Entity Binding + Explicit `DELETE_*` Lifecycle:**
   Instances attach directly onto Arma Objects, Groups, Displays, Controls, or `missionNamespace`. Deleting an `Object` cleans up automatically, and `DELETE_OBJCLASS` / `DELETE_OBJINSTANCE` / `DELETE_INSTANCE` provide deterministic teardown (`Deinit` + field cleanup + ID removal) on persistent objects.
5. **True Multi-Instance Composition on a Single Object:**
   Using `SET_VARS_PREFIX` + auto-incremented `_instanceIndex`, one object can simultaneously host multiple classes and multiple instances of each — with full isolation even during nested cross-instance calls on the same object.
6. **Exact Token-Based Selective Field Loading & Safe Mutable Defaults:**
   Only fields actually referenced as exact SQF identifiers in a method are loaded (no substring false positives like `_pos` matching `_position`), and unsaved `Array` / `HashMap` defaults are deep-copied automatically so instances never share mutable template references.
7. **Dynamic Runtime `TAG_OOP_devMode` Toggle (`OOP_DEV` Marker File):**
   Production builds run maximally optimized and cached, while developers or mission makers can simply drop an empty `OOP_DEV` file into the mission root folder (or set `TAG_OOP_devMode = true;` at runtime) to bypass cache and enable full local debug inspection metadata and instance registries without rebuilding PBOs.
8. **Readable, Self-Documenting Structure:**
   `SET_SELF_VAR`, `FIELD`, `METHOD`, and semantic locality/access tags (`PUBLIC`, `PRIVATE`, `LOCAL`, `GLOBAL`, `SERVER`, `LE`, `GE`) make complex multiplayer entities dramatically easier to maintain than scattered `fn_*.sqf` files with magic `getVariable` strings.

### Limitations, Costs & Caveats (Cons)

1. **Per-Frame Hot-Path Overhead vs. Raw `getVariable`:**
   Even with zero runtime `call compile`, an OOP method invocation still performs function-call dispatch, `HashMap` lookups, nested-call scope bookkeeping, and `private` field declarations. This is fast enough for event-driven code, UI actions, state changes, and medium-frequency loops, **but tight 60+ Hz `EachFrame` / `Draw3D` loops or iterating hundreds of objects per frame should still read the underlying namespace variable directly via a macro** (see [Section 8](#8-performance-guidelines--best-practices)).
2. **No Inheritance, Interfaces, or Polymorphism:**
   `TAG_OOP` is a **flat, composition-only** class system. There is no `EXTENDS`, no `SUPER`, no abstract base classes, and no dynamic method overriding. Reuse is achieved via composition (attaching multiple classes to the same object or holding references to helper instances) and functional utilities.
3. **Access & Locality Modifiers Are Purely Semantic (Not Enforced):**
   `PUBLIC`, `PRIVATE`, `LOCAL`, `GLOBAL`, `SERVER`, `LE`, `GE`, `LA`, `GA` expand to empty tokens. Nothing prevents external code from calling a `PRIVATE` method or calling a `SERVER` method on a client unless you add explicit runtime guards (`if (!isServer) exitWith {};`) and route external callers through a functional API facade.
4. **Explicit Persistence & SQF `params` Shadowing:**
   - Assigning `_field = _val;` inside a method does not persist to `_namespace` unless `SET_SELFVAR*` or `SAVE_VARS` / `SAVE_VAR` is used.
   - Standard SQF `params ["_myField"]` declares a new `private` variable that shadows the class field — use `NP_PARAMS` or distinct parameter names (e.g., `_newRange`).
5. **Direct `spawn _self` Not Supported:**
   Because the old compiled `_instance` closure is no longer generated or networked, always use `SPAWN_SELF` (not raw `spawn _self`) to spawn a method on the current instance. Synchronous `CALL_SELF` and `call _self` both work identically.
6. **Depends on `CBA_A3`:**
   Uses CBA Extended Event Handlers (`XEH_preStart`, `XEH_preInit`) and CBA network events (`CBA_fnc_*Event`). Removing CBA is possible by switching to `CfgFunctions` `preStart`/`preInit` and `remoteExecCall` + `CfgRemoteExec`, though CBA is strongly recommended for multiplayer mods.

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

- **Keep 60+ Hz hot paths OOP-free:** Never invoke `CALL_OBJCLASS` or `CALL_OBJINSTANCE` inside `addMissionEventHandler ["EachFrame", ...]` or `Draw3D`. Read the underlying namespace variable directly with a macro (like `CH_GVAR` shown in [Example 3](#example-3-multi-instance-class--functional-api-facade)).
- **Always set `SET_VARS_PREFIX` when sharing host objects:** If an object can ever hold more than one class, give each class a short unique prefix (`"_dh"`, `"_rad"`, `"_turret"`).
- **Use targeted replication over blind broadcasts:** When only specific players need a field update (e.g., crew inside a vehicle or viewers of a screen), pass an array of owner IDs (`[2, _owner1, _owner2]`) to `SET_SELFVART` / `SAVE_VAR_TARGET` instead of `true`.
- **Use `SET_SELFVAR` or `SAVE_VAR` for single-field updates:** If a method reads 8 fields and modifies only 1, `SET_SELFVAR(_changedField)` or `SAVE_VAR(_changedField)` writes 1 variable instead of 8.
- **Guard `SERVER` methods explicitly:** Add `if (!isServer) exitWith {false};` inside critical `SERVER` methods rather than relying solely on the semantic annotation.
- **Clean up instances on persistent objects:** Call `DELETE_OBJINSTANCE` / `DELETE_OBJCLASS` when removing temporary components from long-lived objects or `missionNamespace`.

---

## 9. Debugging, `devMode`, Caching & Exception Reference

### Controlling `TAG_OOP_devMode` at Runtime

`TAG_OOP` checks `missionNamespace getVariable ["TAG_OOP_devMode", <default>]` dynamically. During `XEH_preInit` (if `TAG_OOP_devMode` is not already set), it automatically initializes to `true` when either `#define DEV` is enabled at compile time **or** a marker file named `OOP_DEV` exists in the mission root (`fileExists "OOP_DEV"`), and `false` otherwise.

- **Enabling DEV mode from a mission (before `preInit`):** Simply place an empty file named **`OOP_DEV`** (no extension) in the root folder of your mission! `TAG_OOP`'s `XEH_preInit` detects it once via `fileExists "OOP_DEV"` before any addon or mission compiles classes (and automatically syncs inside packed MP mission PBOs).
- **Runtime override:** You can also override `missionNamespace setVariable ["TAG_OOP_devMode", true];` (or `false`) at any time before compiling classes; if `TAG_OOP_devMode` is already defined before `XEH_preInit`, `TAG_OOP` will never overwrite it.
- **What changes when `TAG_OOP_devMode = true`:**
  1. Class caching in `parsingNamespace` is bypassed (classes always recompile fresh).
  2. Each compiled class stores `"devMode": true`.
  3. `newInstance` populates local (`_global = false`) debug inspection variables on `_namespace` (`_className`, `_classRegistryName`, `_instanceIndex`, `_varsPrefix`, `_selfNamespaceVar`, `_methods`, `_fields`, `_globalId`) and registers instances in local `TAG_OOP_namespaceClassesInstances` and `TAG_OOP_CLASS_instances`.
  4. `callClassInstance` logs `EXCEPTION_NON_NAMESPACE` on invalid namespace calls.
- **Querying current mode:** `call TAG_OOP_fnc_isDevMode` returns `true` or `false`.

### Managing the Class Cache During Development

In `FINAL` production builds (`TAG_OOP_devMode = false`), `TAG_OOP_cacheClasses` defaults to `true` in `parsingNamespace`. If you hot-reload scripts in the Eden Editor or Debug Console and want classes to recompile cleanly:

```sqf
// Option 1: Enable full DEV mode (automatically disables cache + adds debug metadata)
missionNamespace setVariable ["TAG_OOP_devMode", true];

// Option 2: Disable class caching only (keeps Production instance layout)
parsingNamespace setVariable ["TAG_OOP_cacheClasses", false];

// Clear the entire class cache:
[] call TAG_OOP_fnc_clearClassesCache;

// Or clear a single class from the cache (by full registry name):
["TAG_OOP_CLASS_MYMOD_Radar"] call TAG_OOP_fnc_clearClassesCache;

// Re-run your class compiler:
call MYMOD_fnc_compileClasses;
```

To force a restore of all cached classes manually into `missionNamespace`:

```sqf
call TAG_OOP_fnc_restoreAllCachedClasses;
```

### Exception Codes (`TAG_OOP_fnc_raiseException`)

When `TAG_OOP` encounters an invalid call or broken class definition, it logs a formatted diagnostic line to the RPT via `DLOG` containing the error ID, error name, namespace, instance name, method name, arguments, and parent caller stack — and returns the caller's `_def` fallback value (or `nil` if omitted):

```text
[DLOG:TAG_OOP] ... :: TAG_OOP EXCEPTION: 5 | DATA : _namespace: ...; _instanceName: ...; _methodName: ...; _parentCallerClass: ...; _parentCallerMethodName: ...; _errorTypeData: EXCEPTION_METHOD_DONT_EXISTS
```

| Code | Constant | Cause & Fix |
| :---: | :--- | :--- |
| `0` | `EXCEPTION_CLASS_DONT_EXISTS` | Class is not registered in `missionNamespace` (or `parsingNamespace` cache). Ensure `compileClasses` ran on this machine and `PREFX` matches. |
| `1` | `EXCEPTION_NON_NAMESPACE` | Target `_namespace` failed `IS_VALID_SELF_NAMESPACE` (e.g., `nil`, `""`, or invalid type passed instead of an `Object` / `missionNamespace`). |
| `2` | `EXCEPTION_NO_CLASSNAME` | Corrupted class map missing `"classname"` key. |
| `3` | `EXCEPTION_NO_FIELDS` | Corrupted class map missing `"fields"` key. |
| `4` | `EXCEPTION_NO_METHODS` | Corrupted class map missing `"methods"` key. |
| `5` | `EXCEPTION_METHOD_DONT_EXISTS` | Method name not found in the class's compiled methods map (and not a declared field). Check for typos or missing `"Init"` method. |
| `6` | `EXCEPTION_METHOD_FUNC_DONT_EXISTS` | Compiled method code was missing or not of type `CODE`. |
| `7` | `EXCEPTION_SELF_VAR_NOT_STRING` | `SET_SELF_VAR(...)` was given a non-string value. Pass a quoted local variable name like `SET_SELF_VAR("_vehicle")`. |
| `8` | `EXCEPTION_INSTANCE_DONT_EXISTS` | Instance marker `<instanceName>` not found on `_namespace`. Common causes: calling a method before `NEW_OBJINSTANCE` / `NEW_INSTANCE` ran on this machine, wrong `_instanceId`, or calling after `DELETE_*`. |

### Build Flags (`OOP/includes/options.hpp`)

| Flag | Purpose |
| :--- | :--- |
| `FINAL` | Enables `compileFinal` on OOP core functions and defaults `TAG_OOP_cacheClasses` to `true`. |
| `ADDON` | Marks packed addon build mode (uses `XEH_preStart` / `XEH_preInit` via CBA Extended Event Handlers). |
| `DEV` | Switches `ADDON_PATH` to local mission-folder development paths, includes `main_mission.hpp`, and defaults `TAG_OOP_devMode` to `true` (when not pre-set in `missionNamespace`). |
