Creates a new temporary password for processing payments.

```lua
createTemporaryPassword(password, valid_for)
```

Field|Type|Description  
-----|----|-----------  
`password` | string | Persistent user password     
`valid_for` | int32 | Time during which the temporary password will be valid, in seconds; should be between 60 and 86400

## Example

* Creates new temporary "This is a secret password" password for payments processing that valid for 600 seconds.  

  ```lua
  createTemporaryPassword('This is a secret password', 600)
  ```

  Response:

  ```js
  {
    ["@type"] = "temporaryPasswordState",
    has_password = true,
    valid_for = 600
  }
  ```
