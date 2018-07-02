Invites a bot to a chat (if it is not yet a member) and sends it the /start command.  
Bots can't be invited to a private chat other than the chat with the bot.  
Bots can't be invited to channels (although they can be added as admins) and secret chats.  
Returns the sent message.

```lua
sendBotStartMessage(bot_user_id, chat_id, parameter, callback, data)
```

Field|Type|Description  
-----|----|-----------  
`bot_user_id` | int32 | Identifier of the bot.  
`chat_id` | int53 | Identifier of the target chat.
`parameter` | string | A hidden parameter sent to the bot for deep linking purposes (https://api.telegram.org/bots#deep-linking)

## Example

* Sends the `/start` command to bot `199450810` in chat `1234567890`.

  ```lua
  sendBotStartMessage(199450810, 1234567890, 'start')
  ```

  Response:

  ```js
  {
    ["@type"] = "message",
    author_signature = "",
    can_be_deleted_for_all_users = true,
    can_be_deleted_only_for_self = false,
    can_be_edited = false,
    can_be_forwarded = true,
    chat_id = "1234567890",
    contains_unread_mention = false,
    content = {
      ["@type"] = "messageText",
      text = {
        ["@type"] = "formattedText",
        entities = {
          [0] = {
            ["@type"] = "textEntity",
            length = 19,
            offset = 0,
            type = {
              ["@type"] = "textEntityTypeBotCommand"
            }
          }
        },
        text = "/start@ngaboro_bot"
      }
    },
    date = 1530508133,
    edit_date = 0,
    id = "16412311561",
    is_channel_post = false,
    is_outgoing = true,
    media_album_id = "0",
    reply_to_message_id = 0,
    sender_user_id = 133780085,
    sending_state = {
      ["@type"] = "messageSendingStatePending"
    },
    ttl = 0,
    ttl_expires_in = 0,
    via_bot_user_id = 0,
    views = 0
  }
  ```