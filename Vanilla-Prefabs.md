Instead of modelling cargo yourself to use on vanilla wagons, it's possible to use existing prefabs.

To do so, create a new empty object by right clicking the Hierarchy window, and choosing `Create Empty`. Add a `UseCargoPrefab` component to it, and pick which one you want from the list.

![image](https://github.com/WhistleWiz/dv-custom-cargo/assets/9304724/5f8d1270-207a-4b70-8699-699ee7b315e0)

![image](https://github.com/WhistleWiz/dv-custom-cargo/assets/9304724/1f41dc30-6266-40a6-adf9-36d14503557f)

These prefabs keep all functionality their base versions had, if such properties are enabled in the cargo's properties.

> [!IMPORTANT]
> The component must be added to the root of the prefab to work.

> [!WARNING]
> The prefab will be COMPLETELY replaced.

## Available Prefabs

### Containers

All shipping containers are available.

### Hazmat containers

All hazmat containers are available.

### Military containers

All military containers are available.

### Hazmat warnings

All hazmat warnings are available. These prefabs will disappear if the cargo reaches 100% damage.

Coming soon: images