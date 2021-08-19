Plugin have CLI interface for performing all operations from command line.

### How to use

* Make sure 'ProjectCleaner' plugin installed in project and enabled!
* Open Terminal
* Go to folder `{Location_Where_Engine_Installed}/UE_4.26/Engine/Binaries/Win64`
* Run cli to fixup redirectors `UE4Editor.exe <GameName or uproject> -run=ResavePackages -fixupredirects -autocheckout -projectonly -unattended`
* Run  `UE4Editor-Cmd.exe "{path_to_your_project}" -run=ProjectCleanerCLI`

Example:<br>
Engine Installed path : `W:\ue4_versions\UE_4.26\Engine\Binaries\Win64` <br>
Project path : `C:\dev\ue4\MyProject`

`./UE4Editor-Cmd.exe "C:\dev\ue4\MyProject\MyProject.uproject" -run=ProjectCleanerCLI`
<br>
<br>
![](https://i.ibb.co/sCgkK5m/img-09.png)

### CLI parameters
* -Check
* -ScanDevContent
* -DeleteEmptyFolders
* -ExcludeAssets = "/Game/Path1/Asset1.uasset , /Game/Path2/Asset2.uasset"
* -ExcludeAssetsInPath = "/Game/Blueprint/"
* -ExcludeAssetWithClass= "Blueprint,Material"

### -Check
> Shows only statistics. Wont perform any delete operations.
![](https://i.ibb.co/cgJQg9Z/image.png)
![](https://i.ibb.co/F49KnSj/image.png)