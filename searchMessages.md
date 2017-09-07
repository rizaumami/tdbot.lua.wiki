Searches for messages in all chats except secret chats.  
Returns result in reverse chronological order, i.e. in order of decreasing (date, chat_id, message_id)  
@query Query to search for  
@offset_date Date of the message to search from, you can use 0 or any date in the future to get results from the beginning  
@offset_chat_id Chat identifier of the last found message or 0 for the first request  
@offset_message_id Message identifier of the last found message or 0 for the first request  
@limit Maximum number of messages to be returned, at most 100  
Field|Type|Description  
-----|----|-----------  
`query` | string |   
`offset_date` | int32 |   
`offset_chat_id` | int53 |   
`offset_message_id` | int53 |   
`limit` | int32|  
