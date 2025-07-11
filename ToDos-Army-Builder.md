# Requirements
## Business
* ✅ Heading of profile must be in German
* ✅ Rotate in image carussell
* ✅ Add description of `Gotreks Axt` and `Felix Schwert`
* Check and fix profile points, equipment, figures and unique items of Orcs & Goblins army lists




## Technical



# To-Dos
* Remove duplicate profiles
```
SELECT profile_name, count(*) as num FROM army_list_profile WHERE army_list_id = 9 GROUP BY profile_name having num > 1 ORDER BY num DESC;
```

* Add main model Streitwagen to Grom
* Add profile points to Riesenwolf of Grom
* Add main model Wildschwein to Morglum


# Ideas



# Know-How
