---
name: gamedev-modular
description: >
  Enforces modular game development: every system is a self-contained,
  reusable module that runs standalone in any future game with zero
  game-specific dependencies. Use for "build a game system", "modular game
  code", "reusable game module", "game architecture", "inventory system",
  "save system", "input system", "audio system", "UI system", or any request
  to add or refactor game code.
---

# gamedev-modular

Build every game system as a standalone module. A module must drop into a new
game and work alone. Game-specific code adapts to modules. Modules never adapt
to games.

## Independence rules

Hard rules. Break none.

1. **No game imports.** Module code never imports or references game-specific
   code: no game namespaces, no game managers, no game enums, no game events.
   Dependency direction is one way: game depends on module, never reverse.
2. **One public API.** Each module exposes one entry point: one facade class,
   one interface, or one static API. All else is internal. Consumers touch the
   API only, never internals.
3. **No cross-module state.** Modules never read or write each other's state.
   Two modules need to talk: game layer mediates, or one module exposes an
   event the other subscribes to through its public API.
4. **No hidden globals.** No singletons unless the platform forces one. No
   static mutable state. Pass dependencies in: constructor, init method, or
   explicit setup call.
5. **Data over code.** Tune values live in config: ScriptableObject, JSON,
   resource file, inspector fields. Never hardcode balance numbers, paths, or
   names in module logic.
6. **Engine surface stays thin.** Wrap engine types (MonoBehaviour, Node,
   Scene) behind module interfaces. Engine calls stay in one adapter layer per
   module. Swap the adapter to port the module to another engine.
7. **No scene coupling.** Modules never find scene objects, never assume a
   scene layout, never load scenes. The game layer wires scene references into
   the module at setup time.

## Module contract

Every module ships with:

- `README.md`: purpose, public API, setup steps, config fields.
- An entry in `MODULES.md`: purpose, public API, adapters, config fields,
  reuse notes. Added in the same change as the module.
- Public API header: types and methods consumers may use. Mark the rest
  internal/private.
- Setup entry: one call that takes all dependencies and config.
- Teardown entry: one call that releases everything. No leaks, no dangling
  subscriptions.
- Tests that run without the game, without a scene, and without other modules.

## Structure

```
Modules/<ModuleName>/
  README.md
  Api/            public types only
  Internal/       implementation, never referenced outside
  Adapters/       engine-facing code
  Config/         data assets and schema
  Tests/          standalone tests
```

Adapters may reference engine. Api and Internal may not, except core value
types (vectors, colors).

## Module registry

Everything built under this skill is recorded in [`MODULES.md`](MODULES.md): a
cross-project inventory of each module's purpose, public API, adapters, config
fields and reuse notes. Treat it as the first place to look and the last thing
to update.

Two rules, both mandatory:

1. **Search before you build.** Read `MODULES.md` and match the request against
   the purpose column before writing any module code. Building a module that
   already exists is a defect, not a shortcut.
2. **Register after you build.** A module without a registry entry is
   undiscoverable and will be rebuilt by the next project. The entry goes in the
   same change as the module.

An entry that drifts from the code is worse than no entry: it sends the next
reader to the wrong place. Update the entry whenever the public API, config
fields or engine adapter change.

## Workflow

New system request:

1. **Search `MODULES.md` first.** Match the request against the purpose column
   before writing any module code. Three outcomes:
   - **Reuse as-is.** Do not build a second one. Skip to the wiring step.
   - **Extend.** It nearly fits. Extend it in place, keeping the public API
     source-compatible where possible, then refresh its `README.md` and its
     registry entry before wiring.
   - **Build.** Nothing fits. Continue from step 2, then register in step 7.
2. Define the module boundary first: public API, config fields, dependencies.
   Write it down before code.
3. List dependencies. Each one is: config data, injected service interface, or
   engine adapter. No fourth kind. Reject anything else.
4. Implement Internal, then Adapters, then Api facade.
5. Write standalone tests. Run them with no game present.
6. Write `README.md`.
7. Register the module in `MODULES.md`: one registry row plus an entry block
   covering purpose, public API, adapters, config fields and reuse notes.
8. Wire the module in the game layer. All glue code lives in the game layer.

Existing game code request:

1. Find the reusable part. Search `MODULES.md` first: it may already exist.
2. Extract it into a module first.
3. Move game-specific logic to the game layer. Leave the module clean.
4. Replace direct calls with the module API.
5. Register the module in `MODULES.md` if it is new or changed.

## Reuse check

Before calling a module done, answer all yes:

- Does it compile with zero game code present?
- Can a second game use it with only config and one setup call?
- Can a new team member read `README.md` and use it without reading internals?
- Do tests pass without a scene and without other modules?

Any no: not a module. Fix before shipping.

## Anti-patterns

Reject on sight:

- `GameManager.Instance` calls inside a module.
- Module class named after one game ("ZombieWaveSpawner" in a spawn module).
- `FindObjectOfType`, `GetNode`, scene path strings in module logic.
- Module loading its own scenes or assets by hardcoded path.
- Two modules sharing a static cache or registry.
- Public fields "for convenience" that bypass the API.
- Config read from a global settings object instead of passed in.
