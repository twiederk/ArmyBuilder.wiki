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
* Create sql statement to display army with equipment
```
SELECT a.id AS army_id, au.id AS army_unit_id, au.name AS unit_name, amm.id AS army_main_model_id, amm.name AS main_model_name, asm.id AS army_single_model_id, asm.name AS single_model_name, army_slot.id AS army_slot_id, army_slot.item_class_id as army_slot_item_class_id, i.id AS item_id, i.name AS item_name
FROM army_slot
LEFT JOIN item i ON i.id = army_slot.item_id
LEFT JOIN army_single_model asm ON asm.id = army_slot.army_single_model_id
LEFT JOIN army_main_model amm ON amm.id = asm.army_main_model_id
LEFT JOIN army_unit au ON au.id = amm.army_unit_id
LEFT JOIN army a ON a.id = au. army_id
WHERE army_id = 1;


SELECT a.id AS army_id, au.id AS army_unit_id, au.name AS unit_name
FROM army_unit au
LEFT JOIN army a ON a.id = au. army_id
WHERE army_id = 1;
```
* Implement ArmyListEquipment to load existing army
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


