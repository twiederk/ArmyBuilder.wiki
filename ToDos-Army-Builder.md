# Requirements
## Business
* MainModel should calculate points based on SingleModels
* SingleModel should calculate points based on Profile, Equipment and abilities



## Technical



# To-Dos
* Fix points of profile for high elf army
  * Eltharion: 467, 151
  * Tyrion: 425, 250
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
* Update column army.points of example army


# Ideas
* Remove MainModel.OldPoints and MainModel.NewPoints
* Bug: App crashed when selecting "Drucken" (use `resources/db/armybuilder_craches_printing.db`)
* When all profiles have correct points delete column main_model.points and property MainModel.Points

# Know-How


