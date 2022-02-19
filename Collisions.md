Proposed method for handling collisions:

## Skyrim

Skyrim collisions are structured as:
* Collision object owns
* Collision body owns
* Collision shape

### In Blender

**Root node**
* An NiNode root node with default properties is not represented in Blender.
* A BSFadeNode or root node with top-level special nodes is created as an Empty object in Blender.
* Special top-level nodes are represented as child objects, such as BSInvMarker, BSXFlags, ExtraData, and collision nodes.

**Grouping nodes**
* Some NiNodes seem to be created only to group shapes--e.g. the leeks in skyrim have several NiTriShapes under a node that is controlled by a collision object. Such nodes can be represented explicitly by creating an Empty object with the name "NiNode*".

**Collision Node**
* Collision nodes have names that start with "bhkCollisionObject"
* Flags are a custom property "bhkCollision_Flags"
* The target node is a custom property also, "bhkCollision_Target". Value is the name of the target object (which may be the root node).
* Collision nodes are generally children of the node they affect, and this will be the default.

**Collision body node**
* The collision body is represented as an Empty object, child of the collision node. They have names starting with the name of the type of collision body, e.g. "bhkRigidBody".
* Properties of the collision body are stored as custom properties. They tend to be complex, so copying an existing collision body is likely to be the usual practice.

**Collision shape node**
* The actual collision shape is represented as a mesh object. The name represents the type of shape, e.g. "bhkBoxShape". It is a child of the collision body node it is related to.

* Collision shapes are represented as ordinary blender objects.
* The name of the object determines the type of shape, e.g. "bhkBoxShape.*" indicates a bhkBoxShape, where * can be anything.
* Custom properties on the shape determine the object.