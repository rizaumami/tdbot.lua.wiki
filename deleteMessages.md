Deletes messages.

```lua
deleteMessages(chat_id, message_ids, revoke)  
```

Field|Type|Description  
-----|----|-----------  
`chat_id` | int53 | Chat identifier  
`message_ids` | vector&lt;int53> | Identifiers of the messages to be deleted  
`revoke` | Bool | Pass true to try to delete outgoing messages for all chat members (may fail if messages are too old). Always true for supergroups, channels and secret chats.

## Example
  
  * Deletes messages `17`, `42` and `212` for all chat `1234567890` members.
  
  ```lua
  deleteMessages(1234567890, {[0] = 17, 42, 212}, 1)  
  ```
  
  response:
  
  ```js
  {
    ["@type"] = "ok"
  }
  ```  
