Chat is opened by the user.  
Many useful activities depends on chat being opened or closed.  
For example, in channels all updates are received only for opened chats.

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
    _ = "ok"
  }
  ```
  
