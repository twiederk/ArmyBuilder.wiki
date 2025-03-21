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

|Army List|Points|Equip|Options|Images|
|:--------|:----:|:---:|:-----:|:----:|
|High Elves|✅|✅|✅|✅|
|Dwarves|✅|✅|✅|✅|
|Dark Elves|✅||||
|Orcs & Goblins|||||
|Empire|||||
|Chaos|||||
|Skaven|||||
|Undead|||||
|Wood Elves|||||


# Domain
* Create method SingleModel.Clone()
* Create method Equipment.Clone()
* Improve quality of images
* Add more troopers of dwarven army: Spearmen, Bugmans, Drunken Miner, Long Drongs
* Allow more than one image per main model, this would allow to add standard bearer, musician and specific champions to trooper. Also characters with different equipment could be shown
* Fix publish warning: Warning MSB3331: Unable to apply publish properties for item "db\armybuilder.db".
* Support rune system of dwarfs
* Add damage to Melee Weapon
* Add methods to return all army categories and all kind of items to ArmyList class
* Add Armor Roßharnisch to selectable items only when allowed (Filter armor by MovementType)
* Remove MainModel.OldPoints and MainModel.NewPoints
* Separate ArmyLoader from ArmyListLoader. Use inheritance to reuse shared code.
* Movement of mount/horse is decreased by carried armor
* Add army validation rules
  * Check army points
  * Check number of magic items per single model
* Cache SelectableItems
* Army should contain `date of creation`, `date of last update` and `number of battles won and lost`


# GUI
* Add example data to Gui components so layout can be viewed in Designer
* Use only Menu or ToolBarTray in Views
* Add info menu
* Add preferences menu
* Replace Labels with TextBoxes


## StartView
* Create colored bar to the left containing New icon to create new army
* Add filter to filter armies by army list


## ArmyView
* Allow to edit army name
* Allow to edit unit name
* Allow to edit author name
* Display in different color when old and new points are different (MainModelControl)
* Display equipment in MainModelControl
* Display MainModel Points in ArmyList listboxes
* Display number of real miniatures of main models
* Replace expand and collapse buttons with one button for expand and one button for collapse. For each klick on the button the army tree is expanded/collapsed by one level
* Change order of main models in unit by moving the main models inside the unit
* Add icon in menu to each menu option
* Add filter to only display main models of army list where real tin models are owned
* Display items in different foreground color
* Display ArmyCategoryPoints
* When I doulbe click on a war machine in the army list and a unit with this war machine already exists the count of the war machine should increase.
* When I double click on a main model in the army list and a unit is selected in the army tree the main model is added to the selected unit
* When I drop a main model on an empty space in the army tree a new unit is created.
* Display total point to right of TreeView, use whole width for each TreeNode
* Allies
  * Display drop down containing allied army lists
  * Every unit belonging to another army list counts a ally



## SelectMountWindow
* Display Profile in SelectMountWindow (see screenshot-000539 - 000541)



# ArmyPrint
* Print army category points in a table
* Print allowed ranges of points for different army categories in percentages or calculated values based on army total points



# Database
* Add number of real models to database
* The table main_model doesn't need the columns standard bearer and musician. This is only needed by the table army_main_model
* Delete duplicate profiles of dark elf army
* Enter examples armies of army list books
* Add equipment option to dragons to add wings
* Checkout https://www.sqliteexpert.com/
* Add champions of regiments as main models, like Champion der Schwertmeister von Hoeth
* Add profile points to army lists
  * Wood Elves
  * Empire
  * Orcs & Goblins
  * Chaos
  * Skaven
  * Undead
  * When all profiles have correct points delete column main_model.points and property MainModel.Points
* Check and fix equipment of all armies
* Check and fix equipment options of all armies
* Add ArmyList enum to simplify SQL statements and ORM mapping
