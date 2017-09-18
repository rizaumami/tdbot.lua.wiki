Deletes all messages in the chat sent by the specified user.  
Works only in supergroup channel chats, needs can_delete_messages administrator privileges.

```lua
deleteMessagesFromUser(chat_id, user_id)
```  

Field|Type|Description  
-----|----|-----------  
`chat_id` | int53 | Chat identifier  
`user_id` | int32 | User identifier    

## Example
  
  * Deletes all messages in the chat `1234567890` sent by `133780085`.  
  
  ```lua
  deleteMessagesFromUser(1234567890, 133780085)
  ```  
  
  Response:
  
  ```js
  {
    _ = "ok"
  }
  ```
  
