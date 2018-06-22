Deletes all messages sent by the specified user to a chat.  
Supported only in supergroups; requires can_delete_messages administrator privileges.

```lua
deleteChatMessagesFromUser(chat_id, user_id, callback, data)
```

Field|Type|Description  
-----|----|-----------  
`chat_id` | int53 | Chat identifier.
`user_id` | int32 | User identifier.

## Example

* Deletes all messages sent by user `133780085` from chat `1234567890`.

  ```lua
  deleteChatMessagesFromUser(1234567890, 133780085)
  ```

  Response:

  ```js
  {
    ["@type"] = "ok"
  }  
  ```