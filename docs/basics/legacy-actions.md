# Legacy Actions (`_Actions`)

In retail `.sf` scripts, you will occasionally see actions prefixed with an underscore (`_`), such as `_GetBuildInfo(...)`.

These are handled by **`SLegacyAction`**, which bridges TT Games's older `GameScriptContext` commands (`ScrAction_*` / `ScrFunc_*`) into Script Flow.

---

## How They Work

1. **Underscore prefix:** `SLegacyAction` registers the legacy command into Script Flow with `_` prepended to its name (for example, `ScrAction_GetBuildInfo` becomes `_GetBuildInfo()`).
2. **Single `Text` parameter:** Unlike native `SAction`s with typed parameters, a legacy action always takes a single `Text` string containing all of its arguments:

```sf
_ActionName(Text params);
```

---

## Parameter Parsing

Inside `SLegacyAction::SplitParams()`, the `Text` string is split into arguments using:

- **Delimiters:** spaces, tabs, or commas (`,`)
- **Quoted arguments:** wrap arguments containing spaces in single quotes `'...'` inside the `"..."` string
- **Token limit:** each split argument is capped at 127 characters

```sf
_GetBuildInfo("arg1 arg2");
_PlayAnimation("ChaseMcCain 'Idle Loop'");
```

> **Note:** Because legacy actions bypass Script Flow's normal parameter type checking, the argument count and format depend entirely on the underlying `ScrAction_*` / `ScrFunc_*` implementation.
