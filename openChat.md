This method should be called if the chat is opened by the user.  
Many useful activities depend on the chat being opened or closed (e.g., in supergroups and channels all updates are received only for opened chats).

```lua
openChat(chat_id)
```  

Field|Type|Description  
-----|----|-----------  
`chat_id` | int53 | Chat identifier    

## Example
  
  * Chat `1234567890` is opened by the user. 
  
  ```lua
  openChat(1234567890)
  ```
  
  Response:
  
  ```js
  {
    ["@type"] = "ok"
  }  
  ```
  
