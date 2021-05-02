# Installation

The latest version of the addon is available under "releases". Download and install like any other Blender addon.

## Upgrading

Shut down Blender completely. Then launch a new window and install the new version like normal. No need to uninstall the old version. Do _not_ import or export anything before upgrading. (If you do that, it attaches to the DLL and there's no way to detach it again. You wanted to know that.)

# Importing models

* Use the "Nif file with Nifly" option on the import menu. 
* Skyrim and FO4 nifs can be imported. Other formats are not yet tested. Give it a try, let us know how it goes.
* Shaders are not imported; neither are other extras like extra data nodes. They will be ignored and the import will proceed.

### A note on positioning

Body part meshes are often positioned at the origin in both FO4 and Skyrim. FO4 uses half-precision floating point numbers, and positioning the head where it belongs would make the vertex positions big enough to introduce errors. Putting the head at the origin prevents that. In Skyrim, putting head parts at the origin makes them show up conveniently in CK. 

These parts will be positioned at the origin in Blender but the object will be given an offset to put them where you expect. You can see this in the Object Properties panel. The vertices are actually down around the origin, which you can see by looking at the vertex data, local view. Work with them this way and when you export, they'll be skinned and positioned correctly for the game.

# Working in Blender

* Models come parented to whatever part of the skeleton is included in the nif, plus bones all the way up to the root. The whole nif is loaded in its own collection. You can hide the armature but don't delete it because you'll need it for export.
* Bones are renamed to follow Blender's conventions, with '.L' and '.R' marking left- and right-side bones. This makes mirror operations work conveniently. Bones will be named back to the game conventions on export.
* To change a model to another game, un-parent from the armature, clear the vertex groups, re-parent to the target game's armature, and weight paint. All like normal.
* Shape keys work like normal except if a key starts with an underscore, it will get exported as a separate file. So if you have keys named '_0' and '_1', you'll get two files set up for the 0 and 1 weights of Skyrim. 
* It's fine to work with quads and without splitting the mesh along UV seams. That's taken care of during export.
* Nif files only allow 4 weight groups per vertex. If you have more, the lowest weights will get trimmed. If you want to see in Blender exactly what you'll export, use Blender's tool to limit the weight groups per verted to 4.

# Exporting

* Remember to select your target game! There won't be a warning if you forget.
* All selected objects will be exported to the same file. (Or to multiple files if you have shape keys with underscores. All the objects have to have the same shape keys in that case.)
* Your exported file will have a dummy shader. Copy one over from a working nif and modify.
* Any special nodes will have been lost. Copy them from another nif too.

**_Note that error reporting kinda sucks_** and by kinda I mean a lot. Keep an eye on the system console window, especially if things aren't going right.
