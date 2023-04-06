Here are the transforms in a Nif file and what to do with them:
* Node transform on the NiNode that represents a bone: This is the pose position of the bone. Usually it's the vanilla position, but not necessarily. It's where the bone should be positioned in space when not rigged to a skeleton. (But when the shape is rigged to a skeleton, the skeleton's bone position rules.)
* Transform on a TriShape: Position of the shape. Ignored if the shape is skinned.
* Transform on NiSkinData node (Skyrim only): Sets an overall global to skin transform for all the bones used by the shape. Called the global-to-skin transform in Nifly.
* Skin-to-bone transform (on the NiSkinData bone list in Skyrim; on the BSSkin::BoneData in FO4): Determines the bone's bind position, where the bone was when the mesh was created.

Often shapes are offset from their visible position for reasons. E.g FO4 bodies are positioned below the origin so the vertex positions around the neck seam have small values that will fit in the half-floating point resolution FO4 uses. To find this offset compose the bone node position with the skin-to-bone transform and invert, then average this across all bones. It should be almost the same for all bones, assuming the shape wasn't constructed in some kind of warped pose. This is the equivalent of the skin transform Skyrim has. 
