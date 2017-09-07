Bots only.  
Creates new sticker set.  
Returns created sticker set  

Field|Type|Description  
-----|----|-----------  
`user_id` | int32 | Sticker set owner  
`title` | string | Sticker set title, 1-64 characters  
`name` | string | Sticker set name. Can contain only english letters, digits and underscores. Should end on *"_by_<bot username>"*. *<bot_username>* is case insensitive, 1-64 characters     
`is_masks` | Bool | True, is stickers are masks  
`stickers` | vector<inputSticker> | List of stickers to add to the set    
