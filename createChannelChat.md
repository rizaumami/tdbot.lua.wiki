Returns existing chat corresponding to the known channel.  

```lua
createChannelChat(channel_id)
```

Field|Type|Description  
-----|----|-----------  
`channel_id` | int32 | Channel identifier    

## Example

Returns existing chat corresponding to the known channel `-1001296503210` 

```lua
createChannelChat(-1001296503210)
```

Response:

```js
{
  _ = "chat",
  client_data = "",
  id = "-1001296503210",
  is_pinned = true,
  last_read_inbox_message_id = "13756268544",
  last_read_outbox_message_id = "13753122816",
  notification_settings = {
    _ = "notificationSettings",
    mute_for = 643074703,
    show_preview = true,
    sound = "default"
  },
  order = 0,
  photo = {
    _ = "chatPhoto",
    big = {
      _ = "file",
      id = 165,
      is_being_downloaded = false,
      is_being_uploaded = false,
      local_size = 0,
      path = "",
      persistent_id = "AQADBQATECPKMgAEZqw4YmGVg5tr1gEAAQI",
      remote_size = 0,
      size = 0
    },
    small = {
      _ = "file",
      id = 164,
      is_being_downloaded = false,
      is_being_uploaded = false,
      local_size = 0,
      path = "",
      persistent_id = "AQADBQATECPKMgAEh9twLpxUJgJp1gEAAQI",
      remote_size = 0,
      size = 0
    }
  },
  reply_markup_message_id = 0,
  title = "Supergroup PlayGround",
  top_message = {
    _ = "message",
    author_signature = "",
    can_be_deleted_for_everyone = true,
    can_be_deleted_only_for_self = false,
    can_be_edited = true,
    can_be_forwarded = true,
    chat_id = "-1001296503210",
    content = {
      _ = "messageText",
      entities = {
        [0] = {
          _ = "textEntity",
          length = 7,
          offset = 0,
          type = {
            _ = "textEntityTypeBotCommand"
          }
        }
      },
      text = "/tdpeng"
    },
    date = 1504408944,
    edit_date = 0,
    id = "13756268544",
    is_post = false,
    reply_to_message_id = 0,
    send_state = {
      _ = "messageIsSuccessfullySent"
    },
    sender_user_id = 371233995,
    ttl = 0,
    ttl_expires_in = 0,
    via_bot_user_id = 0,
    views = 0
  },
  type = {
    _ = "chatTypeChannel",
    channel_id = 1296503210,
    is_supergroup = true
  },
  unread_count = 0
}
```
