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
* Rename table: `unit` => `army_unit`
* Create table:
  * `main_model` => `army_main_model`
    * replace `army_list_id` with `unit_id`
    * remove `base_width` and `base_height`
  * `single_model` => `army_single_model`
    * replace `main_model_id` with `army_main_model_id`
  * `slot` => `army_slot`
    * replace `single_model_id` with `army_single_model_id`
* Delete table: unit_main_model

* Reloace MountStatus by
  * Movement type: ON_FOOT, ON_MOUNT
  * Mount: true, false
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


