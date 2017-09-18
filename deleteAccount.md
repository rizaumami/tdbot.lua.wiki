Deletes the account of currently logged in user, deleting from the server all information associated with it.  
Account's phone number can be used to create new account, but only once in two weeks.

```lua
deleteAccount(reason)
```  

Field|Type|Description  
-----|----|-----------  
`reason` | string | Optional reason of account deletion    

## Example
  
  * Deletes the account of currently logged in user, deleting from the server all information associated with it.  
  
  ```lua
  deleteAccount('Testing tdbot.lua')
  ```  
  
  Response:
  
  I've got error code 500, but the account was deleted.
  
  ```js
  {
    _ = "error",
    code = 500,
    message = "Receive false as result of the request"
  }
  ```
