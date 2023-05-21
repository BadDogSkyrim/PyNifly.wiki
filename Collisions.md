Much of this info comes from https://wiki.beyondskyrim.org/wiki/Arcane_University:Mesh_Collisions; more of it came from Candoran2.

Note the latest NifSkope will do some collision handling for you, for Skyrim and FO4 both. See here: https://github.com/eckserah/nifskope_updated/releases and the video here: https://www.youtube.com/watch?v=ISRcNifg_R8
# Skyrim

Skyrim collisions are structured as a:
* Collision object, which owns a
* Collision body, which owns a
* Collision shape

The collision object represents the collision. It has a target, which the thing the collision affects and which it's attached to. It has a single child which is its body and defines how the collision behaves.

The collision body is a single node that mostly holds a mess of properties to define the collision behavior. It is the parent of a single Collision Shape object.

The collision shape can be one of a number of types--see below for supported collisions. Collision shapes have a "material", which is the material it mimics, and a "radius", which provides an extra margin around the collision object. So the actual collision is bigger than what you see by the radius amount.

Collision measurements are in Havoc units, which are meters. Skyrim units are 1/64 of a yard. So the havoc units will be much smaller than you expect. The collision shape does the translation so it reflects the actual collision, but any properties such as the radius are not converted.

Since collisions are meant to cover the actual mesh, they are imported as translucent blue shapes so you can tell them apart. Use "Object" color in "Viewport Shading" to see the effect.

# In Blender
## Collision Object
* Collision Object nodes have names that start with "bhkCollisionObject". The name can have anything you like after that.
* Flags are stored as a custom property "bhkCollision_Flags"
* The target of the collision is the object's parent. If the target is a bone, the bone's armature will be the parent and the bone name will be stored in a custom property, 'pynCollisionTarget'. 
* Collision object location and rotation don't matter. You can move them if they're in your way.

## Collision Body
* The collision body is represented as an Empty object, child of the collision object. They have names starting with the name of the type of collision body, either "bhkRigidBody" or "bhkRigidBodyT". 
* Properties of the collision body are stored as custom properties on the object. There are lots and they are complex, so copying an existing collision body is likely to be easiest.
* "bhkRigidBodyT" bodies can transform the collision shape they are the parent of, when the collision shape doesn't specify absolute vertex positions. Specifying bhkRigidBodyT won't change the collision shape visually--the exporter does the math so the shape still covers the object correctly.

## Collision Shape 
* The actual collision shape is represented as an ordinary mesh object. The name represents the type of shape, e.g. "bhkBoxShape". It is a child of the collision body node it is related to.
* The name of the object determines the type of shape, e.g. "bhkBoxShape" indicates a bhkBoxShape. You can tack any suffix on the name you like.
* Custom properties on the shape provide details, primarily the material the shape mimics.
* The collision shape you end up with is WYSIWYG--if the collision shape covers the object in blender, it should cover it in the nif. Anything else is a bug.

### bhkBoxShape
* Collision is a simple box. Dimensions are determined by the width and height of whatever Blender object you use, so the Blender object does not have to be a simple box--for example, it could be a copy of the object you're applying the collision to.
* The box is aligned with the axes. (I haven't yet found a shape where it isn't.)
* If you use a more complex shape, the shape exported will be a box surrounding your shape. It may be translated or rotated by its parent Collision Body if it's a bhkRigidBodyT.
* The Material property defines the type of material the collision mimics. See SkyrimHavokMaterial below.

### bhkCapsuleShape
* Collision is a pill shape. In Blender, the shape is just a cylinder--it will extend in a hemisphere at either end when exported.
* You can rotate or scale the shape as a whole but don't edit the verts. The exporter will wrap a capsule shape around whatever you give it.

### bhkConvexVerticesShape
* Collision is a convex hull shrink-wrapped around the Blender shape--so your shape doesn't actually need to be a convex hull. Just remember, the shape is supposed to be simple.
* These have material and radius just like other shapes.
* Use this with bhkRigidBody _not_ bhkRigidBodyT - since the verts are individually placed the transform isn't needed.

