Returns a list of frequently used chats.  
Supported only if the chat info database is enabled.

```lua
getTopChats(category, limit, callback, data)
```

Field|Type|Description  
-----|----|-----------  
`category` | string | Category of chats to be returned. `Users`, `Bots`, `Groups`, `Channels`, `InlineBots`, `Calls`
`limit` | int32 |  Maximum number of chats to be returned; up to 30.  

## Example

* Get three frequently used chats with bots.  
  
  ```lua
  getTopChats('Bots', 3)
  ```
  
  Response:
  
  ```js
  {
    ["@type"] = "chats",
    chat_ids = {
      777777777,
      888888888,
      999999999
    }
  }
  ```
