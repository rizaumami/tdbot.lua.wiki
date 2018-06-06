Recovers the password using a recovery code sent to an email address that was previously set up.

```lua
recoverPassword(recovery_code)
```  

Field|Type|Description  
-----|----|-----------  
`recovery_code` | string | Recovery code to check    

## Example

* Recovers the password using a recovery code sent to an email address that was previously set up.

  ```lua
  recoverPassword('1234')
  ```
  
  Response:
  
  ```js
  {
    ["@type"] = "passwordState",
    has_password = true,
    has_recovery_email_address = true,
    password_hint = "",
    unconfirmed_recovery_email_address_pattern = ""
  }
  ```