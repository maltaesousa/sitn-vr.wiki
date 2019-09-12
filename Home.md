# Global requirements
This guide assumes you have FME installed and you're familiar with it (if not, check FME Home licences for free and the online tutorials Safe Software provides).

There's a shapefile containing the bounding box of your project in `datasource\00_perimeter\perimeter.shp`. Edit it first to get started.

# Terrain
## Requirements
In order to create a terrain you'll need:
* A DEM raster
* A landcover vector file

## Importing the data
Unity uses a custom RAW raster file heightmap.
1. Open the workbench located at `import01_terrain/10_GEOTIFF2RAW.fmw`
1. Delete existing `10_terrain.raw` and `RAWsettings.txt` files
2. Replace the GEOTIFF reader with your own DEM
3. Edit workbench published parameters:
  1. min_z : the lowest elevation your project could have
  2. max_z : the highest elevation your project could reach
4. Press play. A `10_terrain.raw` raster and a `RAWsettings.txt` should appear close to your workbench
5. Open Unity, create a new Terrain game object
6. Go to the settings of your terrain, under **Texture Resolutions** section, hit **Import Raw...** button.
7. Check **Flip Vertically** and set the **Terrain Size** settings with the values found in the `RAWsettings.txt` file.
8. Click **import**. You should see the terrain now.

## Texturing
