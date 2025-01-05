# Requirements
## Business
* Calculate and display save of single model
* Print army category points in a table
* Bug: Handle exception when temp_army.pdf is already in use



## Technical
* Move ArmyExample1 from ArmyBuilder project to ArmyBuilder.Test project
* Write down purpose of class. Write down access rules of class. (View, ViewModel, etc.) Which class is responsible for business logic. Which class is allowed to access repository.



# To-Dos
* The equipment (SlotProfiles) should be added to the single model
* Should all single models have the same SlotProfile (simple) or should we have different SlotProfiles (variable)
* Supporting options is new!!!
* Start with Armor only and without options
* Added classes Item (Id, Name, Description, ArmyList, Magic, Points)  and Armor (Save)
* SlotProfiles in client db (CharacterSlotProfile, ArmyStandardBearerSlotProfile, ArmyMusicianSlotProfile, TrooperSlotProfile, StandardBearerSlotProfile, MusicianSlotProfile, EmptySlotProfile, MonsterSlotProfile)
* SlotTypes (Sword Hand, Shield Hand, Range Weapon, Armor, Misc, Standard, Instrument, MonsterWeapon, MonsterArmor)
* Reusing model of client db
  * reuse existing data
  * SlotTypes does not match (Sword Hand and Shield Hand)
  * Options are not supported
* SimpleSlotProfile
  * MeleeWeapon
  * RangedWeapon
  * Armor
* Simplest approach
  * Add Armor to SingleModel
  * Armor has Save
  * Convert Data from client.db to armybuilder.db
  * SingleModel can have none Armor (WarMachine, Monster)
  * SingleModel can have an Armor which is assigned to it (Trooper, Character)
  * SingleModel can have options to have other Armor (Trooper, Character)
  * SingleModel can have option to select between all Armor (Character)





# Ideas



# Know-How



