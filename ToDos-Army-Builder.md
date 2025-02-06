# Requirements
## Business
* ✅ Calculate and display save of single model
* ✅ Check save of monsters and set profile.save accordingly
* ✅ Translate None items into German
* Calculate save of mounted models
  * Save is improved by 1
  * Mount can equip harnish, which improves save again by 1
  * Points of equipment is doubled
  * Movement of mount/horse is decreased by carried armor



## Technical



# To-Dos
* Remove armor slot from mount of Drachenprinz, Standard and Musiker
* Set armor to sch.Rüstung and Harnish => 2+ for Drachenprinz, Standard and Musiker
* Silberhelm: leichte Rüstung + beritten: Save => 5+
* Grenzreiter: leichte Rüstung + beritten: Save => 5+
* How to handle character models with mount?


# Ideas
* Store items of single models in database
  * In `ArmyTreeControl.xaml.cs ComboBox_SelectionChanged` use the ArmyViewModel to store the item of the slot using the _repository
  * `var armyViewModel = DataContext as ArmyViewModel;`
* Remove unique items from selectable items



# Know-How


