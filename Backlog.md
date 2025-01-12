# Goals
* Build Windows desktop application using C# and TDD
  * ✅ Create, read, update and delete army
  * ✅ Print army on PDF
  * Support equipment

* Whats the difference between the StandardBearerSlotProfile and ArmyStandardBearerSlotProfile
* Display label for each slot (Rüstung, Schild, Waffe, Fernwaffe)
* Save and load equipment or army in database
* Dummy implementation of allAllowed = true
* Load all selectable items from database
* Add selectable items to SingleModels
* Add ArmyList enum to simplify SQL statements and ORM mapping
* Rename Standard to Banner!?
* What about MonsterWeapon and MonsterArmor
  * `SELECT s.id AS slot_id, sm.id AS single_model_id, sm.name FROM  slot s, single_model sm WHERE sm.id = s.single_model_id AND s.item_id in (70, 80);`
* Slots which contain a NONE item and are not editable can be deleted!?
* Improve asserts in test ArmyBulderRepositorySqlite.should_read_equipments_of_army_list testing method ArmyListEquipment
* Create test for ArmyViewModel.assignEquipment()
* ArmyTreeView: Support mouse wheel to scroll


# Domain
* Bug: Handle exception when temp_army.pdf is already in use
* Calculate and display save of single model
* Store equipment in database
* Implemente equals and hashCode of entity classes
* Add 2nd example army based on `Hochelfen_Armee.pdf`
* Fix names: armybuilder.db and ArmyBuilderTest.db
* Move ArmyExample1 from ArmyBuilder project to ArmyBuilder.Test project
* Write down purpose of class. Write down access rules of class. (View, ViewModel, etc.) Which class is responsible for business logic. Which class is allowed to access repository.
* Add to ArmyExample1
  * Monster with Save
  * ArmyStandardBearer
  * StandardBearer
  * Musician
  * Wizard
  * Unit with horses including character on horse
  * Special character
* Army should contain `date of creation`, `date of last update` and `number of battles won and lost`
* MainModel should calculate points based on SingleModels
* SingleModel should calculate points based on Profile, Equipment and abilities


# GUI
* Add example data to Gui components so layout can be viewed in Designer
* Use only Menu or ToolBarTray in Views
* Add info menu
* Add preferences menu
* Replace Labels with TextBoxes

## StartView
* Create colored bar to the left containing New icon to create new army

## ArmyView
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
* Print army category points in a table
* Print allowed ranges of points for different army categories in percentages or calculated values based on army total points
* Print equipment

# Database
* Display info while cloud database is sleeping and needs time to wake up
* remove `base_width` and `base_height` from table `main_model`
* remove `base_width` and `base_height` from table `profile`
* Create 2nd database user with ready only access
* Create separate schema for Zoo Manager (zoo) and Army Builder (army)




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

