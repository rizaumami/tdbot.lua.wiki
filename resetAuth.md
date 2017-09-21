Logs out user.  
If force == false, begins to perform soft log out, returns authStateLoggingOut after completion.  
If force == true then succeeds almost immediately without cleaning anything at the server, but returns error with code 401 and description "Unauthorized".  

```lua
resetAuth(force)
```

Field|Type|Description  
-----|----|-----------  
`force` | Bool | If true, just delete all local data. Session will remain in list of active sessions    

## Example
  
  * Logs out currently logged in user. Do not delete local data.  
  
  ```lua
  resetAuth(0)
  ```
  
  Response:
  
  ```js
  {
    _ = "authStateLoggingOut"
  }
  ```
