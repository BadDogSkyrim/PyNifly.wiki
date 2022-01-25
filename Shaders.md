PyNifly will import and export shaders. On import, we do our best to duplicate the shader attributes in Blender, setting up a material and node tree for the shape. On export, we analyze the node tree and export the equivalent to the nif. Any attributes that don't have a Blender equivalent are stored in custom properties on the material and written out on export. You can edit them directly if you know what you're doing.

NOTE that the exporter will look at the Blender shader node tree and Blender attributes and set the values in the output nif accordingly. If you change the shader nodes or property values, the output will change (and it's probably not too hard to confuse the exporter completely). So be careful what you do. If things aren't behaving as you expect, import a good nif and copy the shader structure the importer created.

BSLightingShaderProperty and BSEffectShaderProperty nodes are both supported. The first is general use; the second is used by FO4 for glass in eyeglasses and helmet visors.  

For BSLightingShaderProperty nodes the properties are used as follows:

# Shader Properties
* **Shader Type** -- Read and written. Stored in a Blender property. Not used in Blender.
* **Shader_Flags_1** -- Read and written, also stored in a Blender property. On read, if model_space_normal is set, the Blender normal map is set to object mode and the green and blue channels are swapped to match Blender's convention. On write, the model_space_normal bit is overwritten to match Blender's normal map.
* **Shader_Flags_2** -- Read and written, and stored in a blender property. On write, vertex_colors bit is set or cleared depending on whether the shape has vertex colors.
* **UV_Offset_U, UV_Offset_V** -- Stored in blender properties and exported, not otherwise used.
* **UV_Scale_U, UV_Scale_V** -- Stored in blender properties and exported, not otherwise used.
* **Emissive_Color** -- Used for the "Emission" color of the Blender shader node. Exported.
* **Emissive_Mult** -- Used for the "Emission Strength" setting of the Blender shader node. Exported.
* **Tex_Clamp_Mode** -- Not used, not stored. Always 'WRAP_S WRAP_T' on export.
* **Alpha** -- Used for the "Alpha" property of the Blender shader node and written on export. Not clear this is ever used.
* **Refraction_Str** -- Stored in Blender properties and exported, not otherwise used.
* **Glossiness** -- Used for the "Metallic" property of the Blender shader node, and exported. A scale factor is applied so the appearance in Blender more-or-less matches what you see in game.
* **Specular Color** -- Stored in Blender properties and exported, not otherwise used.
* **Specular Strength** -- Stored in Blender properties and exported, not otherwise used.
* **Soft_Lighting**, aka "Lighting Effect 1" -- Stored in Blender properties and exported, not otherwise used.
* **Rim_Light_Power**, aka "Lighting Effect 2" -- Stored in Blender properties and exported, not otherwise used.
* **Skin Tint Color** -- Stored in Blender properties and exported, not otherwise used. Note this does appear to be used in-game when the "Skin Tint" shader is used. (But not when the face tint shader is used, which limits its usefulness.) If you want to set the skin tint value, set the custom property directly.
* **Shader node name** (FO4 only) -- In FO4, the shader node name is the path to the materials file to use. This is stored and can be set as Blender custom property `BSLSP_Shader_Name` on the Blender object's material.
## Alpha Property
* **flags** -- Low bit ("Enable Blending" in nifskope) sets the Blender "Blend Mode" to "Alpha Clip" or "Alpha Blend" and on export is set to the Blender value.
* **threshold** -- Sets the "clip threshold" in Blender and on export is set to the Blender value.
## Texture paths
* Texture paths are relative to their parent nif, if possible. They are absolute paths in Blender, but truncated to the "textures" folder on export.
* The diffuse texture provides the color in Blender. If there's an alpha property, it also supplies the alpha value, and the material is set up to show transparency.
* The normal texture provides the normal map. A normal map node is created in the Blender shader. Tangent vs. model space normals are set by the shader_flags_1 bit, _not_ by the "_msn" or "_n" extension. 
* If it's a tangent space normal for Skyrim, the alpha channel is used as the specular input to the Blender shader.
* For model space normals, blue and green channels are swapped to conform with Blender's conventions.
* For Skyrim, the SK texture is used for the subsurface input of the Blender shader.
* For Skyrim, the specular texture is used for specular input if it's provided. (Even if there's a tangent space normal. It's not clear what the game does in this situation.)
* For FO4, the specular texture provides both specular (red channel) and glossiness/metallic (green channel). The importer separates the channels and feeds the appropriate inputs to the Blender shader. On export, the specular input to the shader sets the specular texture slot in the nif.
* If a texture file can't be found the shader nodes are still created in Blender to make it easier to set things up later.
* On export, the texture file paths are truncated to the leading "textures" so they'll be relative to the game directory.