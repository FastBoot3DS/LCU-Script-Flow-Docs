# Legacy Functions (`ScrFunc` / `ScrAction`)

Alongside native `SAction`s, Script Flow (`.sf`) scripts can call global functions from TT Games's `GameScriptContext` system (`ScrFunc_*` and `ScrAction_*`).

Unlike native `SAction`s, these functions parse arguments dynamically via `cParseContextItem` and often accept `Name=Value` named parameters and `#Flag` literals (see [Legacy Overview](index.md)).

---

## Traffic & AI Networks

| Action | Description |
| :--- | :--- |
| `CreateTrafficZone()` | Creates a traffic zone with area, priority, and vehicle group weights |
| `DestroyTrafficZone()` | Destroys a traffic zone |
| `EnableTraffic()` | Enables ambient traffic with speed and active-count settings |
| `DisableTraffic()` | Disables ambient traffic |
| `DisableLegacyMovingTraffic()` | Disables legacy moving traffic |
| `AddTrafficVehicleModel()` | Registers a vehicle model for traffic spawning |
| `AddOptionalCommonTrafficVehicleModels()` | Registers optional common traffic vehicle models |
| `RemoveTrafficVehicleModel()` | Removes a vehicle model from traffic spawning |
| `EnableTrafficVehicleModel()` | Enables or disables a traffic vehicle model |
| `ClearTrafficVehicleModels()` | Clears registered traffic vehicle models |
| `AddVehicleToTrafficNetwork()` | Adds a vehicle to the traffic network |
| `RemoveVehicleFromTrafficNetwork()` | Removes a vehicle from the traffic network |
| `EnableAINetworkByArea()` | Enables an AI navigation network within an area |
| `ChangeEdgeGroup()` | Updates an AI navigation edge group |
| `ChangeNodeGroup()` | Updates an AI navigation node group |

---

## Characters, Party & Combat

| Action | Description |
| :--- | :--- |
| `ActivateChar()` | Activates a character |
| `DeactivateChar()` | Deactivates a character |
| `GetCharacterName()` | Gets a character's name |
| `GetCharacterFlags()` | Reads character flags |
| `SetCharacterFlags()` | Sets character flags |
| `ClearCharacterFlags()` | Clears character flags |
| `ReleaseCharacterFlags()` | Releases character flags |
| `SetCharacterInfo()` | Updates character info |
| `SetCharacterAttachment()` | Attaches an object to a character |
| `SetHitPoints()` | Sets character hit points |
| `SetInvulnerable()` | Toggles invulnerability |
| `Kill()` | Kills the target character |
| `SnapToPosition()` | Snaps a character to a position |
| `OverrideAnimation()` | Overrides a character's animation |
| `SetAnimationLayers()` | Configures animation layers |
| `DisableAvoidance()` | Disables character avoidance |
| `ClearLastSafePosition()` | Clears the stored last safe position |
| `InParty()` | Checks if a character is in the party |
| `PlayerCount()` | Returns the active player count |
| `GetClosestPlayer()` | Finds the closest player |
| `GetPartyFollowPlayerOffset()` | Gets party follow offset for a player |
| `TagCharacter()` | Tags a character |
| `SetMy()` | Sets context target (`my`) reference |
| `SetOpponent()` | Sets combat opponent |
| `SetMoveTarget()` | Sets AI movement target |
| `SetShootTarget()` | Sets AI shooting target |
| `RegisterBrawler()` | Registers a brawler AI |
| `AllowOpponentManagerSelection()` | Enables/disables opponent manager selection |
| `RegisterOpponentManagerAttacker()` | Registers an attacker with the opponent manager |
| `SetKrawlieGroupFlags()` | Sets Krawlie group flags |
| `ClearKrawlieGroupFlags()` | Clears Krawlie group flags |
| `SetKrawlieSpawnerFlags()` | Sets Krawlie spawner flags |
| `ClearKrawlieSpawnerFlags()` | Clears Krawlie spawner flags |

---

## Camera, Cutscenes & UI

