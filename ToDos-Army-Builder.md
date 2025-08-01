# Requirements
## Business
* Bug: Save is wrong when putting a character model on a mount
  * Implement [solution form mounts](https://github.com/twiederk/ArmyBuilder/wiki/Mounts)
* Add example armies of Orcs & Goblins army list




## Technical
* Replace SingleModel with MountModel
* Create mount_model table with, id, profile_id, description, image_path
  * Remove column single_model.mountable, army_single_model.mountable
  * Remove column single_model.mount, army_single_model.mount



# To-Dos
## Business Logic
* Create class MountModel
  * id
  * name
  * profile_id
  * mount_save
  * army_list_id
* MountModel.MountSave > 0, for mount (riding animal) => IsMounted == true => providing mount_save and double cost
* MountModel.MountSave == 0, for monster => IsMounted == false => providing mount_save and double cost
* MountModel.toSingleModel() => creates SingleModel with MountSave = 0
* Update `MainModel.AddMount()`
```
public void AddMount(MountModel mountModel)
{
    SingleModels[0].MountSave = mountModel.MountSave;
    SingleModel singleModel = mountModel.toSingleModel();
    AddSingleModel(singleModel);
}
```  
* Update ORM: ```public List<MountModel> Mounts(int armyListId)```
* Delete SingleModel.Mountable
* Delete SingleModel.Mount
* Delete MainModels which are only mounts, like Runenamboß and Runenthron, maybe more


## Data
* Create table mount
* Insert all single models with mountable = 1 AND mount = 0; => 246
* Insert all single models with mountable = 1 AND mount = 1; => 3
  * Set mount_save > 0
* Delete single_model.mount
* Delete single_model.mountable



# Ideas



# Know-How
