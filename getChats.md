Returns list of chats in the right order, chats are sorted by (order, chat_id) in decreasing order.  
For example, to get list of chats from the beginning, the offset_order should be equal 2^63 - 1.

```lua
getChats(offset_order, offset_chat_id, limit)
```  

Field|Type|Description  
-----|----|-----------  
`offset_order` | int64 | Chat order to return chats from     
`offset_chat_id` | int53 | Chat identifier to return chats from   
`limit` | int32 | Maximum number of chats to be returned. There may be less than limit chats returned even the end of the list is not reached    
