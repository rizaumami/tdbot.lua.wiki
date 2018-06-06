Closes the TDLib instance after a proper logout.  
Requires an available network connection.  
All local data will be destroyed.  
After the logout completes, `updateAuthorizationState` with `authorizationStateClosed` will be sent.

```lua
logOut()
```

## Example

* Closes the TDLib instance after a proper logout. 

  ```lua
  logOut()
  ```

  Response:

  ```js
  {
    ["@type"] = "ok"
  }
  ```
