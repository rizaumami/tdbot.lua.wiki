Returns current state of two-step verification.  

```lua
getPasswordState()
```

## Example

* Get current state of two-step verification.  
  
  ```lua
  getPasswordState()
  ```
  
  Response:
  
  ```js
  {
    ["@type"] = "passwordState",
    has_password = true,
    has_recovery_email = true,
    password_hint = "sorry, no hint for you",
    unconfirmed_recovery_email_pattern = ""
  }
  ```
