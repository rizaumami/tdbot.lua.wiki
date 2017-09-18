Deletes messages.

```lua
deleteMessages(chat_id, message_ids, revoke)  
```

Field|Type|Description  
-----|----|-----------  
`chat_id` | int53 | Chat identifier  
`message_ids` | vector<int53> | Identifiers of messages to delete  
`revoke` | Bool | Pass true to try to delete sent messages for all chat members (may fail if messages are too old). Is always true for Channels and SecretChats    

## Example
  
  * Deletes messages `17`, `42` and `212` for all chat `1234567890` members.
  
  ```lua
  deleteMessages(1234567890, {[0] = 17, 42, 212}, 1)  
  ```
  
  response:
  
  ```js
  {
    _ = "ok"
  }
  ```  
