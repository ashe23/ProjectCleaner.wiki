**For better understanding how plugin works, lets first define which assets we considering  **UNUSED**.**

### Used asset criterias:
1. Is Primary Asset
1. Is Dependency of primary asset
1. Used indirectly (in source code or config files)
1. Has external referencers outside "/Game" folder
1. Is excluded asset

So any asset that do not satisfies those criterias will be considered unused.

## Now lets examine criteria one by one
### 1. Primary assets
![](https://i.ibb.co/XSCxTQd/2021-08-19-18-51-30.png)<br>
Level assets for example are primary by default. But you can create primary assets by yourself.<br>
If you create class inherited from `UPrimaryDataAsset` and then register it in AssetManager. <br>
As an example you can look at [ActionRPG](https://www.unrealengine.com/marketplace/en-US/product/action-rpg-01) project from epics.<br>
![](https://i.ibb.co/0JXvztm/image.png)<br>
And its settings<br>
![](https://i.ibb.co/g6ynzH0/image.png)<br>


Here link to official docs about [PrimaryAssets](https://docs.unrealengine.com/4.26/en-US/ProductionPipelines/AssetManagement/#:~:text=Conceptually%2C%20the%20Asset%20management%20system,is%20obtained%20by%20calling%20GetPrimaryAssetId%20.).<br>


### 2. Primary assets dependency
Any asset that used by primary assets will be considered as used asset and remain untouched.

### 3. Used Indirectly
Sometimes we using assets in source code or config files.

For example:<br>
Suppose we have some `M_TestMaterial` asset that we using in `MyActor.cpp` file.<br>
![](https://i.ibb.co/yk5twZg/2021-08-19-19-11-31.png)<br>
```cpp
AMyActor::AMyActor()
{
	// Set this actor to call Tick() every frame.  You can turn this off to improve performance if you don't need it.
	PrimaryActorTick.bCanEverTick = true;

	static ConstructorHelpers::FObjectFinder<UMaterial> Material(TEXT("Material'/Game/M_TestMaterial.M_TestMaterial'"));
	if (Material.Succeeded())
	{
		// using material
	}
}
```


Now lets try to delete it from content browser<br>
![](https://i.ibb.co/1qbk8XV/image.png)<br>
<br>
As you can see engine wont warn us about asset being used in source code, if we delete it we will get CDO warning on next engine loading.
<br>
<br>
![](https://i.ibb.co/vQS7GBM/image.png)<br>

So to prevent this from happening plugin scans following folders
* Config
* Source
* Plugins (and its Config and Source folders)

and finds all assets that used indirectly and those assets we also mark as used.
You can see all of those assets in "Indirectly used assets" tab.<br>
![](https://i.ibb.co/y0qFsYk/image.png)
<br>
<br>
### 4. Has external referencers outside "/Game" folder
Suppose we created Blueprint in 'Engine Content' folder, which uses some static mesh located in '/Game' folder<br>
<br>
![](https://i.ibb.co/fn8Xn4p/image.png)<br>
![](https://i.ibb.co/FDP2b30/image.png)<br>
<br>
Now we have this type of connections in 'Reference Viewer'<br>
![](https://i.ibb.co/c6FyR0T/image.png)<br>

In this situation SM_Monkey will be considered used and wont be included in scanning.

### 5) Is Excluded assets
User can configure ProjectCleaner plugin scan methods and exclude specified assets from scanning.

Available operations:
* Exclude Options:
> * Path
> * Classes
* Exclude selected assets
* Exclude assets of this type


![](https://i.ibb.co/fY7qCLf/image.png)

Excluded assets wont be deleted and will be available for preview in seperate "ExcludedAssets" tab.
