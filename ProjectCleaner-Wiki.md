# Welcome to ProjectCleaner Wiki!
<p align="center">
<img width="960" alt="IconPjcRaw1920x1080" src="https://github.com/ashe23/ProjectCleaner/assets/8270558/265ed34e-1b7b-46fb-953c-bc0d37c10fd1">
</p>

***

## Definition of Unused Assets

Before understanding which assets are considered "Unused", we need to define the criteria for an asset being "Used". An asset is considered "Used" if it falls under any of the following categories:

* The asset is a [Primary](#Primary) asset.
* The asset is an [Editor](#Editor) specific asset.
* The asset is **Indirect**.
* The asset is **ExtReferenced**.
* The asset is **Excluded**.
* The asset is a dependency of another **Used** asset.

Therefore, any asset that does not satisfy any of the above criteria is considered **Unused**.

Now lets examine every category in more detail.

### Primary
If you are not familiar, with terms `Primary` or `Secondary` assets in unreal engine, I recommend you to read this [Docs](https://docs.unrealengine.com/5.2/en-US/asset-management-in-unreal-engine/) first.
Level assets for example are primary by default.

<p align="center">
<img width="611" alt="LevelAssets" src="https://github.com/ashe23/ProjectCleaner/assets/8270558/c2081053-3420-4914-b05a-bc2434a1da97">
</p>

But you can create or register primary assets by yourself, if you create class inherited from `UPrimaryDataAsset` and then register it in AssetManager.
As an example you can look at [ActionRPG](https://www.unrealengine.com/marketplace/en-US/product/action-rpg-01) project from epics.

<p align="center">
<img width="611" alt="AssetManager" src="https://github.com/ashe23/ProjectCleaner/assets/8270558/4bf9fa6b-2c85-4300-a659-d3c8b317216e">
</p>


### Editor
This category of assets includes classes such as `EditorTutorial`, `EditorUtilityBlueprint`, `EditorUtilityWidget`, and similar. These types of assets are not used in Maps, but serve as utilities within the editor.

<p align="center">
<img width="611" alt="Screenshot 2023-06-04 010440" src="https://github.com/ashe23/ProjectCleaner/assets/8270558/fc0ca005-3b06-428f-9d03-eb9eabe15721">
</p>
