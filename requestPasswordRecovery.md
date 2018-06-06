Requests to send a password recovery code to an email address that was previously set up.

```lua
requestPasswordRecovery()
```  

## Example

* Requests to send a password recovery code to an email address that was previously set up.

  ```lua
  requestPasswordRecovery()
  ```

  Response:

  ```js
  {
    ["@type"] = "passwordRecoveryInfo",
    recovery_email_address_pattern = "an******a@email.com"
  }
  ```