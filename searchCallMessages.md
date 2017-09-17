Searches for call messages.  
Returns result in reverse chronological order, i.e. in order of decreasing `message_id`. 

```lua
searchCallMessages(from_message_id, lim, only_missed)
``` 

Field|Type|Description  
-----|----|-----------  
`from_message_id` | int53 | Identifier of the message from which to search, you can use 0 to get results from beginning  
`limit` | int32 | Maximum number of messages to be returned, can't be greater than 100. There may be less than limit messages returned even the end of the history is not reached filter  
`only_missed` | Bool | If true, return only messages with missed calls    
