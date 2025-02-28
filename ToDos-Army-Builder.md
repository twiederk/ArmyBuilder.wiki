# Requirements
## Business
* Replace main model of Musician and Standard Bearer
  * Normal Trooper gets slot for instrument and standard
  * Normal main model gets property (bool) musician and standard bearer. They can be used as checkboxes to add musician and standard bearer
* ✅ Bug: Handle exception when temp_army.pdf is already in use


## Technical
* Checkout https://www.sqliteexpert.com/
* ✅ Create class ArmyList to wrap List<MainModel>
* ✅ Test: Delete unit from army and check if ArmyTree is displayed properly
* ✅ Analyse points of Trianoc Streitwagen


# To-Dos
## add new feature
* Fix example armies
  * Remove main models with suffix Musiker or Standartenträger
    * Remove connected single models
      * Remove connected slots
        * Remove connected slot selections
  * Use statement to delete all musicians and standard bearer from database
  * Update insert statements of main_model, single_model, slot and slot_selection
* Remove out commented tests in MainModelTest and SingleModelTest
* Add checkboxes for standard bearer and musician from to MainModelTreeView for Trooper
* MainModel.Clone must clone standard bearer and musician
* Add columns standard bearer and musician to main_model and army_main_model
* Add column standard bearer and musician from to sql statements in Repositories
* Add slot for standard bearer and musician to equipment of trooper

## remove old feature
* Remove property StandardBearer and Musician from SingleModel
* Remove column standard bearer and musician from from sql statements in Repositories
* Remove column standard bearer and musician from single_model and army_single_model
* Delete all single models of standard bearer and musician
* Delete all main models of standard bearer and musician


# Ideas



# Know-How


