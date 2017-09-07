  
Sends inline query to a bot and returns its results.  
Returns error with code 502 if bot fails to answer the query before query timeout expires.  
Unavailable for bots  
@bot_user_id Identifier of the bot send query to  
@chat_id Identifier of the chat, where the query is sent  
@user_location User location, only if needed  
@query Text of the query  
@offset Offset of the first entry to return  
Field|Type|Description  
-----|----|-----------  
`bot_user_id` | int32 |   
`chat_id` | int53 |   
`user_location` | location |   
`query` | string |   
`offset` | string|  
