# Vehicles

The `Vehicle` type (ID `9`, internal type `ApiVehicle*`) represents a vehicle object in the game world.

## Creation & Conversions

| Action | Inputs | Output | Description |
| :--- | :--- | :--- | :--- |
| `Vehicle()` | `Text` name | `Vehicle` | Looks up a `Vehicle` by name |
| `Vehicle()` | `Text` name, `WorldLevel` level | `Vehicle` | Looks up a `Vehicle` by name in a specific `WorldLevel` |
| `Position()` | `Vehicle` | `Position` | Gets the world position of the specified `Vehicle` |
| `Text()` | `Vehicle` | `Text` | Gets the name of the specified `Vehicle` |
| `CreateAIVehicle()` | `Text` subType, `Text` type, `Position` pos, ? `Number` rot, ? `Text` colour | `Vehicle` | Creates a new AI-controlled vehicle at `pos` (see [Types](../reference/vehicle-types.md) & [Colours](../reference/vehicle-colours.md)) |
| `GetVehicle()` | — | `Vehicle` | Returns "This ApiVehicle" |
| `GetVehicleInArea()` | `Area` area | `Vehicle` | Returns a `Vehicle` inside the specified `Area` |

---

## Position, Movement & Spatial Checks

| Action | Inputs | Output | Description |
| :--- | :--- | :--- | :--- |
| `Vehicle_GetPosition()` | `Vehicle` | `Position` | Returns the vehicle's world `Position` |
| `Vehicle_SetPosition()` | `Vehicle`, `Position` pos | — | Sets the vehicle's `Position` |
| `Vehicle_Teleport()` | `Vehicle`, `Position` pos, `Number` rot | — | Teleports the vehicle to `pos` with facing angle `rot` |
| `Vehicle_GetDirection()` | `Vehicle` | `Number` | Returns the vehicle's facing angle |
| `Vehicle_SetDirection()` | `Vehicle`, `Number` rot | — | Sets the vehicle's facing angle |
| `Vehicle_GetSpeed()` | `Vehicle` | `Number` | Returns the vehicle's current speed |
| `DistanceTo()` | `Vehicle`, `Position` pos | `Number` | 3D distance from the vehicle to `pos` |
| `DistanceToXZ()` | `Vehicle`, `Position` pos | `Number` | Horizontal (XZ) distance from the vehicle to `pos` |
| `Vehicle_InArea()` | `Vehicle`, `Area` area | `Bool` | Returns `true` if the vehicle is inside `area` |
| `InArea()` | `Vehicle`, `Area` area | `Bool` | Returns `true` if the vehicle is inside `area` |
| `OnScreen()` | `Vehicle` | `Bool` | Returns `true` if the vehicle is currently visible on screen |
| `VehicleAction_IsOnItsSide()` | `Vehicle` | `Bool` | Returns `true` if the vehicle is tipped on its side |
| `IsSubmerged()` | `Vehicle` | `Number` | Returns submersion amount/state in water |
| `Vehicle_TriggerAutoUpright()` | `Vehicle` | — | Uprights the vehicle automatically |
| `Vehicle_LockInPlace()` | `Vehicle`, `Bool` lock | — | Locks or unlocks the vehicle's movement |
| `Vehicle_SetCanRamp()` | `Vehicle`, `Bool` allow | — | Toggles whether the vehicle can use ramps |

---

## Seats, Drivers & Occupants

| Action | Inputs | Output | Description |
| :--- | :--- | :--- | :--- |
| `Vehicle_GetDriver()` | `Vehicle` | `Character` | Returns the current driver `Character` |
| `Vehicle_GetOccupant()` | `Vehicle`, `Text` seat | `Character` | Returns the occupant in `seat` (see [Vehicle Seats](../reference/vehicle-seats.md)) |
| `Vehicle_HasOccupant()` | `Vehicle`, `Character` char | `Bool` | Returns `true` if `char` is inside the vehicle |
| `Vehicle_AssignCharacter()` | `Vehicle`, `Text` charName | — | Assigns a character to the vehicle |
| `Vehicle_SetLocked()` | `Vehicle`, `Bool` locked | — | Locks or unlocks all seats on the vehicle |
| `Vehicle_IsLocked()` | `Vehicle` | `Bool` | Returns `true` if the vehicle is locked |
| `Vehicle_SetSeatLocked()` | `Vehicle`, `Text` seat, `Bool` locked | — | Locks or unlocks a specific seat |
| `Vehicle_IsSeatLocked()` | `Vehicle`, `Text` seat | `Bool` | Returns `true` if the specified seat is locked |
| `Vehicle_OperateDoor()` | `Vehicle`, `Bool` open, `Bool` instant | — | Opens or closes the vehicle's doors |
| `SetQueryDismount()` | `Vehicle`, `Bool` enable | — | Toggles query-dismount behavior |
| `IsQueryDismountSet()` | `Vehicle` | `Bool` | Returns `true` if query-dismount is enabled |
| `Vehicle_AddKrawliePassenger()` | `Vehicle`, `Text` type | — | Adds a Krawlie passenger to the vehicle |
| `Vehicle_CreateKrawlieDriver()` | `Vehicle`, `Text` subType, `Text` type | — | Creates a Krawlie driver in the vehicle |
| `Vehicle_TechnoVehicleControlledBy()` | `Vehicle` | `Character` | Returns the `Character` remote-controlling the vehicle |

