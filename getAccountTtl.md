Returns period of inactivity, after which the account of currently logged in user will be automatically deleted.

```lua
getAccountTtl()
```

## Example
  
  * Returns period of inactivity, after which the account of currently logged in user will be automatically deleted.
  
  ```lua
  getAccountTtl()
  ```
  
  Response:
  
  ```js
  {
    _ = "accountTtl",
    days = 365
  }
  ```
  
