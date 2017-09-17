Sends notification about screenshot taken in a chat.  
Works only in private and secret chats.

```lua
sendChatScreenshotTakenNotification(chat_id)
```  

Field|Type|Description  
-----|----|-----------  
`chat_id` | int53 | Chat identifier    

## Example
  
  * Sends notification about screenshot taken in a chat `697402367`.  
  
  ```lua
  sendChatScreenshotTakenNotification(697402367)
  ```  
  
  Response:
  
  ```js
  {
    _ = "ok"
  }
  ```
