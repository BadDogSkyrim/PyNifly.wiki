Animations are a work in progress. Currently import is supported, not export. It would be very helpful to me if folks would import animations they work with and let me know if their are problems.

# Import

* Animations can be imported as part of animated clutter (Skyrim) or as standalone KF files. KF files can be generated from HKX files using hkxcmd. Eventually we will import HKX files directly.

* Each animation in the nif is loaded as an action in Blender. Actions are flagged as assets so they can be accessed through the asset browser, and are given the "fake user" flag so they are stored with the file.

* Blender's FPSsetting controls how many frames you get in the resulting animation. If the animation runs 10 seconds and you have the default 24 FPS, you'll get 240 frames. I recommend increasing the FPS to 60 or so for smoother animations. Do this before importing.

* Animated clutter often has the animation on a node which is the parent of the TriShape mesh. Sometimes it's the parent of several meshes. These will be empties in your import, the animation will be attached to them, and they'll move all their children together.

* Importing a KF file requires you to have an armature selected. This might come from importing the skeleton directly or from importing a skinned nif. Any bones referenced by the animation that aren't in your armature will be ignored. So you'll lose that information if, in the future, you export that animation. Know what you're doing.

* You can, for example, import a body, select the armature, and import an animation. The body will be animated with the armature. Or you can import a skeleton, import an animation, then import a body with the armature selected. You'll get the same result but with a full skeleton.

* Text annotations are not yet supported, but support for them is planned. 

# Export

Work in progress.

# Skeleton files

There are HKX skeleton files, which need to be generated if you want to add auxbones for your animation. pyNifly currently supports generating these files (as XML files). Go into pose mode, select the bones of your armature that you want to include, and export "Skeleton file (XML)". This will generate an XML file which you can put through hkxcmd to make the HKX file. 

# Animation Structure

Notes on how animations are structured in the nif. You should not need this info to import and export animations.

## Animated objects

These are objects like chests that have animations that can be triggered by the game, but which are not skinned.

* The root has a controller, a _NiControllerManager_. But the Controller Manager doesn't control anything directly, not even the root. Instead it parents one or more Controller Sequences.

* _NiControllerSequence_ blocks are the individual animations. The name allows them to be triggered by the game (I assume)--e.g. the chest has one named "Open" and another "Close".

* _NiControllerSequence_ contains one or more Controlled Block structures. Each defines the node that is controlled and references an interpolator and a controller.

* The interpolator can be a NiTransformInterpolator, which just holds a NiTransformData block.

* The NiTransformData block does the real work of animating one node. Animations consist of what Blender calls curves, the path any property of the node takes through time. For these animations, that's translation, rotation, and scale. 

## KF Files

* KF files give us a way to support in-game animations. When complete, the flow will be: 

* Import: HKX -> KF + XML; KF + XML -> Blender. The XML captures text annotations that get lost in the KF format.

* Export: Blender -> KF -> XML; extend the XML with annotations; XML -> HKX. 

* KF files have a _NiControllerSequence_ as the root node. That has a Controlled Block for every bone that gets animated.

***

Necessary files to create for full animation support:

**Project file**: XML -> HKX. pyNifly won't do this--there are other tools.

**Character file**: XML -> HKX. pyNifly won't do.

**Behavior file**: XML -> HKX. PyNifly won't do.

**Skeleton file**: XML -> HKX. pyNifly now supports generating the XML.
