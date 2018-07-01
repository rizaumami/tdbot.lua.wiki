Returns the period of inactivity after which the account of the current user will automatically be deleted.

```lua
getAccountTtl(callback, data)
```

## Example
  
* Returns period of inactivity, after which the account of currently logged in user will be automatically deleted.
  
  ```lua
  getAccountTtl()
  ```
  
  Response:
  
  ```js
  {
    ["@type"] = "accountTtl",
    days = 182
  }
  ```
  
