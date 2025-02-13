# Requirements
## Business
* MainModel should calculate points based on SingleModels
* SingleModel should calculate points based on Profile, Equipment and abilities



## Technical



# To-Dos

## Database
* ✅ Read columns standard bearer, musician, movement_type and mount in single model (ArmyBuilderRepositorySqlite)
  * ✅ public MainModel MainModel(int id)
  * ✅ public List<MainModel> MainModels(int armyListId)
  * ✅ public SingleModel SingleModel(int id)
  * ✅ public Army Army(int id)
  * ✅ public MainModel AddMainModel(int unitId, MainModel mainModel)
* ✅ Update clone method to copy new properties StandardBearer, Musician, MovementType, Mount
* Create tests to test points of single models
  * Drachenprinz of Caledor
  * Drachenprinz of Caledor Standartenträger
  * Drachenprinz of Caledor Musiker

|id|profile_id|name|main_model_id|description|mount_status|standard_bearer|musician|movement_type|mount|
|---|---|---|---|---|---|---|---|---|---|
|46810|11900|Drachenprinz|11900|Banner von Caledor|1|0|0|1|0|
|47437|12466|Drachenprinz Standartenträger|12466|Banner von Caledor|1|1|0|1|0|
|47556|12585|Drachenprinz Musiker|12585|Banner von Caledor|1|0|1|1|0|

* Test costs of rider, standard bearer, musician and riding standard bearer, musician in ArmyListView
* Test costs of rider, standard bearer, musician and riding standard bearer, musician in ArmyTree
* Create table movement_type and insert data
* Remove MountStatus from code use movement_type and mount instead
* drop column mount_status
* Drop profiles which are duplicates, use only those with an name
* Display profile.points next to single model name in profile table
* Update column army.points of example army


## Costs
* Profile
  * Base 8
  * Elite 10
  * Champion 48
  * Hero 98
  * General 160
  * Elfenroß 3
* Waffen
  * Speer 1
  * Lanze 2
  * Hellebarde 2
  * Zweihändige Waffe 2
  * Bogen 2
  * Langbogen 2
* Rüstung
  * Schild 1
  * leichte Rüstung 2
  * schwere Rüstung 3
  * Roßharnisch 4

## Trooper
* Bogenschütze (10) ✅
  * Base profil (8) + Bogen (2) = 10
  * Bürgermiliz
* Schattenkrieger (12) ⛔
  * Base profil (8) + Bogen (2) + Schild (1) = 11
  * Lockere Formation, Besondere Aufstellung, Hass auf Dunkelelfen, Stadtmiliz
* Speerträger (12) ✅
  * Base profil (8) + Speer (1) + leichte Rüstung (2) + Schild (1) = 12
  * Bürgermiliz
* Seegarde von Lothern (14) ✅
  * Base profil (8) + Speer (1) + Bogen (2) + leichte Rüstung (2) + Schild (1) = 14
  * Bürgermiliz
* Schwertmeister von Hoeth (16) ⛔
  * Elite profil (10) + Zweihändige Waffe (2) + schwere Rüstung (3) = 15
  * Schwertmeister, Geschosse beiseiteschlagen
* Phönixgarde (14) ✅
  * Elite profil (10) + Hellebarde (2) + leichte Rüstung (2) = 14
* Weiße Löwen (16) ⛔
  * Elite profil (10) + schwere Rüstung (3) + weißer Pelz (?) = 13
  * Weißer Pelz
## Rider
* Grenzreiter (25) ⛔
  * Base profil (8) + leichte Rüstung (2) + Elfenroß (3) = 13
  * Lockere Formation, Zusätzlich Marschbewegung, Vorzügliche Reiter, Schießen und Fliehen
* Silberhelme (31) ⛔
  * Elite profil (10) + Lanze (2) + leichte Rüstung (2) + Elfenroß (3) = 18
* Drachenprinzen 43 ⛔
  * Elite profil (10) + Lanze (2) + schwere Rüstung (3) + Schild (1) + Roßharnisch (4) + Elfenroß (3) = 23
  * Banner von Caledor
* What about Standard Bearer and Musician?
## Fix points of profile for high elf army
  * Drachenprinz: 43, 10
  * Grenzreiter: 25, 2
  * Schwertmeister: 16, 14
  * Silberhelm: 31, 4
  * Weiße Löwen: 16, 14
  * Zwillingskämpfer: 9, 11
  * All musicians and standard bearer
  * Repetier Speerschleuder: 100, 2
  * Streitwagen mit einem Elf: 72, 4
  * Streitwagen mit zwei Elfen: 84, 2

# Ideas
* Create ArmyBuilderRepositoryArmyTest and ArmyBuilderRepositoryArmyListTest
* Remove MainModel.OldPoints and MainModel.NewPoints
* Bug: App crashed when selecting "Drucken" (use `resources/db/armybuilder_craches_printing.db`)
* When all profiles have correct points delete column main_model.points and property MainModel.Points

# Know-How


