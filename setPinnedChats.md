Changes list or order of pinned chats.  

```lua
setPinnedChats(chat_ids)
```

Field|Type|Description  
-----|----|-----------  
`chat_ids` | vector<int53> | New list of pinned chats  

## Example
  
  * Changes list or order of pinned chats `1234567890`, `2222233333`, and `4444455555`.  
  
  ```lua
  setPinnedChats({[0] = 1234567890, 2222233333, 4444455555})
  ```
  
  Response:
  
  ```js
  {
    _ = "ok"
  }
  ```
  
