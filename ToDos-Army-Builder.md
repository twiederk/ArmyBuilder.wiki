# Requirements
## Business
* ✅ Support adding specific equipment to trooper (equipment options)
* Bug: Points of character models get duplicated when put on mount



## Technical
* Load all selectable items from database
* Create/Import selectable items in database
  * Character
  * Trooper
  * War Machine
  * Monster
* Move ArmyExample1 from ArmyBuilder project to ArmyBuilder.Test project
* Separate Repositories for ArmyList, Army and Equipment



# To-Dos
* Update ArmyListEquipment and ArmyEquipment to load data from slot_selection and map it to slot
* Is it necessary to update `ArmyListLoader.AssignSelectableItemsToSingleModel`
* MainModel.clone include Slot.SelectableItems
* Insert into army_slot_selection in AddMainModel* methods



# Ideas
* Read army_slot_selection in ArmyEquipment
* Simplify `SlotItem` in `ArmyBuilderRepositorySqlite`
* Store data in army_selection, when adding a main_model
* Delete army_slot_selection when deleting army, unit, main_model



# Know-How


