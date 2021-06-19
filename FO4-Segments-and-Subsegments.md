FO4 uses a method of segmenting nifs entirely different from Skyrim. A nif is broken into segments, which don't have names or IDs, and subsegments, which do. Segments are used both like Skyrim bodyparts, to hide hair and such, and for dismemberment. 

To make a Skyrim segment, create a Blender vertex group called "FO4Segment #<n>" where n is a unique number. If a segment has subsegments, don't assign the segment any vertices--that will be covered in the subsegments.

To create a subsegment, create a vertex group and use one of the names below. The body parts are much like Skyrim--make sure they cover the mesh and don't overlap. The body part number is stored in the nif and referenced in the ESP, just like Skyrim.

Dismemberment should follow the patterns set up by the vanilla game--at least, that's what the exporter expects. You'll find the dismember names need to be repeated--e.g. the right arm gets 3 "R-Up Arm" subsegments and one "R-Lo Arm" segment. Blender will add a suffix to the name (.001, .002, etc.) to keep them unique and the exporter won't be confused. The exporter knows all the "arm" subsegments go under one segment and will put them there, creating it if necessary. Subsegments also have a "material" property, which is a CRC code of bone names. It's set automatically based on the dismember name.

There's also an external ssf file, which is pretty much a mystery. The filepath will be stored in a "FO4_SEGMENT_FILE" Custom Property on the Blender mesh. You can set it yourself should you need to.

## Body Part Slots

* FO4 30 - Hair Top
* FO4 31 - Hair Long
* FO4 32 - Head
* FO4 33 - Body
* FO4 35 - R Hand
* FO4 36 - [U] Torso
* FO4 37 - [U] L Arm
* FO4 38 - [U] R Arm
* FO4 39 - [U] L Leg
* FO4 40 - [U] R Leg
* FO4 41 - [A] Torso
* FO4 42 - [A] L Arm
* FO4 43 - [A] R Arm
* FO4 44 - [A] L Leg
* FO4 45 - [A] R Leg
* FO4 46 - Headband
* FO4 47 - Eyes
* FO4 48 - Beard
* FO4 49 - Mouth
* FO4 50 - Neck
* FO4 51 - Ring
* FO4 52 - Scalp
* FO4 53 - Decapitation
* FO4 54 - Unnamed
* FO4 55 - Unnamed
* FO4 56 - Unnamed
* FO4 57 - Unnamed
* FO4 58 - Unnamed
* FO4 59 - Shield
* FO4 60 - Pipboy

## Dismember Types

