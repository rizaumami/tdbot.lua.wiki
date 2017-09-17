Searches for messages in secret chats.  
Returns result in reverse chronological order.

```lua
searchSecretMessages(chat_id, query, from_search_id, limit, filter)
```

Field|Type|Description  
-----|----|-----------  
`chat_id` | int53 | Identifier of a chat to search in. Specify 0 to search in all secret chats  
`query` | string | Query to search for. If empty, searchChatMessages should be used instead  
`from_search_id` | int64 | Identifier from the result of previous request, use 0 to get results from the beginning  
`limit` | int32 | Maximum number of messages to be returned, can't be greater than 100  
`filter` | SearchMessagesFilter | Filter for content of searched messages    
