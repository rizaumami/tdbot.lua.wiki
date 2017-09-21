Returns information about a channel by its identifier, offline request if current user is not a bot.  

```lua
getChannel(channel_id)
```

Field|Type|Description  
-----|----|-----------  
`channel_id` | int32 | Channel identifier  

## Example

* Returns information about channel `-1001096508210`.
  
  ```lua
  getChannel(-1001096508210)
  ```
  
  Response:
  
  ```js
  {
    _ = "channel",
    anyone_can_invite = true,
    date = 1488803919,
    id = 1096508210,
    is_supergroup = true,
    is_verified = false,
    restriction_reason = "",
    sign_messages = true,
    status = {
      _ = "chatMemberStatusAdministrator",
      can_be_edited = false,
      can_change_info = true,
      can_delete_messages = true,
      can_edit_messages = false,
      can_invite_users = true,
      can_pin_messages = true,
      can_post_messages = false,
      can_promote_members = false,
      can_restrict_members = true
    },
    username = "testchan"
  }
  ```
