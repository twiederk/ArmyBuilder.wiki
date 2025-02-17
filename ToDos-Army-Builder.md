# Requirements
* Allow non-unique characters to select mount/monster to ride on
* Remove unique items from selectable items
* ✅ Create `Hochelfen_Armee.pdf` via Gui and check for missing features and errors
* ✅ Replace ArmyExample1 with army based on `Hochelfen_Armee.pdf`



## Business
* ✅ Create separate tests for ArmyListRepositoryTest, ArmyRepositoryTest and EquipmentListRepositoryTest



## Technical
* ✅ Bug: Profile_id isn't stored in army_single_model table



# To-Dos
## Allow non-unique characters to select mount/monster to ride on
* Mount button should only be displayed for non-unique character models
* By clicking on mount button a list of mountable main models appears.
  * Implement MountView (see screenshot-000539 - 000541)
  * Return selected mount to `ArmyTreeControl.xaml.cs.AddMountButton_Click`
  * Delete `ArmyViewModel.AddMountButton_Click`
* Set MovementType to OnMount if single model is added to customizable main model is a mount

## Remove unique items from selectable items
* Map uniquely column to items
* Implement tests to filter uniquely items



# Ideas



# Know-How


