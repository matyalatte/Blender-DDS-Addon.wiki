Cubemap is an array of 6 textures for cube faces.  
It's used in many games as skyboxes, reflection probes, etc.  
The addon will read it as a concatenated 2D texture because Blender only supports 2D textures.  

## Layouts

The addon supports the following layouts for cubemap faces.  
But please note that a cubemap does not support all layouts.  
(Because the actual layout is arbitrary, and some layouts have different face rotations than others.)  
If you select the wrong layout, the addon will place faces with wrong rotations.  

### Cross

Place faces in a cube net.  

<img src=https://user-images.githubusercontent.com/69258547/199758427-9b8259cf-11df-458f-9a82-724628853d52.png width=200>
<img src=https://user-images.githubusercontent.com/69258547/199758690-87c31d91-76e6-4c8c-b510-efa990243fa4.png height=200>  

### Cross (Flip -Z)

Use cross layouts but rotate -Z face by 180 degrees.  

<img src=https://user-images.githubusercontent.com/69258547/199757958-403148ca-2d28-49b9-8527-30846cb30d1f.png width=200>
<img src=https://user-images.githubusercontent.com/69258547/199759139-c76a4268-ce71-4b7c-96e5-6d34c16bfb0b.png height=200>  

### Strip

Place faces in a row.  

<img src=https://user-images.githubusercontent.com/69258547/199760639-2802b32e-0a84-42d1-a939-ca004cb7b8fc.png width=200>
<img src=https://user-images.githubusercontent.com/69258547/199760662-f1b51c6b-7526-4816-b1d6-1b1d45d3a906.png height=200>  

## Import

You can import cubemaps in the same way as 2D textures.  
And you can select one of the layouts with `Layout for Cubemap Faces` option.  
![import](https://user-images.githubusercontent.com/69258547/199765701-b0fab627-002e-481c-bcf2-5a9a933b0b81.png)  

## Export

You should select `Cube` or `Cube Array` as `Type` property.  
And You should select one of the layout with `Layout for Cubemap Faces` property.  
![export](https://user-images.githubusercontent.com/69258547/219371383-5eea98aa-3d24-42ee-8e0e-5760303fdcb6.png)  

## Cubemap Array

A DDS file can store an array of cubemaps.  
The addon will load it as multiple 2D textures.  
See [here](https://github.com/matyalatte/Blender-DDS-Addon/wiki/Texture-Arrays) for the details.  
