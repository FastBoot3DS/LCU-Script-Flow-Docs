# Gizmos (`Gizmo`)

The `Gizmo` type (ID `31`, internal type `Gizmo*`) represents interactive LEGO objects in a level (switches, doors, buildables, props, super builds, etc.).

Actions that take `Gizmo` as their first parameter can also be called as member methods (e.g. `gizmo.Trigger()` or `Trigger(gizmo)`).

---

## Lookups & Conversions

| Action | Inputs | Output | Description |
| :--- | :--- | :--- | :--- |
| `Gizmo()` | `Text` | `Gizmo` | Looks up a `Gizmo` by name |
| `Gizmo()` | `Text`, `WorldLevel` | `Gizmo` | Looks up a `Gizmo` by name in a specific `WorldLevel` |
| `TileGizmo()` | `Text`, `WorldLevel` | `Gizmo` | Looks up a tile `Gizmo` by name in a specific `WorldLevel` |
| `Text()` | `Gizmo` | `Text` | Gets the name of the specified `Gizmo` |
| `Position()` | `Gizmo` | `Position` | Gets the `Position` of the specified `Gizmo` |
| `GetCentre()` | `Gizmo` | `Position` | Returns the center `Position` of the `Gizmo` |
| `GetDirection()` | `Gizmo` | `Number` | Returns the facing angle of the `Gizmo` |
| `DistanceTo()` | `Gizmo`, `Position` | `Number` | Returns distance from the `Gizmo` to a `Position` |

---

## State & Activation

| Action | Inputs | Output | Description |
| :--- | :--- | :--- | :--- |
| `SetActive()` | `Gizmo`, `Bool` | — | Enables or disables the `Gizmo` |
| `SetVisible()` | `Gizmo`, `Bool` | — | Shows or hides the `Gizmo` |
| `FadeIn()` | `Gizmo`, `Number` | — | Fades the `Gizmo` in over a duration |
| `FadeOut()` | `Gizmo`, `Number` | — | Fades the `Gizmo` out over a duration |
| `Trigger()` | `Gizmo` | — | Triggers the `Gizmo` |
| `Reset()` | `Gizmo` | — | Resets the `Gizmo` to its initial state |
| `JumpToComplete()` | `Gizmo` | — | Immediately completes the `Gizmo` |
| `InUse()` | `Gizmo` | `Bool` | Returns `true` if the `Gizmo` is currently in use |
| `HasFinished()` | `Gizmo` | `Bool` | Returns `true` if the `Gizmo` has finished |
| `HasFailed()` | `Gizmo` | `Bool` | Returns `true` if the `Gizmo` has failed |
| `GetOutput()` | `Gizmo`, `Number` | `Bool` | Reads the `Bool` state of an output channel |
| `GetType()` | `Gizmo` | `Number` | Returns the numeric gizmo type ID |
| `GetTriggeredByPlayer()` | `Gizmo` | `Character` | Returns the player `Character` that triggered the `Gizmo` |
| `SetTriggeredByPlayer()` | `Gizmo`, `Character` | — | Sets which player `Character` triggered the `Gizmo` |

---

## Colour, Icons & Swappers

| Action | Inputs | Output | Description |
| :--- | :--- | :--- | :--- |
| `SetColour()` | `Gizmo`, `Text` | — | Sets the colour of the `Gizmo` |
| `GetColour()` | `Gizmo` | `Number` | Returns the current colour index |
| `Gizmo_SwapperColour()` | `Gizmo`, `Text` | — | Sets the colour on a colour-swapper `Gizmo` |
| `Gizmo_GetSwapperColour()` | `Gizmo` | `Number` | Gets the current colour on a colour-swapper `Gizmo` |
| `SetIcon()` | `Gizmo`, `Number`, `Number`, `Number`, `Text` | — | Sets an icon on the `Gizmo` |
| `SetIcon()` | `Gizmo`, `Number`, `Number`, `Number`, `Text`, `Bool` | — | Sets an icon on the `Gizmo` with an extra `Bool` flag |
| `RemoveIcon()` | `Gizmo` | — | Removes the icon from the `Gizmo` |
| `SetGizmoHintComplete()` | `Text`, `Bool` | — | Marks a named gizmo hint as complete |

---

## Props, Minicuts & Layers

| Action | Inputs | Output | Description |
| :--- | :--- | :--- | :--- |
| `ResetSimpleProp()` | `Gizmo` | — | Resets a simple prop `Gizmo` |
| `DestroySimpleProp()` | `Gizmo` | — | Destroys a simple prop `Gizmo` |
| `GetSuperBuildValue()` | `Gizmo` | `Number` | Returns the brick cost / value of a Super Build |
| `CameraStartUp()` | `Gizmo` | — | Starts a camera gizmo |
| `CameraShutDown()` | `Gizmo` | — | Stops a camera gizmo |
| `MinicutEndStage()` | `Gizmo`, `Number` | — | Ends a minicut stage on the `Gizmo` |
| `MinicutGetPlayTime()` | `Gizmo`, `Number`, `Number` | `Number` | Gets minicut playback time |
| `SetMiniCutCanSplit()` | `Gizmo`, `Bool` | — | Sets whether a minicut can split-screen |
| `ForceGizmoLayerOn()` | `Number`, `Bool`, `WorldLevel` | — | Forces a gizmo layer on in a `WorldLevel` |
| `ForceGizmoLayerOff()` | `Number`, `Bool`, `WorldLevel` | — | Forces a gizmo layer off in a `WorldLevel` |

---

## Example

```sf
Gizmo gzSwitch("VaultSwitch");

State WaitForSwitch() {
    Actions {
        gzSwitch.SetActive(true);

        while (!gzSwitch.HasFinished()) {
            Wait();
        }
    }
}

WaitForSwitch();
```
