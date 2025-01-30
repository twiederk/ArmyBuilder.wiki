# Requirements
## Business
* ✅ Don't display equipment in ArmyTreeNode, when single model has no equipment
* ✅ Print equipment of single model


## Technical
* Check slots of single models in high elf army list



# To-Dos
* Rules of cleaning up slots
  * Slots of special characters containing items should have editable = false
  * Slots of special characters containing None item should be deleted
  * General characters need as many Misc (editable, magic) slots as the can carry magic items
    * Add number of magic items to single model
  * Import data (number of magic items) from client.accdb
  * Standard bearer and musician are missing equipment and mount

## army list
### Trooper
* Hochelfen|Trooper|11898|Ellyrianische Grenzreiter|46808|Grenzreiter
  * Option: None, Shield (Shield)
  * Option: None, Bogen (RangedWeapon)
  * Option: Handwaffe, Speer (MeleeWeapon)
* Hochelfen|Trooper|12464|Ellyrianische Grenzreiter Standartenträger|47435|Grenzreiter Standartenträger
  * Add horse
  * Add equipment
  * Option: None, Shield (Shield)
  * Option: None, Bogen (RangedWeapon)
  * Option: Handwaffe, Speer (MeleeWeapon)
* Hochelfen|Trooper|12583|Ellyrianische Grenzreiter Musiker|47554|Grenzreiter Musiker
  * Missing horse and leicht Rüstung
  * Option: None, Shield (Shield)
  * Option: None, Bogen (RangedWeapon)
  * Option: Handwaffe, Speer (MeleeWeapon)

* Hochelfen|Trooper|11899|Silberhelme|46809|Silberhelme
  * Option: None, Schild (Shield)
  * Option: leichte Rüstung, schwere Rüstung (Armor)
* Hochelfen|Trooper|Silberhelme|46709|Elfenroß
  * Option: None, Roßharnisch
* Hochelfen|Trooper|12584|Silberhelme Musiker|47555|Silberhelme Musiker
  * Add horse
  * Add equipment Lanze and leichte Rüstung 
  * Option: None, Schild (Shield)
  * Option: leichte Rüstung, schwere Rüstung (Armor)
* Hochelfen|Trooper|12465|Silberhelme Standartenträger|47436|Silberhelme Standartenträger
  * Add horse
  * Add equipment Lanze and leichte Rüstung 
  * Option: None, Schild (Shield)
  * Option: leichte Rüstung, schwere Rüstung (Armor)

* Hochelfen|Trooper|11900|Drachenprinzen von Caledor|46710|Elfenroß
  * Add schwere Rüstung
* Hochelfen|Trooper|12585|Drachenprinzen von Caledor Musiker|47556|Drachenprinz Musiker
  * Add equipment
  * Add horse
* Hochelfen|Trooper|12466|Drachenprinzen von Caledor Standartenträger|47437|Drachenprinz Standartenträger
  * Add equipment
  * Add horse

* Hochelfen|Trooper|Schwertmeister von Hoeth|46811|Schwertmeister
  * Option: None, Schild (Shield)
* Hochelfen|Trooper|12467|Schwertmeister von Hoeth Standartenträger|47438|Schwertmeister Standartenträger
  * Add equipment
  * Option: None, Schild (Shield)
* Hochelfen|Trooper|12586|Schwertmeister von Hoeth Musiker|47557|Schwertmeister Musiker
  * Add equipment
  * Option: None, Schild (Shield)

* Hochelfen|Trooper|11902|Phönixgarde|46812|Phönixgarde
  * Option: leichte Rüstung, schwere Rüstung
* Hochelfen|Trooper|12468|Phönixgarde Standartenträger|47439|Phönixgarde Standartenträger
  * Add equipment
  * Option: leichte Rüstung, schwere Rüstung
* Hochelfen|Trooper|12587|Phönixgarde Musiker|47558|Phönixgarde Musiker
  * Add equipment
  * Option: leichte Rüstung, schwere Rüstung

* Hochelfen|Trooper|11903|Weiße Löwen von Chrace|46813|Weißer Löwe
  * Option: None, Schild (Shield)
* Hochelfen|Trooper|12469|Weiße Löwen von Chrace Standartenträger|47440|Weißer Löwe Standartenträger
  * Add equipment
  * Option: None, Schild (Shield)
