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

> [!IMPORTANT]
> The leaks parent object **MUST** be at the origin!
>
> ![image](https://github.com/derail-valley-modding/custom-car-loader/assets/9304724/7b3815fd-9c38-4e0b-afff-6a346e584ad1)

# Reactions

Reactions control how cargo interacts with hazmat effects like fires and other cargo leaks.

# Licenses

Depending on what properties you added to the cargo, the inspector provides a button that will assign the highest necessary license for you.

Otherwise, the official stance on which cargo needs which license is the following:

* Hazmat 1 allows flammable, asphyxiating and oxidizing cargo
* Hazmat 2 allows explosive, corrosive and toxic cargo
* Hazmat 3 allows radioactive and biohazardous cargo