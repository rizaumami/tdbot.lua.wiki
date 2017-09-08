Returns information about a group by its identifier, offline request if current user is not a bot  

```lua
getGroup(group_id)
```

Field|Type|Description  
-----|----|-----------  
`group_id` | int32 | Group identifier    

**Response**

```js
{
  _ = "group",
  everyone_is_administrator = false,
  id = 26806903,
  is_active = true,
  member_count = 5,
  migrated_to_channel_id = 0,
  status = {
    _ = "chatMemberStatusMember"
  }
}
```