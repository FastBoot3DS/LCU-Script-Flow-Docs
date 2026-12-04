# LCU Script Flow Docs

Documentation for **Script Flow** (`.sf`), the scripting language used in **LEGO City Undercover** to drive missions, characters, vehicles, world triggers, and audio.

---

## Quick Navigation

- **[What is Script Flow?](about/index.md)** — High-level overview of Script Flow and how scripts fit into the game
- **[The Basics](basics/index.md)** — Core concepts and anatomy of a `.sf` script
- **[Syntax](basics/syntax.md)** — Comments, literals, variables, states, functions, and operators
- **[Keywords](basics/keywords.md)** — Reference for all built-in Script Flow keywords
- **[Data Types](basics/types.md)** — Primitive types, entities, world/mission/audio types, and storage modifiers
- **[Specifics](specifics/index.md)** — Deep dives into `Arrays`, `CityArrays`, `Characters`, `Vehicles`, `HotSpots`, `WorldLevels`, `Jobs`, and `Gizmos`
- **[Legacy](legacy/index.md)** — `GameScriptContext` (`ScrFunc_*` / `ScrAction_*`) commands used in retail `.sf` scripts
- **[Reference](reference/index.md)** — Lookup lists for vehicle/character types, vehicle colours, and hotspot icons

---

## Quick Example

```sf
Global Character cPlayer1;
Vehicle vCar;

Position pos(cPlayer1.GetPosition());

State Init() {
    Actions {
        vCar = CreateAIVehicle("Hero", "Enforcer", #Driver, pos, 0);
        cPlayer1.EnterVehicle(vCar);
    }
}

Init();
```
