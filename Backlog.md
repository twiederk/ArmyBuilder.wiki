# Goals
* Build Windows desktop application using C# and TDD
  * Create✅, read, update and delete army
  * Print army on PDF
  * Support multiple users
* Build WebInterface
  * Read and display army
  * Support multiple users



# Technical Dept
* Extract view components in ArmyView in different componentes/classes
* Fix names: armybuilder.db and ArmyBuilderTest.db



# Domain
* Army should contain `date of creation`, `date of last update` and `number of battles won and lost`
* Points must know their ArmyCatetory
* MainModel should calculate points based on SingleModels
* SingleModel should calculate points based on Profile, Equipment and abilities



# GUI
* Replace Labels with TextBoxes
* Create army in database when new army is created
* Create unit in database when it is added to army/unit
* Update points in database when total points of army change
* Calculate and display save of single model

## StartView
* Create colored bar to the left containing New icon to create new army

## NewArmyView
* Replace ok-Button in NewArmyView with double click
* Add option to navigate to StartView

## ArmyView
* Display image of main models
* Add unit to army with double click on MainModel in ArmyList
* Add option to remove main model from unit
* Add option to remove unit from army
* Add option to navigate to StartView
* Update screenshot in README.md with new version of ArmyBuilder
* Display total point to right of TreeView, use whole width for each TreeNode
* Display heading of Profile in DataTemplate of SingleModelNode
* Display description of single model
* Display number of real miniatures of main models





## Allies
* Display drop down containing allied army lists
* Every unit belonging to another army list counts a ally



# Database
* Create 2nd database user with ready only access
* Create separate schema for Zoo Manager (zoo) and Army Builder (army)
* remove `base_width` and `base_height` from table `main_model`
* remove `base_width` and `base_height` from table `profile`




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

