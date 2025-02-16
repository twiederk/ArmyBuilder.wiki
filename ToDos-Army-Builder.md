# Requirements
* ✅ Create `Hochelfen_Armee.pdf` via Gui and check for missing features and errors
* ✅ Replace ArmyExample1 with army based on `Hochelfen_Armee.pdf`
* Allow non-unique characters to select mount/monster to ride on
* Remove unique items from selectable items



## Business
* Create ArmyBuilderRepositoryArmyTest and ArmyBuilderRepositoryArmyListTest



## Technical
* BUG BUG BUG: Profile_id isn't stored in army_single_model table



# To-Dos
* Mount button should only be displayed for non-unique character models
* Add column unique to main_model and army_main_model table
* Update methods in ArmyBuilderRespositorySqlite to map unique column to unique property
* By clicking on mount button a list of mountable main models appears.
  * see screenshot-000539 - 000541
* Add method Mounts to ArmyBuilderRespositorySqlite
  * Add column mountable to single_model
  * Fill mountable column of troopers and monsters
* Add method AddSingleModelToMainModel in ArmyViewModel
  * Add single model to main main
* Add method AddSingleModelToMainModel in ArmyBuilderRespositorySqlite
  * Store new single model in database with main_model_id of main model


# Ideas



# Know-How


