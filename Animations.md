Animations are not yet supported. This page contains notes on what we need to do to support them properly.

***

Necessary files to create
- **Project file**: XML -> HKX
* **Character file**: XML -> HKX
- **Behavior file**: XML -> HKX
* **Skeleton file**: HKX. How to create?
* Anton has a way of exporting the skeleton associated with an animation, but it’s not clear he produces a skeleton.hkx file—maybe it’s just the necessary bones in a nif file.
* SesamePaste has a way of exporting the skeleton file from 3DS. This is what allows creating auxbones.
- **Animation files**: KF -> HKX 
- Create using hkxcmd.exe. Requires an HKX skeleton file. 
- Anton has a text format and converter for creating the KF file; or export directly from Blender. NifTools does this; Nifly has some code for this.
- Resulting animation files are for LE and have to be converted for SE. (Why? Thought this was not necessary.)

All XML files can be created by hand in a text editor and then converted using hkxcmd.exe. _Idea:_ Use Excel or something to make creating the XML easier, with a little VB code.

Everyone seems to generate HKX animation files from KF files. Looks like creating HKX files directly is not a thing. KF files seem to be NIF files with limited information. Anton's text file has bone names in it but the KF file does not, that I can tell. Dafuq?

Project steps:
1. Check out what DocClox was doing and see if anything can be scavenged from that.
1. Look at Anton's flying mod. Those wings are getting animated somehow. Looks like BGED does _not_ specify "controls base skeleton" and the fairy wings do include a skeleton.hkx file. So it looks like he's using the auxbones system. Question is did he produce the skeleton with his tools or use 3DS.
1. Generate KF files directly from Blender. Optionally run _hkxcmd_ automatically, or let the user do it.
1. Figure out how to export part of an armature as a hkx skeleton. What's in this file? Nothing but hkxcmd and 3DS seem to write hkx files directly, so this may be irreproducible magic, unless we can find out what the 3DS exporter is doing.
