Creates new channel supergroup chat from existing group chat and send corresponding `messageChatMigrateTo` and `messageChatMigrateFrom`.  
Deactivates group.

```lua
migrateGroupChatToChannelChat(chat_id)
```  

Field|Type|Description  
-----|----|-----------  
`chat_id` | int53 | Group chat identifier    

## Example
  
  * Creates new channel supergroup chat from existing group chat `1234567890`
  
  ```lua
  migrateGroupChatToChannelChat(1234567890)
  ```  
  
  Response:
  
  ```js
  {
    _ = "chat",
    client_data = "",
    id = "-1001061560003",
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
    title = "Test Membuat Grup",
    top_message = {
      _ = "message",
      author_signature = "",
      can_be_deleted_for_everyone = false,
      can_be_deleted_only_for_self = false,
      can_be_edited = false,
      can_be_forwarded = false,
      chat_id = "-1001061560003",
      content = {
        _ = "messageChatMigrateFrom",
        group_id = 1234567890,
        title = "Test Membuat Grup"
      },
      date = 1504319217,
      edit_date = 0,
      id = 1048576,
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
      channel_id = 1061560003,
      is_supergroup = true
    },
    unread_count = 0
  }
  ```
  
