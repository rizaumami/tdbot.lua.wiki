Creates new channel chat and send corresponding messageChannelChatCreate, returns created chat  

```lua
createNewChannelChat(title, is_supergroup, description)
```

Field|Type|Description  
-----|----|-----------  
`title` | string | Title of new channel chat, 1-255 characters    
`is_supergroup` | Bool | True, if supergroup chat should be created     
`description` | string | Channel description, 0-255 characters    

## Example

Creates new supergroup chat titled "Just A Test". 

```lua
createNewChannelChat('Just A Test', 1)
```

Response:

```js
{
  _ = "chat",
  client_data = "",
  id = "-1001233721890",
  is_pinned = false,
  last_read_inbox_message_id = 1048576,
  last_read_outbox_message_id = 0,
  notification_settings = {
    _ = "notificationSettings",
    mute_for = 0,
    show_preview = true,
    sound = "default"
  },
  order = 0,
  reply_markup_message_id = 0,
  title = "Just A Test",
  top_message = {
    _ = "message",
    author_signature = "",
    can_be_deleted_for_everyone = false,
    can_be_deleted_only_for_self = false,
    can_be_edited = false,
    can_be_forwarded = false,
    chat_id = "-1001233721890",
    content = {
      _ = "messageChannelChatCreate",
      title = "Just A Test"
    },
    date = 1504227618,
    edit_date = 0,
    id = 1048576,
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
    channel_id = 1233721890,
    is_supergroup = true
  },
  unread_count = 0
}
```
