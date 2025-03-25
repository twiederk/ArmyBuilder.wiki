# Requirements
## Business
* Add number of real models to database
  * Display number of real miniatures of main models
* ✅ Add more troopers of dwarven army: ✅ Spearmen, ✅ Bugmans, ✅ Long Drongs
* ✅ Enter examples armies of army list books: high elves, dwarves
  * ✅ Scan example armies and add them to resources



## Technical
* ✅ Delete duplicate profiles of dark elf army
* ✅ Fix publish warning: Warning MSB3331: Unable to apply publish properties for item "db\armybuilder.db".



# To-Dos
* Add number of real models to database
  * Add MainModel.NumberOfFigures
  * Display MainModel.NumberOfFigures below image: Anzahl der Figuren: 10
  * Update MainModel.Clone()
  * Add main_model.number_of_figures
  * Add army_main_model.number_of_figures
  * Update ORM: ArmyListRepositorySqlite, ArmyRepositorySqlite
  * Fill main_model.number_of_figures with data from excel or access file(s)
* Add example army of dwarves containing Long Drong (ExampleArmy_Dwarves_4.pdf)
* Test if publish warning is fixed



# Ideas
* Zweihändige Waffe should display star (*) at initative value in profile instead of strength
* Bug: main_model is deleted bug single_model, slot and slot_selection is still "alive" in the tables
* Add champions of regiments as main models, like Champion der Schwertmeister von Hoeth
* Display additional attack of pistol in profile
* What to do with drunken dwarfs minatures (Dwarf_DrunkenMiner.jpg)
* Create class ArmyListMainModel and ArmyMainModel. Both inherit from MainModel


# Know-How


