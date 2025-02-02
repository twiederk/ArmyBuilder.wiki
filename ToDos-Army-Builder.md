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
* "Rollback" the last commit
* When item is changed save needs to be updated
  * The SlotViewModels knows his EquipmentTreeNode as parent
    * The EquipmentTreeNode knows his SingleModel as parent
      * The SingleModel updates its save
* In ArmyTreeControl the ArmyViewModel is called to update the item of the slot using the _repository
* Does the column mount exist? Can it be used to calculate save of rider?
* How to handle character models with mount?
* Check save of monsters and set profile.save accordingly


# Ideas



# Know-How


