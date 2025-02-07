# Requirements
## Business
* Save and load equipment of army
* Add to ArmyExample1
  * Monster with Save
  * ArmyStandardBearer
  * StandardBearer
  * Musician
  * Wizard
  * Unit with horses including character on horse
  * Special character
* Add 2nd example army based on `Hochelfen_Armee.pdf`



## Technical
* Store items of single models in database
  * In `ArmyTreeControl.xaml.cs ComboBox_SelectionChanged` use the ArmyViewModel to store the item of the slot using the _repository
  * `var armyViewModel = DataContext as ArmyViewModel;`
* Add ArmyList enum to simplify SQL statements and ORM mapping
* remove `base_width` and `base_height` from table `main_model`
* remove `base_width` and `base_height` from table `profile`



# To-Dos
* Tables containing data of armies must start with army_ in name. 



# Ideas



# Know-How


