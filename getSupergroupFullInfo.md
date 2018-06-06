Returns full information about a supergroup or channel by its identifier, cached for up to 1 minute.

```lua
getSupergroupFullInfo(supergroup_id)
```

Field|Type|Description  
-----|----|-----------  
`supergroup_id` | int32 | Supergroup or channel identifier  

## Example

* Get full information about supergroup or channel `1234567890`.

  ```lua
  getSupergroupFullInfo(1234567890)
  ```

  Response:

  ```js
  {
    ["@type"] = "supergroupFullInfo",
    administrator_count = 1,
    banned_count = 0,
    can_get_members = true,
    can_set_sticker_set = false,
    can_set_username = true,
    description = "",
    invite_link = "",
    is_all_history_available = true,
    member_count = 2,
    pinned_message_id = 0,
    restricted_count = 0,
    sticker_set_id = "0",
    upgraded_from_basic_group_id = 288208802,
    upgraded_from_max_message_id = 187695104
  }  
  ```
  