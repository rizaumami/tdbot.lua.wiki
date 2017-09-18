Deletes default reply markup from chat.  
This method needs to be called after one-time keyboard or ForceReply reply markup has been used.  
UpdateChatReplyMarkup will be send if reply markup will be changed.

```lua
deleteChatReplyMarkup(chat_id, message_id)
```  

Field|Type|Description  
-----|----|-----------  
`chat_id` | int53 | Chat identifier  
`message_id` | int53 | Message identifier of used keyboard    
