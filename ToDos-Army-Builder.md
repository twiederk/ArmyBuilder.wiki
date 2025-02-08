# Requirements
## Business
* Save and load equipment of army



## Technical
* Store items of single models in database
  * In `ArmyTreeControl.xaml.cs ComboBox_SelectionChanged` use the ArmyViewModel to store the item of the slot using the _repository
  * `var armyViewModel = DataContext as ArmyViewModel;`
* Add ArmyList enum to simplify SQL statements and ORM mapping
* remove `base_width` and `base_height` from table `main_model`
* remove `base_width` and `base_height` from table `profile`



# To-Dos
* Rename table: unit => army_unit
* Craete table:
  * main_model => army_main_model
  * single_model => army_single_model
  * slot => army_slot
* Delete table: unit_main_model

* Reorganize tables of army
  * all tables start with army_ prefix
    * army_unit
    * army_main_model
    * army_single_model
    * army_slot
* Separate Repositories for ArmyList and Army



# Ideas
* Add to ArmyExample1
  * Monster with Save
  * ArmyStandardBearer
  * StandardBearer
  * Musician
  * Wizard
  * Unit with horses including character on horse
  * Special character
* Add 2nd example army based on `Hochelfen_Armee.pdf`



# Know-How


