# Requirements
## Business
* ✅ Bug: Save is wrong when putting a character model on a mount
  * ✅Implement [solution form mounts](https://github.com/twiederk/ArmyBuilder/wiki/Mounts)
* Add example armies of Orcs & Goblins army list




## Technical
* ✅ Replace SingleModel with MountModel
* ✅ Create mount_model table
* Remove column single_model.mountable, army_single_model.mountable
* Remove column single_model.mount, army_single_model.mount



# To-Dos
## Business Logic
* ✅ Create class MountModel
* ✅ MountModel.toSingleModel() => creates SingleModel with MountSave = 0
* ✅ Update `MainModel.AddMount()`
* ✅ Create table mount
* ✅Insert all single models with mountable = 1 AND mount = 0; => 246
* ✅ Insert all single models with mountable = 1 AND mount = 1; => 3
  * ✅ Set mount_save > 0
* ✅ Update ORM: ```public List<MountModel> Mounts(int armyListId)```
* Remove Manticore as mount from army lists except undead
* Check mounts of completed army lists
  * High Elf
  * Dark Elf
  * Dwarf
  * Orcs & Goblins
    * Add wolf
* Delete SingleModel.Mountable
* Delete SingleModel.Mount
* Delete single_model.mount
* Delete single_model.mountable
* Delete MainModels which are only mounts, like Runenamboß and Runenthron, maybe more



# Ideas
* Add description and image to mount models



# Know-How
