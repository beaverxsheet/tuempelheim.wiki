1. Design in blender, apply texture map, unwrap, etc
1. Export as .obj
1. Put .obj into Assets/Models
1. Put texture into Assets/Textures
1. Import .obj "as mesh"
1. Scale meshobject
1. Meshobject: apply shader (or something like that); under Albedo drop in the texture
1. Make meshobject child of appropriate spatial node (or subclass, eg WorldInteractor/Domain/etc) as scene root
1. Meshobject: add trimesh collision sibling
1. Save scene under Scenes/RawAssets, use for any other scenes