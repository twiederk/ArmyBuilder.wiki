# Requirements
## Business
* ✅ Bug: Images of Orcs & Goblins are missing
* ✅ Only half price for equipment of single models with base cost <= 5
* ✅ Bug: In MainModelControl the space is missing `Gotreks Axt (125)Felix Schwert (50)`
* Wildschwein give +2 to save
* Kampfechsen give +2 to save
* Add example armies of Orcs & Goblins army list





## Technical
* ✅ Check equipment of trooper models of army list in ArmyBuilder
  * ✅ Netzgitz: Old: 3.5, New: 4.5 => Halve price rule
  * ✅ Squigjäger: Old: 68, New: 71 => Halve price rule
  * ✅ Ork Schweinereiter: Old: 27, New 25 => 25




# To-Dos
* ✅ Create tests to calculate save based on new property SingleMode.Save
* ✅ Implement business logic
* Update database
  * update schemas.sql
  * update data.sql
  * update army.sql
  * update mount_save depending on Movement.Type in single_model and army_single_model table
* Update ORM (load and save)
* Check saves of Drachenprinzen in example army
* Replace SingleModel.MovementType == Movement.OnMount with SingleModel.isMounted()
* Delete MovementType
* Replace logic in SingleModel.isMounted() with SingleModel.MountSave > 0
* Delete single_model.movement_type from database
* Check if solution works for character models places on a mount (Horse, Boar, Kampfechse)
* Clean up all mount columns in single_model and army_single_model table: movement_type_id, mount, mountable


# Ideas



# Know-How