### bhkListShape
* Collects a list of collision shapes as children. Allows you to build up a complex collision from a bunch of simpler shapes. See `dlc01\weapons\falmerstaff\staff.nif` for an example.

### bhkConvexTransformShape
* Applies a transform to its child

## bhkCOFlags
    ACTIVE = 1
    NOTIFY = 1 << 2
    SET_LOCAL = 1 << 3
    DBG_DISPLAY = 1 << 4
    USE_VEL = 1 << 5
    RESET = 1 << 6
    SYNC_ON_UPDATE = 1 << 7
    ANIM_TARGETED = 1 << 10
    DISMEMBERED_LIMB = 1 << 11

## bhkRigidBodyProps
    collisionFilter_layer: SkyrimCollisionLayer
    collisionFilter_flags
    collisionFilter_group
    broadPhaseType: BroadPhaseType
    prop_data
    prop_size
    prop_flags
    collisionResponse: hkResponseType
    unusedByte1
    processContactCallbackDelay
    unkInt1
    collisionFilterCopy_layer
    collisionFilterCopy_flags
    collisionFilterCopy_group
    unkShorts2
    translation
    rotation
    linearVelocity
    angularVelocity
    inertiaMatrix
    center
    mass
    linearDamping
    angularDamping
    timeFactor
    gravityFactor
    friction
    rollingFrictionMult
    restitution
    maxLinearVelocity
    maxAngularVelocity
    penetrationDepth
    motionSystem: hkMotionType
    deactivatorType: hkDeactivatorType
    solverDeactivation: hkSolverDeactivation
    qualityType: hkQualityType
    autoRemoveLevel
    responseModifierFlag
    numShapeKeysInContactPointProps
    forceCollideOntoPpu
    unusedInts1_0
    unusedInts1_1
    unusedInts1_2
    unusedBytes2_0
    unusedBytes2_1
    unusedBytes2_2
    bodyFlagsInt
    bodyFlags

### SkyrimCollisionLayer
    UNIDENTIFIED = 0
    STATIC = 1
    ANIMSTATIC = 2
    TRANSPARENT = 3
    CLUTTER = 4
    WEAPON = 5
    PROJECTILE = 6
    SPELL = 7
    BIPED = 8
    TREES = 9
    PROPS = 10
    WATER = 11
    TRIGGER = 12
    TERRAIN = 13
    TRAP = 14
    NONCOLLIDABLE = 15
    CLOUD_TRAP = 16
    GROUND = 17
    PORTAL = 18
    DEBRIS_SMALL = 19
    DEBRIS_LARGE = 20
    ACOUSTIC_SPACE = 21
    ACTORZONE = 22
    PROJECTILEZONE = 23
    GASTRAP = 24
    SHELLCASING = 25
    TRANSPARENT_SMALL = 26
    INVISIBLE_WALL = 27
    TRANSPARENT_SMALL_ANIM = 28
    WARD = 29
    CHARCONTROLLER = 30
    STAIRHELPER = 31
    DEADBIP = 32
    BIPED_NO_CC = 33
    AVOIDBOX = 34
    COLLISIONBOX = 35
    CAMERASHPERE = 36
    DOORDETECTION = 37
    CONEPROJECTILE = 38
    CAMERAPICK = 39
    ITEMPICK = 40
    LINEOFSIGHT = 41
    PATHPICK = 42
    CUSTOMPICK1 = 43
    CUSTOMPICK2 = 44
    SPELLEXPLOSION = 45
    DROPPINGPICK = 46
    NULL = 47

### BroadPhaseType
    INVALID = 0
    ENTITY =  1
    PHANTOM = 2
    BORDER = 3

### hkResponseType
    INVALID = 0
    SIMPLE_CONTACT = 1
    REPORTING = 2
    NONE = 3

