# Installation

* If you just want to run the addon, click on io_scene_nifly.zip on the main page. (I haven't made a real release yet.) Click the "download" link on the next page. Install like any other Blender addon.

# Importing models

* Use the "Nif file with Nifly" option on the import menu. 
* Skyrim and FO4 nifs can be imported. Other formats are not yet tested. Give it a try, let us know how it goes.
* Shaders are not imported; neither are other extras like extra data nodes. They will be ignored and the import will proceed.

### Positioning:

Body part meshes are often positioned at the origin in both FO4 and Skyrim. FO4 uses half-precision floating point numbers, and positioning the head where it belongs would make the vertex positions big enough to introduce errors. Putting the head at the origin prevents that. In Skyrim, putting head parts at the origin makes them show up conveniently in CK. 

These parts will be positioned at the origin in Blender but the object will be given an offset to put them where you expect. You can see this in the Object Properties panel. The vertices are actually down around the origin, which you can see by looking at the vertex data, local view. Work with them this way and when you export, they'll be skinned and positioned correctly for the game.

# Working in Blender

* Models come in with whatever part of the skeleton is included in the nif, parented to that skeleton. The whole nif is loaded in its own collection.
* Bones are renamed to follow Blender's conventions, with '.L' and '.R' marking left- and right-side bones. This makes mirror operations work conveniently. Bones will be named back to the game conventions on export.
* To change a model to another game, clear the parent, clear the vertex groups, re-parent to the target game's armature, and weight paint. All like normal.
* Shape keys work like normal except if a key starts with an underscore, it will get exported as a separate file. So if you have keys named '_0' and '_1', you'll get two files set up for the 0 and 1 weights of Skyrim. 
* It's fine to work with quads and without splitting the mesh along UV seams. That's taken care of during export.

# Exporting

* Remember to select your target game! There won't be a warning if you forget.
* All selected objects will be exported to the same file. (Or to multiple files if you have shape keys with underscores. All the objects have to have the same shape keys in that case.)
* Your exported file will have a dummy shader. Copy one over from a working nif and modify.
* Any special nodes will have been lost. Copy them from another nif too.

**_Note that error reporting kinda sucks_** and by kinda I mean a lot. Keep an eye on the system console window, especially if things aren't going right.
