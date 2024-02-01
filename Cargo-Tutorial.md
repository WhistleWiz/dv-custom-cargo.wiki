To create cargo, you can create a json file manually, use the console application for minimal functionality, or use the Unity Editor package (required to pack models).

# Using the Unity package

Import the package into a project and it will automatically be setup for cargo creation. You do not need to use an empty project, and it is recommended to use the same project where [Custom Car Loader](https://github.com/derail-valley-modding/custom-car-loader) (CCL) is installed, if you used it before. Future functionality of CCL will be available in custom cargo too, which requires both mod packages in the same project.

## Creating cargo

Create a folder with the name of your cargo. Inside it, you can right click the Project view, and on the menu choose `Create > DVCustomCargo > Custom Cargo`. Name the asset as you wish.

![image](https://github.com/WhistleWiz/dv-custom-cargo/assets/9304724/931e2841-153e-4fa8-8b5b-967b4bf02302)

*An example cargo*

> [!NOTE]
> You can hover a field with your mouse to show a tooltip with what it does.

> [!WARNING]
> It is mandatory for the `Identifier` field to be unique. The mod **will refuse** to load any cargo that has the same ID as an existing one.

### Stations

Source and destination stations use the IDs, not the full names. You can also use IDs of stations from custom maps. The cargo will ONLY be loaded if there's at least one source and one destination station available in the current map. [Future content] You can also define the source and destination stations of the cargo in Mapify maps directly, without specifing them here.

<details>
<summary>Vanilla station IDs</summary>

* OWC
* FRS
* MFMB
* CSW
* IME
* MF
* FF
* HMB
* HB
* MB
* CM
* GF
* FM
* SM
* SW
* IMW
* OWN
* FRC
</details>

### Cargo groups

Cargo groups are groups of cargo that can be loaded together. The editor will enforce a group for a cargo to have itself.

You do not need multiple groups for multiple combinations, a group with cargos A, B and C will create jobs in multiple ways: (A), (B), (C), (A B), (A C), (B C), and (A B C).

> [!TIP]
> You can use the identifiers of other custom cargo mods or vanilla cargo in the groups. If those cargos aren't available (for example, you don't have one of the mods), the group will ignore the missing cargo.

### Translations

Custom cargo supports translations in 2 ways:
* Direct translation strings entered in the editor
* Online CSV file

> [!IMPORTANT]
> CSV files use [this template](https://github.com/derail-valley-modding/language-helper/blob/master/Data/translation_template.csv). Translations using these will update automatically as the file is updated.

## Assigning models

When loading custom cargo onto vanilla wagons, it's possible to use custom models. You can create a model set asset manually using `Create > DVCustomCargo > Model Collection` or use the button at the bottom of the cargo inspector to automatically create and assing it. Pick a car type before clicking the button, of course. Colliders for the cargo work the same way as colliders in CCL, you can check the [wiki article on that mod](https://github.com/derail-valley-modding/custom-car-loader/wiki/Colliders) for more information.

When cargo is loaded, a random model will be picked from the list.

### What about models for CCL wagons?

CCL support for custom cargo is coming in its next update. It can be setup like any other cargo directly on the car,  models here are only for vanilla wagons.

## Icons

In the same folder as your cargo asset, you can include a file named `icon.png`. This will automatically be assigned to the cargo and is the icon that shows up in the job papers when it is loaded onto a wagon.

> [!NOTE]
> If there're no models for a car type, no icon will show up when the car is loaded.

This is a template icon. Make sure you keep the image's size, or it will be stretched. Avoid exceeding the horizontal bounds to keep cargo within car limits, but vertically you can go outside the boundaries.

![icon](https://github.com/WhistleWiz/dv-custom-cargo/assets/9304724/0ceb8b6e-72b4-4c3f-8c9b-012e6b6f8bab)

<details>
<summary>Examples</summary>

Box loaded on top of a flatbed

![example](https://github.com/WhistleWiz/dv-custom-cargo/assets/9304724/fc239175-fcf8-4206-985c-963a0fd6e4de)

Pink container

![icon](https://github.com/WhistleWiz/dv-custom-cargo/assets/9304724/76b84ad7-3555-4b2f-a6fe-a95bcdff166b)

</details>

Similarly, you can include a file named `resource_icon.png`, which is the industry icon for the cargo. The template is below.

![resource_icon](https://github.com/WhistleWiz/dv-custom-cargo/assets/9304724/2b05b8ea-7f4a-4432-9cae-acd61ab6b7b6)

## Exporting

Once you have finished your cargo, just click the `Export` button. It will automatically zip your cargo into a mod that can be drag-and-dropped into UMM, or manually extracted to the mods folder.

> [!CAUTION]
> The mod will be validated before exporting. If it fails, the button will change colour and the reason will be printed in the console. You can click `Export` again and force the mod to be exported, but it might yield unexpected results ingame so please fix any warnings.

### Can I make a pack with multiple cargos?

Yes! Unfortunately the process is not yet automated, but you can include multiple cargos inside a single mod.

![image](https://github.com/WhistleWiz/dv-custom-cargo/assets/9304724/0d9091f1-8dec-4e87-8af9-3170ef7b494e)

The mod's folder should have the `Info.json` file for the mod, and a folder for each cargo included. The cargo folders do not need the `Info.json`, and you can safely delete it.

You also do not need to define the cargo groups on every cargo, just once.