| Action | Description |
| :--- | :--- |
| `PlayCutScene()` | Plays a cutscene |
| `CutScenePlaying()` | Checks if a cutscene is currently playing |
| `WaitForCutSceneToEnd()` | Yields until the current cutscene finishes |
| `MiniCutPlaying()` | Checks if a minicut is currently playing |
| `WaitForMiniCutToEnd()` | Yields until the current minicut finishes |
| `SetCameraRail()` | Sets a camera rail |
| `SetCameraRoll()` | Sets camera roll |
| `SetCameraVolume()` | Sets a camera volume |
| `SetIgnoreCamVolumes()` | Toggles ignoring camera volumes |
| `SetSplitAreaSettings()` | Configures split-screen area settings |
| `DrawBossHitPoints()` | Draws boss health UI |
| `DrawDoorMarker()` | Draws a door marker |
| `ActivateHint()` | Activates a gameplay hint |
| `SetMessage()` | Sets an on-screen message |
| `SetFlowInterfaceFlags()` | Sets UI flow interface flags |
| `ClearFlowInterfaceFlags()` | Clears UI flow interface flags |

---

## World, AddOns, Audio & Misc

| Action | Description |
| :--- | :--- |
| `FreePlay()` | Checks or toggles Free Play mode |
| `PlaySFX()` | Plays a sound effect |
| `AddVfx()` | Spawns a visual effect |
| `SetLEDObjectVisible()` | Toggles LED object visibility |
| `SetCheckPoint()` | Sets a checkpoint |
| `SetStreamingLevelInfo()` | Updates streaming level info |
| `SetGizmoFlags()` | Sets gizmo flags |
| `ClearGizmoFlags()` | Clears gizmo flags |
| `SetSpecialObjFlags()` | Sets special object flags |
| `ClearSpecialObjFlags()` | Clears special object flags |
| `SetBlockTypes()` | Sets block types |
| `IncrementMiniKitCounter()` | Increments the minikit counter |
| `GetVehicleInfo()` | Gets vehicle info |
| `GetVehicleName()` | Gets a vehicle's name |
| `GetLocatorFromSetIndex()` | Gets a locator from a locator set by index |
| `AddAdditionalResident()` | Adds an additional resident resource |
| `CreateTargetAddOn()` | Creates a target AddOn |
| `FindCreatureAddon()` | Finds a creature AddOn |
| `FindLevelAddon()` | Finds a level AddOn |
| `FindScriptAddon()` | Finds a script AddOn |
| `CreatureAddonExists()` | Checks if a creature AddOn exists |
| `LevelAddonExists()` | Checks if a level AddOn exists |
| `ScriptAddonExists()` | Checks if a script AddOn exists |
| `SendToScriptLevelAddOn()` | Sends a message to a script level AddOn |
| `IntegerToText()` | Converts an integer to `Text` |
| `ResetContext()` | Resets the script context |
| `PrintFrame()` | Prints debug frame info |
| `DebugDisablePostEffects()` | Disables post-processing effects (debug) |

---

## Legacy Actions (`ScrAction_*`)

### Movement, Combat & Character Actions

| Action | Description |
| :--- | :--- |
| `IAm()` | Sets character AI/identity state |
| `IAmVariant()` | Sets character AI/identity variant |
| `MoveToTarget()` | Moves toward a target |
| `MoveAwayFromTarget()` | Moves away from a target |
| `FaceTarget()` | Turns to face a target |
| `JumpToTarget()` | Jumps toward a target |
| `ShootAtTarget()` | Shoots at a target |
| `MeleeTarget()` | Performs a melee attack on a target |
| `MeleeShootTarget()` | Performs a combined melee/shoot attack |
| `ThrowItemAtTarget()` | Throws an item at a target |
| `PlayAnimation()` | Plays an animation |
| `PlaySpecialMove()` | Plays a special move |
| `InAnimation()` | Checks if playing an animation |
| `InContext()` | Checks if in a given context |
| `BeenHit()` | Checks if hit |
| `PressButton()` | Simulates or checks a button press |
| `ManageItem()` | Equips, gives, or removes an item |
| `HasItem()` | Checks if holding an item |
| `ManageTakeOver()` | Manages character takeover |
| `MechCharacterCodeCutOut()` | Triggers code cutout on a mech character |
| `ScaleOverride()` | Overrides character scale |
| `GetCharacterInfo()` | Queries character info |
| `EmitCoins()` | Emits studs/coins |

