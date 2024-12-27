# Goals
* Build Windows desktop application using C# and TDD
  * Create, read, update and delete army
  * Print army on PDF
  * Support multiple users
* Build WebInterface
  * Read and display army
  * Support multiple users



# Technical Dept
* Use in-memory database for tests
* Fix names: armybuilder.db and ArmyBuilderTest.db
* Extract view components in ArmyView in different componentes/classes
* Points must know their ArmyCatetory



# GUI
* Add option to remove main model from unit
* Add option to remove unit from army
* Display total point to right of TreeView, use whole width for each TreeNode
* Display heading of Profile in DataTemplate of SingleModelNode
* Replace menu bar with modern user interface like in MS Word
  * Create colored bar to the left containing New icon to create new army
  * List existing armies in center of screen with information about
    * Army list
    * Points
    * Author
    * Date of creation
    * Date of last update
    * Number of battles won and lost
* Add character, regiment, war machine, monster to unit
* Display description of single model
* Display number of real miniatures of main models
* Display army category of main model in German
* Calculate and display save of single model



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

