# Requirements
## Business
### Army Lists
* Add profile points to army lists
  * Orcs & Goblins
  * Empire
  * Dark Elves
  * Chaos
  * Skaven
  * Undead
  * Wood Elves


### Melee Weapon
* Add strength and damage to MeleeWeapon
  * Display Handwaffe: `<Str>`
  * Display Zweihändige Waffe: `*<Str + 2>*`
  * Display Flegel: `<Str+2>/<Str>`
  * Display Hellebarde: `<Str+1>/<Str>`
  * Display Speer: `<Str+1>/<Str>` only for riders!!!
  * Display Lanze: `<Str + 2>/<Str>`
  * Display Zweihänder von Hoeth: `<Str + 2>`


### Army Tree
* Support mouse wheel to scroll in ArmyTreeView
* Add standard: Banner von Caledor
* Add option to collapse army on unit level
* Display heading of Profile in DataTemplate of SingleModelNode
* Display description of single model


### Print
* ✅ Add margin to display of equipment
* ✅ Add padding to display of next main model in unit
* ✅ Page break should be between units
* Print description of single model



## Technical
* Write down purpose of class. Write down access rules of class. (View, ViewModel, etc.) Which class is responsible for business logic. Which class is allowed to access repository.
* Bug: App crashed when selecting "Drucken" (use `resources/db/armybuilder_craches_printing.db`)



# To-Dos
* Create tests for Melee Weapon 
* Create tests for single model
* Add column strength to melee_weapon table
* Check if strength gets updated when equipment changes
* Insert strength to new column
* Update EquipmentRepository (tests)



# Ideas



# Know-How



