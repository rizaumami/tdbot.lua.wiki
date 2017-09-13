Returns notification settings for a given scope.  

```lua
getNotificationSettings(scope, chat_id)
```

Field|Type|Description  
-----|----|-----------  
`scope` | NotificationSettingsScope | Scope to return information about notification settings
`chat_id` | int53 | Chat identifier. Only for `Chat` scope.    

# `NotificationSettingsScope`

Describes kinds of chat for which notification settings are applied

`notificationSettingsScope` | Description
----------------------------|------------
`Chat` | Notification settings applied to particular chat
`PrivateChats` | Notification settings applied to all private chats
`GroupChats` | Notification settings applied to all group and broadcast channel chats (supergroup channels have no common settings)
`AllChats` | Notification settings applied to all chats

## Example
  
  * Get `Chat` notification settings for chat `1234567890`.
  
  ```lua
  getNotificationSettings('Chat', 1234567890)
  ```
  
  Response:
  
  ```js
  {
    _ = "notificationSettings",
    mute_for = 642187169,
    show_preview = true,
    sound = "default"
  }
  ```
  
  * Get notification settings for all chats.
  
  ```lua
  getNotificationSettings('AllChats')
  ```
  
  Response:
  
  ```js
  {
    _ = "notificationSettings",
    mute_for = 0,
    show_preview = true,
    sound = "default"
  }
  ```
