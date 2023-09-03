Animations support is complete **_for Skyrim LE only_**, though additional features and extensions can be expected. It would be very helpful to me if folks would import animations they work with and let me know if their are problems.

Video tutorial covering basic functionality [here](https://youtu.be/OFuoH80JOIY?si=PmT9vg-eu_5FiISF).

# Import

* Animations can be imported as part of animated clutter (Skyrim), as standalone KF files, or as HKX files. 

* Animation files need an armature for import. Import the skeleton first, typically with "Create Bones" off and "Use Blender Orientation" and "Rename Bones" on. Import any body parts you like. Then, with the skeleton selected, import the animation. Any bones that are affected by the animation but not in your armature will be ignored, so check the console. The animation will be fine but if you export it those bones will be missing and that may be a problem.

* Animation files also need an HKX skeleton for import, because the animation file itself has no skeleton information. Provide the skeleton.hkx file for people, or the equivalent for other types of actors. (In the future we may obviate this step.)

* Each animation in the nif is loaded as an action in Blender. Actions are flagged as assets so they can be accessed through the asset browser, and are given the "fake user" flag so they are stored with the file.

* Blender's FPS setting controls how many frames you get in the resulting animation. If the animation runs 10 seconds and you have the default 24 FPS, you'll get 240 frames. I recommend increasing the FPS to 60 or so for smoother animations. Do this before importing.

* Animated clutter often has the animation on a node which is the parent of the TriShape mesh. Sometimes it's the parent of several meshes. These will be empties in your import, the animation will be attached to them, and they'll move all their children together.

* You can, for example, import a body, select the armature, and import an animation. The body will be animated with the armature. Or you can import a skeleton, import a body with the armature selected, then import an animation. You'll get the same result but with a full skeleton.

* Text annotations appear as markers. Markers are associated with the Scene, not with the Action, so you'll need different scenes or just different files to handle animations with different annotations.

# Export

* Select the animated armature and export. You may need to provide a skeleton.hkx file, but if you imported to this armature the skeleton file you used will be remembered.

* The animation will be exported at 30 fps by default. You can change the number if you like. You can probably blow up the system that way.

# Skeleton files

There are HKX skeleton files, which need to be generated if you want to add auxbones for your animation. pyNifly currently supports generating these files (as XML files). Go into pose mode, select the bones of your armature that you want to include, and export "Skeleton file (XML)". This will generate an XML file which you can put through hkxcmd to make the HKX file. 

# Animation Structure

Notes on how animations are structured in the nif. You should not need this info to import and export animations.

## Animated objects

These are objects like chests that have animations that can be triggered by the game, but which are not skinned.

* The root has a controller, a _NiControllerManager_. But the Controller Manager doesn't control anything directly, not even the root. Instead it parents one or more Controller Sequences.

* _NiControllerSequence_ blocks are the individual animations. The name allows them to be triggered by the game (I assume)--e.g. the chest has one named "Open" and another "Close".

* _NiControllerSequence_ contains one or more Controlled Block structures. Each defines the node that is controlled and references an interpolator and a controller.

* The interpolator can be a _NiTransformInterpolator_, which just holds a NiTransformData block.

* The _NiTransformData _block does the real work of animating one node. Animations consist of what Blender calls curves, the path any property of the node takes through time. For these animations, that's translation, rotation, and scale. 

## HKX Animation Files

Animations are handled through KF files (which are just a type of nif file). HKXCMD is used to transform between HKX and KF format. HKXCMD is also used to go between HKX and XML files, which lets us add information to the animation that KF doesn't support. None of this is directly visible, though you'll see notifications in the console showing the names of generated temporary files.

The flow is:

* Import: HKX -> KF + XML; KF + XML -> Blender. The XML captures text annotations that get lost in the KF format.

* Export: Blender -> KF -> HKX -> XML; extend the XML with annotations; XML -> HKX. 

* KF files have a _NiControllerSequence_ as the root node. That has a Controlled Block for every bone that gets animated.

***

Necessary files to create for full animation support:

**Project file**: XML -> HKX. pyNifly won't do this--there are other tools.

**Character file**: XML -> HKX. pyNifly won't do.

**Behavior file**: XML -> HKX. PyNifly won't do.

**Skeleton file**: XML -> HKX. pyNifly now supports generating the XML.
