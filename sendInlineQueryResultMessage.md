Sends result of the inline query as a message.  
Returns sent message.  
Always clears chat draft message  
@chat_id Chat to send message  
@reply_to_message_id Identifier of a message to reply to or 0  
@disable_notification Pass true, to disable notification about the message, doesn't works in secret chats  
@from_background Pass true, if the message is sent from background  
@query_id Identifier of the inline query  
@result_id Identifier of the inline result  
Field|Type|Description  
-----|----|-----------  
`chat_id` | int53 |   
`reply_to_message_id` | int53 |   
`disable_notification` | Bool |   
`from_background` | Bool |   
`query_id` | int64 |   
`result_id` | string|  
