# HotSpots (`HotSpot`)

The `HotSpot` type (ID `34`) is used to define interactive areas that can trigger specific actions or behaviors when activated.

## Lookups & Conversions

| Action | Inputs | Output | Description |
| :--- | :--- | :--- | :--- |
| `HotSpot()` | `Text`, `WorldLevel` | `HotSpot` | Looks up or creates a `HotSpot` with the specified name and world level. |
| `HotSpot()` | `Text` | `HotSpot` | Looks up or creates a `HotSpot` with the specified name in the current world level. |
| `Position()` | `HotSpot` | `Position` | Retrieves the position of the specified `HotSpot`. |
| `Text()` | `HotSpot` | `Text` | Retrieves the name of the specified `HotSpot`. |

## Actions and Checks

| Action | Inputs | Output | Description |
| :--- | :--- | :--- | :--- |
| `HotSpot_SetIcon()` | `HotSpot`, `Text` | - | Sets the icon for the specified `HotSpot`. |
| `HotSpot_SetActive()` | `HotSpot`, `Bool` | - | Sets the active state of the specified `HotSpot`. |
| `HotSpot_SetAutoDisable()` | `HotSpot`, `Bool` | - | Sets whether the specified `HotSpot` should automatically disable after activation. |
| `HotSpot_SetHaloVisible()` | `HotSpot`, `Bool` | - | Sets the visibility of the halo effect for the specified `HotSpot`. |
| `HotSpot_Trigger()` | `HotSpot`, `Character` | - | Triggers the specified `HotSpot` for the given `Character`. |
| `HotSpot_Trigger()` | `HotSpot` | - | Triggers the specified `HotSpot` without requiring a `Character`. |
| `HotSpot_Clear()` | `HotSpot` | - | Clears the specified `HotSpot`. |
| `HotSpot_WaitForSafeGuard()` | `HotSpot`, `Bool` | - | Sets if specified `HotSpot` should wait for Safe Guard. |
| `HotSpot_ScriptResponse()` | `HotSpot`, `Text` | - | Sets the script response for the specified `HotSpot`. |
| `HotSpot_NoCondition()` | `HotSpot` | - | Removes any conditions associated with the specified `HotSpot`. | 
| `ContainsCharacter()` | `HotSpot`, `Character` | `Bool` | Checks if the specified `Character` is within the bounds of the `HotSpot`. |
| `ContainsVehicle()` | `HotSpot`, `Vehicle` | `Bool` | Checks if the specified `Vehicle` is within the bounds of the `HotSpot`. |

## HUD Marker

| Action | Inputs | Output | Description |
| :--- | :--- | :--- | :--- |
| `SetHotSpot()` | `Area` | - | Shows the HUD marker at the specified `Area`. |
| `SetHotSpot()` | — | - | Hides the HUD marker. |

## Example

```sf
Global Character cPlayer1;
HotSpot hsDoor;

State CheckDoor() {
    Actions {
        hsDoor = HotSpot("MissionDoor");
        hsDoor.SetActive(true);
        hsDoor.SetHaloVisible(true);

        if (hsDoor.ContainsCharacter(cPlayer1)) {
            hsDoor.Trigger(cPlayer1);
        }
    }
}

CheckDoor();
```
