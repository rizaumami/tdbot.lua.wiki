Edits text of text or game message.  
Non-bots can edit message in a limited period of time.  
Returns edited message after edit is complete server side.

```lua
editMessageText(chat_id, message_id, reply_markup, text, disable_web_page_preview, clear_draft, entity, text_parse_mode)
```  

Field|Type|Description  
-----|----|-----------  
`chat_id` | int53 | Chat the message belongs to   
`message_id` | int53 | Identifier of the message   
`reply_markup` | ReplyMarkup | Bots only. New message reply markup     
`input_message_content` | InputMessageContent | New text content of the message. Should be of type InputMessageText    
