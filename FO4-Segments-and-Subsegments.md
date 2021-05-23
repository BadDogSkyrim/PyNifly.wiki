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

* FO4 Human 2
* FO4 Human 4
* FO4 Human 5
* FO4 Human 6
* FO4 Head/Hair
* FO4 Neck
* FO4 R-Up Arm
* FO4 R-Lo Arm
* FO4 L-Up Arm
* FO4 L-Lo Arm
* FO4 R-Up Thi
* FO4 R-Kne-Clf
* FO4 R-Lo Ft-Ank
* FO4 L-Up Leg
* FO4 L-Kne-Clf
* FO4 L-Lo Ft-Ank
* FO4 Ghoul R-Up Arm
* FO4 Ghoul R-Lo Arm
* FO4 Ghoul R-Hand
* FO4 Ghoul L-Up Arm
* FO4 Ghoul L-Lo Arm
* FO4 Ghoul L-Hand
* FO4 Death Claw Neck
* FO4 Death Claw R-Up-Arm
* FO4 Death Claw R-Elbow-4Arm
* FO4 Death Claw R-Hand
* FO4 Death Claw L-Up-Arm
* FO4 Death Claw L-Elbow-4Arm
* FO4 Death Claw L-Hand
* FO4 Death Claw R-Up Thi
* FO4 Death Claw R-Lo Leg
* FO4 Death Claw R-Lo Ft
* FO4 Death Claw L-Lo Thi
* FO4 Death Claw L-Lo Leg
* FO4 Death Claw L-Lo Ft
* FO4 Ghoul R-Up Thi
* FO4 Ghoul R-Lo Leg
* FO4 Ghoul R-Lo Ft
* FO4 Ghoul L-Lo Thi
* FO4 Ghoul L-Lo Leg
* FO4 Ghoul L-Lo Ft
* FO4 Mut Hound Fr-Lf Up Leg
* FO4 Mut Hound Fr-Lf Lo Leg
* FO4 Mut Hound Fr-Lf Foot
* FO4 Mut Hound Bk-Lf Thigh
* FO4 Mut Hound Bk-Lf Knee
* FO4 Mut Hound Bk-Lf Ankle
* FO4 Mut Hound Bk-Lf Foot
* FO4 Mut Hound Bk-Ri Thigh
* FO4 Mut Hound Bk-Ri Knee
* FO4 Mut Hound Bk-Ri Ankle
* FO4 Mut Hound Bk-Ri Foot
* FO4 Mut Hound Fr-Ri Up Leg
* FO4 Mut Hound Fr-Ri Lo Leg
* FO4 Mut Hound Fr-Ri Foot
* FO4 Mirelurk Fr-Ri-Up Arm
* FO4 Mirelurk Fr-Ri-Lo Arm
* FO4 Mirelurk R Claw
* FO4 Mirelurk L Shoulder
* FO4 Mirelurk L-Up Arm
* FO4 Mirelurk L Elbow
* FO4 Mirelurk L Claw
* FO4 Mirelurk Fr-Ri Hip
* FO4 Mirelurk Fr-Ri Thigh
* FO4 Mirelurk Fr-Ri Calf
* FO4 Mirelurk Fr-Ri Foot
* FO4 Mirelurk Fr-Lf Hip-Thigh
* FO4 Mirelurk Fr-Lf Kne-Clf
* FO4 Mirelurk Fr-Lf Foot
* FO4 Mirelurk Bk-Ri Hip-Thigh
* FO4 Mirelurk Bk-Ri Kne-Clf
* FO4 Mirelurk Bk-Ri Foot
* FO4 Mirelurk Bk-Lf Hip-Thigh
* FO4 Mirelurk Bk-Lf Kne-Clf
* FO4 Mirelurk Bk-Lf Foot
* FO4 Dog Fr-Lf Knee
* FO4 Dog Fr-Lf Calf
* FO4 Dog Fr-Lf Heel+Arch
* FO4 Dog Fr-Lf Paw
* FO4 Dog Bk-Lf Knee
* FO4 Dog Bk-Lf Calf
* FO4 Dog Bk-Lf Heel+Arch
* FO4 Dog Bk-Lf Paw
* FO4 Dog Bk-Ri Knee
* FO4 Dog Bk-Ri Calf+Heel
* FO4 Dog Bk-Ri Arch
* FO4 Dog Bk-Ri Paw
* FO4 Dog Fr-Ri Knee
* FO4 Dog Fr-Ri Calf
* FO4 Dog Fr-Ri Heel+Arch
* FO4 Dog Fr-Ri Paw
* FO4 Behemoth R-Arm+Elbow
* FO4 Behemoth R-4 Arm
* FO4 Behemoth R-Hand
* FO4 Behemoth L-Arm+Elbow
* FO4 Behemoth L-4 Arm
* FO4 Behemoth L-Hand
* FO4 Behemoth R-Calf
* FO4 Behemoth R-Foot
* FO4 Behemoth L-Calf
* FO4 Behemoth Torso
* FO4 Robot 3 | Torso