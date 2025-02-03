# Requirements
## Business
* ✅ Calculate and display save of single model
* ✅ Check save of monsters and set profile.save accordingly
* Calculate save of mounted models
  * Save is improved by 1
  * Mount can equip harnish, which improves save again by 1
  * Points of equipment is doubled
  * Movement of mount/horse is decreased by carried armor
* Translate None items into German


## Technical



# To-Dos
* Does the column mount exist? Can it be used to calculate save of rider?
* How to handle character models with mount?


# Ideas
* Store items of single models in database
  * In `ArmyTreeControl.xaml.cs ComboBox_SelectionChanged` use the ArmyViewModel to store the item of the slot using the _repository
  * `var armyViewModel = DataContext as ArmyViewModel;`
* Remove unique items from selectable items



# Know-How


