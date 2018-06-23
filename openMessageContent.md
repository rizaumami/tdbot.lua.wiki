This method should be called if the message content has been opened (e.g., the user has opened a photo, video, document, location or venue, or has listened to an audio file or voice note message).  
An `updateMessageContentOpened` update will be generated if something has changed.

```lua
openMessageContent(chat_id, message_id, callback, data)
```  

Field|Type|Description  
-----|----|-----------  
`chat_id` | int53 | Chat identifier of the message.
`message_id` | int53 | Identifier of the message with the opened content.

## Example
  
* Open message id `212` content in chat `1234567890`.
  
  ```lua
  openMessageContent(1234567890, 212)
  ```  
  
  Response:
  
  ```js
  {
    ["@type"] = "ok"
  }
  ```
  
