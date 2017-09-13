Returns list of created public chats.  

```lua
getCreatedPublicChats()
```

## Example
  
  * Get list of created public chats.
  
  ```lua
  getCreatedPublicChats()
  ```
  
  Response:
  
  ```js
  
  {
    _ = "chats",
    chat_ids = {
      "-1001234567890",
      "-1009876543210",
      [0] = "-1001122334455"
    }
  }
  ```
