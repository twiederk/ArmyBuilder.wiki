# Requirements
## Business
* ✅ Display label for each slot (Rüstung, Schild, Waffe, Fernwaffe)
* Add selectable items to Slots
* Support mouse wheel to scroll in ArmyTreeView



## Technical
* Implement equals and hashCode of entity classes



# To-Dos
* Add test to sort items in ArmyViewModel
* Refactor ArmyViewModel
  * extract methods in LoadMainModels()
  * Refactor selectableItems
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
* None item should be displayed on top of selectabel items list
* Create ArmyBuilderService which loads main models and adds equipment etc. Replace ArmyViewModel.LoadMainModels with this service.
* How are charaters on mounts handled
* How are charaters on monsters handled
* Print description of magic items at the end of army


# Know-How
* [Quest PDF - Getting Started](https://www.questpdf.com/getting-started.html)


