# Welcome to ProjectCleaner Wiki!
<p align="center">
<img width="960" alt="IconPjcRaw1920x1080" src="https://github.com/ashe23/ProjectCleaner/assets/8270558/265ed34e-1b7b-46fb-953c-bc0d37c10fd1">
</p>

***

## How to Use?
Click on the `Scan Project` button to view the assets that have been detected. The results will be displayed in a per-folder tree view with detailed statistics on how many unused assets each folder contains. If you wish, you can exclude certain assets. Next, click on the "Clean Project" button, and it will delete all unused assets and empty folders in the project.

## Unused Assets

Before understanding which assets are considered "Unused", we need to define the criteria for an asset being "Used". An asset is considered "Used" if it falls under any of the following categories:

* The asset is a [Primary](#Primary) asset.
* The asset is an [Editor](#Editor) specific asset.
* The asset is [Indirect](#Indirect) .
* The asset is [ExtReferenced](#ExtReferenced).
* The asset is [Excluded](#Excluded).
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

### Indirect
Sometimes we use assets in source code or config files. For instance, we might use a Material from `StarterContent` in the source code, loading it programmatically using C++.

<p align="center">
<img width="611" alt="Screenshot 2023-06-04 012246" src="https://github.com/ashe23/ProjectCleaner/assets/8270558/08228afd-0631-44ff-837c-35e0d4f35f5d">
</p>

```cpp
static ConstructorHelpers::FObjectFinder<UMaterial> Material(TEXT("/Game/StarterContent/Materials/M_ColorGrid_LowSpec.M_ColorGrid_LowSpec"));
if (Material.Succeeded())
{
	// using material
}
```
Now you compiled and everything works perfectly. But what happens if we try to delete that asset from ContentBrowser? Lets see.

<p align="center">
<img width="453" alt="Screenshot 2023-06-04 012358" src="https://github.com/ashe23/ProjectCleaner/assets/8270558/df4919ac-63e9-4d09-bc6d-8c6de291795d">
</p>

As you can observe, there's no clear indication that this asset is being used in the source code. If we delete it, we will receive a `CDO` error upon the next editor load.

Another example is asset usage in project configurations.

<p align="center">
<img width="800" alt="Screenshot 2023-06-04 011545" src="https://github.com/ashe23/ProjectCleaner/assets/8270558/e6a49ef1-883c-42db-bba8-ac8d782d9932">
</p>

All these assets are tracked by the plugin and can be viewed in the `Assets Indirect` tab.

<p align="center">
<img width="1920" alt="Screenshot 2023-06-04 013021" src="https://github.com/ashe23/ProjectCleaner/assets/8270558/6a0a5f8b-66fb-457e-8673-cb90470c2e2e">
</p>

As you can see, our material that we used in the source code earlier is detected and will now be marked as a `Used` asset. For additional information, the file path and line number where the asset is used are also displayed.

### ExtReferenced
These are assets that have external references outside the project's `Content` folder.

### Excluded
While the plugin can detect most unused assets, there may be situations where a user might want to exclude certain types of assets from scanning. Fortunately, we have asset exclude settings where you can specify which folders, assets, or asset classes to exclude. Note that the buttons in the toolbar and the buttons in the context menu perform the same actions. 

<p align="center">
<img width="400" alt="Screenshot 2023-06-04 013832" src="https://github.com/ashe23/ProjectCleaner/assets/8270558/7c4c9768-57b8-4ecd-9dbc-1e768c3455a6">
<img width="400" alt="Screenshot 2023-06-04 013945" src="https://github.com/ashe23/ProjectCleaner/assets/8270558/4d14fd73-6f21-4f5d-84f7-26d5d02c2a04">
</p>

If you want to view the excluded assets, you can activate the `ProjectCleaner Filters` -> `Assets Excluded` filter in the `ContentBrowser`.

<p align="center">
<img width="1000" alt="Screenshot 2023-06-04 014343" src="https://github.com/ashe23/ProjectCleaner/assets/8270558/a2211d16-c6f6-447e-a371-e4b967318e51">
</p>

## Corrupted Assets
There may be situations when not all assets load correctly. While there could be many possible reasons that we can't cover exhaustively, all asset files with engine asset file extensions that are not loaded will be displayed in the `Assets Corrupted` tab.

<p align="center">
<img width="1000" alt="Screenshot 2023-06-04 015415" src="https://github.com/ashe23/ProjectCleaner/assets/8270558/e998cf9a-8442-4748-a5cc-c7d8365b5c3a">
</p>

## External Files
The plugin also displays files that are not engine asset files but reside in the project's Content folder. Again, you can exclude the files you need and delete the rest. There may be situations where a folder appears empty in the `ContentBrowser`, but you can't delete it. In such cases, navigate to the `Files External` tab to view and remove all files you consider unused.
<p align="center">
<img width="1000" alt="Screenshot 2023-06-04 020016" src="https://github.com/ashe23/ProjectCleaner/assets/8270558/6494734e-a49d-42ae-b3c2-0506cd1f646f">

</p>

## Blueprints and Python
Most of plugin functionality are exposed via `UPjcSubsystem` class and can be used in blueprints or python scripts.