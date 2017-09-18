Pins a message in a supergroup channel chat.  
Needs appropriate rights in the channel.

```lua
pinChannelMessage(channel_id, message_id, disable_notification)
```  

Field|Type|Description  
-----|----|-----------  
`channel_id` | int32 | Identifier of the channel  
`message_id` | int53 | Identifier of the new pinned message  
`disable_notification` | Bool | True, if there should be no notification about the pinned message    

## Example
  
  * Pins message `42` in a supergroup channel chat `1234567890` and disable the notification.  
  
  ```lua
  pinChannelMessage(1234567890, 42, 0)
  ```  
  
  Response:
  
  ```js
  {
    _ = "ok"
  }
  ```
  
