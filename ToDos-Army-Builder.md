# Requirements
## Business
* ✅ Don't display equipment in ArmyTreeNode, when single model has no equipment
* ✅ Print equipment of single model


## Technical
* Check slots of single models in high elf army list



# To-Dos
* Delete unsused SingleModelPrintCompontent
* Rules of cleaning up slots
  * Slots of special characters containing items should have editable = false
  * Slots of special characters containing None item should be deleted
  * General characters need as many Misc (editable, magic) slots as the can carry magic items
    * Add number of magic items to single model
  * Import data (number of magic items) from client.accdb

## army list
### Trooper
* Hochelfen|Trooper|Ellyrianische Grenzreiter|46708|Elfenroß
* Hochelfen|Trooper|Ellyrianische Grenzreiter|46808|Grenzreiter
  * Option: None, Shield (Shield)
  * Option: None, Bogen (RangedWeapon)
  * Option: Handwaffe, Speer (MeleeWeapon)
* Hochelfen|Trooper|Ellyrianische Grenzreiter Standartenträger|47435|Grenzreiter Standartenträger
  * Missing horse and leicht Rüstung
  * Option: None, Shield (Shield)
  * Option: None, Bogen (RangedWeapon)
  * Option: Handwaffe, Speer (MeleeWeapon)
* Hochelfen|Trooper|Ellyrianische Grenzreiter Musiker|47554|Grenzreiter Musiker
  * Missing horse and leicht Rüstung
  * Option: None, Shield (Shield)
  * Option: None, Bogen (RangedWeapon)
  * Option: Handwaffe, Speer (MeleeWeapon)
* Hochelfen|Trooper|Silberhelme|46809|Silberhelme
* Hochelfen|Trooper|Silberhelme|46709|Elfenroß
* Hochelfen|Trooper|Drachenprinzen von Caledor|46810|Drachenprinz
* Hochelfen|Trooper|Drachenprinzen von Caledor|46710|Elfenroß
* Hochelfen|Trooper|Schwertmeister von Hoeth|46811|Schwertmeister
* Hochelfen|Trooper|Phönixgarde|46812|Phönixgarde
* Hochelfen|Trooper|Weiße Löwen von Chrace|46813|Weißer Löwe
* Hochelfen|Trooper|Speerträger|46814|Speerträger
* Hochelfen|Trooper|Seegarde von Lothern|46815|Seegardist
* Hochelfen|Trooper|Bogenschützen|46816|Bogenschütze
* Hochelfen|Trooper|Schattenkrieger|46817|Schattenkrieger
* Hochelfen|Trooper|Jungferngarde der Immerkönigin|46946|Jungferngarde
* Hochelfen|Trooper|Zwillingskämpfer|46963|Zwillingskämpfer
* Hochelfen|Trooper|Silberhelme Standartenträger|47436|Silberhelme Standartenträger
* Hochelfen|Trooper|Drachenprinzen von Caledor Standartenträger|47437|Drachenprinz Standartenträger
* Hochelfen|Trooper|Schwertmeister von Hoeth Standartenträger|47438|Schwertmeister Standartenträger
* Hochelfen|Trooper|Phönixgarde Standartenträger|47439|Phönixgarde Standartenträger
* Hochelfen|Trooper|Weiße Löwen von Chrace Standartenträger|47440|Weißer Löwe Standartenträger
* Hochelfen|Trooper|Speerträger Standartenträger|47441|Speerträger Standartenträger
* Hochelfen|Trooper|Seegarde von Lothern Standartenträger|47442|Seegardist Standartenträger
* Hochelfen|Trooper|Bogenschützen Standartenträger|47443|Bogenschütze Standartenträger
* Hochelfen|Trooper|Schattenkrieger Standartenträger|47444|Schattenkrieger Standartenträger
* Hochelfen|Trooper|Jungferngarde der Immerkönigin Standartenträger|47489|Jungferngarde Standartenträger
* Hochelfen|Trooper|Zwillingskämpfer Standartenträger|47504|Zwillingskämpfer Standartenträger
* Hochelfen|Trooper|Silberhelme Musiker|47555|Silberhelme Musiker
* Hochelfen|Trooper|Drachenprinzen von Caledor Musiker|47556|Drachenprinz Musiker
* Hochelfen|Trooper|Schwertmeister von Hoeth Musiker|47557|Schwertmeister Musiker
* Hochelfen|Trooper|Phönixgarde Musiker|47558|Phönixgarde Musiker
* Hochelfen|Trooper|Weiße Löwen von Chrace Musiker|47559|Weißer Löwe Musiker
* Hochelfen|Trooper|Speerträger Musiker|47560|Speerträger Musiker
* Hochelfen|Trooper|Seegarde von Lothern Musiker|47561|Seegardist Musiker
* Hochelfen|Trooper|Bogenschützen Musiker|47562|Bogenschütze Musiker
* Hochelfen|Trooper|Schattenkrieger Musiker|47563|Schattenkrieger Musiker
* Hochelfen|Trooper|Jungferngarde der Immerkönigin Musiker|47375|Jungferngarde Musiker
* Hochelfen|Trooper|Zwillingskämpfer Musiker|47390|Zwillingskämpfer Musiker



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



# Know-How