### AddOns & Activities

| Action | Description |
| :--- | :--- |
| `AddOn()` | Runs/references an AddOn |
| `CharacterAddOn()` | Runs/references a character AddOn |
| `LevelAddOn()` | Runs/references a level AddOn |
| `ScriptLevelAddOn()` | Runs/references a script level AddOn |
| `CreateAddOn()` | Creates an AddOn |
| `CreateCharacterAddOn()` | Creates a character AddOn |
| `CreateLevelAddOn()` | Creates a level AddOn |
| `DestroyAddOn()` | Destroys an AddOn |
| `DestroyCharacterAddOn()` | Destroys a character AddOn |
| `DestroyLevelAddOn()` | Destroys a level AddOn |
| `SendToAddOn()` | Sends a message to an AddOn |
| `SendToCharacterAddOn()` | Sends a message to a character AddOn |
| `SendToLevelAddOn()` | Sends a message to a level AddOn |
| `WaitForAddOnComplete()` | Waits until an AddOn completes |
| `WaitForAddOnCondition()` | Waits for an AddOn condition |
| `CreateActivity()` | Creates an activity |
| `RunActivities()` | Runs activities |

### World, Gizmos, Checks & Misc

| Action | Description |
| :--- | :--- |
| `GetBuildInfo()` | Checks build/platform info (e.g. `#Switch`) |
| `BeenToLevel()` | Checks if a level has been visited |
| `GetCheckPoint()` | Gets checkpoint state |
| `GetMessage()` | Checks/gets a message |
| `GetGizmoFlags()` | Reads gizmo flags |
| `WaitForGizmoFlags()` | Waits for gizmo flags |
| `GizmoInteract()` | Interacts with a gizmo |
| `CanUseGizmo()` | Checks if a gizmo can be used |
| `GoThroughDoor()` | Sends character through a door |
| `GetSpecialObjFlags()` | Reads special object flags |
| `GetKrawlieGroupFlags()` | Reads Krawlie group flags |
| `GetKrawlieSpawnerFlags()` | Reads Krawlie spawner flags |
| `GetFlowInterfaceFlags()` | Reads UI flow interface flags |
| `Range()` | Checks distance/range condition |
| `InVolume()` | Checks if inside a volume |
| `InDirection()` | Checks facing/direction condition |
| `Random()` | Random check/value |
| `Wait()` | Waits for a duration or condition |
| `ShakeCamera()` | Triggers camera shake |
| `ScreenWrite()` | Writes debug text to screen |
| `NeedHelpWithTriggers()` | Checks if trigger help is needed |
| `HelpWithTriggers()` | Displays trigger help |

### `GetBuildInfo()`

```sf
Number GetBuildInfo(#Flag, ...);

// Example:
if (GetBuildInfo(#Switch))
{
    EnableTraffic(MinSpeed=3.0, MaxSpeed=5.0, MaxUniqueModels=0, MaxActive=16);
}
```

Returns `1.0` if all passed `#Flag` tags match the current build (and `0.0` otherwise). Supported tags in `main.nso` (`0x7100cdcd38`) include:

- **Platforms:** `#Switch`, `#NX`, `#WiiU`, `#PS4`, `#PS3`, `#XboxOne`, `#PC`, `#DX11`
- **Build types:** `#Master`, `#Debug`, `#Demo`

---

## Examples (from Retail `ACTIVATING.SF`)

```sf
Function SetupTraffic()
{
    DisableLegacyMovingTraffic();

    if (GetBuildInfo(#Switch))
    {
        EnableTraffic(MinSpeed=3.0, MaxSpeed=5.0, MaxUniqueModels=0, MaxActive=16);
    }
    else
    {
        EnableTraffic(MinSpeed=3.0, MaxSpeed=5.0, MaxUniqueModels=0, MaxActive=24);
    }
}

Function CreateTrafficZones()
{
    CreateTrafficZone(Name=#DisableAllPolice,
        #Global, Enabled=0, Priority=10,
        AddVehicleGroup="AllPoliceVehicles", 0.0);

    CreateTrafficZone(Name=#Pursuers,
        #Global, Priority=100);
}
```
