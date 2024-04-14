# Adding CustomDoor components to custom models

## External Doors

These are doors that allow transition to building or dungeon interiors from a RMB exterior. The model can be a replacement of a classic DF model id or a completely new custom model and should be imported into unity editor then placed into a prefab named with the model id you're using. The model file can be named whatever you want and doesn't need adding to the files list in mod builder. Same goes for the textures?? Using this model id in any RMB model data files will use this prefab.

If your model is replacing a standard DF model with a new or modified model (i.e. using the classic model id and affecting all blocks the model is used in) then you can check DisableClassicDoors on the CustomDoor component to disable the original doors. Note that checking this on any of the CustomDoor components in your prefab will disable all original doors on the model. For this use case you can also utilise the copy door mechanism detailed below if desired.

### Adding the first door

To add a custom door to your model prefab, add a CustomDoor component which will also automatically add a BoxCollider component. To use the standard mechanism the StaticDoorCopied field should have the the default value of '-1'. Select the appropriate door type, which defaults to building, then use the edit button on the box collider to define the door bounds. You can only manipulate each face with this unity tool, so I find that loading a preset for either X or Z facing doors to set the size, and then altering the x,y,z position of the collider in the inspector to position it where desired. The presets set the size to (1.25, 2.25, 0.5) for X, or (0.5, 2.25, 1.25) for Z. You can make any size and position you want, just ensure that the dimension going into the door is smaller than the other two so the door normal can be calculated, and the bounds intersect the exterior of the model where you want the door to be activated so hit registration works.

### Adding subsequent doors

Adding more than one door to the prefab requires that a BoxCollider is added to a child GameObject. To do this right click on the model GameObject in the prefab hierarchy and 'Create Empty' and rename it to "door2" for example. (you can call it whatever you want) Then select this and add a BoxCollider component in inspector and edit the bounds and position like before. Switch back to the model GameObject and add a new CustomDoor component and change the settings as required. Link this to the BoxCollider you just added using the name used. Repeat for any other doors you want.

### Original copy mechanism

If replacing a standard DF model with a new or modified model (i.e. using the classic model id) then the original copy mechanism can be used, since it's been kept for backwards compatibility. To do this, everything is the same as described above, but you set the StaticDoorCopied to the door index number that you want the CustomDoor to use the StaticDoor data of instead of calculating new data. This might be useful if the custom doors are just moving a little, but generally this mechanism is not useful and only retained for backwards compatibility. Note that if all original doors on the model are disabled and all new CustomDoor's use the copy mechanism then the exit player positioning doesn't work at all, otherwise the original doors are used for exit positioning.

## Currently unsupported uses for custom doors
* Misc RMB models (RmbBlock.Misc3dObjectRecords) like graveyard blocks do, move the model data into RmbBlock.RmbSubRecord.Exterior.Block3dObjectRecords.
* Interior building models (RmbBlock.RmbSubRecord.Interior.Block3dObjectRecords), use existing model pieces with a door.
* Interior dungeon models (RdbObjects), use the "Entrance/Exit - Standalone" model in the WDE Dung. Parts list (model id 70300)

## Notes
* First model in RmbSubRecord is used for hit registration for the building so it should be the main / largest model with the doors. Other models can have doors, but they need to be in the bounding box used for building hit registration. (1% larger than model size)