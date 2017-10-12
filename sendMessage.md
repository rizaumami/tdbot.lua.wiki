Sends a message.  
Returns sent message.

```lua
sendMessage(chat_id, reply_to_message_id, InputMessageContent, disable_notification, from_background, reply_markup)
```  

Field|Type|Description  
-----|----|-----------  
`chat_id` | int53 | Chat to send message  
`reply_to_message_id` | int53 | Identifier of a message to reply to or 0  
`disable_notification` | Bool | Pass true, to disable notification about the message, doesn't works in secret chats  
`from_background` | Bool | Pass true, if the message is sent from background  
`reply_markup` | ReplyMarkup | Bots only. Markup for replying to message  
`input_message_content` | InputMessageContent | Content of a message to send    
