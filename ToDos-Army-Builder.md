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

* Use tables `army_main_model`, `army_single_model` and `army_slot` in ArmyBuilderRepositorySqlite:
  * Delete methods must delete `army_single_model` and `army_slot`
    * DeleteArmy, DeleteUnit, DeleteMainModelFromUnit
    * Remove duplicate code (sql statements)
* Implement ArmyListEquipment
* Add assert to `should_add_main_model_to_unit` test
```
_repository.ArmyListEquipment(army.Id);
testEquipment.Slots.Should().HaveCount(2);
```


* Replace MountStatus by
  * Movement type: ON_FOOT, ON_MOUNT
  * Mount: true, false
* Separate Repositories for ArmyList, Army and Equipment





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


