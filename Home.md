# Modders!

What you can do 
* Load up a mesh. Can be skinned. Animations and collisions and extra data won't be imported, but won't prevent the import either. Each import goes into its own collection.
* Shaders and textures aren't imported or exported. Set them up in blender if you need to.
* Modify in Blender. Weight painting from a mesh that's skinned for your game works as expected.
* I encourage you to work with quads and don't separate the mesh along UV seams (join it if you imported from a nif). The exporter will make tris and split seams as needed.

Export to your game. 

* Skyrim, Skyrim SE, and FO4 supported right away. Any game supported by BS/OS can be supported in theory, but I need people to tell me they care and volunteer to test.
* All selected objects will be exported to the same file.
* Skinned meshes have to be parented to an armature with bones for the target game. Make sure you export to the right game, the system won't stop you from choosing one that doesn't make sense.
* If you have shape keys with names that start with an underscore, you'll get multiple files--one for each such shape key, named appropriately. Makes it easy to use shape keys for male and female variants, or _0 and _1 weights in Skyrim.
* Copy your shader over from another nif, and edit to your needs.

_Note that error reporting kinda sucks_ and by kinda I mean a lot. Keep an eye on the system console window, especially if things aren't going right.
