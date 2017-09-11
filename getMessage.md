Returns information about a message  

```lua
getMessage(chat_id, message_id)
```

Field|Type|Description  
-----|----|-----------  
`chat_id` | int53 | Identifier of the chat, message belongs to  
`message_id` | int53 | Identifier of the message to get    

## Example

* Returns information about message `13566476288` in chat `-1001096508210`.
  
  ```lua
  getMessage(-13566476288, 13566476288)
  ```
  
  Response:
  
  ```js
  {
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
  }
  ```
