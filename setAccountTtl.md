Changes the period of inactivity after which the account of the current user will automatically be deleted.

```lua
setAccountTtl(ttl, callback, data)
```

Field|Type|Description  
-----|----|-----------  
`ttl` | int32 | Number of days of inactivity before the account will be flagged for deletion; should range from 30-366 days.

## Example

* Set TTL to 365 days.

  ```lua
  setAccountTtl(365)
  ```

  Response:

  ```js
  {
    ["@type"] = "ok"
  }  
  ```
