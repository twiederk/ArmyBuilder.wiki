# Requirements
## Business
* ✅ Display label for each slot (Rüstung, Schild, Waffe, Fernwaffe)
* Add selectable items to Slots
* Support mouse wheel to scroll in ArmyTreeView



## Technical
* Implement equals and hashCode of entity classes



# To-Dos
* Write down how equipment of Belannaer must be displayed
  * Sternenmantel: ItemClass: Armor (3), editable = false
  * Waffe: Klinge von Bel-Korhadris: MeleeWeapon (0), editable = false
  * Das Buch des Phönix: Misc (4), editable = false
  * Stab des Cyeos, editable = false
* Insert Stab des Cyeos into misc table
* Bug: Crash when equipment of Belannaer, Lehrmeister von Hoeth expands
  * select * from melee_weapon where id = 6055;
  * => `id|name|points|description|army_list_id|unique|magic`
  * => `6055|Stab des Cyeos|25||7|1|1`
  * `select * from slot where id = 77;`
  * `id|ItemId|Editable|AllItems|ItemClass`
  * `77|6055|1|0|4 => Misc`
  * Updated: `77|46369|6055|1|1|1|0`
  * Slot of "Stab des Cyeos" enthält ItemClass.Misc, but "Stab des Cyeos" is stored in melee_weapon table
  * => Why is item not displayed?
* Bug: None is displayed twice in MeleeWeapon and Armor
* Add test to filter an sort items in ArmyViewModel
* Create/Import selectable items in database
  * Character
  * Trooper
  * War Machine
  * Monster
* Refactor ArmyViewModel
  * extract methods in LoadMainModels()
* Cache SelectableItems



# Ideas
* Remove MonsterWeapon and MonsterArmor from table in database
* None item should be displayed on top of selectabel items list
* Create ArmyBuilderService which loads main models and adds equipment etc. Replace ArmyViewModel.LoadMainModels with this service.
* Remove column slot_profile_id from single_model table




# Know-How