---

## Health, Destruction & Flags

| Action | Inputs | Output | Description |
| :--- | :--- | :--- | :--- |
| `Vehicle_GetHealth()` | `Vehicle`, `Text` type | `Number` | Returns the vehicle's health |
| `Vehicle_SetHealth()` | `Vehicle`, `Text` type, `Number` health | — | Sets the vehicle's health |
| `SetInvulnerable()` | `Vehicle`, `Bool` invulnerable, ? `#Flags` | — | Toggles vehicle invulnerability |
| `Vehicle_SetBoobyTrap()` | `Vehicle`, `Bool` enable | — | Enables or disables booby-trap behavior |
| `Vehicle_SetBlowUpTimer()` | `Vehicle`, `Number` seconds | — | Sets a countdown timer before the vehicle explodes |
| `Vehicle_ExplodeCamera()` | `Vehicle` | — | Triggers camera shake/effect for vehicle explosion |
| `Vehicle_Destroy()` | `Vehicle`, ? `#Flags` | — | Destroys the vehicle |
| `Vehicle_Release()` | `Vehicle` | — | Releases the vehicle handle/instance |
| `Vehicle_EmitPickups()` | `Vehicle`, `Number` count, `Bool` flag | — | Emits stud pickups from the vehicle |
| `SetMissionCritical()` | `Vehicle`, `Bool` critical, `Bool` flag | — | Marks the vehicle as mission-critical |
| `IsMissionCritical()` | `Vehicle` | `Bool` | Returns `true` if the vehicle is mission-critical |
| `SetMissionCriticalRespawnAtStart()` | `Vehicle`, `Bool` enable | — | Toggles respawning mission-critical vehicle at start |
| `Vehicle_SetBossIcons()` | `Vehicle`, `#Flags` | — | Configures boss icons for the vehicle |
| `Vehicle_SetParked()` | `Vehicle`, `Bool` parked, `Number` param | — | Sets parked state |
| `Vehicle_SetScript()` | `Vehicle`, `Text` scriptName | — | Attaches a script to the vehicle |
| `SetMassMul()` | `Vehicle`, `Text` multiplier | — | Sets mass multiplier |
| `Vehicle_ReduceTumbling()` | `Vehicle`, `Number` factor | — | Reduces vehicle tumbling |
| `ForceMaxDetail()` | `Vehicle`, `Bool` enable | — | Forces maximum LOD detail on the vehicle |
| `Vehicle_DisableControls()` | `Vehicle`, `Bool` disable | — | Disables or enables player controls for the vehicle |
| `Vehicle_DisableManualAIControl()` | `Vehicle`, `Bool` disable | — | Disables or enables manual AI control |

---

## Driverless AI, Traffic & Population

| Action | Inputs | Output | Description |
| :--- | :--- | :--- | :--- |
| `Vehicle_DriverlessDriveTo()` | `Vehicle`, `Locator` loc, `Number` speed, `Vehicle` target, `Position` pos, `Number` radius, `Number` mode, ? `#Flags` | — | Drives a driverless vehicle toward a destination |
| `Vehicle_DriverlessPursue()` | `Vehicle`, `Character` target, `Number` speed, ? `#Flags` | — | Orders a driverless vehicle to pursue a `Character` |
| `Vehicle_DriverlessPursue()` | `Vehicle`, `Vehicle` target, `Number` speed, ? `#Flags` | — | Orders a driverless vehicle to pursue another `Vehicle` |
| `Vehicle_DriverlessFlee()` | `Vehicle`, `Character` fromChar, `Number` speed, ? `#Flags` | — | Orders a driverless vehicle to flee from a `Character` |
| `Vehicle_DriverlessFlee()` | `Vehicle`, `Vehicle` fromVeh, `Number` speed, ? `#Flags` | — | Orders a driverless vehicle to flee from another `Vehicle` |
| `Vehicle_DriverlessSetDriveToBoost()` | `Vehicle`, `Number` boost | — | Sets boost for driverless AI driving |
| `Vehicle_DriverlessAddDriveRubberBand()` | `Vehicle`, `Vehicle` target, `Character` charTarget, `Number` min, `Number` max | — | Adds rubber-banding to driverless AI driving |
| `Vehicle_IsTakingAction()` | `Vehicle` | `Bool` | Returns `true` if the vehicle AI is currently performing an action |
| `Vehicle_IsBoostEnabled()` | `Vehicle` | `Bool` | Returns `true` if boost is enabled |
| `Vehicle_SetUnlimitedBoost()` | `Vehicle`, `Number` mode | — | Enables or configures unlimited boost |
| `RequestParkedVehicle()` | `WorldLevel` level, `Text` subType, `Text` type, `Position` pos, ? `Number` rot, ? `Text` colour, ? `Bool` flag | — | Requests a parked vehicle spawn from population |
| `DestroyVehiclesFromPopulation()` | `Text` subType, `Text` type | — | Destroys population vehicles matching the given type |
| `EnableAggressiveVehiclesFromTraffic()` | `Text` subType, `Text` type, `Number` p1, `Number` p2, `Number` p3, ? `#Flags` | — | Enables aggressive traffic vehicles |
| `DisableAggressiveVehiclesFromTraffic()` | `Text` subType, `Text` type | — | Disables aggressive traffic vehicles |
| `KillTrafficVehicle()` | — | — | Kills/removes a traffic vehicle |
| `UnlockVehicleGroup()` | `Number` groupId | — | Unlocks a vehicle group |
| `PurgeVehicleModelPool()` | — | — | Purges the vehicle model pool |
| `DustOffVehicleModelPool()` | — | — | Refreshes/cleans the vehicle model pool |

