# Goals
* Build Windows desktop application using C# and TDD
  * ✅ Create, read, update and delete army
  * ✅ Print army on PDF
  * Support equipment



# Domain
* Mounted models
  * Save is improved by 1
  * Mount can equip harnish, which improves save again by 1
  * Points of equipment is doubled
  * Movement of mount/horse is decreased by carried armor
* How to handle the save of a monster? Should save be part of the profile or should it be an armor?
* Add army validation rules
  * Check army points
  * Check number of magic items per single model
* Create/Import selectable items in database
  * Character
  * Trooper
  * War Machine
  * Monster
* Add Armor Roßharnisch to selectable items only when allowed
* None item should be displayed on top of selectabel items list
* In selectable items display non-magical items before magical items
* Remove unique items from selectable items
* Cache SelectableItems
* How are charaters on mounts/monsters handled
  * Add them as main models for example (General on Pegasus, General on Horse, Hero on Pegasus, Hero on Horse)
  * Add Harnisch as armor option like: Harnisch, leicht Rüstung + Harnisch, schwere Rüstung + Harnisch OR add additional Armor slot for Harnisch only for characters like General, Hero or Champion
* Add ArmyList enum to simplify SQL statements and ORM mapping
* Rename Standard to Banner!?
* Bug: Handle exception when temp_army.pdf is already in use
* Calculate and display save of single model
* Add 2nd example army based on `Hochelfen_Armee.pdf`
* Fix names: armybuilder.db and ArmyBuilderTest.db
* Move ArmyExample1 from ArmyBuilder project to ArmyBuilder.Test project
* Write down purpose of class. Write down access rules of class. (View, ViewModel, etc.) Which class is responsible for business logic. Which class is allowed to access repository.
* Add to ArmyExample1
  * Monster with Save
  * ArmyStandardBearer
  * StandardBearer
  * Musician
  * Wizard
  * Unit with horses including character on horse
  * Special character
* Army should contain `date of creation`, `date of last update` and `number of battles won and lost`
* MainModel should calculate points based on SingleModels
* SingleModel should calculate points based on Profile, Equipment and abilities


# GUI
* Add example data to Gui components so layout can be viewed in Designer
* Use only Menu or ToolBarTray in Views
* Add info menu
* Add preferences menu
* Replace Labels with TextBoxes

## StartView
* Create colored bar to the left containing New icon to create new army

## ArmyView
* Add filter to only display main models of army list where real tin models are owned
* Translate 'None' to German for RangedWeapon, Shield, Armor, Standard, Instrument and Misc items
* Support mouse wheel to scroll in ArmyTreeView
* Display total points of equipment
* Display items in different foreground color
* Display ArmyCategoryPoints
* Allow multi selection in list boxes, so musician and standard bearer can be dropped together on a unit
* Add option to collapse army on unit level
* When I doulbe click on a war machine in the army list and a unit with this war machine already exists the count of the war machine should increase.
* When I double click on a main model in the army list and a unit is selected in the army tree the main model is added to the selected unit
* When I drop a main model on an empty space in the army tree a new unit is created.
* Display image of main models
* Display total point to right of TreeView, use whole width for each TreeNode
* Display heading of Profile in DataTemplate of SingleModelNode
* Display description of single model
* Display number of real miniatures of main models
* Allies
  * Display drop down containing allied army lists
  * Every unit belonging to another army list counts a ally


# ArmyPrint
* Print description of magic items at the end of army
* Print army category points in a table
* Print allowed ranges of points for different army categories in percentages or calculated values based on army total points



# Database
* Two profiles for Elfenroß exist 12024 and 12036. The profile with id 12036 has only movement 8
* Remove duplicates main models from table, espacially monsters
* Save and load equipment or army in database
* Load all selectable items from database
* Display info while cloud database is sleeping and needs time to wake up
* remove `base_width` and `base_height` from table `main_model`
* remove `base_width` and `base_height` from table `profile`
* Create 2nd database user with ready only access
* Create separate schema for Zoo Manager (zoo) and Army Builder (army)

