# Requirements
## Business
* ✅ Display label for each slot (Rüstung, Schild, Waffe, Fernwaffe)
* Add selectable items to Slots
* Support mouse wheel to scroll in ArmyTreeView



## Technical
* Implement equals and hashCode of entity classes



# To-Dos
* Add test to SlotViewMode.SlotName()
* Add test to filter an sort items in ArmyViewModel
* Bug: Crash when equipment of Belannaer, Lehrmeister von Hoeth expands
* Bug: None is displayed twice in MeleeWeapon and Armor
* Create/Import selectable items in database
  * Character
  * Trooper
  * War Machine
  * Monster
* Refactor ArmyViewModel
  * foreach -> Stream
  * extract methods in LoadMainModels()
* Cache SelectableItems



# Ideas
* Add item_class table in database
* None item should be displayed on top of selectabel items list
* Create ArmyBuilderService which loads main models and adds equipment etc. Replace ArmyViewModel.LoadMainModels with this service.
* Remove column slot_profile_id from single_model table




# Know-How



