Returns a list of public chats created by the user.

```lua
getCreatedPublicChats(callback, data)
```

## Example
  
* Get a list of public chats created by the user.
  
  ```lua
  getCreatedPublicChats()
  ```
  
  Response:
  
  ```js
  {
    ["@type"] = "chats",
    chat_ids = {
      "-1006666666666",
      "-1007777777777",
      "-1008888888888",
      "-1009999999999"
    }
  }
  ```
