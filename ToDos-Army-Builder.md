# Requirements
## Business
* ✅ Display label for each slot (Rüstung, Schild, Waffe, Fernwaffe)
* Add selectable items to Slots
* Support mouse wheel to scroll in ArmyTreeView



## Technical
* Implement equals and hashCode of entity classes



# To-Dos
* Bug: None is displayed twice in MeleeWeapon and Armor
* Don't set selectable items when editable is false
* Add test to filter and sort items in ArmyViewModel
* Allow to filter magic items for selectable items
* Create/Import selectable items in database
  * Character
  * Trooper
  * War Machine
  * Monster
* Check equipment of all single models in high elf army
  * Character
  * Trooper
  * War Machine
  * Monster
* Refactor ArmyViewModel
  * extract methods in LoadMainModels()
* Cache SelectableItems
* Remove column slot_profile_id from single_model table
* Remove column all_item from slot table


# Ideas
* Remove MonsterWeapon and MonsterArmor from table in database
* None item should be displayed on top of selectabel items list
* Create ArmyBuilderService which loads main models and adds equipment etc. Replace ArmyViewModel.LoadMainModels with this service.
* How are charaters on mounts handled
* How are charaters on monsters handled
* Print description of magic items at the end of army



# Know-How



