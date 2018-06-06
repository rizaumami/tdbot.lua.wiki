Returns full information about a user by their identifier.

```lua
getUserFullInfo(user_id)
```

Field|Type|Description  
-----|----|-----------  
`user_id` | int32 | User identifier   

## Example

* Get full information about user `1234567890`.

  ```lua
  getUserFullInfo(1234567890)
  ```

  Response:

  ```js
  {
    ["@type"] = "userFullInfo",
    bio = "Da aku mah siapa atuh...",
    can_be_called = false,
    group_in_common_count = 0,
    has_private_calls = false,
    is_blocked = false,
    share_text = ""
  }  
  ```