This page collects notes and discoveries about using Blender through the python API.

# Custom normals and split normals

There's one normal associated with each vertex, which appears to average the face normals. "Smooth shading" on the model ends up using this normal. These are calculated with mesh.calc_normals(). Blender does the calc when it needs to; you need to call it explicitly before depending on the normals.

Split normals are stored on the mesh loops, which means there's one for each face-on-vertex. A vertex at the corner of 3 faces will have 3 split normals. These have to be calculated before they will be correct, using mesh.calc_normals_split().

Custom normals are also stored on loops, added on as a layer of some sort [TBS]. This can be seen in the mesh properties panel, Geometry Data, where you can add or remove custom normals.

The Data Transform modifier and operator can transfer normals from one shape to another. It's called "Custom Normals" in the UI because that's how the result is stored. Note the operator works *backwards* -- the active object (selected last) is the _source_ of the normals.

A BMesh will give you access to the custom normals and they will be wrong. I haven't figured out how to get correct normals through a BMesh.
