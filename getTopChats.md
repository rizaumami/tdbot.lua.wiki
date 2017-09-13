Returns a list of frequently used chats.  
Supported only if chat info database is enabled  

```lua
getTopChats(category, limit)
```

Field|Type|Description  
-----|----|-----------  
`category` | TopChatCategory | Category of chats to return. `Users`, `Bots`, `Groups`, `Channels`, `InlineBots`, `Calls`
`limit` | int32 | Maximum number of chats to be returned, at most 30    

## Example

* Get three frequently used chats with bots.  
  
  ```lua
  getTopChats('Bots', 3)
  ```
  
  Response:
  
  ```js
  {
    _ = "chats",
    chat_ids = {
      1234567890,
      9876543210,
      [0] = 272572121
    }
  }
  ```
