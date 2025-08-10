# Requirements
## Business
* Add empire army list
  * Assign profile points
    * Delete duplicates
  * Equipment
    * Characters
    * Troopers
    * War machines
    * Monsters
  * Images
    * Copy all images to project.
    * In Visual Studio set property `Copy to Ouput Directory` of all images to `Copy if newer`
    * Add all images to publish settings
  * Unique items
* Add Hexenkönigin as main model to dark elf army list



## Technical
* ✅ Rename directory and image name from human to empire
* ✅ Create method SingleModel.Clone()
* ✅ Create method Equipment.Clone()
* Compare Orcs & Goblins example army with army in Army Builder



# To-Dos
* Turn pages of dwarves army list properly
* Compare Orcs & Goblins example army with army in Army Builder
  * Points check
    * Magische Kriegsbemalung: are they different for trooper and characters
    * Add magische Kriegsbemalung as Description to Wildork and Wildorkschweinereiter
    * Modify Points and save in profile of Wildorks
    * Check Magische Kriegsbemalung as magic item
      * 5 points
      * Who is using it? Who can use it?
    * Check points of Wildork Schweinereiter Boss
    * Check points of Wildork Schweinereiter mit Speer
    * Check points of Wildork Schweinereiter mit Keule
  * Schwarzorks Generalseinheit: Musiker fehlt
* Bug: ArmyMainModelViewModel.equipment displays wrong comma
  * Goblin Wolfsreiter: ","
  * Goblin Wolfsstreitwagen: ", Leichte Rüstung, "
  



# Ideas
* Display proper costs for equipment for single models with cost <= 5
* Create separate private repository for ArmyBuilder resources
* Display descriptor of normal items in print out




# Know-How
* https://whfb.lexicanum.com/wiki/Army_Books_4th_Edition#google_vignette
