# Requirements
## Business
* ✅ Bug: Images of Orcs & Goblins are missing
* ✅ Only half price for equipment of single models with base cost <= 5
* ✅ Bug: In MainModelControl the space is missing `Gotreks Axt (125)Felix Schwert (50)`
* ✅ Wildschwein give +2 to save
* ✅ Kampfechsen give +2 to save





## Technical
* ✅ Check equipment of trooper models of army list in ArmyBuilder
  * ✅ Netzgitz: Old: 3.5, New: 4.5 => Halve price rule
  * ✅ Squigjäger: Old: 68, New: 71 => Halve price rule
  * ✅ Ork Schweinereiter: Old: 27, New 25 => 25




# To-Dos
* Check for use of MovementType.OnMount and MovementType.OnFoot
* Delete MovementType
  * Replace logic in SingleModel.isMounted() with SingleModel.MountSave > 0
  * remove movement_type from ORM
  * Delete table movement_type from database
  * Delete single_model.movement_type from database
  * Remove SingleModel.MovementType
  * Remove enum MovementType



# Ideas
* Bug: Save is wrong when putting a character model on a mount
* Add example armies of Orcs & Goblins army list
* Clean up all mount columns in single_model and army_single_model table: movement_type_id, mount, mountable



# Know-How
