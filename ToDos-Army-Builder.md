# Requirements
## Business
* Display equipment of single model
* Import all Items from client.db


## Technical




# To-Dos
* DoD



# Ideas
* Whats the difference between the StandardBearerSlotProfile and ArmyStandardBearerSlotProfile
* Display label for each slot (Rüstung, Schild, Waffe, Fernwaffe)
* Save and load equipment or army in database
* Dummy implementation of allAllowed = true
* Load all selectable items from database
* Add selectable items to SingleModels
* Add ArmyList enum to simplify SQL statements and ORM mapping
* Rename Standard to Banner!?
* What about MonsterWeapon and MonsterArmor
  * `SELECT s.id AS slot_id, sm.id AS single_model_id, sm.name FROM  slot s, single_model sm WHERE sm.id = s.single_model_id AND s.item_id in (70, 80);`
* Slots which contain a NONE item and are not editable can be deleted!?
* Improve asserts in test ArmyBulderRepositorySqlite.should_read_equipments_of_army_list testing method ArmyListEquipment
* Create test for ArmyViewModel.assignEquipment()
* ArmyTreeView: Support mouse wheel to scroll





# Know-How



