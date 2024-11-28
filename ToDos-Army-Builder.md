# Requirements
## Business
* Create application with
  * [DONE] title "Warhammer Armeelisten (v0.1.0.0)"
  * [DONE] menu bar containing "Datei" menu with menu item "Neu..."
  * by selecting "Neu..." display list of army lists



## Technical
* [DONE] Setup solution with two projects
  * [DONE] ArmyBuilder
    * [DONE] Add dependency injection and verify with test class
  * [DONE] ArmyBuilder.Test
    * [DONE] Add FluentAssertions
* Publish with ClickOnce to /download/armybuilder
* Let Markus test the publish process



# To-Dos
* Rename table army to armylist
* Move class ArmyList from Test project to Prod
* Create packages/folders to structure code files (GUI and Domain)
* Display available army lists in list box of NewArmyView
* Display the name of the selected army list in ArmyView

* Create separate report for publishing releases to GitHub pages


# Idea
* Add icon for Army Builder
* Replace menu bar with modern user interface like in MS Word
  * Get code from GitHub CoPilot
  * Create colored bar to the left containing New icon to create new army
  * List existing armies in center of screen with information about
    * Army list
    * Points
    * Author
    * Date of creation
    * Date of last update
    * Number of battles won and lost
* Create separate schema for Zoo Manager (zoo) and Army Builder (army)



# Know-How



