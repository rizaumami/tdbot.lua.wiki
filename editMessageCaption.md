Edits message content caption.  
Non-bots can edit message in a limited period of time.  
Returns edited message after edit is complete server side.

```lua
editMessageCaption(chat_id, message_id, reply_markup, caption)
```  

Field|Type|Description  
-----|----|-----------  
`chat_id` | int53 | Chat the message belongs to   
`message_id` | int53 | Identifier of the message  
`reply_markup` | ReplyMarkup | Bots only. New message reply markup     
`caption` | string | New message content caption, 0-200 characters    
