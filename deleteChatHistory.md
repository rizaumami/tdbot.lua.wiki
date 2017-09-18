Deletes all messages in the chat.  
Can't be used for channel chats.

```lua
deleteChatHistory(chat_id, remove_from_chat_list)
```  

Field|Type|Description  
-----|----|-----------  
`chat_id` | int53 | Chat identifier  
`remove_from_chat_list` | Bool | Pass true, if chat should be removed from the chat list    

## Example
  
  * Deletes all messages in the chat `1234567890` and remove chat from the chat list.  
  
  ```lua
  deleteChatHistory(1234567890, 1)
  ```  
  
  Response:
  
  ```js
  {
    _ = "ok"
  }
  ```
  
