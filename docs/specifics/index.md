# Specifics

This section covers topics more in depth

!!! tip "Member Methods"

    Any action whose first input is a type (such as `Character`, `Vehicle`, `Job`, `Gizmo`, `HotSpot`, or `Array`) can also be called as a member method on a variable of that type — stripping any `Type_` prefix:

    === "Member Method"

        ```sf
        vCar.GetClass();
        ```

    === "Global Action"

        ```sf
        Vehicle_GetClass(vCar);
        ```

!!! note "Hashing Text Identifiers"

    Identifier parameters shown as `Text` in these tables (such as character/vehicle types, seat names, icons, or keys) are hashed internally as `Hash` values, so you can pass readable `Text` directly or a `Hash`.

!!! note "Optional Parameters"

    Optional parameters are indicated in the tables with `?` before the parameter's type (for example, `? Number rot`).

## Topics

- [Arrays](arrays.md)
- [CityArrays](city-arrays.md)
- [Characters](characters.md)
- [Vehicles](vehicles.md)
- [HotSpots](hotspots.md)
- [WorldLevels](world-levels.md)
- [Jobs](jobs.md)
- [Gizmos](gizmos.md)
- [Audio](audio.md)