## Data conversion
* Rules of cleaning up slots
  * Slots of special characters containing items should have editable = false
  * Slots of special characters containing None item should be deleted
  * General characters need as many Misc (editable, magic) slots as the can carry magic items
    * Add number of magic items to single model
    * Import data (number of magic items) from client.accdb
  * Standard bearer and musician are missing equipment and mount

## Options of high elf army list
  * Hochelfen|War Machine|Tiranoc Streitwagen mit einem Elfen|47127|Elfenroß
    * Option: None, Roßharnisch (Armor)
    * Beware: Both Elfenrösser need Roßharnisch => 8 Points
  * Hochelfen|War Machine|Tiranoc Streitwagen mit einem Elfen|46726|Streitwagen
    * Option: None, Sichelräder (MeleeWeapon?)
  * Hochelfen|War Machine|Tiranoc Streitwagen mit einem Elfen|47064|Streitwagenlenker
    * Option: Handwaffe, Speer
    * Option: leichte Rüstung, schwere Rüstung (Armor)
    * Option: None, Schild (Shield)
    * Option: Bogen, Lanbogen (RangedWeapon)
  * Hochelfen|War Machine|Tiranoc Streitwagen mit zwei Elfen|47131|Elfenroß
    * Option: None, Roßharnisch (Armor)
    * Beware: Both Elfenrösser need Roßharnisch => 8 Points
  * Hochelfen|War Machine|Tiranoc Streitwagen mit zwei Elfen|46727|Streitwagen
    * Option: None, Sichelräder (MeleeWeapon?)
  * Hochelfen|War Machine|Tiranoc Streitwagen mit zwei Elfen|47069|Streitwagenlenker
    * Option: Handwaffe, Speer
    * Option: leichte Rüstung, schwere Rüstung (Armor)
    * Option: None, Schild (Shield)
    * Option: Bogen, Lanbogen (RangedWeapon)
    * Beware: Both Streitwagenlenker need Roßharnisch => 8 Points
* Hochelfen|Trooper|11898|Ellyrianische Grenzreiter|46808|Grenzreiter
  * Option: None, Shield (Shield)
  * Option: None, Bogen (RangedWeapon)
  * Option: Handwaffe, Speer (MeleeWeapon)
* Hochelfen|Trooper|12464|Ellyrianische Grenzreiter Standartenträger|47435|Grenzreiter Standartenträger
  * Option: None, Shield (Shield)
  * Option: None, Bogen (RangedWeapon)
  * Option: Handwaffe, Speer (MeleeWeapon)
* Hochelfen|Trooper|12583|Ellyrianische Grenzreiter Musiker|47554|Grenzreiter Musiker
  * Option: None, Shield (Shield)
  * Option: None, Bogen (RangedWeapon)
  * Option: Handwaffe, Speer (MeleeWeapon)
* Hochelfen|Trooper|11899|Silberhelme|46809|Silberhelme
  * Option: None, Schild (Shield)
  * Option: leichte Rüstung, schwere Rüstung (Armor)
* Hochelfen|Trooper|Silberhelme|46709|Elfenroß
  * Option: None, Roßharnisch
* Hochelfen|Trooper|12584|Silberhelme Musiker|47555|Silberhelme Musiker
  * Option: None, Schild (Shield)
  * Option: leichte Rüstung, schwere Rüstung (Armor)
* Hochelfen|Trooper|12465|Silberhelme Standartenträger|47436|Silberhelme Standartenträger
  * Option: None, Schild (Shield)
  * Option: leichte Rüstung, schwere Rüstung (Armor)
* Hochelfen|Trooper|Schwertmeister von Hoeth|46811|Schwertmeister
  * Option: None, Schild (Shield)
* Hochelfen|Trooper|12467|Schwertmeister von Hoeth Standartenträger|47438|Schwertmeister Standartenträger
  * Option: None, Schild (Shield)
* Hochelfen|Trooper|12586|Schwertmeister von Hoeth Musiker|47557|Schwertmeister Musiker
  * Option: None, Schild (Shield)

