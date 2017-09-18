Message content is opened, for example the user has opened a photo, a video, a document, a location or a venue or have listened to an audio or a voice message.  
You will receive updateOpenMessageContent if something has changed.

```lua
openMessageContent(chat_id, message_id)
```  

Field|Type|Description  
-----|----|-----------  
`chat_id` | int53 | Chat identifier of the message    
`message_id` | int53 | Identifier of the message with opened content    

## Example
  
  * Message `212` content in chat `1234567890` is opened.
  
  ```lua
  openMessageContent(chat_id, message_id)
  ```  
  
  Response:
  
  ```js
  {
    _ = "ok"
  }
  ```
  
