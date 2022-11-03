## Installation
![installation](https://user-images.githubusercontent.com/69258547/195659917-95b074c8-9d19-4a05-b225-9e4fc7f50378.png)  

1. Update Blender if you are using Blender 2.7x.
1. Download `blender_dds_addon_*.zip` from [the releases page](https://github.com/matyalatte/Blender-DDS-Addon/releases).
1. Launch Blender.
1. Open the `Preferences` window (Edit > Preferences).
1. Select the `Add-ons` tab.
1. Click `Install...`.
1. Select the zip file you downloaded and click `Install Add-on`.
1. Enable the installed addon.

## Import
![import](https://user-images.githubusercontent.com/69258547/195661550-b5e0e653-8075-4c16-a2ef-799ed52bb009.png)  

1. Open the image editor. (You can see it on the `Texture Paint` workspace for the default scene.)
1. Open the DDS panel.
1. Click `Import DDS`.
1. Select `.DDS` files.


## Export

![Export](https://user-images.githubusercontent.com/69258547/195662491-9acd4b60-a9d8-4d73-a387-330d407472f5.png)  

1. Open the image editor.
1. Select a texture on the editor.
1. Open the DDS panel.
1. Click `Export as DDS`.
1. Select a DXGI format from the drop down. (The default value is `BC1_UNORM`)
1. Select a file path for the DDS.

## About `Allow Slow Codec` Option
`Allow Slow Codec` is an export option for BC6 and BC7 formats.  
The addon will discard the export operation for BC6 or BC7 if it can NOT use GPU.  
Because the CPU codec will use a very slow function for them.  
If you want to use the CPU codec, you should enable the `Allow Slow Codec` option.  

## About Cubemaps
Please see here if you will use cubemaps.  

[Cubemaps · matyalatte/Blender-DDS-Addon Wiki](https://github.com/matyalatte/Blender-DDS-Addon/wiki/Cubemaps)  

## Uninstallation
You can't remove the addon after Blender load it.  
If you want to uninstall it, you should fllow the steps below.

1. Uncheck the checkbox to disable the addon. (`Preferences > Addons > DDS textures`)
1. Restart Blender.
1. Remove the addon. (`Preferences > Addons > DDS textures`)

![uninstall](https://user-images.githubusercontent.com/69258547/199790870-ba86a1f8-02d7-4f06-8bce-6810800bf869.png)
