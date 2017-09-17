Gives or revokes all members of the group administrator rights.  
Needs creator privileges in the group.

```lua
toggleGroupAdministrators(group_id, everyone_is_administrator)
```
  
Field|Type|Description  
-----|----|-----------  
`group_id` | int32 | Identifier of the group  
`everyone_is_administrator` | Bool | New value of everyone_is_administrator  

  ## Example
  
  * Gives all members of group `1234567890` the administrator rights.
  
  ```lua
  toggleGroupAdministrators(1234567890, 1)
  ```
  
  Response:
  
  ```js
  {
    _ = "ok"
  }
  ```
  
  * Revokes all members of group `1234567890` the administrator rights.
  
  ```lua
  toggleGroupAdministrators(1234567890, 0)
  ```
  
  Response:
  
  ```js
  {
    _ = "ok"
  }
  ```  
