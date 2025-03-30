* Use all images of dwarven army list
* Display equipment in MainModelControl as a single, read-only line like in print out
* Display additional attack of pistol in profile
* Allow to edit army name
* Allow to edit unit name
* Allow to edit author name


# Domain
* Create and apply naming convention for images: <army_list_name>_<main_model_name>_???.jpg
* What about army main models, does they need figures?
* Rename directory and image name from human to empire
* What to do with image: `HighElf_Musician.jpg`
* Zweihändige Waffe should display star (*) at initative value in profile instead of strength
* Bug: main_model is deleted bug single_model, slot and slot_selection is still "alive" in the tables
* What to do with drunken dwarfs minatures (Dwarf_DrunkenMiner.jpg)
* Create class ArmyListMainModel and ArmyMainModel. Both inherit from MainModel
* Remove all warnings of publish process
* Magic items can modify different values of a profile, one solution would be to add a profile to each item. This profile contains the values to modify the existing profile of the single model. By applying this item profile to the single profile all combination of bonus are supported.
* The table main_model doesn't need the columns standard bearer and musician. This is only needed by the table army_main_model
* Add ArmyList enum to simplify SQL statements and ORM mapping
* Create method SingleModel.Clone()
* Create method Equipment.Clone()
* Improve quality of images
* Support rune system of dwarfs
* Add damage to Melee Weapon
* Add methods to return all army categories and all kind of items to ArmyList class
* Add Armor Roßharnisch to selectable items only when allowed (Filter armor by MovementType)
* Remove MainModel.OldPoints and MainModel.NewPoints
* Separate ArmyLoader from ArmyListLoader. Use inheritance to reuse shared code.
* Movement of mount/horse is decreased by carried armor
* Add army validation rules
  * Check army points
  * Check number of magic items per single model
* Cache SelectableItems
* Army should contain `date of creation`, `date of last update` and `number of battles won and lost`


# GUI
* Add example data to Gui components so layout can be viewed in Designer
* Use only Menu or ToolBarTray in Views
* Add info menu
* Add preferences menu
* Replace Labels with TextBoxes


## StartView
* Create colored bar to the left containing New icon to create new army
* Add filter to filter armies by army list


## ArmyView
* Display description of (magic) items
* Add icon in menu to each menu option
* Allies
  * Display drop down containing allied army lists
  * Every unit belonging to another army list counts a ally

### ArmyListControl
* Add filter to only display main models of army list where real tin models are owned
* When I doulbe click on a war machine in the army list and a unit with this war machine already exists the count of the war machine should increase.
* When I double click on a main model in the army list and a unit is selected in the army tree the main model is added to the selected unit

### MainModelControl

## ArmyTreeControl
* Replace expand and collapse buttons with one button for expand and one button for collapse. For each klick on the button the army tree is expanded/collapsed by one level
* Change order of main models in unit by moving the main models inside the unit
  * OR sord main models in get-method of MainModel.children with sort order characters first then MainModel.points
* Display items in different foreground color
* Display ArmyCategoryPoints
* When I drop a main model on an empty space in the army tree a new unit is created.
* Display total point to right of TreeView, use whole width for each TreeNode


## SelectMountWindow
* Display Profile in SelectMountWindow (see screenshot-000539 - 000541)



# ArmyPrint
* Print army category points in a table
* Print allowed ranges of points for different army categories in percentages or calculated values based on army total points



# Database
|Army List|Points|Equip|Options|Images|Figures|
|:--------|:----:|:---:|:-----:|:----:|:-----:|
|High Elves|✅|✅|✅|✅|✅|
|Dwarves|✅|✅|✅|✅||
|Dark Elves|✅|||||
|Orcs & Goblins||||||
|Empire||||||
|Chaos||||||
|Chaos Dwarves ||||||
|Skaven||||||
|Undead||||||
|Wood Elves||||||

* Add champions of regiments as main models, like Champion der Schwertmeister von Hoeth
  * Grenzreiter Champion : HighElf_BorderRider_Fighter.jpg (79)
  * Drachenprinzen Champion: HighElf_Dragonprince_Fighter.jpg (82)
  * Seegarde von Lothern Champion: HighElf_SeaGuardOfLothern_Champion_bemalt.JPG (501)
  * Silberhelme Champion: HighElf_SilverHelmFighter.jpg (84)
  * Weiße Löwen Champion: HighElf_WhiteLion_Fighter.jpg (74)
## Champions
### Elfen
* Bogenschützen
* Drachenprinzen von Caledor
* Ellyrianische Grenzreiter
* Jungferngarde der Immerkönigin
* Phönixgarde
* Schattenkrieger
* Schwertmeister von Hoeth
* Seegarde von Lothern
* Silberhelme
* Speerträger
* Weiße Löwen von Chrace
* Zwillingsklinge

### Zwerge
* Armbrustschützen
* Bergwerker
* Bugman
* Eisenbrecher
* Hammerträger
* Langbärte
* Musketenschützen
* Slayerpiraten
* Speerträger
* Trollslayer
* Zwergenkrieger

* Add equipment option to dragons to add wings
* Checkout https://www.sqliteexpert.com/
* Add profile points to all army lists
  * When all profiles have correct points delete column main_model.points and property MainModel.Points
* Check and fix equipment of army lists
* Check and fix equipment options of army lists
* Using wrong image, because correct images is missing

|Id|Name|producer|
|:--------|:----:|:---:|
|96|Jungferngarde|Eigenproduktion|
|98|Phönixgarde|Eigenproduktion|
|100|Seegarde von Lothern|Eigenproduktion|
|102|Schattenkrieger|Eigenproduktion|
|104|Silberhelme|Eigenproduktion|
|108|Zwillingsklinge|Eigenproduktion|
|111|Standartenträger der Hochelfen|Fremdfirma|
