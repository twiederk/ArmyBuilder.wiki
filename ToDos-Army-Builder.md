# Requirements
## Business
* ✅ Character models should not offer buttons to increase count of main model
* ✅ None item should be displayed on top of selectabel items list
* ✅ In selectable items display non-magical items before magical items
* Print Standard Bearer and Musician without profile
* Add Armor Roßharnisch to selectable items only when allowed (Filter armor by MovementType)



## Technical
* Support update of application without overwriting database (database versioning)



# To-Dos
* Crash when adding main model to army using double click
* Check if journal table exists in created database
* Test
  * Add own army
  * Create new script (0004_add_data.sql)
  * Check new script is executed and appears in journal table
  * Check if own army still exits after update
* Configure ClickOnce
  * remove armybuilder.db
  * add scripts to assembly or filesystem



# Ideas
* Replace main model of Musician and Standard Bearer
  * Normal Trooper gets slot for instrument and standard
  * Normal main model gets property (bool) musician and standard bearer. They can be used as checkboxes to add musician and standard bearer
* Checkout https://www.sqliteexpert.com/

# Know-How


