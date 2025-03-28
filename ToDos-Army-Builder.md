# Requirements
## Business
* ✅ Display MainModel Points in ArmyList listboxes
* ✅ Add description of Bugmans Runenaxt and Bugmans Bierkrug
* ✅ Display in different color when old and new points are different (MainModelControl)
* Add champions of regiments as main models, like Champion der Schwertmeister von Hoeth
* Allow more than one image per main model (ImageGallery)
  * this would allow to add standard bearer, musician and specific champions to trooper
  * also characters with different equipment could be shown
  * storing number of real models per image allows to implement an management for management real tin models!!!


## Technical



# To-Dos
## Image gallery
* Fill figure table with data from Zinnfigurenliste.accdb
* File main_model_figure for high elfs
* Update `ArmyViewModel.loadImage` line 116
  * `string filePath = System.IO.Path.Combine(AppDomain.CurrentDomain.BaseDirectory, "images", relativePath);`
* Update ORM mapping in ArmyListRepositorySql
* Delete the old solution
  * Delete MainModel.ImagePath, MainModel.NumberOfFigures
  * Delete ORM in Repositories
  * Delete from database 



## Champions
### Elfen
* Bogenschützen
* Drachenprinzen von Caledor
* Ellyrianische Grenzreiter
* Jungferngarde der Immerkönigin
* Phönixgarde
* Schattenkrieger
* Schwertmeister von Hoeth
* Seegarde von Lothern
* Silberhelme
* Speerträger
* Weiße Löwen von Chrace
* Zwillingsklinge

### Zwerge
* Armbrustschützen
* Bergwerker
* Bugman
* Eisenbrecher
* Hammerträger
* Langbärte
* Musketenschützen
* Slayerpiraten
* Speerträger
* Trollslayer
* Zwergenkrieger


# Ideas
* Display equipment in MainModelControl
* What about army main models, does they need figures?
* Rename directory and image name from human to empire


# Know-How


