Returns a recovery email address that was previously set up.  
This method can be used to verify a password provided by the user.

```lua
getRecoveryEmailAddress(password)
```

Field|Type|Description  
-----|----|-----------  
`password` | string | The password for the current user

## Example

* Returns a recovery email address that was previously set up.

  ```lua
  getRecoveryEmailAddress('m98TFcfhoo875')
  ```

  Response:

  ```js
  {
    ["@type"] = "recoveryEmailAddress",
    recovery_email_address = "anu@email.com"
  }
  ```
