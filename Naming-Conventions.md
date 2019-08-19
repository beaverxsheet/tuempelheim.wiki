## .obj-files (the 3D-models exported from Blender):

`LocID_`**number**`.obj`

Please make sure that these objects are at least roughly to scale (use metric system in Blender and eyeball it)

eg LocID_14.obj

## Albedo textures (PNG) for these obj-files:

`LocID_`**number**`_Albedo.png`

Please make sure that texture files are square with side lengths as multiples of 1024 pixels. The system we currently use does not support transparency or bump/normal shading so refrain from using transparency and just draw some simple shadows directly onto the albedo map.

## Scenes made from the 3D objects (Locations):

`LocID_`**number**`_I.tscn`

For exterior scenes just drop the trailing `_I`.
