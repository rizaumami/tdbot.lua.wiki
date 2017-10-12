Recovers password with recovery code sent to email.  
Works only when getAuthState returns authStateWaitPassword.  
Returns authStateOk on success.

```lua
recoverAuthPassword(recovery_code)
```  

Field|Type|Description  
-----|----|-----------  
`recovery_code` | string | Recovery code to check    
