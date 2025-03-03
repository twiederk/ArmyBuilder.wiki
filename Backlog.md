# Goals (MVP)
* ✅ Build Windows desktop application using C# and TDD
* ✅ Create, read, update and delete army
* ✅ Print army on PDF
* ✅ Support equipment
* ✅ Support adding mount/monster to character
* ✅ Support adding specific equipment to trooper (equipment options)
* ✅ Support update of application without overwriting database (database versioning)
* ✅ Replace implemenation of musician and standard bearer
* ✅ Support count property of single model
* Support main army lists
  * ✅ High Elves
  * Dwarves
  * Orcs & Goblins
  * Empire
  * Dark Elves
  * Chaos
  * Skaven
  * Undead
  * Wood Elves

# Domain
* Add order of slots: MeleeWeapon, RangedWeapon, Shield, Armor, Standard, Instrument, Misc
* Add methods to return all army categories and all kind of items to ArmyList class
* Add Armor Roßharnisch to selectable items only when allowed (Filter armor by MovementType)
* Add standard: Banner von Caledor
* Add strength and damage to MeleeWeapon
* Remove MainModel.OldPoints and MainModel.NewPoints
* Separate ArmyLoader from ArmyListLoader. Use inheritance to reuse shared code.
* Separate Repositories for ArmyList, Army and Equipment
* Movement of mount/horse is decreased by carried armor
* Add army validation rules
  * Check army points
  * Check number of magic items per single model
* Cache SelectableItems
* Write down purpose of class. Write down access rules of class. (View, ViewModel, etc.) Which class is responsible for business logic. Which class is allowed to access repository.
* Army should contain `date of creation`, `date of last update` and `number of battles won and lost`


# GUI
* Add example data to Gui components so layout can be viewed in Designer
* Use only Menu or ToolBarTray in Views
* Add info menu
* Add preferences menu
* Replace Labels with TextBoxes


## StartView
* Create colored bar to the left containing New icon to create new army

## NewArmyView
* Display message when selecting an army list with missing profile points and equipment


## ArmyView
* Change order of main models in unit by moving the main models inside the unit
* Remove display of count of character models
* Remove empty columns of character models (increase and decrease buttons)
* Display points of musician and standard bearer in ArmyTree
* Add icon in menu to each menu option
* Display profile values of zero with dash
* Display MeleeWeapon Speer: <Str+1>/<Str>
* Display Zweihändige Waffe: *<Str + 2>*
* Display Lanze: <Str + 2>/<Str>
* Add filter to only display main models of army list where real tin models are owned
* Support mouse wheel to scroll in ArmyTreeView
* Display items in different foreground color
* Display ArmyCategoryPoints
* Allow multi selection in list boxes, so musician and standard bearer can be dropped together on a unit
* Add option to collapse army on unit level
* When I doulbe click on a war machine in the army list and a unit with this war machine already exists the count of the war machine should increase.
* When I double click on a main model in the army list and a unit is selected in the army tree the main model is added to the selected unit
* When I drop a main model on an empty space in the army tree a new unit is created.
* Display image of main models
* Display total point to right of TreeView, use whole width for each TreeNode
* Display heading of Profile in DataTemplate of SingleModelNode
* Display description of single model
* Display number of real miniatures of main models
* Allies
  * Display drop down containing allied army lists
  * Every unit belonging to another army list counts a ally



## SelectMountWindow
* Display Profile in SelectMountWindow (see screenshot-000539 - 000541)



# ArmyPrint
* Bug: App crashed when selecting "Drucken" (use `resources/db/armybuilder_craches_printing.db`)
* Print Standard Bearer and Musician without profile
* Add margin to display of equipment
* Add margin to display of next main model in unit
* Page break should be between units
* Print description of magic items at the end of army
* Print army category points in a table
* Print allowed ranges of points for different army categories in percentages or calculated values based on army total points



# Database
* Add equipment option to dragons to add wings
* Checkout https://www.sqliteexpert.com/
* Add champions of regiments as main models, like Champion der Schwertmeister von Hoeth
* When all profiles have correct points delete column main_model.points and property MainModel.Points
* Check and fix equipment of all armies
  * Bretonnen, Chaos, Horden des Chaos, Chaoszwerge, Dämonen, Dunkelelfen, Echsenmenschen, Imperium, Orks & Goblins, Skaven, Biestmenschen, Untote, Waldelfen, Zwerge
* Check and fix equipment options of all armies
  * Bretonnen, Chaos, Horden des Chaos, Chaoszwerge, Dämonen, Dunkelelfen, Echsenmenschen, Imperium, Orks & Goblins, Skaven, Biestmenschen, Untote, Waldelfen, Zwerge
* Add ArmyList enum to simplify SQL statements and ORM mapping
