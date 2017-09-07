Returns list of common chats with an other given user.  
Chats are sorted by their type and creation date  

Field|Type|Description  
-----|----|-----------  
`user_id` | int32 | User identifier     
`offset_chat_id` | int53 | Chat identifier to return chats from, use 0 for the first request  
`limit` | int32 | Maximum number of chats to be returned, up to 100    