* Hochelfen|Trooper|12588|Weiße Löwen von Chrace Musiker|47559|Weißer Löwe Musiker
  * Add equipment
  * Option: None, Schild (Shield)

* Hochelfen|Trooper|11904|Speerträger|46814|Speerträger
  * Option: leichte Rüstung, schwere Rüstung
* Hochelfen|Trooper|12470|Speerträger Standartenträger|47441|Speerträger Standartenträger
  * Add equipment
  * Option: leichte Rüstung, schwere Rüstung
* Hochelfen|Trooper|12589|Speerträger Musiker|47560|Speerträger Musiker
  * Add equipment
  * Option: leichte Rüstung, schwere Rüstung

* Hochelfen|Trooper|11905|Seegarde von Lothern|46815|Seegardist
  * Option: leicht Rüstung, schwere Rüstung (Armor)
  * Option: Bogen, Langbogen (RangedWeapon)
* Hochelfen|Trooper|12471|Seegarde von Lothern Standartenträger|47442|Seegardist Standartenträger
  * Add equipment
  * Option: leicht Rüstung, schwere Rüstung (Armor)
  * Option: Bogen, Langbogen (RangedWeapon)
* Hochelfen|Trooper|12590|Seegarde von Lothern Musiker|47561|Seegardist Musiker
  * Add equipment
  * Option: leicht Rüstung, schwere Rüstung (Armor)
  * Option: Bogen, Langbogen (RangedWeapon)

* Hochelfen|Trooper|11906|Bogenschützen|46816|Bogenschütze
  * Option: None, leichte Rüstung (Armor)
  * Option: Bogen, Langbogen (RangedWeapon)
* Hochelfen|Trooper|12472|Bogenschützen Standartenträger|47443|Bogenschütze Standartenträger
  * Add equipment
  * Option: None, leichte Rüstung (Armor)
  * Option: Bogen, Langbogen (RangedWeapon)
* Hochelfen|Trooper|12591|Bogenschützen Musiker|47562|Bogenschütze Musiker
  * Add equipment
  * Option: None, leichte Rüstung (Armor)
  * Option: Bogen, Langbogen (RangedWeapon)

* Hochelfen|Trooper|11907|Schattenkrieger|46817|Schattenkrieger
  * Option: None, leichte Rüstung (Armor)
  * Option: Bogen, Langbogen (RangedWeapon)
* Hochelfen|Trooper|12473|Schattenkrieger Standartenträger|47444|Schattenkrieger Standartenträger
  * Add equipment
  * Option: None, leichte Rüstung (Armor)
  * Option: Bogen, Langbogen (RangedWeapon)
* Hochelfen|Trooper|12592|Schattenkrieger Musiker|47563|Schattenkrieger Musiker
  * Add equipment
  * Option: None, leichte Rüstung (Armor)
  * Option: Bogen, Langbogen (RangedWeapon)

* Hochelfen|Trooper|12518|Jungferngarde der Immerkönigin Standartenträger|47489|Jungferngarde Standartenträger
  * Add equipment
  * Add Banner von Avelorn, magical, not editable
* Hochelfen|Trooper|12637|Jungferngarde der Immerkönigin Musiker|47375|Jungferngarde Musiker
  * Add equipment
  * Add Horn von Isha, magical, not editable

* Hochelfen|Trooper|11997|Zwillingskämpfer|46963|Zwillingskämpfer
  * Add Zweite Handwaffe
  * Add leichte Rüstung
* Hochelfen|Trooper|12533|Zwillingskämpfer Standartenträger|47504|Zwillingskämpfer Standartenträger
  * Add Zweite Handwaffe
  * Add leichte Rüstung
* Hochelfen|Trooper|12652|Zwillingskämpfer Musiker|47390|Zwillingskämpfer Musiker
  * Add Zweite Handwaffe
  * Add leichte Rüstung



# Ideas
* Mounted models
  * Save is improved by 1
  * Mount can equip harnish, which improves save again by 1
  * Points of equipment is doubled
  * Movement of mount/horse is decreased by carried armor
* How to handle the save of a monster? Should save be part of the profile or should it be an armor?
* Remove duplicates main models from table, espacially monsters
* Add high elf General/Held auf Pegasus as main model
* Add high elf General/Held/Champion auf Elfenroß as main model
* Add options to high elf army list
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
* Two profiles for Elfenroß exist 12024 and 12036. The profile with id 12036 has only movement 8


# Know-How


