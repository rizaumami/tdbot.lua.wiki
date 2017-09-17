Messages are viewed by the user.  
Many useful activities depends on message being viewed.  
For example, marking messages as read, incrementing of view counter, updating of view counter, removing of deleted messages in channels.  

```lua
viewMessages(chat_id, message_ids)
```

Field|Type|Description  
-----|----|-----------  
`chat_id` | int53 | Chat identifier  
`message_ids` | vector<int53> | Identifiers of viewed messages  

## Example
  
  * Messages id `17`, `42`, and `212` from chat `1234567890` are viewed by the user.  
  
  ```lua
  viewMessages(1234567890, {[0] = 17, 42, 212})
  ```
  
  Response:
  
  ```js
  {
    _ = "ok"
  }
  ```  
