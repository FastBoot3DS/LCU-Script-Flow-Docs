# Legacy Actions (`ScrAction` / `ScrFunc`)

In retail `.sf` scripts (such as `ACTIVATING.SF`), you can also call commands from TT Games's **`GameScriptContext`** system (`ScrAction_*` and `ScrFunc_*`) directly alongside native `SAction`s.

```sf
if (GetBuildInfo(#Switch))
{
    EnableTraffic(MinSpeed=3.0, MaxSpeed=5.0, MaxUniqueModels=0, MaxActive=16);
}
```

---

## Direct Calls (`ScrAction_*` / `ScrFunc_*`)

Commands like `GetBuildInfo()`, `EnableTraffic()`, `DisableLegacyMovingTraffic()`, and `CreateTrafficZone()` are called **directly by name** (without any `_` prefix) and commonly use `Param=Value` named arguments and `#Flag` literals:

```sf
CreateTrafficZone(Name=#DisableAllPolice,
    #Global, Enabled=0, Priority=10,
    AddVehicleGroup="AllPoliceVehicles", 0.0);
```

---

## `_`-Prefixed `SLegacyAction` Wrappers

`main.nso` also contains `SLegacyAction`, which wraps legacy commands with an underscore (`_`) prefix and takes a single `Text` parameter split on spaces, tabs, or commas (with `'...'` quotes for arguments containing spaces, capped at 127 characters per token):

```sf
_SomeLegacyCommand("arg1 arg2");
```