* FO4 1
* FO4 Human 2
* FO4 Human 4
* FO4 Human 5
* FO4 Human 6
* FO4 Head/Hair
* FO4 Neck
* FO4 Up Arm.R
* FO4 Lo Arm.R
* FO4 Up Arm.L
* FO4 Lo Arm.L
* FO4 Up Thi.R
* FO4 Kne-Clf.R
* FO4 Lo Ft-Ank.R
* FO4 Up Leg.L
* FO4 Kne-Clf.L
* FO4 Lo Ft-Ank.L
* FO4 Ghoul Up Arm.R
* FO4 Ghoul Lo Arm.R
* FO4 Ghoul Hand.R
* FO4 Ghoul Up Arm.L
* FO4 Ghoul Lo Arm.L
* FO4 Ghoul Hand.L
* FO4 Death Claw Neck
* FO4 Death Claw Up-Arm.R
* FO4 Death Claw Elbow-4Arm.R
* FO4 Death Claw Hand.R
* FO4 Death Claw Up-Arm.L
* FO4 Death Claw Elbow-4Arm.L
* FO4 Death Claw Hand.L
* FO4 Death Claw p Thi.R
* FO4 Death Claw Lo Leg.R
* FO4 Death Claw Lo Ft.R
* FO4 Death Claw Lo Thi.L
* FO4 Death Claw Lo Leg.L
* FO4 Death Claw Lo Ft.L
* FO4 Ghoul Up Thi.R
* FO4 Ghoul Lo Leg.R
* FO4 Ghoul Lo Ft.R
* FO4 Ghoul Lo Thi.L
* FO4 Ghoul Lo Leg.L
* FO4 Ghoul Lo Ft.L
* FO4 Mut Hound Fr Up Leg.L
* FO4 Mut Hound Fr Lo Leg.L
* FO4 Mut Hound Fr Foot.L
* FO4 Mut Hound Bk Thigh.L
* FO4 Mut Hound Bk Knee.L
* FO4 Mut Hound Bk Ankle.L
* FO4 Mut Hound Bk Foot.L
* FO4 Mut Hound Bk Thigh.R
* FO4 Mut Hound Bk Knee.R
* FO4 Mut Hound Bk Ankle.R
* FO4 Mut Hound Bk Foot.R
* FO4 Mut Hound Fr Up Leg.R
* FO4 Mut Hound Fr Lo Leg.R
* FO4 Mut Hound Fr Foot.R
* FO4 Mirelurk Fr Up Arm.R
* FO4 Mirelurk Fr Lo Arm.R
* FO4 Mirelurk Claw.R
* FO4 Mirelurk Shoulder.L
* FO4 Mirelurk Up Arm.L
* FO4 Mirelurk Elbow.L
* FO4 Mirelurk Claw.L
* FO4 Mirelurk Fr Hip.R
* FO4 Mirelurk Fr Thigh.R
* FO4 Mirelurk Calf.R
* FO4 Mirelurk Foot.R
* FO4 Mirelurk Hip-Thigh.L
* FO4 Mirelurk Kne-Clf.L
* FO4 Mirelurk Fr Foot.L
* FO4 Mirelurk Bk Hip-Thigh.R
* FO4 Mirelurk Bk Kne-Clf.R
* FO4 Mirelurk Bk Foot.R
* FO4 Mirelurk Bk Hip-Thigh.L
* FO4 Mirelurk Bk Kne-Clf.L
* FO4 Mirelurk Bk Foot.L
* FO4 Dog Fr Knee.L
* FO4 Dog Fr Calf.L
* FO4 Dog Fr Heel+Arch.L
* FO4 Dog Fr Paw.L
* FO4 Dog Bk Knee.L
* FO4 Dog Bk Calf.L
* FO4 Dog Bk Heel+Arch.L
* FO4 Dog Bk Paw.L
* FO4 Dog Bk Knee.R
* FO4 Dog Bk Calf+Heel.R
* FO4 Dog Bk Arch.R
* FO4 Dog Bk Paw.R
* FO4 Dog Fr Knee.R
* FO4 Dog Fr Calf.R
* FO4 Dog Fr Heel+Arch.R
* FO4 Dog Fr Paw.R
* FO4 Behemoth Arm+Elbow.R
* FO4 Behemoth 4 Arm.R
* FO4 Behemoth Hand.R
* FO4 Behemoth Arm+Elbow.L
* FO4 Behemoth 4 Arm.L
* FO4 Behemoth Hand.L
* FO4 Behemoth Calf.R
* FO4 Behemoth Foot.R
* FO4 Behemoth Calf.L
* FO4 Robot 3 Torso

## Setting up partitions for a FO4 body

### Female Body

Arms: Partitions from shoulders down to wrists, with x-positions taken on outside of arm.

FO4 Up Arm.L: -8.6 - -18.6
FO4 Up Arm.L.001: -18.6 - -24.2
FO4 Up Arm.L.002: -24.2 - -30.9
FO4 Lo Arm.L: -30.9 - (end of arm)

Legs: partitions from thigh down to feet, with approximate global z-positions. Duplicate on right side.

FO4 Up Thi.L: 59.75 - 67.3
FO4 Up Thi.L.001: 46.2 - 59.75
FO4 Up Thi.L.002: 32.9 - 46.2
FO4 Kne-Clf.L: 9.3 - 32.9
FO4 Lo Ft-Ank.L: 0 - 9.3

Torso gets a remaining segment, no subsegments.

SSF file is "Meshes\Actors\Character\CharacterAssets\FemaleBody.ssf"

