Some nifs are animated: chests and doors that open and close, flags that wave, and so forth. These animations are embedded in the nif file with the mesh. 

* An animation in the nif is represented as a single Action in Blender with Action Slots for each element. There may be fewer Action Slots in Blender than Controlled Blocks in the nif because an Action Slot can affect multiple properties through different fcurves. 

* There may be multiple named animations in the nif ("open"/"close" on a chest, for example). Each animation can affect multiple objects, for example the Dwemer chest which has multiple gears and levers. There will only be one Action but in order to see it work (to switch from "open" to "close" animations), you have to set the action and the slot correctly on every affected element.

* To make it easier to apply an animation, there's a routine to help. F3 -> "Apply Nif Animation" -> Choose the one you want.

* Actions implementing a named animation are marked as assets and given the "fake user" flag so you can find them later and so they won't disappear. The action name is the name of the animation in the nif file if it has one, otherwise it's usually the name of the thing animated.

* Animated clutter often has the animation on a node which is the parent of the TriShape mesh. Sometimes it's the parent of several meshes. These will be empties in your import, the animation will be attached to them, and they'll move all their children together.

**Under the hood**

* An element (object or material node tree) to be animated with a named animation must have the "pynActionSlots" property set to a value like "Open|Object003||Close|Object003". This indicates when the "Open" Action is applied to it, it should get Action Slot "Object003". That's because one Action can have an Action Slot which makes a gear turn and another which makes a door slide, and the Action Slots can be applied to anything. Object003 has to get (say) the turning Action Slot, not the sliding Action Slot. This is handled for you on import. If you're building animations from scratch, you have to know about it.

* If you want an Action to be exported as a Controller Sequence handled by a Controller Manager, it must have the custom property "pynController" set to "NiControllerSequence". This is necessary so that we don't export Controller Managers when they aren't necessary.
