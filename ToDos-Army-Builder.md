# Requirements
## Business
* ✅ Display label for each slot (Rüstung, Schild, Waffe, Fernwaffe)
* Add selectable items to Slots
* Support mouse wheel to scroll in ArmyTreeView



## Technical
* Implement equals and hashCode of entity classes



# To-Dos
* Bug: None is displayed twice in Armor
  * Remove MonsterArmor from table in database
* Add test to filter and sort items in ArmyViewModel

* Refactor ArmyViewModel
  * extract methods in LoadMainModels()
  * Refactor selectableItems
* Remove column slot_profile_id from single_model table
* Remove column all_item from slot table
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
* Cache SelectableItems



# Ideas
* In selectable items display non-magical items before magical items
* Remove unique items from selectable items
* Translate 'None' to German for RangedWeapon, Shield, Armor, Standard, Instrument and Misc items
* Translate 'Harness' to German for Armor
* None item should be displayed on top of selectabel items list
* Create ArmyBuilderService which loads main models and adds equipment etc. Replace ArmyViewModel.LoadMainModels with this service.
* How are charaters on mounts handled
* How are charaters on monsters handled
* Print description of magic items at the end of army
* Rename SQL files
  * create_database.sql => create.sql
  * data_army.sql => army.sql


# Know-How



