Validates order information provided by the user and returns available shipping options for flexible invoice.  
  
```lua
validateOrderInfo(chat_id, message_id, order_info, allow_save)
```

Field|Type|Description  
-----|----|-----------  
`chat_id` | int53 | Chat identifier of the Invoice message  
`message_id` | int53 | Message identifier  
`order_info` | orderInfo | Order information, provided by the user  
`allow_save` | Bool | True, if order information can be saved  
