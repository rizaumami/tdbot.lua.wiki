Returns information about a message.

```lua
getMessage(chat_id, message_id, callback, data)
```

Field|Type|Description  
-----|----|-----------  
`chat_id` | int53 | Identifier of the chat the message belongs to.
`message_id` | int53 | Identifier of the message to get.  

## Example

* Get information about message `13566476288` in chat `1234567890`.
  
  ```lua
  getMessage(1234567890, 13566476288)
  ```
  
  Response:
  
  ```js
  {
    ["@type"] = "message",
    author_signature = "",
    can_be_deleted_for_all_users = true,
    can_be_deleted_only_for_self = false,
    can_be_edited = true,
    can_be_forwarded = true,
    chat_id = "1234567890",
    contains_unread_mention = false,
    content = {
      ["@type"] = "messageText",
      text = {
        ["@type"] = "formattedText",
        entities = {
          {
            ["@type"] = "textEntity",
            length = 5,
            offset = 0,
            type = {
              ["@type"] = "textEntityTypeBotCommand"
            }
          }
        },
        text = "/help"
      }
    },
    date = 1530422353,
    edit_date = 0,
    id = "16298016768",
    is_channel_post = false,
    is_outgoing = true,
    media_album_id = "0",
    reply_to_message_id = 0,
    sender_user_id = 999999999,
    ttl = 0,
    ttl_expires_in = 0,
    via_bot_user_id = 0,
    views = 0
  }
  ```
