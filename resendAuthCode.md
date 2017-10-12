Resends authentication code to the user.  
Works only when getAuthState returns authStateWaitCode and next_code_type of result is not null.  
Returns authStateWaitCode on success.

```lua
resendAuthCode()
```  

Field|Type|Description  
-----|----|-----------  
