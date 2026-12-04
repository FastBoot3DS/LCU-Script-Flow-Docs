# Vehicle Seats

Seat names used by `Character_EnterVehicle()`, `Character_SetVehicle()`, [Vehicle_GetOccupant()](../specifics/vehicles.md#seats-drivers-occupants), `Vehicle_SetSeatLocked()`, and `Vehicle_IsSeatLocked()`.

Extracted from `ScriptHelper::GetVehicleSeatIndex()` (`0x7100cbdef0`) in `main.nso`.

| Seat ID | Seat Name |
| :---: | :--- |
| `1` | `Driver` |
| `2` | `Passenger1` |
| `3` | `Passenger2` |
| `4` | `Passenger3` |
| `5` | `Passenger4` |
| `6` | `Passenger5` |
| `7` | `Passenger6` |
| `8` | `Passenger7` |

Seats are matched case-insensitively and can be passed either as `Text` (`"Driver"`, `"Passenger1"`) or as a `#Flag` / `Hash` (`#Driver`, `#Passenger1`):

```sf
cPlayer1.EnterVehicle(vCar, "Driver");
npc.EnterVehicle(vCar, #Passenger1);
```
