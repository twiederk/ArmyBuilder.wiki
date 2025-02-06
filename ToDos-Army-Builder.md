# Requirements
## Business
* ✅ Calculate and display save of single model
* ✅ Check save of monsters and set profile.save accordingly
* ✅ Translate None items into German



## Technical



# To-Dos
* DoD



# Ideas
* How to handle character models with mount?
* Special rules for mounted models
  * Points of equipment is doubled
  * Movement of mount/horse is decreased by carried armor
* Store items of single models in database
  * In `ArmyTreeControl.xaml.cs ComboBox_SelectionChanged` use the ArmyViewModel to store the item of the slot using the _repository
  * `var armyViewModel = DataContext as ArmyViewModel;`
* Remove unique items from selectable items
* Filter armor by MountStatus



# Know-How


