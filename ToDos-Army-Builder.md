# Requirements
## Business
* Calculate and display save of single model
  * Add items
  * Add options
* Print army category points in a table
* Bug: Handle exception when temp_army.pdf is already in use



## Technical
* Move ArmyExample1 from ArmyBuilder project to ArmyBuilder.Test project
* Write down purpose of class. Write down access rules of class. (View, ViewModel, etc.) Which class is responsible for business logic. Which class is allowed to access repository.



# To-Dos
* Display equipment in army tree
  * Display label of Slot (Waffe, Fernwaffe, Rüstung, Schild, Standarte, Instrument, Mag. Gegenstand)
  * Add spacing between the lines
* Implementes equals and hashCode of entity classes

* Update Item in Slot in combobox_SelectionChanged
* Dummy implementation of allAllowed = true
* Add to ArmyExample1
  * Monster with Save
  * ArmyStandardBearer
  * StandardBearer
  * Musician
  * Wizard
  * Unit with horses including character on horse
  * Special character
* Rename ArmyControl to ArmyTreeControl
* Whats the difference between the StandardBearerSlotProfile and ArmyStandardBearerSlotProfile
* SlotProfiles in client db (CharacterSlotProfile, ArmyStandardBearerSlotProfile, ArmyMusicianSlotProfile, TrooperSlotProfile, StandardBearerSlotProfile, MusicianSlotProfile, EmptySlotProfile, MonsterSlotProfile)
* SlotTypes (Sword Hand, Shield Hand, Range Weapon, Armor, Misc, Standard, Instrument, MonsterWeapon, MonsterArmor)
* Reusing model of client db
  * reuse existing data
  * SlotTypes does not match (Sword Hand and Shield Hand)
  * Options are not supported
* Simplest approach
  * Add Armor to SingleModel
  * Armor has Save
  * Convert Data from client.db to armybuilder.db
  * SingleModel can have none Armor (WarMachine, Monster)
  * SingleModel can have an Armor which is assigned to it (Trooper, Special Character)
  * SingleModel can have options to have other Armor (Trooper)
  * SingleModel can have option to select between all Armor (Character)
* Import all Items from client.db
* Create separate classes and tables for MeleeWeapon, RangeWeapon, Armor, Shield, Misc, Instrument, Standard
* Each Item needs an Empty Item, which shows that an Item can be selected here
* GUI
  * Display only slots of Equipment
  * Display label when the slot can't be changed
  * Display Drop-Down when the slot can be changed
* Add equipment to ArmyExample1 using the current class diagram



# Ideas
* Create EquipmentTreeNode to allow to collapse the equipment
* Display total points of equipment
* Display items in different foreground color


# Know-How



