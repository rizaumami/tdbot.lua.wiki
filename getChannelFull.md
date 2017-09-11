Returns full information about a channel by its identifier, cached for at most 1 minute  

```lua
getChannelFull(channel_id)
```

Field|Type|Description  
-----|----|-----------  
`channel_id` | int32 | Channel identifier  

## Example

* Returns full information about channel `1234567890`.
  
  ```lua
  getChannelFull(1234567890)
  ```
  
  Response:
  
  ```js
  {
    _ = "channelFull",
    administrator_count = 3,
    banned_count = 0,
    can_get_members = true,
    can_set_username = false,
    description = "",
    invite_link = "",
    member_count = 8,
    migrated_from_group_id = 49716522,
    migrated_from_max_message_id = "1274337558528",
    pinned_message_id = "8984199168",
    restricted_count = 0
  }
  ```
