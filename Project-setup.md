### Required for project:

1. [Visual Studio 2019](https://github.com/Redacted00/BR_MapTemplate/wiki/Install-Visual-Studio-2019)
2. [Unreal Engine](https://github.com/Redacted00/BR_MapTemplate/wiki/Install-Unreal-Engine)

### Setup

1. Run "BrickRigs.uproject"
2. In "Missing BrickRigs Modules" window press "Yes" and wait
Done!

### How to rename map and put your icon?
1. In content browser (in editor) go to BrickRigs > Levels > (MapName) (You can rename folder in "Levels")
2. In folder you can rename map (Remember! Don't remove "SB_" in name at the map) and rename [Level Info](https://github.com/Redacted00/BR_MapTemplate/wiki/Level-Info). For example: LI_MyMap
3. Open [Level Info](https://github.com/Redacted00/BR_MapTemplate/wiki/Level-Info) (LI_MapName) 
4. Edit "Display Name" and "Display Icon"

### Cook content and pak
Download [UnrealPak](https://drive.google.com/file/d/1VqFw-noJ7xena3e8cJicQTP7yRS-lUjD/view) and transfer 3 .bat files to ...\UE_4.26\Engine\Binaries\Win64

1. Go to File > Cook content from windows 
2. Open project folder and go to Saved > Cooking > WindowsNoEditor
3. Copy "BrickRigs" folder
4. Go to "Saved" and create folder (For example: MyMap_P) and in folder paste "BrickRigs"
5. In MyMap_P > BrickRigs delete "Metadata" folder and "AssetRegistry.bin"
![](https://cdn.discordapp.com/attachments/887603824729128960/887604956545318932/unknown.png)
6. In MyMap_P > BrickRigs > Content > BrickRigs delete 3 folders: "Blueprints", "BrickEditor", "Buildings"
![](https://cdn.discordapp.com/attachments/887603824729128960/887605040523665458/unknown.png)
7. After transfer "MyMap_P" folder to "UnrealPak-With-Compression.bat" ![](https://cdn.discordapp.com/attachments/887603824729128960/887603868194705429/7WdLBOrGtR.gif)
