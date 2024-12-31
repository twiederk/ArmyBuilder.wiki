# Requirements
## Business
* Add unit to army with double click on MainModel in ArmyList
* ✅ Replace ok-Button in NewArmyView with double click



## Technical
* Store army in database 



# To-Dos
* Update unit in database when count is changed
  * Move Code/Commands to change count from MainModelTreeView to ArmyViewModel
  * Delete RelayCommands. Instead have the same behavior like for creating a unit or adding a main model
    * Call method in ArmyView.axml.cs
      * Use data provided from the GUI compontent. TreeNode (sender) already contain the necessary data!
      * Access ArmyViewModel and execute _respository call
      * Call method on GUI component to update it
* Update points in database when total points of army change
* Delete main models from unit when unit is deleted
* ArmyTreeViewModel should provide access to TreeViewNode.Army, instead of keeping a reference in ArmyTreeViewModel._army
* Rename propert children of TreeNodes to classes (Units, MainModels, SingleModels)
* Check renaming of ArmyTreeViewModel.Root


# Ideas
* Add option to remove main model from unit
* Add option to remove unit from army
* Add option to collapse army on unit level
* When I doulbe click on a war machine in the army list and a unit with this war machine already exists the count of the war machine should increase.
* When I double click on a main model in the army list and a unit is selected in the army tree the main model is added to the selected unit
* When I drop a main model on an empty space in the army tree a new unit is created.



# Know-How



