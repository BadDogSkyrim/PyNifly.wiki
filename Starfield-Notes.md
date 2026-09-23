# Special Considerations for Starfield NIFs

As of 2026-09-11 Starfield I/O supports:

* Basic import/export of **bodypart nifs**. Other types of nifs may work but have NOT been tested. 
  * In Starfield, the mesh data may be held internal to the nif (as with past games) or externally in a .mesh file. We support both, though external meshes have gotten the most testing. 
  * External meshes may be given a filepath or a default may be used. 
    `Properties -> Object -> Pynifly Block -> Starfield Geometry -> mesh_path`
  * Morphs may be imported and exported. Starfield morphs have the name "morph.dat" and are in either a "performance" (expressions) or "chargen" (face shape) directory. Morphs may be exported with the mesh. The path must be set in the shape properties. `Properties -> Object -> PyNifly Block -> Starfield Morphs -> chargen_path` and `performance_path`
  * We do not currently support LOD levels (just 0), collisions, physics, controllers, or constraints.
* Basic import/export of **materials files**.
  * Starfield materials files have multiple layers with blend modes to combine them. See the [Bethesda Library](https://github.com/BadDogSkyrim/BethesdaLibrary/blob/main/docs/game-specific/starfield/materials.md) for details.
  * On import each layer is represented as image nodes feeding a "SF Layer n" group node. Layers are combined with "SF Blend Skin" group nodes. The Blender representation is as close as we can get it to the in-game look.
  * The materials file location is recorded in `Properties -> Custom Properties -> BSLSP_Shader_Name`. 
  * We can optionally generate a materials file on export (the default is OFF). We look for the same structure as we create on import--if not found we show a warning. 

_**WARNING**_: Unlike earlier games, the location of the ancillary files (mesh, materials, morphs) is NOT associated with the location of the nif. You MUST set them where you want them using the above properties. If creating a new model from an existing nif, you MUST change these paths or you'll overwrite the original.


**The skeleton file**

Prior games kept their skeleton.nif files in game units. Starfield does *not* - it keeps the skeleton file in havok units. If you import it into Blender you'll get a stupid small skeleton. If you want the complete skeleton in Blender, import from PyNifly's reference skeleton at `io_scene_nifly\skeletons\SF\skeleton.nif` (or scale up by 70).
