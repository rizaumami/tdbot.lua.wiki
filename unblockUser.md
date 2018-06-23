Removes a user from the blacklist.

```lua
unblockUser(user_id, callback, data)
```

Field|Type|Description  
-----|----|-----------  
`user_id` | int32 | User identifier  

## Example
  
* Removes user `133780085` from the black list.
  
  ```lua
  unblockUser(133780085)
  ```
  
  Response:
  
  ```js
  {
    ["@type"] = "ok"
  }
  ```
