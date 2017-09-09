Returns existing chat corresponding to the known secret chat  

```lua
createSecretChat(secretchat_id)
```

Field|Type|Description  
-----|----|-----------  
`secret_chat_id` | int32 | SecretChat identifier    

## Example

Returns existing chat corresponding to `548098415` chat.  

```lua
createSecretChat(548098415)
```

Response:

```js
{
  _ = "chat",
  client_data = "",
  id = "-1999451999585",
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
      id = 4,
      is_being_downloaded = false,
      is_being_uploaded = false,
      local_size = 0,
      path = "",
      persistent_id = "AQADBQADs6cxG8uUIBYACDcdzDIABAqdBynDDuIi8zoCAAEC",
      remote_size = 0,
      size = 0
    },
    small = {
      _ = "file",
      id = 3,
      is_being_downloaded = false,
      is_being_uploaded = false,
      local_size = 0,
      path = "",
      persistent_id = "AQADBQADs6cxG8uUIBYACDcdzDIABGyfLe1irdwv8ToCAAEC",
      remote_size = 0,
      size = 0
    }
  },
  reply_markup_message_id = 0,
  title = "Nyi Iteung",
  top_message = {
    _ = "message",
    author_signature = "",
    can_be_deleted_for_everyone = true,
    can_be_deleted_only_for_self = false,
    can_be_edited = false,
    can_be_forwarded = false,
    chat_id = "-1999451999585",
    content = {
      _ = "messageText",
      entities = {},
      text = "OK"
    },
    date = 1504520669,
    edit_date = 0,
    id = 3145728,
    is_post = false,
    reply_to_message_id = 0,
    send_state = {
      _ = "messageIsIncoming"
    },
    sender_user_id = 133780085,
    ttl = 0,
    ttl_expires_in = 0,
    via_bot_user_id = 0,
    views = 0
  },
  type = {
    _ = "chatTypeSecret",
    secret_chat_id = 548098415,
    user_id = 133780085
  },
  unread_count = 1
}
```