### hkMotionType
    INVALID = 0,
    DYNAMIC = 1,
    SPHERE_INERTIA = 2,
    SPHERE_STABILIZED = 3,
    BOX_INERTIA = 4,
    BOX_STABILIZED = 5, 
    KEYFRAMED = 6,
    FIXED = 7,
    THIN_BOX = 8,
    CHARACTER = 9

### hkDeactivatorType
    INVALID = 0
    NEVER = 1
    SPATIAL = 2

### hkSolverDeactivation
    INVALID = 0
    OFF = 1
    LOW = 2
    MEDIUM = 3
    HIGH = 4
    MAX = 5

### hkQualityType
    INVALID = 0
    FIXED = 1
    KEYFRAMED = 2
    DEBRIS = 3
    MOVING = 4
    CRITICAL = 5
    BULLET = 6
    USER = 7
    CHARACTER = 8
    KEYFRAMED_REPORT = 9

## SkyrimHavocMaterial
    BROKEN_STONE = 131151687
    LIGHT_WOOD = 365420259
    SNOW = 398949039
    GRAVEL = 428587608
    MATERIAL_CHAIN_METAL = 438912228
    BOTTLE = 493553910
    WOOD = 500811281
    SKIN = 591247106
    UNKNOWN_617099282 = 617099282
    BARREL = 732141076
    MATERIAL_CERAMIC_MEDIUM = 781661019
    MATERIAL_BASKET = 790784366
    ICE = 873356572
    STAIRS_STONE = 899511101
    WATER = 1024582599
    UNKNOWN_1028101969 = 1028101969
    MATERIAL_BLADE_1HAND = 1060167844
    MATERIAL_BOOK = 1264672850
    MATERIAL_CARPET = 1286705471
    SOLID_METAL = 1288358971
    MATERIAL_AXE_1HAND = 1305674443
    UNKNOWN_1440721808 = 1440721808
    STAIRS_WOOD = 1461712277
    MUD = 1486385281
    MATERIAL_BOULDER_SMALL = 1550912982
    STAIRS_SNOW = 1560365355
    HEAVY_STONE = 1570821952
    UNKNOWN_1574477864 = 1574477864
    UNKNOWN_1591009235 = 1591009235
    MATERIAL_BOWS_STAVES = 1607128641
    MATERIAL_WOOD_AS_STAIRS = 1803571212
    GRASS = 1848600814
    MATERIAL_BOULDER_LARGE = 1885326971
    MATERIAL_STONE_AS_STAIRS = 1886078335
    MATERIAL_BLADE_2HAND = 2022742644
    MATERIAL_BOTTLE_SMALL = 2025794648
    SAND = 2168343821
    HEAVY_METAL = 2229413539
    UNKNOWN_2290050264 = 2290050264
    DRAGON = 2518321175
    MATERIAL_BLADE_1HAND_SMALL = 2617944780
    MATERIAL_SKIN_SMALL = 2632367422
    STAIRS_BROKEN_STONE = 2892392795
    MATERIAL_SKIN_LARGE = 2965929619
    ORGANIC = 2974920155
    MATERIAL_BONE = 3049421844
    HEAVY_WOOD = 3070783559
    MATERIAL_CHAIN = 3074114406
    DIRT = 3106094762
    MATERIAL_ARMOR_LIGHT = 3424720541
    MATERIAL_SHIELD_LIGHT = 3448167928
    MATERIAL_COIN = 3589100606
    MATERIAL_SHIELD_HEAVY = 3702389584
    MATERIAL_ARMOR_HEAVY = 3708432437
    MATERIAL_ARROW = 3725505938
    GLASS = 3739830338
    STONE = 3741512247
    CLOTH = 3839073443
    MATERIAL_BLUNT_2HAND = 3969592277
    UNKNOWN_4239621792 = 4239621792
    MATERIAL_BOULDER_MEDIUM = 4283869410
