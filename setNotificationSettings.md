Changes notification settings for a given scope. 

```lua
setNotificationSettings(scope, chat_id, mute_for, sound, show_preview, callback, data)
```  
  
Field|Type|Description  
-----|----|-----------  
`scope` | string | Scope for which to change the notification settings: `Chat`, `PrivateChats`, `BasicGroupChats` and `AllChats`.
`chat_id` | int53 | Chat identifier.
`mute_for` | int32 | Time left before notifications will be unmuted, in seconds.
`sound` | string | n audio file name for notification sounds; only applies to iOS applications .
`show_preview` | Bool | True, if message content should be displayed in notifications.

## Example 

* Mute all chats notification in chat `1234567890` for 1 minute.

  ```lua
  setNotificationSettings('AllChats', 1234567890, 60)
  ```

  Response:

  ```js
  {
    ["@type"] = "ok"
  }
  ```