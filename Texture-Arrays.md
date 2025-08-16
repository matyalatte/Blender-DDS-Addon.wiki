DDS supports the following texture array formats.  

- `Cubemap`: An array of 6 textures.
- `2D Array`: An array of 2D textures.
- `Cubemap Array`: An array of cubemaps.
- `Volume texture`: A 3D texture.

A cubemap is loaded as a 2D texture. (See [here](https://github.com/matyalatte/Blender-DDS-Addon/wiki/Cubemaps) for the details.)  
Texture arrays and volume textures are loaded as arrays of 2D textures.  

## Import

You can import texture arrays in the same way as 2D textures.  
The first indexed texture is loaded as a DDS file.  
And it has other textures as a custom property (extra textures).  
  
Here is an example.  
The displayed image is the first indexed texture.  
`array-1` is the second texture. `array-2` is the third one.  
![texture array example](https://user-images.githubusercontent.com/69258547/219363533-993daf53-bada-461c-bb0c-3c02c66c3224.png)  

The extra textures (`array-1` and `array-2`) won't be exported as DDS files since they have `None` as DXGI formats.  
![none](https://user-images.githubusercontent.com/69258547/219364138-7fb7360f-c514-4411-850b-7c8bda7fe4de.png)  

> [!Note]
> If you want to make a texture array from scratch, select one of the DXGI formats, and select one of non-2D formats as `Type` property.  
> Then, you can edit the `Extra textures` property.

## Edit Array
On the `Custom Properties` panel, you can edit the texture array.  
![edit](https://user-images.githubusercontent.com/69258547/219370639-fabea0ff-d6c1-4e8f-9672-43d871938177.png)  

However, please note that the followings.  

- Extra textures should have the same size as the first indexed texture.  
- Null pointer is not allowed. (Specify a texture for each item of the array.)
- Set `None` as DXGI formats of extra textures.

## Export

You can export texture arrays in the same way as 2D textures.  
When exporting the first indexed texture, the extra textures will be saved with it in a DDS file.  
