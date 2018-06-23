Changes the pinned state of a chat.  
You can pin up to `GetOption("pinned_chat_count_max")` non-secret chats and the same number of secret chats.

```lua
toggleChatIsPinned(chat_id, is_pinned, callback, data)
```  
  
Field|Type|Description  
-----|----|-----------  
`chat_id` | int53 | Chat identifier.  
`is_pinned` | Bool | New value of `is_pinned`.  

## Example
  
* Pin chat `1234567890`.
   
  ```lua
  toggleChatIsPinned(1234567890, 1)
  ```  
  
  Response:
  
  ```js
  {
    ["@type"] = "ok"
  }
  ```
  
  * Unpin chat `1234567890`.
   
  ```lua
  toggleChatIsPinned(1234567890, 0)
  ```  
  
  Response:
  
  ```js
  {
    ["@type"] = "ok"
  }
  ```
  
