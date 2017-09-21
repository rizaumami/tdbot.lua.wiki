Returns information about a chat by its identifier, offline request if current user is not a bot.  

```lua
getChat(chat_id)
```

Field|Type|Description  
-----|----|-----------  
`chat_id` | int53 | Chat identifier  

## Example

* Returns information about a chat `-1001096508210`.

  ```lua
  getChat(-1001096508210)
  ```
  
  Response:
  
  ```js
  {
    _ = "chat",
    client_data = "",
    id = "-1001096508210",
    is_pinned = false,
    last_read_inbox_message_id = "13566476288",
    last_read_outbox_message_id = "13555990528",
    notification_settings = {
      _ = "notificationSettings",
      mute_for = 643324489,
      show_preview = true,
      sound = "default"
    },
    order = 0,
    photo = {
      _ = "chatPhoto",
      big = {
        _ = "file",
        id = 183,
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
        id = 182,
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
      chat_id = "-1001096508210",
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
        text = "/tdpang"
      },
      date = 1504159158,
      edit_date = 0,
      id = "13566476288",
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
      _ = "chatTypeChannel",
      channel_id = 1096508210,
      is_supergroup = true
    },
    unread_count = 0
  }
  ```
