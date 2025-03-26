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
  * Create Figure class with properties: Id, Count, ImagePath
  * MainModel.Figures = List<Figure>
  * Table figures with columns id, main_model_id, count, image_path


## Technical



# To-Dos
## Image gallery
* Create Figure class with properties: Id, Count, ImagePath
* MainModel.Figures = List<Figure>
* Display image of MainModel.Figures[0]
* Allow to circle through the list of figures
  * Add next and previous button
* Create table figure (see Zinnfigurenliste.accdb)
* Fill figure table with data from Zinnfigurenliste.accdb
* Create table main_model_figure with columns id, main_model_id, figure_id
* File main_model_figure for high elfs
* Update ORM mapping in ArmyListRepositorySql
* What about main models belonging to an army, does it need image data?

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



# Know-How


