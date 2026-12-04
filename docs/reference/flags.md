# Common `#Flags`

`#Flag` literals (type `7` for variadic `#Flags` lists, or `6` when passed as a single `Hash`) are used across Script Flow actions to pass options and modifiers.

Flags are matched case-insensitively. Below are the most common flags used across retail `.SF` scripts.

---

## Movement, Pathing & Driving

| Flag | Purpose |
| :--- | :--- |
| `#STRAIGHTLINE` | Move/drive in a straight line |
| `#FORCEFLATPACE` | Force a flat/constant movement pace |
| `#IGNORETRAFFICLIGHTS` | Ignore traffic lights while AI driving |
| `#IgnoreRoadRules` | Ignore road rules while AI driving |
| `#USEPARKOUR` | Allow parkour traversal during movement |
| `#OFFROAD` | Allow off-road driving |
| `#Avoid` | Enable avoidance |
| `#MATCHSPEED` | Match target speed |
| `#CLEARONARRIVAL` | Clear movement/waypoint on arrival |
| `#ADDASWAYPOINT` | Add target as a waypoint |

---

## Spawning, Cleanup & Physics

| Flag | Purpose |
| :--- | :--- |
| `#FadeIn` | Fade entity in on spawn/activation |
| `#FadeOutDestroy` | Fade entity out and destroy |
| `#Instant` | Apply immediately without transition |
| `#Release` | Release entity/handle |
| `#DontPush` | Prevent pushing |
| `#LockedIn` | Lock entity in place |
| `#NoTerrain` | Disable terrain collision |
| `#AnimModeSnap` | Snap animation mode |
| `#TakenOver` | Mark/filter taken-over state |
| `#RELEASEPURSUERS` | Release pursuers |

---

## Vehicles & Seats

| Flag | Purpose |
| :--- | :--- |
| `#Driver` | Driver seat (see [Vehicle Seats](vehicle-seats.md)) |
| `#Passenger1` – `#Passenger7` | Passenger seats 1–7 |
| `#AllowPassengers` | Allow passengers to enter |
| `#HasRider` | Vehicle has a rider |

---

## Traffic & Zones

Used with `AddTrafficVehicleModel()` and `CreateTrafficZone()`:

| Flag | Purpose |
| :--- | :--- |
| `#Common` | Marks vehicle model as common traffic |
| `#CommonCurrentGen` | Marks vehicle model as common on current-gen platforms |
| `#OptionallyCommon` | Marks vehicle model as optionally common |
| `#Global` | Marks a traffic zone as global |
| `#AddAllVehicles` | Adds all vehicle groups to a traffic zone |
| `#Emergency`, `#Industrial`, `#Residential`, `#Sports` | Traffic vehicle `Category=` tags |

---

## UI, Map & Hints

| Flag | Purpose |
| :--- | :--- |
| `#SHOWONDRC` | Show on Wii U GamePad / DRC |
| `#ShowOnMap` | Show on the minimap/map |
| `#ShowHint` | Show hint prompt |
| `#RestartHint` | Restart hint prompt |
| `#UseFlashUI` | Use Flash UI |
| `#GoalIcons` | Show goal icons |
| `#RobberIcons` | Show robber icons |
| `#GangRobberIcons` | Show gang robber icons |

---

## Platform & Build Flags

Used with [`GetBuildInfo()`](../legacy/functions.md#getbuildinfo):

`#Switch`, `#NX`, `#WiiU`, `#PS4`, `#PS3`, `#XboxOne`, `#PC`, `#DX11`, `#Master`, `#Debug`, `#Demo`
