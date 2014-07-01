All pickers (with the exception of Enums, as hard-coding Umbraco Ids to an Enum probably isn't a good idea) can be mapped to a Relation Type. In order to successfully create a relation, the picked keys must be able to be converted into integers representing Umbraco Ids of the correct Object Type as specified by the Relation Type.

[[Images/RelationMappingConfigParentToChild.png]]

By default, relations will be created in a reverse direction (where the current Content / Media or Member being edited) will be the childId, whilst the picked key will be the parentId. This is useful as the current Content / Media or Member can already easily query it's picked keys, whilst the reverse nature of the relation mapping allows the lookup from a picked item to see where it has been picked. 

Relation Mapping can be used in conjunction with [Relation Labels](Editor-Controls#relationlabels)

 - for example this can be used in conjunction with the Relation Labels Property Editor placed on picked content.

When a Bidirectional Relation Type is selected, a new Save Format option becomes available.

[[Images/RelationMappingConfigBidirectional.png]]

If the Save Format is set to Relations Only, then this ensures no local value is stored on the item being edited, instead the picked keys are loaded and saved to relations data only - this enabled picked to be 'wired-up' such that changing a picker on one end will result in any corresponding pickers to update in sync. For example a picker could be used to identify related products, such that if product 1 picks product 3, then the picker on product 3 will be also be updated such that it has picked product 1.