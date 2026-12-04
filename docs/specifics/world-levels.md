# WorldLevels (`WorldLevel`)

The `WorldLevel` type (ID `15`, internal type `StreamingLevel*`) represents a streaming level context.

!!! note "Using `WorldLevel` in Lookups"

    Many object lookup functions (such as `Character()`, `Vehicle()`, `HotSpot()`, `Area()`, `Locator()`, and `Gizmo()`) accept a `WorldLevel` as their second parameter to look up objects inside a specific streaming level.

## Lookups & Conversions

| Action | Inputs | Output | Description |
| :--- | :--- | :--- | :--- |
| `WorldLevel()` | `Text` name | `WorldLevel` | Looks up or creates a `WorldLevel` with the specified name. |
| `Text()` | `WorldLevel` | `Text` | Gets the name of the specified `WorldLevel`. |

## Actions & Checks

| Action | Inputs | Output | Description |
| :--- | :--- | :--- | :--- |
| `WorldLevel_Enable()` | `WorldLevel`, `Bool` enable | - | Enables / Disables the specified `WorldLevel`. |
| `WorldLevel_ForceLoad()` | `WorldLevel`, `Bool` force | - | Set if the specified `WorldLevel` should be force loaded. |
| `WorldLevel_IsFullyLoaded()` | `WorldLevel` | `Bool` | Checks if the specified `WorldLevel` is fully loaded. |
| `WorldLevel_IsLoaded()` | `WorldLevel` | `Bool` | Checks if the specified `WorldLevel` is loaded. |

## Example

```sf
WorldLevel wlCity("Lego_City");
HotSpot hsDoor;

State LoadArea() {
    Actions {
        wlCity.Enable(true);
        wlCity.ForceLoad(true);

        while (!wlCity.IsFullyLoaded()) {
            Wait();
        }

        hsDoor = HotSpot("MissionDoor", wlCity);
    }
}

LoadArea();
```
