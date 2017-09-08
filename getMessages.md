Returns information about messages.  
If message is not found, returns null on the corresponding position of the result  

```lua
getMessages(chat_id, message_ids)
```

Field|Type|Description  
-----|----|-----------  
`chat_id` | int53 | Identifier of the chat, messages belongs to  
`message_ids` | vector<int53> | Identifiers of the messages to get    

**Response**

```js
{
  _ = "messages",
  messages = {
    {
      -- messages array ---
    },
    [0] = {
      _ = "message",
      author_signature = "",
      can_be_deleted_for_everyone = true,
      can_be_deleted_only_for_self = false,
      can_be_edited = true,
      can_be_forwarded = true,
      chat_id = "-1001096508210",
      content = {
        _ = "messageText",
        entities = {},
        text = "SATU"
      },
      date = 1504320365,
      edit_date = 0,
      id = "13682868224",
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
    }
  },
  total_count = 3
}
```