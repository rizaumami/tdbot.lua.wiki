Searches for call messages.  
Returns result in reverse chronological order, i.e. in order of decreasing message_id  
@from_message_id Identifier of the message from which to search, you can use 0 to get results from beginning  
@limit Maximum number of messages to be returned, can't be greater than 100.  
There may be less than limit messages returned even the end of the history is not reached filter  
@only_missed If true, return only messages with missed calls  
Field|Type|Description  
-----|----|-----------  
`from_message_id` | int53 |   
`limit` | int32 |   
`only_missed` | Bool|  
