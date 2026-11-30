# Legacy (`ScrFunc` / `ScrAction`)

Alongside native `SAction`s, retail `.sf` scripts (such as `ACTIVATING.SF`) can call commands from TT Games's **`GameScriptContext`** system (`ScrFunc_*` and `ScrAction_*`).

```sf
if (GetBuildInfo(#Switch))
{
    EnableTraffic(MinSpeed=3.0, MaxSpeed=5.0, MaxUniqueModels=0, MaxActive=16);
}
```

---

## How They Differ from Native `SAction`s

- **Direct calls by name:** Commands like `GetBuildInfo()`, `EnableTraffic()`, `DisableLegacyMovingTraffic()`, and `CreateTrafficZone()` are called directly without any `_` prefix.
- **Dynamic arguments:** Instead of fixed `SCmdParams` slots, they parse `cParseContextItem` tokens dynamically and commonly use `Name=Value` named arguments and `#Flag` literals:

```sf
CreateTrafficZone(Name=#DisableAllPolice,
    #Global, Enabled=0, Priority=10,
    AddVehicleGroup="AllPoliceVehicles", 0.0);
```

- **Reference list:** See [Functions & Actions](functions.md) for the full list of `ScrFunc_*` and `ScrAction_*` commands in `main.nso`.

---

## `_`-Prefixed `SLegacyAction` Wrappers

`main.nso` also contains `SLegacyAction`, which wraps legacy commands with an underscore (`_`) prefix and takes a single `Text` parameter split on spaces, tabs, or commas (with `'...'` quotes for arguments containing spaces, capped at 127 characters per token):

```sf
_SomeLegacyCommand("arg1 arg2");
```
