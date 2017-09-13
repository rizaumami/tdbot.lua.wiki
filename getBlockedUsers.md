Returns users blocked by the current user.

```lua
getBlockedUsers(offset, limit)
```  

Field|Type|Description  
-----|----|-----------  
`offset` | int32 | Number of users to skip in result, must be non-negative     
`limit` | int32 | Maximum number of users to return, can't be greater than 100    

## Example
  
  * Get `10` users blocked by the current user.
  
  ```lua
  getBlockedUsers(0, 10)
  ```
  
  Response:
  
  ```js
  {
    _ = "users",
    total_count = 9,
    user_ids = {
      111111111,
      123456123,
      234543221,
      978379478,
      666666666,
      999978881,
      112233445,
      555555555,
      [0] = 109839758
    }
  }
  ```
  
