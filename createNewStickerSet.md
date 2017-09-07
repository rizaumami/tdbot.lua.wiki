Bots only.  
Creates new sticker set.  
Returns created sticker set  
@user_id Sticker set owner  
@title Sticker set title, 1-64 characters  
@name Sticker set name.  
Can contain only english letters, digits and underscores.  
Should end on *"_by_<bot username>"*.  
*<bot_username>* is case insensitive, 1-64 characters  
@is_masks True, is stickers are masks  
@stickers List of stickers to add to the set  
Field|Type|Description  
-----|----|-----------  
`user_id` | int32 |   
`title` | string |   
`name` | string |   
`is_masks` | Bool |   
`stickers` | vector<inputSticker>|  
