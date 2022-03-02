[WIP]
How collisions are/will be handled.

Much of this info comes from https://wiki.beyondskyrim.org/wiki/Arcane_University:Mesh_Collisions

## Skyrim

Skyrim collisions are structured as:
* Collision object, which owns
* Collision body, which owns
* Collision shape

Collision object represents the collision:
* Represented as an Empty object in blender. No parent (because the parent might be a bone, and that gets complicated).
* Target -- the node the collision is applied to. May be a bone or root node. (Maybe also a TriShape node?)
* Collision flags. See bhkCOFlags below.
* Child is a single Collision Body.

Collision Body can be one of bhkRigidBody or bhkRigidBodyT. The "T" suffix means the Collision Body can have a transform. 
* Represented as an Empty Blender object, child of the Collision Object.
* pynBlockname custom property in Blender holds "bhkRigidBody" or "bhkRigidBodyT" 
* Properties define how the collision behaves. They are stored as custom properties on the object. See bhkRigidBodyProps below.
* Child is a single collision shape.

Collision Shape represents the collision itself. There are many different types, not all of which are supported. Right now:
* bhkBoxShape - a simple box. May be translated or rotated by its parent Collision Body.
* Material property defines the type of material the collision mimics. See SkyrimHavokMaterial below.

### In Blender

**Root node**
* The root node is not represented in Blender directly. Instead its properties--block type, flags, and name--are custom properties on the top-level shapes in the nif. This lets you separate shapes in a nif without losing the root information. If you export multiple shapes and they have different root node properties, the exporter will select one randomly.
* See RootFlags below for root node flags.
* Special top-level nodes are represented as child objects, such as BSInvMarker, BSXFlags, ExtraData, and collision nodes.
(True for all nifs, not just collisions)

**Grouping nodes**
* Some NiNodes seem to be created only to group shapes--e.g. the leeks in skyrim have several NiTriShapes under a node that is controlled by a collision object. Such nodes can be represented explicitly by creating an Empty object with the name "NiNode*".
(Not yet implemented)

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
