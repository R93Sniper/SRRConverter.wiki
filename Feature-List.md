A list of the file types that can be converted and their features

### SRM to FBX
- Vertices
- Triangles
- UVs
- Material IDs
- Mesh Normals
- Bone Transforms
- Skin Weights

### Textures
Can convert the Soul Reaver textures to the following formats:
- DDS (Non-DX10)
- PNG
- TGA
- TIF/TIFF


### Heirarchy
Skeletons in the Soul Reaver games do not have a heirarchy, as the games themselves seem to bake the animations out with everything parented to the root object and simply trace the transforms relative to it. While this may work well for that use case, it is less than useful for the purposes of having a usable model in a DCC app or for authoring custom animations. There is functionality to create a heirarchy definition file so that the exporter can automatically reparent the bones accordingly.