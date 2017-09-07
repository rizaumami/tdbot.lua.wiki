Changes chat photo.  
Works only for group and channel chats.  
Requires administrator rights in groups and appropriate administrator right in channels.  
Photo will not change before request to the server completes  

Field|Type|Description  
-----|----|-----------  
`chat_id` | int53 | Chat identifier     
`photo` | InputFile | New chat photo. You can use zero InputFileId to delete chat photo. Files accessible only by HTTP URL are not acceptable    
