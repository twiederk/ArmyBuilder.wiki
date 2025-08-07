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
* Compare Orcs & Goblins example army with army in Army Builder
  * Profile errors
    * ✅ Moral value of Wildork must be 7 instead of 6
    * Profile Orks Ork Basis KG der Besatzung ist falsch: 4 statt 3
      * ✅ Set profile 11851 to KG 3
      * Create new Orks Ork Elite Profile with KG 4 and points 6,5
      * Assign Orks Ork Elite Profile to Ork Schweinereiter
      * Check: New Points of Ork Schweinereiter doesn't mach old points. Old: 27, New 25
  * Item description
    * Skarsniks Prodder: Reichweite: 24“, Stärke: 4, Rettwungswurf: keiner
    * Bogen: RW: 24“ Stärke: 3
    * Kurzbogen: RW: 24“ Stärke: 3
    * Langbogen: RW: 30“ Stärke: 3
    * Armbrust: RW: 30 Stärke: 4
    * Description: Speer, Schild, Magische Kriegsbemalung, Sichelräder
  * MainModel description
    * Schädelquetscha: Reichweite: 48 Zoll, Stärke: 7, Schaden: W3; Save: keiner
    * Menschenfetza: Reichweite: 60 Zoll, Stärke: 10, Schaden: W6; Save: keiner
    * Kamikaze Katapult: Direkter Treffer: Reichweite: gesamtes Spielfeld, Stärke: 10, Schaden: W6; Save: keiner // Indirekter Treffer: Reichweite: gesamtes Spielfeld, Stärke: 5, Schaden: 1; Save: -2
    * Description: Flusstrolle, Steintrolle, normale Trolle?
  * Points check
    * Check points of Wildork Schweinereiter Boss
    * Check points of Wildork Schweinereiter mit Speer
    * Check points of Wildork Schweinereiter mit Keule
  * Schwarzorks Generalseinheit: Musiker fehlt
  



# Ideas
* Display proper costs for equipment for single models with cost <= 5




# Know-How
* https://whfb.lexicanum.com/wiki/Army_Books_4th_Edition#google_vignette
