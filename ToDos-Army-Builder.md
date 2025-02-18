# Requirements
## Business
* Support adding specific equipment to trooper (equipment options)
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
* Create new table slot_selection with columns: `id, slot_id, item_id`
* Update ArmyListEquipment and ArmyEquipment to load data from slot_selection and map it to slot
* Is it necessary to update `ArmyListLoader.AssignSelectableItemsToSingleModel`



# Ideas



# Know-How


