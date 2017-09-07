Searches for messages in secret chats.  
Returns result in reverse chronological order  
@chat_id Identifier of a chat to search in.  
Specify 0 to search in all secret chats  
@query Query to search for.  
If empty, searchChatMessages should be used instead  
@from_search_id Identifier from the result of previous request, use 0 to get results from the beginning  
@limit Maximum number of messages to be returned, can't be greater than 100  
@filter Filter for content of searched messages  
Field|Type|Description  
-----|----|-----------  
`chat_id` | int53 |   
`query` | string |   
`from_search_id` | int64 |   
`limit` | int32 |   
`filter` | SearchMessagesFilter|  
