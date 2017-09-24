Forwards previously sent messages.  
Returns forwarded messages in the same order as message identifiers passed in message_ids.  
If message can't be forwarded, null will be returned instead of the message.  

```lua
forwardMessages(chat_id, from_chat_id, message_ids, disable_notification, from_background)
```

Field|Type|Description  
-----|----|-----------  
`chat_id` | int53 | Identifier of a chat to forward messages     
`from_chat_id` | int53 | Identifier of a chat to forward from  
`message_ids` | vector<int53> | Identifiers of messages to forward  
`disable_notification` | Bool | Pass true, to disable notification about the message, doesn't works if messages are forwarded to secret chat     
`from_background` | Bool | Pass true, if the message is sent from background  

## Example
  
  * Forwards messages `195035136`, `196083712` and `197132288` from chat `1234567890` to chat `1234567890`. 
  
  ```lua
  forwardMessages(1234567890, 1234567890, {[0]= 195035136, 196083712, 197132288})
  ```
  
  Response:
   
  ```js
  {
    _ = "messages",
    messages = {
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
          _ = "messageText",
          entities = {},
          text = "DUA"
        },
        date = 1506258905,
        edit_date = 0,
        forward_info = {
          _ = "messageForwardedFromUser",
          date = 1506258863,
          sender_user_id = 339592328
        },
        id = 198180881,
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
      },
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
          _ = "messageText",
          entities = {},
          text = "TILU"
        },
        date = 1506258905,
        edit_date = 0,
        forward_info = {
          _ = "messageForwardedFromUser",
          date = 1506258869,
          sender_user_id = 339592328
        },
        id = 198180889,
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
      },
      [0] = {
        _ = "message",
        author_signature = "",
        can_be_deleted_for_everyone = true,
        can_be_deleted_only_for_self = false,
        can_be_edited = false,
        can_be_forwarded = true,
        chat_id = "1234567890",
        contains_unread_mention = false,
        content = {
          _ = "messageText",
          entities = {},
          text = "HIJI"
        },
        date = 1506258905,
        edit_date = 0,
        forward_info = {
          _ = "messageForwardedFromUser",
          date = 1506258858,
          sender_user_id = 339592328
        },
        id = 198180873,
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
    },
    total_count = 3
  }
  ```
