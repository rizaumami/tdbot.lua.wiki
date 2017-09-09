Returns existing chat corresponding to the given user.  

```lua
createPrivateChat(user_id)
```

Field|Type|Description  
-----|----|-----------  
`user_id` | int32 | User identifier    

## Example

Returns existing chat corresponding to `133780085`.  

```lua
createPrivateChat(133780085)
```

Response:

```js
{
  _ = "chat",
  client_data = "",
  id = 133780085,
  is_pinned = false,
  last_read_inbox_message_id = "1481867526144",
  last_read_outbox_message_id = "1579948179456",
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
      id = 50,
      is_being_downloaded = false,
      is_being_uploaded = false,
      local_size = 0,
      path = "",
      persistent_id = "AQADBQADvKcxG-t28AEACEIpHSwABDCcHxjsa4E_sL4AAgI",
      remote_size = 0,
      size = 0
    },
    small = {
      _ = "file",
      id = 49,
      is_being_downloaded = false,
      is_being_uploaded = false,
      local_size = 0,
      path = "",
      persistent_id = "AQADBQADvKcxG-t28AEACEIpHSwABEVfAAH9wVzjlK6-AAIC",
      remote_size = 0,
      size = 0
    }
  },
  reply_markup_message_id = 0,
  title = "Si Anu",
  top_message = {
    _ = "message",
    author_signature = "",
    can_be_deleted_for_everyone = true,
    can_be_deleted_only_for_self = true,
    can_be_edited = true,
    can_be_forwarded = true,
    chat_id = 133780085,
    content = {
      _ = "messageText",
      entities = {},
      text = "/tdpang"
    },
    date = 1504167242,
    edit_date = 0,
    id = "1579948179456",
    is_post = false,
    reply_to_message_id = 0,
    send_state = {
      _ = "messageIsSuccessfullySent"
    },
    sender_user_id = 24904272,
    ttl = 0,
    ttl_expires_in = 0,
    via_bot_user_id = 0,
    views = 0
  },
  type = {
    _ = "chatTypePrivate",
    user_id = 133780085
  },
  unread_count = 0
}
```
