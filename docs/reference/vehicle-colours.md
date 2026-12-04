# Vehicle Colours

The 27 valid colour names for [CreateAIVehicle()](../specifics/vehicles.md#creation-conversions) and `RequestParkedVehicle()`, extracted from `s_colorHashes` in `main.nso` (`LegoCityVehicleSettings::LoadLegoCityVehiclesResources`).

Colours are matched case-insensitively (`NuStrHashUpperCaseFNV1`), so `"Red"`, `"RED"`, and `"red"` all work.

| ID | Colour Name |
| :---: | :--- |
| `0` | `BLACK` |
| `1` | `BLUE` |
| `2` | `BLUEDARK` |
| `3` | `BLUELIGHT` |
| `4` | `BROWN` |
| `5` | `BROWNDARK` |
| `6` | `GOLD` |
| `7` | `GREEN` |
| `8` | `GREENDARK` |
| `9` | `GREENLIGHT` |
| `10` | `GREENYELLOW` |
| `11` | `GREYDARK` |
| `12` | `LILAC` |
| `13` | `LILACDARK` |
| `14` | `NOUGAT` |
| `15` | `NOUGATLIGHT` |
| `16` | `ORANGE` |
| `17` | `PINK` |
| `18` | `PINKLIGHT` |
| `19` | `RED` |
| `20` | `REDDARK` |
| `21` | `TURQUOISE` |
| `22` | `TURQUOISELIGHT` |
| `23` | `WHITE` |
| `24` | `YELLOW` |
| `25` | `YELLOWDARK` |
| `26` | `YELLOWLIGHT` |

```sf
Vehicle vCar(CreateAIVehicle("Hero", "Enforcer", pos, 0, "Red"));
```
