# Requirements
## Business
* Display profile.points next to single model name in profile table
* Display total points of equipment



## Technical
* Add property SingleModel.Count. This allows main models with more than one single model of the same type, like a crew of a war machine.
  * Trianoc Streitwagen is missing 2nd Elfenroß
  * Repetier Speerschleuder is missing 2nd crew member
* Add naming convention for profile names
* Recreate example armies and update 0003_army.sql



# To-Dos
* Add property SingleModel.count
* Add unit tests for organ cannon and chariot
* Update MainModel.Clone() to copy count property
* Add column count to table single_model and army_single_model
  * Update 0001_schema.sql
  * Update 0002_data.sql
  * Update 0003_army.sql
* Update SQL statements in ArmyList- and ArmyRepository
  * to read column
  * to update column
* Update count in single_model for war machines of high elf army list
* Update profile points of war machines of high elf army list
* Check old and new points in GUI (ArmyView)
* Update count in army_single_model for war machines of army_single_model 




# Ideas
* Display message when selecting an army list with missing profile points and equipment



# Know-How



