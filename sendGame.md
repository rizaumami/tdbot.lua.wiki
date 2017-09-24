Message with a game, can't be used in broadcast channels and secret.

```lua
sendGame(chat_id, reply_to_message_id, botuserid, gameshortname, disable_notification, from_background, reply_markup, callback, data)
```

Field|Type|Description  
-----|----|-----------  
`bot_user_id` | int32 | User identifier of a bot owned the game
`game_short_name` | string | Game short name
`chat_id` | int53 | Chat to send message
`reply_to_message_id` | int53 | Identifier of a message to reply to or 0
`disable_notification` | Bool | Pass true, to disable notification about the message, doesn't works in secret chats 
`from_background` | Bool | Pass true, if the message is sent from background
`reply_markup` | ReplyMarkup | Bots only. Markup for replying to message

## Example
  
  * Send message with a game `Math Battle` from bot id `166035794` to chat `1234567890`.
  
  ```lua
  sendGame(1234567890, 0, 166035794, 'MathBattle')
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
      _ = "messageGame",
      game = {
        _ = "game",
        description = "",
        id = 0,
        photo = {
          _ = "photo",
          has_stickers = false,
          id = 0,
          sizes = {}
        },
        short_name = "MathBattle",
        text = "",
        text_entities = {},
        title = ""
      }
    },
    date = 1506258552,
    edit_date = 0,
    id = 192937993,
    is_post = false,
    reply_to_message_id = 0,
    send_state = {
      _ = "messageIsBeingSent"
    },
    sender_user_id = 339592328,
    ttl = 0,
    ttl_expires_in = 0,
    via_bot_user_id = 166035794,
    views = 0
  }
  ```
