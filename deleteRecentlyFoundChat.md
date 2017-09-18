Deletes chat from the list of recently found chats.

```lua
deleteRecentlyFoundChat(chat_id)
```

Field|Type|Description  
-----|----|-----------  
`chat_id` | int53 | Identifier of the chat to delete    

## Example
  
  * Deletes chat `1234567890` from the list of recently found chats.
  
  ```lua
  deleteRecentlyFoundChat(1234567890)
  ```
  
  Response:
  
  ```js
  {
    _ = "ok"
  }
  ```
  
