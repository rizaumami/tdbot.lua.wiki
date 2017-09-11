Returns information about a group by its identifier, offline request if current user is not a bot.  

```lua
getGroup(group_id)
```

Field|Type|Description  
-----|----|-----------  
`group_id` | int32 | Group identifier    

## Example

* Returns information about group `-232862962`.

  ```lua
  getGroup(-232862962)
  ```
  
  Response:
  
  ```js
  {
    _ = "group",
    everyone_is_administrator = true,
    id = 232862962,
    is_active = true,
    member_count = 2,
    migrated_to_channel_id = 0,
    status = {
      _ = "chatMemberStatusCreator"
    }
  }
  ```