---

## Trailers, Cranes, Rails & Splines

| Action | Inputs | Output | Description |
| :--- | :--- | :--- | :--- |
| `Vehicle_GetTrailer()` | `Vehicle` | `Vehicle` | Returns the attached trailer `Vehicle` |
| `Vehicle_ReleaseCarriage()` | `Vehicle` | — | Releases an attached carriage/trailer |
| `Vehicle_ConnectRailVehicles()` | `Vehicle` v1, `Vehicle` v2 | `Bool` | Connects two rail vehicles |
| `Vehicle_LockVelocityOfRailVehicle()` | `Vehicle`, `Bool` lock, `Number` vel, `Number` p2 | — | Locks velocity of a rail vehicle |
| `Vehicle_LockVelocityOfRailVehicleTimed()` | `Vehicle`, `Bool` lock, `Number` vel, `Number` p2, `Number` duration | — | Locks rail vehicle velocity for a duration |
| `Vehicle_AttachToSpline_YFree()` | `Vehicle`, `Text` spline, `Bool` flag | `Bool` | Attaches the vehicle to a spline (free Y) |
| `Vehicle_AttachToSpline_LoopTheLoop()` | `Vehicle`, `Text` spline | `Bool` | Attaches the vehicle to a loop-the-loop spline |
| `Vehicle_SetLimitsOnSpline()` | `Vehicle`, `Number` min, `Number` max | `Bool` | Sets min/max limits along a spline |
| `Vehicle_IsAtTheEndOfSpline()` | `Vehicle` | `Bool` | Returns `true` if the vehicle has reached the end of its spline |
| `Vehicle_SetCraneMode()` | `Vehicle`, `Bool` enable, `Bool` flag | — | Toggles crane mode |
| `Vehicle_SetPickupForCrane()` | `Vehicle`, `Gizmo` gizmo | — | Sets a `Gizmo` pickup for a crane vehicle |
| `Vehicle_GetCraneLoadIfGizmo()` | `Vehicle` | `Gizmo` | Returns the crane's current load if it is a `Gizmo` |
| `Vehicle_SetTargetForCraneLoad()` | `Vehicle`, `Gizmo` target, `Bool` flag | — | Sets the drop-off target `Gizmo` for a crane load |

---

## Info & Sirens

| Action | Inputs | Output | Description |
| :--- | :--- | :--- | :--- |
| `Vehicle_GetClass()` | `Vehicle` | `Text` | Returns the vehicle's class name |
| `Vehicle_GetCategory()` | `Vehicle` | `Text` | Returns the vehicle's category name |
| `Vehicle_GetModelName()` | `Vehicle` | `Text` | Returns the vehicle's model name |
| `VehicleAction_HasSiren()` | `Vehicle` | `Bool` | Returns `true` if the vehicle has a siren |
| `Vehicle_TurnOnSirene()` | `Vehicle`, `Bool` on | — | Turns the vehicle's siren on or off *(spelled `Sirene` in `main.nso`)* |

---

## Example

```sf
Global Character cPlayer1;
Vehicle vCar;

Position pos(cPlayer1.GetPosition());

State SpawnAndEnter() {
    Actions {
        vCar = CreateAIVehicle("Hero", "Enforcer", pos, 0);
        vCar.TurnOnSirene(true);
        cPlayer1.EnterVehicle(vCar, "Driver");
    }
}

SpawnAndEnter();
```
