Adds a user to the blacklist.

```lua
blockUser(user_id, callback, data)
```

Field|Type|Description  
-----|----|-----------  
`user_id` | int32 | User identifier.   

## Example
  
* Adds user `133780085` to the black list. 
  
  ```lua
  blockUser(user_id)
  ```
  
  Response:
  
  ```js
  {
    ["@type"] = "ok"
  }
  ```
  
