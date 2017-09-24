Message with location.

```lua
sendLocation(chat_id, reply_to_message_id, latitude, longitude, disable_notification, from_background, reply_markup)
```

Field|Type|Description  
-----|----|-----------  
`latitude` | double | Latitude of location in degrees as defined by sender
`longitude` | double | Longitude of location in degrees as defined by sender
`chat_id` | int53 | Chat to send message
`reply_to_message_id` | int53 | Identifier of a message to reply to or 0
`disable_notification` | Bool | Pass true, to disable notification about the message, doesn't works in secret chats 
`from_background` | Bool | Pass true, if the message is sent from background
`reply_markup` | ReplyMarkup | Bots only. Markup for replying to message

## Example
  
  * Send message with location latitude `-7.88393` and longitude `112.524` to chat `1234567890`.
  
  ```lua
  sendLocation(1234567890, 0, -7.88393, 112.524)
  ```
  
  Response:
  
  ```js
  {
    _ = "message",
    author_signature = "",
    can_be_deleted_for_everyone = true,
    can_be_deleted_only_for_self = false,
    can_be_edited = false,
    can_be_forwarded = true,
    chat_id = "1234567890",
    contains_unread_mention = false,
    content = {
      _ = "messageLocation",
      location = {
        _ = "location",
        latitude = -7.88393,
        longitude = 112.524
      }
    },
    date = 1506257837,
    edit_date = 0,
    id = 188743689,
    is_post = false,
    reply_to_message_id = 0,
    send_state = {
      _ = "messageIsBeingSent"
    },
    sender_user_id = 339592328,
    ttl = 0,
    ttl_expires_in = 0,
    via_bot_user_id = 0,
    views = 0
  }
  ```
  
