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
* Add property StandardBearer and Musician to MainModel
* Update MainModel.TotalPoints() and Points() to include StandardBearer and Musician (TDD)
  * SingleModel
    * GetTrooperPoints()
      * Profile.Points + Equipment.NonMagicalItems()
    * GetMagiItemPoints()
      * Equipment.MagicalItems()
   * MainModel
     * CharacterTotalPoints()
       * foreach(sm.TrooperPoints) * mm.count + foreach(sm.MagicItemPoints)
     * TrooperTotalPoints()
       * sm.TrooperPoints * mm.count + (sm.TrooperPoints  * 2) + (sm.TrooperPoints  * 2) + sm.MagicItemPoints
     * WarMachineTotalPoints()
       * sm.TrooperPoints * mm.count + sm.MagicItemPoints
     * MonsterTotalPoints()
       * sm.TrooperPoints * mm.count + sm.MagicItemPoints
   * Is reference to MainModel still needed?
* Add checkboxes for standard bearer and musician from to MainModelTreeView for Trooper
* MainModel.Clone must clone standard bearer and musician
* Add columns standard bearer and musician to main_model and army_main_model
* Add column standard bearer and musician from to sql statements in Repositories
* Add slot for standard bearer and musician to equipment of trooper

## remove old feature
* Remove StandardBearer and Musician from SingleModel.TotalPoints 
* Remove property StandardBearer and Musician from SingleModel
* Remove column standard bearer and musician from from sql statements in Repositories
* Remove column standard bearer and musician from single_model and army_single_model
* Delete all single models of standard bearer and musician
* Delete all main models of standard bearer and musician


# Ideas



# Know-How


