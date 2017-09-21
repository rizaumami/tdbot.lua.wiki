Searches public chat by its username.  
Currently only private and channel chats can be public.  
Returns chat if found, otherwise some error is returned.

```lua
searchPublicChat(username)
```  

Field|Type|Description  
-----|----|-----------  
`username` | string | Username to be resolved    

## Example
  
  * Searches user "@kuncen".
  
  ```lua
  searchPublicChat('kuncen')
  ```  
  
  Response:
  
  ```js
  {
    _ = "chat",
    client_data = "",
    id = 24904272,
    is_pinned = false,
    last_read_inbox_message_id = 0,
    last_read_outbox_message_id = 0,
    notification_settings = {
      _ = "notificationSettings",
      mute_for = 0,
      show_preview = true,
      sound = "default"
    },
    order = 0,
    photo = {
      _ = "chatPhoto",
      big = {
        _ = "file",
        id = 177,
        is_being_downloaded = false,
        is_being_uploaded = false,
        local_size = 0,
        path = "",
        persistent_id = "AQADBQADzacxG1ACfAEACLIXHSwABDkQ5rMLq76zojAAAgI",
        remote_size = 0,
        size = 0
      },
      small = {
        _ = "file",
        id = 176,
        is_being_downloaded = false,
        is_being_uploaded = false,
        local_size = 0,
        path = "",
        persistent_id = "AQADBQADzacxG1ACfAEACLIXHSwABGJb2dSNxephoDAAAgI",
        remote_size = 0,
        size = 0
      }
    },
    reply_markup_message_id = 0,
    title = "Mentari",
    type = {
      _ = "chatTypePrivate",
      user_id = 24904272
    },
    unread_count = 0,
    unread_mention_count = 0
  }
  ```
  
