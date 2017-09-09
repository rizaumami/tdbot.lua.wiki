Creates new group chat and send corresponding messageGroupChatCreate, returns created chat  

```lua
createNewGroupChat(user_ids, title)
```

Field|Type|Description  
-----|----|-----------  
`user_ids` | vector<int32> | Identifiers of users to add to the group    
`title` | string | Title of new group chat, 1-255 characters    

## Example

User `24904272` creates a new group chat titled "Test Membuat Grup" and invite `32536299` as its member.

```lua
createNewGroupChat({[0] = 24904272, 32536299}, 'Test Membuat Grup')
```

Response:

```js
{
  _ = "chat",
  client_data = "",
  id = -234552890,
  is_pinned = false,
  last_read_inbox_message_id = 0,
  last_read_outbox_message_id = 0,
  notification_settings = {
    _ = "notificationSettings",
    mute_for = 0,
    show_preview = true,
    sound = "default"
  },
  order = 0,
  reply_markup_message_id = 0,
  title = "Test Membuat Grup",
  top_message = {
    _ = "message",
    author_signature = "",
    can_be_deleted_for_everyone = true,
    can_be_deleted_only_for_self = true,
    can_be_edited = false,
    can_be_forwarded = false,
    chat_id = -234552890,
    content = {
      _ = "messageGroupChatCreate",
      member_user_ids = {
        32536299,
        [0] = 24904272
      },
      title = "Test Membuat Grup"
    },
    date = 1504319165,
    edit_date = 0,
    id = "1579960762368",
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
    _ = "chatTypeGroup",
    group_id = 234552890
  },
  unread_count = 0
}
```
