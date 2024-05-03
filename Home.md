**Welcome to the UnequalTiffs wiki!**

<img src="https://katpyxa.info/software/UnequalTiffs_logo.png" align="right" style="padding:100px"/>This is [FIJI](https://fiji.sc/) plugin for concatenating, making montages, or exploring in [BDV](https://imagej.net/plugins/bdv/)/[BVV](https://github.com/UU-cellbiology/bvv-playground)  
[.tif](https://en.wikipedia.org/wiki/TIFF) images of different sizes, but with the same number of dimensions.

The plugin uses caching to access tif files, so it is possible to work  
with a large number of images using relatively little memory. 

The detailed documentation is still in development.

### Installation
To install the plugin, download the latest _jar_ file from [Releases](https://github.com/ekatrukha/UnequalTiffs/releases) and copy it to the _**jars**_ folder of your FIJI.  
After restarting FIJI, it should appear in the _Plugins > UnequalTiffs X.X.X_ menu.  
 
If you want to use _Explore [BVV](https://github.com/UU-cellbiology/bvv-playground)_ functionality, 
you have to download and unzip to the _**jars**_ folder the latest release of [bvv-playground](https://github.com/UU-cellbiology/bvv-playground/releases).

## Main functions
### UT Montage
Creates a virtual cached montage image with a specified number of rows and columns from a set of tif files stored on a disk.

### UT Concatenate

Creates a virtual concatenated hyperstack image from a set of tif files stored on a disk, concatenating them along a specified axis.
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
![UT_ExploreBVV-2024-04-21_13 09 15](https://github.com/ekatrukha/UnequalTiffs/assets/779131/60ff370a-7ab5-4ae1-a8c6-c1ec0763fa44)
