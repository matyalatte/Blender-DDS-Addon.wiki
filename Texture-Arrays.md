DDS supports the following texture array formats.  

- `Cubemap`: An array of 6 textures.
- `2D Array`: An array of 2D textures.
- `Cubemap Array`: An array of cubemaps.
- `Volume texture`: A 3D texture.

A cubemap will be loaded as a 2D texture. (See [here](https://github.com/matyalatte/Blender-DDS-Addon/wiki/Cubemaps) for the details.)  
Texture arrays and volume textures will be loaded as an array of 2D textures.  
In this page, I will explain how to import and export the texture arrays.  

## Import

You can import texture arrays in the same way as 2D textures.  
The first indexed texture will be loaded as a DDS file.  
And it will have other textures as a custom property (extra textures).  
  
Here is an example.  
The displayed image is the first indexed texture.  
`array-1` is the second texture. `array-2` is the third.  
![texture array example](https://user-images.githubusercontent.com/69258547/219363533-993daf53-bada-461c-bb0c-3c02c66c3224.png)  

The extra textures (`array-1` and `array-2`) will have `None` as DXGI formats.  
So, they won't be exported as DDS files.  
![Screenshot (818)](https://user-images.githubusercontent.com/69258547/219364138-7fb7360f-c514-4411-850b-7c8bda7fe4de.png)  

> If you want to make a texture array from scratch, select one of the DXGI formats, and select one of non-2D formats as `Type` property.  
> Then, you can edit the `Extra textures` property.

## Edit Array
On the `Custom Properties` panel, you can edit the texture array.  
![Screenshot (819)](https://user-images.githubusercontent.com/69258547/219370639-fabea0ff-d6c1-4e8f-9672-43d871938177.png)  

But please note that the followings.  

- Extra textures should have the same size as the first indexed texture.  
- Null pointer is not allowed. (Specify a texture for each item of the array.)
- Set `None` as DXGI formats of extra textures.

## Export

You can export texture arrays in the same way as 2D textures.  
When exporting the first indexed texture, the extra textures will be saved with it in a DDS file.  
