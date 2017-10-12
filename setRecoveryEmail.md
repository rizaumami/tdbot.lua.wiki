Changes user recovery email.  
If new recovery email is specified, then error EMAIL_UNCONFIRMED is returned and email will not be changed until email confirmation.  
Application should call getPasswordState from time to time to check if email is already confirmed.  
If new_recovery_email coincides with the current set up email succeeds immediately and aborts all other requests waiting for email confirmation.

```lua
setRecoveryEmail(passwdord, new_recovery_email)
```  
  
Field|Type|Description  
-----|----|-----------  
`password` | string | Current user password   
`new_recovery_email` | string | New recovery email  
