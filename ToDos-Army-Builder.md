# Requirements
## Business
* Add selectable items to Slots
* Display label for each slot (Rüstung, Schild, Waffe, Fernwaffe)
* Support mouse wheel to scroll in ArmyTreeView



## Technical
* Implemente equals and hashCode of entity classes



# To-Dos
* Display label for each slot in German (Rüstung, Schild, Waffe, Fernwaffe)
  * Implement method in `SlotViewModel`
* Cache SelectableItems
  * Character
  * Trooper
  * War Machine
  * Monster
* Refactor ArmyViewModel
  * foreach -> Stream
  * extract methods in LoadMainModels()
* Create/Import selectable items in database



# Ideas
* Bug: Crash when equipment of Belannaer, Lehrmeister von Hoeth expands
* Bug: None is displayed twice in MeleeWeapon and Armor
* Add item_class table in database





# Know-How



