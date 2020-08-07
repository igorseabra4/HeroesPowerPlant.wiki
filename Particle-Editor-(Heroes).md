This page will guide you on using Heroes Power Plant's Particle Editor for working with particles for Sonic Heroes.

![Particle Editor](https://github.com/igorseabra4/HeroesPowerPlant/wiki/images/HPP_ptcleditor.png)

Press F8 or open it from the Editors menu.

## Using the Particle Editor
The particle effect editor allows you to add, remove and modify particle entries. **Note: apparently, the game doesn't like it when you add or remove the entries. Copy an existing particle file for use in your level and make sure the amount of entries in the file is the same as the original one.**
* You can open `s**_ptcl.bin` files or create new ones.
* The selected particle entry's properties will be displayed and editable in the property box. Not everything about them is known yet, and some attributes might be wrongly labeled.
* Particles can be emitted by the [layout](Layout-Editor) object Particle Emitter (01 FF). The reference in the object is offset by 50, so particle number 50 in the object will be number 0 in the ptcl.
* Particles are referenced by certain objects by their index, so if you remove entries, you might break objects.
* Know something we don't? Tell us! Don't keep it to yourself.