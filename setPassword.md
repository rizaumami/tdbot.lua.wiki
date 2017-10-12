Changes user password.    
If new recovery email is specified, then error EMAIL_UNCONFIRMED is returned and password change will not be applied until email confirmation.    
Application should call getPasswordState from time to time to check if email is already confirmed.

```lua
setPassword(old_password, new_password, new_hint, set_recovery_email, new_recovery_email)
```  
  
Field|Type|Description  
-----|----|-----------  
`old_password` | string | Old user password  
`new_password` | string | New user password, may be empty to remove the password  
`new_hint` | string | New password hint, can be empty  
`set_recovery_email` | Bool | Pass True, if recovery email should be changed   
`new_recovery_email` | string | New recovery email, may be empty  
