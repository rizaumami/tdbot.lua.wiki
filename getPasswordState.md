Returns the current state of 2-step verification.

```lua
getPasswordState()
```

## Example

* Get the current state of two-step verification.  
  
  ```lua
  getPasswordState()
  ```
  
  Response:
  
  ```js
  {
    ["@type"] = "passwordState",
    has_password = true,
    has_recovery_email_address = true,
    password_hint = "sorry, no hint for you",
    unconfirmed_recovery_email_address_pattern = ""
  }
  ```
