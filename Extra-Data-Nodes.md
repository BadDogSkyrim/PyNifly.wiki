Extra data nodes are imported along with the nif. **BSBehaviorGraphExtraData**, **NiStringExtraData**, and **BSClothExtraData** nodes are handled at this time. These nodes may be at the top level or the Shape level.

Because they are their own node in the nif file, they are represented as Empty shapes in Blender:

* The name indicates the type of extra data node
* The *_Name custom property captures the name of the value
* The *_Value property captures the value
* If at the top level, they are put under the single collection that holds the entire import
* If under a shape, their parent is set to the shape.

NOTE that if the extra data is under a shape, it will be exported with the shape. If it's at the top level you have to select it explicitly for it to be included in the export.