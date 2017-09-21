Returns information about one participant of the chat.

```lua
getChatMember(chat_id, user_id)
```  

Field|Type|Description  
-----|----|-----------  
`chat_id` | int53 | Chat identifier  
`user_id` | int32 | User identifier  

## Example
  
  * Get information about `133780085` of the chat `1234567890`.
  
  ```lua
  getChatMember(1234567890, 133780085)
  ```  
  
  Response:
  
  ```js
  {
    _ = "chatMember",
    inviter_user_id = 321567299,
    join_date = 1447806832,
    status = {
      _ = "chatMemberStatusCreator"
    },
    user_id = 133780085
  }
  ```
