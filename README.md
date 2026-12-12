# Deus Ex: The Fall (Definitive Edition)
Credit to Eidos Interactive Corp. for making the game.
(This project is AI assisted)

<img width="250" height="250" alt="dxf" src="https://github.com/user-attachments/assets/de1fdebf-7004-4550-9267-8b1a6830f49f" />

## Why Call This The "Definitive Edition"?
- All cut content has been restored/finished as much as it can be by using unused data tables and unused scripts and assets found across two leaked dev builds (Australia and NYC, along with more turntable models and the final boss fight, and iAP cut from the Steam edition)
- Game has been updated to Unity 2018.2.19f1, and alot of the original bugs have been fixed
- Alot of QOL improvements for the Vita (stick drift dead zones, touch pad dead zones, 30/60 FPS mode, trophy support, graphics options, and more)

## Controls

<img width="960" height="544" alt="DXControls" src="https://github.com/user-attachments/assets/e74c0e1f-39d0-4ce8-841c-ef4bbc7f8a5b" />

## Installation

Install NoTrpDRM, DMR, & UnityTweaks plugins.

NoTrpDrm - https://github.com/Rinnegatamante/NoTrpDrm  
DMR - https://github.com/GrapheneCt/DMR  
UnityTweaks - https://github.com/Rinnegatamante/UnityTweaks  

config.txt should look a little like this:
```
*main
ux0:tai/NoTrpDrm.suprx

*KERNEL
ux0:tai/DMR.skprx

*DXTF00001
ux0:tai/UnityTweaks.suprx
```

No VPK is provided directly. Release contains an xdelta patch that must be
applied to your own copy of the original games resources.assets file.
You must own the game on Steam and obtain the resources.assets file from the Steam directory. (SteamLibrary\steamapps\common\Deus Ex The Fall\DeusEx_steam_Data)

1. Install `DXFall_v1.1-stub.vpk` on your Vita with VitaShell or VitaDB
2. Download [xdelta3](https://github.com/jmacd/xdelta) ([Windows builds here](https://github.com/jmacd/xdelta-gpl/releases)) and put `xdelta3.exe`, the resources.assets file and `DXFallData.xdelta` in the same folder
```
Newly Created Folder
└── /resources.assets
└── /DXFallData.xdelta
└── /xdelta3.exe
```
3. Open a command prompt in that folder and run:     

`./xdelta3 -d -B 1073741824 -s resources.assets DXFallData.xdelta DXFallData.zip`

4. Extract `DXFallData.zip` and copy the "Media" folder into `ux0:app/DXTF00001/`
and merge with the existing files
5. Launch Deus Ex: The Fall
