# Requirements
## Business
* Support adding specific equipment to trooper (equipment options)
* Bug: Points of character models get duplicated when put on mount



## Technical
* ✅ Load slot.selection from database
* ✅ Add equipment options of high elf army list
* Move ArmyExample1 from ArmyBuilder project to ArmyBuilder.Test project
* Separate Repositories for ArmyList, Army and Equipment



# To-Dos
* Read army_slot_selection in ArmyEquipment
* Simplify `SlotItem` in `ArmyBuilderRepositorySqlite`
* Insert into army_slot_selection in AddMainModel* methods
  * Only trooper and war machines store selection OR character don't store selection
* Delete army_slot_selection when deleting army, unit, main_model
* Fix unit tests
* Update validation sql statements



# Ideas



# Know-How


