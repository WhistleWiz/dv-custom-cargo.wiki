All cargo has properties related to how it interacts with the world.

The default values provided with the mod are the same values used when such properties don't exist, so you can easily reset them if you are not sure what to change.

# Valid Combinationss

There are some limits to what types can be combined. If the combination is not here, it's very likely that it will not produce the effects you expect.

| Liquid | Gas | Solid |
| :----: | :-: | :---: |
| Oil<br>Flammable<br>Explosive<br>Radioactive | Flammable<br>Explosive<br>Radioactive | Flammable<br>Explosive<br>Radioactive |

# Leaks

To add leaks to a cargo model (instead of to the car itself like tankers), add a child to it whose name stars with `LeakPositions`.

Vanilla tanker cars, and some vanilla cargos available with this mod (ISO Tanks, some military containers) already include these transforms and will automatically work.

# Reactions

Reactions control how cargo interacts with hazmat effects like fires and other cargo leaks.