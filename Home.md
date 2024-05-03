**Welcome to the UnequalTiffs wiki!**


This is [FIJI](https://fiji.sc/) plugin for working with a set of [.tif](https://en.wikipedia.org/wiki/TIFF) images of different sizes, but with the same number of dimensions.

The plugin can perform their concatenation to a hyperstack, making 3D/4D/5D montage, or browse them in [BigDataViewer](https://imagej.net/plugins/bdv/)/[BigVolumeViewer](https://github.com/UU-cellbiology/bvv-playground). 

The plugin uses caching to access tif files, so it is possible to work  
with a large number of images using relatively little memory. 

The detailed documentation is still in development.

### Installation
To install the plugin, download the latest _jar_ file from [Releases](https://github.com/ekatrukha/UnequalTiffs/releases) and copy it to the _**jars**_ folder of your FIJI.  
After restarting FIJI, it should appear in the _Plugins > UnequalTiffs X.X.X_ menu.  
 
If you want to use _Explore [BVV](https://github.com/UU-cellbiology/bvv-playground)_ functionality, 
you have to download and unzip to the _**jars**_ folder the latest release of [bvv-playground](https://github.com/UU-cellbiology/bvv-playground/releases).

## Main functions

In all cases, the input for the plugin is a user-specified folder containing multiple tif files.  
They should have the same number of dimensions, 
but the size of each dimension can vary (apart from the number of channels).  
In addition, they all should have the same bit depth.   

The output is always sorted alphabetically by filename.  

There are always two options to position each tif file in the final image:  
zero (top-left) or centered.  

### UT Montage

Creates a virtual cached montage image with a specified number of rows and columns.

### UT Concatenate

Creates a virtual concatenated hyperstack image, concatenating them along a specified axis.

### UT Explore BDV

If tif files are 3D, the plugin creates a 3D montage volume and loads it to BDV.  
The whole montage volume can be rotated using a regular BDV mouse navigation means.   
Individual volumes can be rotated by pressing and holding **`D`** button on the keyboard and moving the mouse.  
Shortcut **`1`** centers montage volume in the center of the viewer along the global XY plane.  
Shortcut **`2`** aligns all individual volumes to XY plane of the montage volume.  
Shortcut **`3`** aligns all individual volumes to XZ plane (of the montage volume).  
Shortcut **`4`** aligns all individual volumes to YZ plane (of the montage volume).  
See the movie below for the illustration.   

### UT Explore BVV 

Same as above function for 3D volumes, only using BVV (BigVolumeViewer).  
At the moment, due to some missing functionality, the current version of BVV  
does not allow to add more than 4-5 volumes/tiffs.  
It should be fixed relatively soon.   
![UT_small](https://github.com/ekatrukha/UnequalTiffs/assets/779131/da21ea66-85ed-4886-96b6-703058b8d8e9)

