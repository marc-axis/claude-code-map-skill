---
name: map
description: Use when exploring unfamiliar parts of a codebase, before implementing features in a new area, or when the user invokes /map. Loads per-directory structural index maps.
---

# Codebase Map

Structural index maps are available for this project in `.maps/`. Each map file contains function signatures, type definitions, and exported symbols for one top-level directory.

## When to Use

- Before implementing a feature in an unfamiliar area of the codebase
- When you need to understand what functions/types exist in a component
- When the user asks about project structure or architecture
- When navigating between components to understand interfaces

## How to Use

1. **Read the index first:** `Read .maps/index.md` to see all components and their symbol counts
2. **Load the relevant component:** `Read .maps/{component}.md` for the area you're working in
3. **Never load all maps at once.** Only load what you need for the current task.

## Available Commands

- `/map` — Show the project overview (reads `.maps/index.md`)
- `/map {component}` — Show structural index for a specific component (reads `.maps/{component}.md`)
- `/map init` — Initialize maps for the current project (creates `.maps/config.json` and generates maps)

## Map Format

Maps list every file with its exported symbols:

```
## path/to/file.ts
- functionName(params): ReturnType
- type TypeName
- interface InterfaceName { member1, member2 }
- (internal) privateHelper()
```

## Keeping Maps Fresh

Maps auto-regenerate on session start via the SessionStart hook. If you modify files during a session, maps may be slightly stale — this is fine for navigation purposes.

## Setup for New Projects

If `.maps/config.json` doesn't exist, run `/map init` to auto-detect directories and generate maps.
