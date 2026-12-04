# Vehicle Colours

The 27 valid colour names for [CreateAIVehicle()](../specifics/vehicles.md#creation-conversions) and `RequestParkedVehicle()`, extracted from `s_colorHashes` in `main.nso` (`LegoCityVehicleSettings::LoadLegoCityVehiclesResources`).

Colours are matched case-insensitively (`NuStrHashUpperCaseFNV1`), so `"Red"`, `"RED"`, and `"red"` all work.

| ID | Swatch | Colour Name |
| :---: | :---: | :--- |
| `0` | <span class="colour-swatch" style="background: #313031;"></span> | `BLACK` |
| `1` | <span class="colour-swatch" style="background: #205DA4;"></span> | `BLUE` |
| `2` | <span class="colour-swatch" style="background: #18305A;"></span> | `BLUEDARK` |
| `3` | <span class="colour-swatch" style="background: #9CC2F6;"></span> | `BLUELIGHT` |
| `4` | <span class="colour-swatch" style="background: #7B5D39;"></span> | `BROWN` |
| `5` | <span class="colour-swatch" style="background: #312000;"></span> | `BROWNDARK` |
| `6` | <span class="colour-swatch" style="background: #BD9541;"></span> | `GOLD` |
| `7` | <span class="colour-swatch" style="background: #008531;"></span> | `GREEN` |
| `8` | <span class="colour-swatch" style="background: #004420;"></span> | `GREENDARK` |
| `9` | <span class="colour-swatch" style="background: #DEEA94;"></span> | `GREENLIGHT` |
| `10` | <span class="colour-swatch" style="background: #A4CA18;"></span> | `GREENYELLOW` |
| `11` | <span class="colour-swatch" style="background: #626562;"></span> | `GREYDARK` |
| `12` | <span class="colour-swatch" style="background: #8B14A4;"></span> | `LILAC` |
| `13` | <span class="colour-swatch" style="background: #4A1C94;"></span> | `LILACDARK` |
| `14` | <span class="colour-swatch" style="background: #C5855A;"></span> | `NOUGAT` |
| `15` | <span class="colour-swatch" style="background: #FFC694;"></span> | `NOUGATLIGHT` |
| `16` | <span class="colour-swatch" style="background: #FF5D00;"></span> | `ORANGE` |
| `17` | <span class="colour-swatch" style="background: #D5389C;"></span> | `PINK` |
| `18` | <span class="colour-swatch" style="background: #FF9DCD;"></span> | `PINKLIGHT` |
| `19` | <span class="colour-swatch" style="background: #B40000;"></span> | `RED` |
| `20` | <span class="colour-swatch" style="background: #730018;"></span> | `REDDARK` |
| `21` | <span class="colour-swatch" style="background: #089DA4;"></span> | `TURQUOISE` |
| `22` | <span class="colour-swatch" style="background: #7BCADE;"></span> | `TURQUOISELIGHT` |
| `23` | <span class="colour-swatch" style="background: #C5C6C5;"></span> | `WHITE` |
| `24` | <span class="colour-swatch" style="background: #FFCA10;"></span> | `YELLOW` |
| `25` | <span class="colour-swatch" style="background: #F6AA00;"></span> | `YELLOWDARK` |
| `26` | <span class="colour-swatch" style="background: #FFEE6A;"></span> | `YELLOWLIGHT` |

```sf
Vehicle vCar(CreateAIVehicle("Hero", "Enforcer", pos, 0, "Red"));
```
