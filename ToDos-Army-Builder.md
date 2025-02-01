# Requirements
## Business
* Calculate and display save of single model
* Remove unique items from selectable items
* Translate None items to German
* Mounted models
  * Save is improved by 1
  * Mount can equip harnish, which improves save again by 1
  * Points of equipment is doubled
  * Movement of mount/horse is decreased by carried armor

## Technical



# To-Dos
* Add column save to profile. Default value is 7.
* Add method save() => int to single model.
  * Read save form profile
  * Get all armor forum equipment
  * Sum up saves of armor
  * Subtract sum from profile save value
* Add save property to SingleModelNode
  * The save property calls method which converts SingleModel.save() to string
    * 7 or more: "-"
    * 6: "6"
    * <6: $"{value}+"
* Does the column mount exist? Can it be used to calculate save of rider?
* How to handle character models with mount?
* Check save of monsters and set profile.save accordingly

# Ideas



# Know-How


