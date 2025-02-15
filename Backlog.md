# Goals
* Build Windows desktop application using C# and TDD
  * ✅ Create, read, update and delete army
  * ✅ Print army on PDF
  * ✅ Support equipment
  * Support equipment options

* Add version to crash database
* Create new wiki page with title Database Content
* Add to ArmyExample1
  * Monster with Save
  * ArmyStandardBearer
  * StandardBearer
  * Musician
  * Wizard
  * Unit with horses including character on horse
  * Special character
* Add 2nd example army based on `Hochelfen_Armee.pdf`
* Create `Hochelfen_Armee.pdf` via Gui and check for missing features and errors
* Create ArmyBuilderRepositoryArmyTest and ArmyBuilderRepositoryArmyListTest
* Remove unique items from selectable items
* Allow characters to select mount/monster to ride on


# Domain
* Add property SingleModel.Count. This allows main models with more than one single model of the same type, like a crew of a war machine.
* Add strength and damage to MeleeWeapon
* Remove MainModel.OldPoints and MainModel.NewPoints
* Bug: App crashed when selecting "Drucken" (use `resources/db/armybuilder_craches_printing.db`)
* Create class ArmyList to wrap List<MainModel>
* Separate ArmyLoader from ArmyListLoader. Use inheritance to reuse shared code.
* Separate Repositories for ArmyList, Army and Equipment
* Movement of mount/horse is decreased by carried armor
* Add army validation rules
  * Check army points
  * Check number of magic items per single model
* Create/Import selectable items in database
  * Character
  * Trooper
  * War Machine
  * Monster
* Add Armor Roßharnisch to selectable items only when allowed (Filter armor by MovementType)
* None item should be displayed on top of selectabel items list
* In selectable items display non-magical items before magical items
* Cache SelectableItems
* Bug: Handle exception when temp_army.pdf is already in use
* Move ArmyExample1 from ArmyBuilder project to ArmyBuilder.Test project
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

## ArmyView
* Add filter to only display main models of army list where real tin models are owned
* Support mouse wheel to scroll in ArmyTreeView
* Display profile.points next to single model name in profile table
* Display total points of equipment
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


# ArmyPrint
* Print description of magic items at the end of army
* Print army category points in a table
* Print allowed ranges of points for different army categories in percentages or calculated values based on army total points



# Database
* Add champions of regiments as main models, like Champion der Schwertmeister von Hoeth
* Add database versioning framework
* When all profiles have correct points delete column main_model.points and property MainModel.Points
* Check and fix equipment of all armies
* Check and fix options of all armies
* Add ArmyList enum to simplify SQL statements and ORM mapping
* Load all selectable items from database




# Rulesystem
* Create own magic system
  * Spells are like magic items, they provide extra power for additional point costs
  * for each level a spell caster can buy a spell
  * "Schädelplatzer-Test"!?
* Rework magic items
* Connect points to profile
  * exponential growth of point cost?
  * base profile and elite profile
* What is good and needs no rework
  * Movement
  * Shooting, including special war machines rules
  * Hand-to-Hand
* Make project together with Markus
* Check other rules systems, including modern rules of Warhammer Fantasy and 40K

