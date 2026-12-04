# HotSpots (`HotSpot`)

The `HotSpot` type (ID `34`) is used to define interactive areas that can trigger specific actions or behaviors when activated.

## Lookups & Conversions

| Action | Inputs | Output | Description |
| :--- | :--- | :--- | :--- |
| `HotSpot()` | `Text` name, ? `WorldLevel` level | `HotSpot` | Looks up a `HotSpot` by name (optionally in a specific `WorldLevel`). |
| `Position()` | `HotSpot` | `Position` | Retrieves the position of the specified `HotSpot`. |
| `Text()` | `HotSpot` | `Text` | Retrieves the name of the specified `HotSpot`. |

## Actions and Checks

| Action | Inputs | Output | Description |
| :--- | :--- | :--- | :--- |
| `HotSpot_SetIcon()` | `HotSpot`, `Text` icon | - | Sets the icon for the specified `HotSpot` (see [HotSpot Icons](../reference/hotspot-icons.md)). |
| `HotSpot_SetActive()` | `HotSpot`, `Bool` active | - | Sets the active state of the specified `HotSpot`. |
| `HotSpot_SetAutoDisable()` | `HotSpot`, `Bool` autoDisable | - | Sets whether the specified `HotSpot` should automatically disable after activation. |
| `HotSpot_SetHaloVisible()` | `HotSpot`, `Bool` visible | - | Sets the visibility of the halo effect for the specified `HotSpot`. |
| `HotSpot_Trigger()` | `HotSpot`, ? `Character` char | - | Triggers the specified `HotSpot` (optionally for a specific `Character`). |
| `HotSpot_Clear()` | `HotSpot` | - | Clears the specified `HotSpot`. |
| `HotSpot_WaitForSafeGuard()` | `HotSpot`, `Bool` wait | - | Sets if specified `HotSpot` should wait for Safe Guard. |
| `HotSpot_ScriptResponse()` | `HotSpot`, `Text` response | - | Sets the script response for the specified `HotSpot`. |
| `HotSpot_NoCondition()` | `HotSpot` | - | Removes any conditions associated with the specified `HotSpot`. | 
| `ContainsCharacter()` | `HotSpot`, `Character` char | `Bool` | Checks if the specified `Character` is within the bounds of the `HotSpot`. |
| `ContainsVehicle()` | `HotSpot`, `Vehicle` veh | `Bool` | Checks if the specified `Vehicle` is within the bounds of the `HotSpot`. |

## HUD Marker

| Action | Inputs | Output | Description |
| :--- | :--- | :--- | :--- |
| `SetHotSpot()` | ? `Area` area | - | Shows the HUD marker at `area`, or hides it if omitted. |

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
