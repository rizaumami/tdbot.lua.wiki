This method should be called if the chat is closed by the user.  
Many useful activities depend on the chat being opened or closed.

```lua
closeChat(chat_id)
```

Field|Type|Description  
-----|----|-----------  
`chat_id` | int53 | Chat identifier    

## Example

* Chat `1234567890` is closed by the user.  

  ```lua
  closeChat(1234567890)
  ```

  Response:

  ```js
  {
    ["@type"] = "ok"
  }  
  ```