* Hochelfen|Trooper|11902|Phönixgarde|46812|Phönixgarde
  * Option: leichte Rüstung, schwere Rüstung
* Hochelfen|Trooper|12468|Phönixgarde Standartenträger|47439|Phönixgarde Standartenträger
  * Option: leichte Rüstung, schwere Rüstung
* Hochelfen|Trooper|12587|Phönixgarde Musiker|47558|Phönixgarde Musiker
  * Option: leichte Rüstung, schwere Rüstung
* Hochelfen|Trooper|11903|Weiße Löwen von Chrace|46813|Weißer Löwe
  * Option: None, Schild (Shield)
* Hochelfen|Trooper|12469|Weiße Löwen von Chrace Standartenträger|47440|Weißer Löwe Standartenträger
  * Option: None, Schild (Shield)
* Hochelfen|Trooper|12588|Weiße Löwen von Chrace Musiker|47559|Weißer Löwe Musiker
  * Option: None, Schild (Shield)

* Hochelfen|Trooper|11904|Speerträger|46814|Speerträger
  * Option: leichte Rüstung, schwere Rüstung
* Hochelfen|Trooper|12470|Speerträger Standartenträger|47441|Speerträger Standartenträger
  * Option: leichte Rüstung, schwere Rüstung
* Hochelfen|Trooper|12589|Speerträger Musiker|47560|Speerträger Musiker
  * Option: leichte Rüstung, schwere Rüstung

* Hochelfen|Trooper|11905|Seegarde von Lothern|46815|Seegardist
  * Option: leicht Rüstung, schwere Rüstung (Armor)
  * Option: Bogen, Langbogen (RangedWeapon)
* Hochelfen|Trooper|12471|Seegarde von Lothern Standartenträger|47442|Seegardist Standartenträger
  * Option: leicht Rüstung, schwere Rüstung (Armor)
  * Option: Bogen, Langbogen (RangedWeapon)
* Hochelfen|Trooper|12590|Seegarde von Lothern Musiker|47561|Seegardist Musiker
  * Option: leicht Rüstung, schwere Rüstung (Armor)
  * Option: Bogen, Langbogen (RangedWeapon)

* Hochelfen|Trooper|11906|Bogenschützen|46816|Bogenschütze
  * Option: None, leichte Rüstung (Armor)
  * Option: Bogen, Langbogen (RangedWeapon)
* Hochelfen|Trooper|12472|Bogenschützen Standartenträger|47443|Bogenschütze Standartenträger
  * Option: None, leichte Rüstung (Armor)
  * Option: Bogen, Langbogen (RangedWeapon)
* Hochelfen|Trooper|12591|Bogenschützen Musiker|47562|Bogenschütze Musiker
  * Option: None, leichte Rüstung (Armor)
  * Option: Bogen, Langbogen (RangedWeapon)

* Hochelfen|Trooper|11907|Schattenkrieger|46817|Schattenkrieger
  * Option: None, leichte Rüstung (Armor)
  * Option: Bogen, Langbogen (RangedWeapon)
* Hochelfen|Trooper|12473|Schattenkrieger Standartenträger|47444|Schattenkrieger Standartenträger
  * Option: None, leichte Rüstung (Armor)
  * Option: Bogen, Langbogen (RangedWeapon)
* Hochelfen|Trooper|12592|Schattenkrieger Musiker|47563|Schattenkrieger Musiker
  * Option: None, leichte Rüstung (Armor)
  * Option: Bogen, Langbogen (RangedWeapon)


# Rulesystem
* Create own magic system
  * Spells are like magic items, they provide extra power for additional point costs
  * for each level a spell caster can buy a spell
  * "Schädelplatzer-Test"!?
* Rework magic items
* Connect points to profile
  * exponential growth of point cost?
  * base profile and elite profile
* What is good and needs no rework
  * Movement
  * Shooting, including special war machines rules
  * Hand-to-Hand
* Make project together with Markus
* Check other rules systems, including modern rules of Warhammer Fantasy and 40K

