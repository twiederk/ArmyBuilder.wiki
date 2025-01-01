# Goals
* Build Windows desktop application using C# and TDD
  * Create, read✅, update and delete army
  * Print army on PDF
  * Support multiple users
* Build WebInterface
  * Read and display army
  * Support multiple users


* Add option to remove main model from unit
* Add option to remove unit from army
* Add link to release in GitHub, so that it can be installed using ClickOnce (`https://yourserver.com/YourApp/Application%20Files/YourAppName_1_0_0_0/YourAppName_1_0_0_0.application`)
* Add info menu
* Add preferences menu
* Write down purpose of class. Write down access rules of class. (View, ViewModel, etc.) Which class is responsible for business logic. Which class is allowed to access repository.
* Use only Menu or ToolBarTray in Views
* ArmyView: Allow multi selection in list boxes, so musician and standard bearer can be dropped together on a unit
* Add link to ClickOnce installation on README.md

# Technical Dept
* Check if it is possible change type of  ArmyTreeViewModel.Root which is ObservableCollection<ArmyTreeNode> to something which is not a Collection
* Extract view components in ArmyView in different componentes/classes
* Fix names: armybuilder.db and ArmyBuilderTest.db



# Domain
* Army should contain `date of creation`, `date of last update` and `number of battles won and lost`
* Points must know their ArmyCatetory
* MainModel should calculate points based on SingleModels
* SingleModel should calculate points based on Profile, Equipment and abilities



# GUI
* Replace Labels with TextBoxes
* Calculate and display save of single model

## StartView
* Create colored bar to the left containing New icon to create new army

## NewArmyView
* Add option to navigate to StartView

## ArmyView
* Add option to collapse army on unit level
* When I doulbe click on a war machine in the army list and a unit with this war machine already exists the count of the war machine should increase.
* When I double click on a main model in the army list and a unit is selected in the army tree the main model is added to the selected unit
* When I drop a main model on an empty space in the army tree a new unit is created.
* Display image of main models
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

