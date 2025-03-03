# Data conversion
## Equipment Slots
### High Elves
* Points of Eltharion and Ellyrianische Grenzreiter doesn't match old and new points
* Points of Schwertmeister, Weiße Löwen and Schattenkrieger are fixed by using special equipment (Zweihänder von Hoeth (3), Löwenumhang (1), Schattenumhang (1))
* Trianoc Streitwagen doesn't support Roßharnisch as equipment option

### Common
* Rules of cleaning up slots
  * Slots of special characters containing items should have editable = false
  * Slots of special characters containing None item should be deleted
  * General characters need as many Misc (editable, magic) slots as the can carry magic items
    * Add number of magic items to single model
    * Import data (number of magic items) from client.accdb
  * Standard bearer and musician are missing equipment and mount

## Slot Selection
* Slots must be editable
* Item class of Slot must fit
* If an option is completly new a new slot must be created
* If an option adds an item to an already existing item, the Slot is used
  * The existing item must also be added to slot selection



# SQL statements
```
-- select slots of single model/equipment
SELECT s.id AS slot_id, i.id AS item_id, i.name FROM slot s LEFT JOIN item i ON s.item_id = i.id WHERE s.single_model_id = 47563;

-- select slot_selection of slot 
SELECT * FROM slot_selection WHERE slot_id = 4880;

-- id|single_model_id|item_id|editable|magic|item_class_id
INSERT INTO slot VALUES(4884,46726,60,1,0,4);

-- id|slot_id|item_id
INSERT INTO slot_selection VALUES(105, 4884, 60);
```


