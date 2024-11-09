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
![import](https://user-images.githubusercontent.com/69258547/213446827-c28a0227-6fd3-45bc-9b96-8551b22b364c.png)  

1. Open the image editor. (You can see it on the `Texture Paint` workspace for the default scene.)
1. Open the DDS panel.
1. Click `Import Files` and select `.dds` files.
1. Or click `Import from a Directory` and select a directory.

## Drag and Drop Import

With Blender 4.1 or later, you can drop dds files onto the addon's panel to import them.

> [!WARNING]
> Do NOT drop files on the image editor. It calls built-in functions to import dds.

![dnd](https://github.com/matyalatte/Blender-DDS-Addon/assets/69258547/47b7534b-e197-4743-93b9-4d7ffa7d0969)

## Custom Properties
![CustomProps](https://user-images.githubusercontent.com/69258547/213448960-d1c113d8-44fc-4780-acdd-5b561861e708.png)  
The addon can store meta data (e.g. DXGI format) for each image. You can see them on the DDS panel.  

> [!Note]
> If you don't want to use custom properties, uncheck `Use Custom Properties` in the addon's preferences
> (Edit > Preferences > Add-ons > Imoprt-Export: DDS textures).
> It'll remove the DDS properties from Image objects.  
> ![Setting](https://user-images.githubusercontent.com/69258547/213449902-c4078cfc-1e4a-4c3a-9c99-27f0661b2704.png)  

## Export

![Export](https://user-images.githubusercontent.com/69258547/213447654-d7eb882e-34c1-464a-8425-5e327498f53e.png)  

1. Open the image editor.
1. Open the DDS panel.
1. Edit custom properties if you want to. (They will be used as export options.)
1. Click `Export Selected Image` and select a file path.
1. Or click `Export All Images` and select a directory.

> [!Note]
> If you have images that you don't want to export, use `None` as DXGI format.
> The addon will skip the images when executing `Export All Images` operation.  

## `Allow Slow Codec` Option
`Allow Slow Codec` is an export option for BC6 and BC7 formats. The addon will discard the export operation for them if it can NOT use GPU, as the CPU codec will use a very slow function for them. If you want to use the slow codec, you should enable the `Allow Slow Codec` option.  

## Non-2D Textures
The addon supports non-2D textures except for partial cubemaps.  
See the other pages for the details.  

- [Cubemaps](https://github.com/matyalatte/Blender-DDS-Addon/wiki/Cubemaps)  
- [Texture Arrays](https://github.com/matyalatte/Blender-DDS-Addon/wiki/Texture-Arrays)  

## Uninstallation

1. Uncheck the checkbox to disable the addon. (`Preferences > Addons > DDS textures`)  
1. Click `Remove` to remove the installed files.  

![uninstall](https://user-images.githubusercontent.com/69258547/199790870-ba86a1f8-02d7-4f06-8bce-6810800bf869.png)  

> [!Note]
> If you get an error when removing the addon, restart Blender and try to remove it again.  