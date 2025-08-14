# Requirements
## Business
* ✅ Bug: ArmyMainModelViewModel.equipment displays wrong comma
* ✅ Bug: Units are missing musician in print out
* ✅ Compare Orcs & Goblins example army with army in Army Builder
* ✅ Add Hexenkönigin as main model to dark elf army list
* Add empire army list




## Technical
* ✅ Rename directory and image name from human to empire
* ✅ Create method SingleModel.Clone()
* ✅ Create method Equipment.Clone()



# To-Dos
* [Assign profile points](https://github.com/twiederk/ArmyBuilder/wiki/Database-Content#assign-profile-points)
  * Imperator Karl Franz profile.points = 107
  * Magnus der Fromme profile.points = 206
  * Ludwig Schwarzhelm profile.points = 67
  * Grosstheogonist Volkmar profile.points = 47
  * Boris Wüterich profile.points = 79
  * Alderand Ludenhor profile.points = 79
  * Valmir von Raukov profile.points = 79
  * Marius Leitdorf profile.points = 79
  * Fix name of Feldmarschall Kurt Helbrog
  * Check strength in Empire Elite profiles!!!
  * Check profiles of Kurfürsten
  * Delete duplicates
* [Equipment](https://github.com/twiederk/ArmyBuilder/wiki/Database-Content#equipment)
  * Characters
    * General
      * New misc slot: None
      * New misc slot: None
    * Armeestandarte
      * New misc slot: None
    * Held
      * New misc slot: None
    * Oberzauberer
      * New misc slot: None
    * Großzauberer
      * New misc slot: None
      * New misc slot: None
    * Meisterzauberer
      * New misc slot: None
      * New misc slot: None
      * New misc slot: None
    * Imperator Karl Franz
      * New misc slot: None
      * New misc slot: None
      * New shield slot: None
      * New ranged_weapon slot: None
      * Existing armor slot: editable + Schwere Rüstung
    * Ludwig Schwarzhelm
      * Existing armor slot: Schwere Rüstung, Roßharnisch
    * Grosstheogonist Volkmar
      * New armor slot: Roßharnisch
    * Heiliger Patriarch der Magieorden
      * Remove armor Slot
      * New misc slot: None
      * New misc slot: None
    * Feldmarschall Kurt Helborg
      * Existing armor slot: editable, Schwere Rüstung, Roßharnisch
      * New shield slot: None
      * New ranged_weapon slot: None
      * New misc slot: None
      * New misc slot: None
    * Boris Wüterich
      * Existing armor slot: Schwere Rüstung, Roßharnisch
    * Aldebrand Ludenhof
      * Existing armor slot: Schwere Rüstung, Roßharnisch
    * Valadimir Raukov
      * Existing armor slot: Schwere Rüstung, Roßharnisch
    * Marius Leitdorf
      * Existing armor slot: Schwere Rüstung, Roßharnisch
    * Tzarin Katarina 
      * Remove armor Slot
      * New misc slot: None
  * Troopers
    * Ritter des Weißen Wolfes
      * Existing armor slot: Schwere Rüstung, Roßharnisch
    * Pantherritter
      * Existing armor slot: Schwere Rüstung, Roßharnisch
    * Ritter der Reichsgard
      * Existing armor slot: Schwere Rüstung, Roßharnisch
    * Ritter des Sonnenordens
      * Existing armor slot: Schwere Rüstung, Roßharnisch
    * Schützenreiter
      * Existing armor slot: Leichte Rüstung, Roßharnisch
      * Rename Pellet Musket to Bündelmuskete oder Pfefferbüchse
    * Hellebardenträger
      * New armor slot: None, Leichte Rüstung
      * New shild slot: None, Shield
    * Speerträger
      * New armor slot: None, Leichte Rüstung
    * Bihandkämpfer
      * New armor slot: None, Leichte Rüstung
    * Schwertkämpfer
      * New armor slot: None, Leichte Rüstung
    * Musketenschüzten
      * New armor slot: None, Leichte Rüstung
    * Bogenschützen
      * New armor slot: None, Leichte Rüstung
      * New shield slot: None, Shield
    * Armbrustschützen
      * New armor slot: None, Leichte Rüstung
      * New shield slot: None, Shield
    * Zwerge
      * New melee weapon slot: None, Speer
      * New ranged weapon slot: None, Armbrust
      * New shield slot: None, Shield
    * Halblinge
      * New melee weapon slot: None, Speer
      * New shield slot: None, Shield
      * New ranged weapon slot: None, Bogen
      * New armor slot: None, Leichte Rüstung
    * Oger
      * new melee weapon slot: None, zweite Handwaffe, zweihändige Waffe, Hellebarde
      * New armor slot: None, Leichte Rüstung

  * War machines
    * Mörser: Add description: Reichweite: 12-48", S: 7, Schaden: W3, RW: -4
    * Grosskanone: Add description: Reichweite: 60", S: 10, Schaden: W6, RW: keiner
    * Salvenkanone: Add description: 0-12": Artilleriewürfel, S: 5; 12-24": Halber Artilleriewürfel, S: 4 
  * ✅ Monsters
* [Figures](https://github.com/twiederk/ArmyBuilder/wiki/Database-Content#figures)
  * Copy all images to project.
  * In Visual Studio set property `Copy to Ouput Directory` of all images to `Copy if newer`
  * Add all images to publish settings
* [Unique items](https://github.com/twiederk/ArmyBuilder/wiki/Database-Content#unique-items)
* New items
  * Bündelmuskete
  * Pfefferbüchse
  * Hochland-Langbüchse
  * Donnerbüchse
  * Todeskragen
  * Hakenhellebarde
  * Morgenstern


# Ideas
* Display proper costs for equipment for single models with cost <= 5
* Create separate private repository for ArmyBuilder resources
* Display descriptor of normal items in print out
* Add description to normal items: Sichelräder, Magische Kriegsbemalung




# Know-How
* https://whfb.lexicanum.com/wiki/Army_Books_4th_Edition#google_vignette
