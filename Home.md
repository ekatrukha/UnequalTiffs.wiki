**Welcome to the UnequalTiffs wiki!**

This is [open-source](http://www.gnu.org/licenses/gpl.html) [FIJI](https://fiji.sc/) plugin for concatenating, making montages, or exploring in [BDV](https://imagej.net/plugins/bdv/)/[BVV](https://github.com/UU-cellbiology/bvv-playground)  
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

In case 

### UT Explore BVV