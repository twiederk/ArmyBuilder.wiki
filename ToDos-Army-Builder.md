# Requirements
## Business
* Display equipment of single model
* Import all Items from client.db
  * Create separate classes and tables for MeleeWeapon, RangeWeapon, Armor, Shield, Misc, Instrument, Standard
  * Each Item needs an Empty Item, which shows that an Item can be selected here
* SlotProfiles in client db (CharacterSlotProfile, ArmyStandardBearerSlotProfile, ArmyMusicianSlotProfile, TrooperSlotProfile, StandardBearerSlotProfile, MusicianSlotProfile, EmptySlotProfile, MonsterSlotProfile)
* Whats the difference between the StandardBearerSlotProfile and ArmyStandardBearerSlotProfile
* SlotTypes (Sword Hand, Shield Hand, Range Weapon, Armor, Misc, Standard, Instrument, MonsterWeapon, MonsterArmor)
* Display label for each slot (Rüstung, Schild, Waffee, Fernwaffe)


## Technical




# To-Dos
* ✅ Import items from MS Access database to Sqlite database
  * ✅ MeleeWeapon 204
  * ✅ RangedWeapon 21
  * ✅ Armor 77
  * ✅ Standard 55
  * ✅ Instrument 1
  * ✅ Misc 86
  * ✅ All Items => 444
  * ✅ Create SQL statement to sum up the number of datarows of item tables
  * ✅ Separate Shield from Armor
* ✅ Assign items to single models
  * ✅ Fill slot table
  * ✅ Fill column item_class based on the table (melee_weapon, ranged_weapon, etc. ) in which the id is stored
* ✅ Load items from database
* ✅ Add items to SingleModels
* ✅ Clone SingleModels by cloning MainModels
* Slots which contain a NONE item and are not editable can be deleted!!!
* Improve asserts in test ArmyBulderRepositorySqlite.should_read_equipments_of_army_list testing method ArmyListEquipment
* Create test for ArmyViewModel.assignEquipment()

# Ideas
* Dummy implementation of allAllowed = true
* Load all selectable items from database
* Add selectable items to SingleModels
* Add ArmyList enum to simplify SQL statements and ORM mapping
* Rename Standard to Banner!?
* What about MonsterWeapon and MonsterArmor
  * `SELECT s.id AS slot_id, sm.id AS single_model_id, sm.name FROM  slot s, single_model sm WHERE sm.id = s.single_model_id AND s.item_id in (70, 80);`





# Know-How



