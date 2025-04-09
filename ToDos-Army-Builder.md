# Requirements
## Business
* ✅ Change color of select node in ArmyTreeView, that the text stays readable
* ✅ ArmyView: Replace menu items with toolbar and buttons in ArmyView
* ✅ Allow to edit name of army main model
* ✅ Display Profile in SelectMountWindow
* ✅ Add description of Stärkungstrank
* Check all unique items if they are really unique
* Check dark elf example army
  * Check profiles of dark elf example army
  * Rename main models of dark elf example army
  * Add missing Stärkungstrank



## Technical



# To-Dos
* Check excel list of unique items
* Create sql to select main model and single model who carries the item by name
```
SELECT mm.id, mm.name, sm.id, sm.name, s.id AS slot_id, i.id AS item_id, i.name AS item_name FROM item i INNER JOIN slot s ON s.item_id = i.id INNER JOIN single_model sm ON sm.id = s.single_model_id INNER JOIN main_model mm ON mm.id = sm.main_model_id WHERE i.id = 6026;`

SELECT i.item_type, al.name AS army_list_name, mm.id, mm.name, sm.id, sm.name, s.id AS slot_id, i.id AS item_id, i.name AS item_name FROM item i INNER JOIN slot s ON s.item_id = i.id INNER JOIN single_model sm ON sm.id = s.single_model_id INNER JOIN main_model mm ON mm.id = sm.main_model_id INNER JOIN army_list al ON al.id = mm.army_list_id WHERE i.id IN (SELECT id FROM item WHERE uniquely = 1) ORDER BY i.item_type, army_list_name;

SELECT * FROM item WHERE uniquely = 1 ORDER BY item_type, name;
```
* Check dark elf example army
  * Verzauberter Schild is missing RW Bonus (+2)
  * How do the General and the Echsenritter get their RW?
  * Check profiles of dark elf example army
  * Rename main models of dark elf example army
  * Add missing Stärkungstrank


# Ideas
* Use FontAwesome to diplay icons in toolbar buttons
* Display modular windows in center of screen



# Know-How
