# Modders!

What you can do 
* Load up a mesh. Can be skinned. Animations and collisions and extra data won't be imported, but won't prevent the import either. Each import goes into its own collection.
* Modify in Blender. Weight painting from a mesh that's skinned for your game works as expected.
Export to your game. 
* Skyrim, Skyrim SE, and FO4 supported right away. Any game supported by BS/OS can be supported in theory, but I need people to tell me they care and volunteer to test.
* All selected objects will be exported to the same file.
* Skinned meshes have to be parented to an armature with bones for the target game.
* If you have shape keys with names that start with an underscore, you'll get multiple files--one for each such shape key, named appropriately. Makes it easy to use shape keys for male and female variants, or _0 and _1 weights in Skyrim.

_Note that error reporting kinda sucks_ and by kinda I mean a lot. Keep an eye on the system console window, especially if things aren't going right.
